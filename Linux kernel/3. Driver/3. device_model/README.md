## 1. Linux Device Model là gì

### 1.1. Vấn đề

Trên MCU không có khái niệm quản lý thiết bị. Ta biết chip nào nối vào đâu ngay lúc viết code và gọi thẳng hàm của nó.

Linux thì khác: một hệ thống có thể có hàng trăm thiết bị nằm trên nhiều loại bus khác nhau (platform, i2c, spi, pci, usb, mmc), xuất hiện và biến mất bất kỳ lúc nào. Kernel luôn phải trả lời được ba câu hỏi:

1. **Hiện có những thiết bị nào?** Thiết bị gắn cứng trong SoC thì biết từ Device Tree nhưng thiết bị USB thì chỉ biết khi người dùng cắm vào.
2. **Thiết bị này do driver nào điều khiển?** Driver có thể được build-in hoặc là module chỉ load khi cần.
3. **Làm sao cho user space biết?** Node trong `/dev` phải được tạo, quyền phải được đặt, ứng dụng phải biết thiết bị vừa xuất hiện.

Ngoài ra còn hai việc ít lộ ra hơn nhưng không kém quan trọng: biết lúc nào được phép giải phóng bộ nhớ của một thiết bị vừa bị rút ra và biết thứ tự suspend/resume các thiết bị.

Nếu mỗi bus tự giải quyết những việc này theo cách riêng thì kernel sẽ có hàng chục cơ chế trùng lặp và mỗi lần thêm một bus mới lại phải viết lại từ đầu.

### 1.2. Linux Device Model là gì

Linux Device Model (LDM) là cách kernel ghi nhớ toàn bộ phần cứng của hệ thống dưới dạng một cấu trúc dữ liệu chung, cộng với một bộ luật để thao tác trên cấu trúc đó. Cụ thể nó gồm ba thứ:

1. **Một bộ struct chung để mô tả mọi thứ.** Thiết bị là `struct device`, driver là `struct device_driver`, bus là `struct bus_type`, nhóm chức năng là `struct class`. Mọi driver và subsystem trong kernel, dù là I2C, USB, input hay network thì đều dùng đúng bốn struct này.
2. **Một cây đối tượng nằm trong RAM của kernel.** Mỗi thiết bị khi được phát hiện sẽ được đăng ký thành một node trên cây, nối với thiết bị cha của nó, đồng thời được đưa vào danh sách của bus và class mà nó thuộc về.
3. **Một bộ hàm lõi làm việc trên cây đó.** `device_register()`, `driver_register()`, cơ chế match/probe, uevent, đếm tham chiếu, power management. Các hàm này viết một lần, dùng chung cho mọi bus.

Ví dụ một board AM335x có cảm biến nhiệt độ TMP102 nối vào I2C2. Bên trong kernel, LDM lưu nó như sau:

```
Cây device (quan hệ cha-con)          Bus i2c                    Class hwmon
                                      +---------------------+    +-------------+
platform                              | devices: 2-0048     |    | hwmon0      |
 +-- 4819c000.i2c  (I2C controller)   | drivers: tmp102     |    +-------------+
      +-- i2c-2    (I2C adapter)      +---------------------+
           +-- 2-0048  (chip TMP102)  <-- thuộc bus i2c, driver = tmp102
                +-- hwmon0            <-- thuộc class hwmon
```

Cùng một thiết bị được móc vào nhiều chỗ: nó có vị trí trên cây cha-con, có tên trong danh sách của bus, có thể có tên trong danh sách của class. Nhờ vậy kernel tra được thiết bị theo nhiều cách: theo vị trí phần cứng, theo đường kết nối, theo chức năng.

Bản thân LDM không điều khiển phần cứng nào. Nó là cái khung nằm giữa driver và user space:

```
+-----------------------------------------------------------+
| User space:   /sys (sysfs)              /dev (udev)       |
+-----------------------------------------------------------+
        ^ đọc/ghi file                        ^ uevent
        |                                     |
+-----------------------------------------------------------+
| Driver và subsystem: omap_i2c, tmp102, tty, input, net... |
+-----------------------------------------------------------+
| Linux Device Model: device, device_driver, bus_type, class|
+-----------------------------------------------------------+
| kobject, kset, kref (lib/kobject.c)                       |
+-----------------------------------------------------------+
```

Cây đối tượng trong RAM là thứ userspace không nhìn thấy được nên kernel in nó ra thành thư mục trong `/sys`. Có thể nói `/sys` chính là LDM nhìn từ userspace.

### 1.3. LDM giải quyết vấn đề gì

Mỗi vấn đề ở mục 1.1 được giải quyết bởi một phần của LDM:

| Vấn đề | LDM giải quyết bằng |
|---|---|
| Hiện có những thiết bị nào? | Mỗi thiết bị là một `struct device` đăng ký vào cây chung, dù nó đến từ Device Tree, USB hay PCI |
| Thiết bị này do driver nào điều khiển? | Bus giữ danh sách device và driver, tự ghép cặp bằng `match()` rồi gọi `probe()` |
| Làm sao cho user space biết? | Cây đối tượng được expose qua sysfs, mỗi lần thêm/bớt device kernel phát uevent để udev tạo node trong `/dev` |
| Khi nào được giải phóng bộ nhớ? | Mọi đối tượng có bộ đếm tham chiếu, chỉ giải phóng khi không còn ai dùng |
| Suspend/resume theo thứ tự nào? | Cây cha-con cho sẵn thứ tự: suspend con trước cha, resume cha trước con |

Cách dễ thấy nhất giá trị của LDM là nhìn xem người viết driver phải làm gì. Driver TMP102 chỉ cần khai báo nó điều khiển được thiết bị nào rồi đăng ký vào bus:

```c
static const struct of_device_id tmp102_of_match[] = {
    { .compatible = "ti,tmp102" },   /* tôi điều khiển được chip này */
    { }
};

static struct i2c_driver tmp102_driver = {
    .driver = {
        .name           = "tmp102",
        .of_match_table = tmp102_of_match,
    },
    .probe  = tmp102_probe,
    .remove = tmp102_remove,
};

module_i2c_driver(tmp102_driver);    /* đăng ký driver vào bus i2c */
```

Driver không tự đi tìm chip, không tự tạo thư mục trong `/sys`, không tự gọi `mknod`. Phần còn lại do LDM làm:

- Tìm trên bus i2c device nào có `compatible = "ti,tmp102"` thấy `2-0048` thì gọi `tmp102_probe()`.
- Tạo `/sys/bus/i2c/drivers/tmp102/` và symlink `driver` trong thư mục của `2-0048`.
- Phát uevent để udev biết và load module nếu cần.
- Gọi `tmp102_remove()` khi `rmmod` hoặc khi device biến mất và chỉ giải phóng `struct device` khi không còn ai dùng.
- Suspend chip trước I2C controller khi hệ thống ngủ.

## 2. kobject, kref và kset

Device Model phải quản lý hàng nghìn đối tượng (device, driver, bus, class) với các yêu cầu chung:

- Tổ chức theo cây (thiết bị con nằm dưới thiết bị cha, bus chứa danh sách device...)
- Hiển thị ra sysfs (`/sys`) để userspace xem và cấu hình
- Biết khi nào được phép giải phóng bộ nhớ, vì một đối tượng có thể vẫn đang được nhiều nơi sử dụng (một file sysfs đang mở, một tiến trình đang giữ `/dev/mydev`...)
- Báo sự kiện cho user space khi thiết bị xuất hiện/biến mất (uevent)

Thay vì mỗi loại đối tượng tự làm lại các việc trên, kernel gom chúng vào một lớp cơ sở là kobject. Có thể hình dung theo kiểu hướng đối tượng:

| Khái niệm | Tương đương OOP | Vai trò |
| --------- | --------------- | ------- |
| kobject   | Lớp cơ sở (base class)    | Tên, cha, bộ đếm tham chiếu, thư mục sysfs |
| ktype     | Bảng phương thức (vtable) | Cách release, cách đọc/ghi attribute |
| kset      | Một tập hợp/container     | Gom nhiều kobject, xử lý uevent |
| kref      | Smart pointer             | Đếm tham chiếu, gọi hàm release khi về 0 |

### 2.1. kobject

Cấu trúc bên trong `struct kobject`

```c
struct kobject {
    const char        *name;     /* tên thư mục trong /sys */
    struct list_head   entry;
    struct kobject    *parent;   /* thư mục cha -> quyết định vị trí trong cây sysfs */
    struct kset       *kset;     /* tập hợp mà nó thuộc về */
    const struct kobj_type *ktype;  /* release() và attribute mặc định */
    struct kernfs_node *sd;      /* node tương ứng trong sysfs */
    struct kref        kref;     /* bộ đếm tham chiếu */
    ...
};
```

`kobject` gần như không bao giờ đứng một mình. Driver không dùng nó trực tiếp mà dùng `struct device`, struct này đã nhúng một `kobject` bên trong:

```c
struct device {
    struct kobject kobj;        /* nhúng kobject -> tự có thư mục trong /sys */
    struct device *parent;
    struct bus_type *bus;
    struct device_driver *driver;
    ...
};
```

Dùng `struct device` thì được: thư mục trong sysfs, cơ chế match với driver, uevent, power management, devres. Tự tạo `kobject` trần thì chỉ được một thư mục rỗng và phải tự làm mọi thứ còn lại. Thử trực tiếp ta sẽ thấy rõ:

```c
static struct kobject *my_kobj;

static int __init my_init(void)
{
    /* kernel_kobj là kobject của /sys/kernel */
    my_kobj = kobject_create_and_add("my_kobj", kernel_kobj);
    if (!my_kobj) return -ENOMEM;

    return 0;
}

static void __exit my_exit(void)
{
    kobject_put(my_kobj);
}
```

```bash
ls -a /sys/kernel/my_kobj/
# .  ..                       <- thư mục có thật nhưng không có file nào

# Không xuất hiện ở bất kỳ góc nhìn nào khác
ls /sys/devices/ | grep my_kobj    # không có
ls /sys/class/   | grep my_kobj    # không có
ls /dev/         | grep my_kobj    # không có
```

Vị trí thư mục do `parent` quyết định: truyền `kernel_kobj` thì ra `/sys/kernel/my_kobj`, truyền `NULL` thì nằm thẳng ở `/sys/my_kobj`. Không có `uevent`, không có `power/`, không có `subsystem` vì ba thứ đó là file do `device_add()` tạo chứ không phải của kobject.

**Mối liên hệ với sysfs**

| Trong kernel      | Trong sysfs |
| ----------------- | ----------- |
| Một kobject       | Một thư mục |
| kobj->parent      | Thư mục cha |
| Một attribute     | Một file trong thư mục đó |
| Liên kết giữa các kobject	| Một symlink |

Ví dụ: `/sys/devices/platform/soc/40005400.i2c/i2c-1/1-0076/` là một chuỗi kobject lồng nhau, mỗi tầng là một struct device có kobject bên trong.

### 2.2. ktype

Ktype định nghĩa hành vi chung cho một nhóm kobject cùng loại:

```c
struct kobj_type {
    void (*release)(struct kobject *kobj);           /* bắt buộc */
    const struct sysfs_ops *sysfs_ops;               /* show/store chung */
    const struct attribute_group **default_groups;   /* attribute mặc định */
    /* namespace, get_ownership ... */
};
```

`release()` là phần quan trọng nhất. Kernel gọi hàm này khi bộ đếm tham chiếu về 0 và đây là nơi duy nhất được phép giải phóng struct chứa kobject:

```c
static void my_obj_release(struct kobject *kobj)
{
    struct my_obj *obj = to_my_obj(kobj);
    kfree(obj);
}
```

Nếu kobject không có `release()`, kernel sẽ in cảnh báo vì đó gần như chắc chắn là lỗi quản lý bộ nhớ.

`sysfs_ops` gồm hai hàm `show` (gọi khi user đọc file) và `store` (gọi khi user ghi file). Chúng nhận `struct attribute *` và chuyển tiếp đến hàm cụ thể của từng attribute.

### 2.3. kset

`kset` vừa là một kobject, vừa là danh sách các kobject thành viên.

```c
struct kset {
    struct list_head list;              /* danh sách các kobject con */
    spinlock_t list_lock;
    struct kobject kobj;                /* bản thân kset cũng là kobject */
    const struct kset_uevent_ops *uevent_ops;
};
```

Nó đóng vai trò:

- Nhóm các đối tượng cùng loại lại, ví dụ tất cả device trên một bus.
- Là nơi phát **uevent**: khi một thành viên được thêm hoặc bỏ thì kset chịu trách nhiệm thông báo cho userspace.

Ví dụ trong thực tế: mỗi `bus_type` có các kset nội bộ tương ứng với `/sys/bus/<bus>/devices/` và `/sys/bus/<bus>/drivers/`. Mỗi class có kset tương ứng với `/sys/class/<class>/`.

:::warning Lưu ý
kset quyết định đối tượng thuộc nhóm nào, còn parent quyết định đối tượng nằm ở đâu trong cây sysfs. Hai thứ này có thể khác nhau. Đó là lý do một thiết bị thật nằm ở `/sys/devices/...` (theo cây cha-con phần cứng), còn `/sys/bus/i2c/devices/` và `/sys/class/...` chỉ chứa symlink trỏ về.
:::

### 2.4. Reference counting và kref

Giả sử ta rút một thiết bị USB hoặc gỡ module, trong khi lúc đó:

- Một tiến trình đang đọc file sysfs của thiết bị
- Một driver khác đang giữ con trỏ đến nó

Nếu giải phóng bộ nhớ ngay thì các bên kia sẽ truy cập vùng nhớ đã bị giải phóng, gây crash hoặc lỗ hổng bảo mật. Giải pháp: đếm xem có bao nhiêu nơi đang dùng đối tượng, chỉ giải phóng khi không còn ai.

Khi đếm về 0, kernel gọi callback `release()` của device. Từ đó có ba quy tắc:

- **Không bao giờ `kfree()` một `struct device`.** Bộ nhớ phải được giải phóng trong `release()` vì chỉ kernel biết lúc nào không còn ai tham chiếu.
- **Không giữ con trỏ device sau `remove()`.** Sau khi `remove()` trả về, driver phải coi như device không còn. Nếu cần dùng tiếp, phải `get_device()` trước và `put_device()` sau.
- **Hủy mọi thứ chạy nền trong `remove()`.** Timer, workqueue, thread phải bị dừng và chờ xong (`del_timer_sync`, `cancel_work_sync`) trước khi tài nguyên bị tháo. Bỏ qua bước này là nguồn gốc kinh điển của crash lúc `rmmod`.

## 3. Bốn struct cốt lõi của device model

LDM định nghĩa bốn struct mà mọi bus, driver và subsystem đều dùng:

| Loại đối tượng   | Cấu trúc đại diện trong kernel  | Mô tả                                             |
| ---------------- | ------------------------------- | ------------------------------------------------- |
| **Device**       | `struct device`                 | Thiết bị vật lý hoặc logic                        |
| **Driver**       | `struct device_driver`          | Trình điều khiển cho thiết bị                     |
| **Bus**          | `struct bus_type`               | Kiểu bus kết nối (I2C, SPI, platform, PCI,...)    |
| **Class**        | `struct class`                  | Nhóm logic của các thiết bị (net, leds, input,...)|

### 3.1. struct device

Controller I2C trong SoC, chip cảm biến trên bus I2C, cổng `ttyS0`, card mạng `eth0` hay thẻ nhớ `mmcblk0` đều là `struct device`. Kernel không có cơ chế quản lý riêng cho từng loại thiết bị. Các struct chuyên biệt chỉ là lớp vỏ nhúng `struct device` bên trong và thêm thông tin riêng của bus hoặc subsystem:

```c
struct platform_device {
    const char      *name;
    int              id;
    struct device    dev;            /* phần LDM */
    u32              num_resources;
    struct resource *resource;       /* vùng thanh ghi, IRQ lấy từ DT */
    ...
};

struct i2c_client {
    unsigned short      addr;        /* địa chỉ slave */
    struct i2c_adapter *adapter;     /* nằm trên controller nào */
    struct device       dev;         /* phần LDM */
    ...
};
```

Tương tự với `spi_device`, `usb_device`, `pci_dev`, `input_dev`, `net_device`, `gendisk`... LDM chỉ làm việc với phần `struct device` bên trong. Khi cần thông tin riêng, kernel đi ngược ra struct bọc ngoài bằng `container_of`, ví dụ `to_platform_device(dev)` hay `to_i2c_client(dev)`.

Vậy các device khác nhau ở đâu? Ở giá trị của vài trường trong `struct device`:

```c
struct device {
    struct kobject             kobj;     /* thư mục trong /sys */
    struct device             *parent;   /* thiết bị cha */
    const struct bus_type     *bus;      /* thuộc bus nào -> tham gia match/probe */
    struct device_driver      *driver;   /* driver đang bind, NULL nếu chưa có */
    const struct class        *class;    /* thuộc nhóm chức năng nào */
    const struct device_type  *type;     /* phân loại nhỏ trong cùng bus/class */
    dev_t                      devt;     /* major:minor, khác 0 thì có node /dev */
    struct device_node        *of_node;  /* node Device Tree sinh ra device này */
    ...
};
```

| Trường | Ý nghĩa |
|---|---|
| `parent` | Thiết bị cha, quyết định vị trí trong cây `/sys/devices`. Chip nhiệt độ trên bus I2C có parent là I2C controller, controller lại có parent là bus nội của SoC. Không có parent thì device nằm ở `/sys/devices/virtual/` |
| `bus` | Device nằm trên bus nào. Có giá trị thì device xuất hiện trong `/sys/bus/<bus>/devices` và được bus mang đi match với driver |
| `driver` | Driver đang điều khiển device. Có giá trị nghĩa là đã probe thành công |
| `class` | Nhóm chức năng. Có giá trị thì device xuất hiện trong `/sys/class/<class>` |
| `devt` | Số `major:minor`. Khác 0 thì uevent mang `MAJOR`/`MINOR` và udev tạo node trong `/dev` |
| `type` | Phân biệt các device cùng bus hoặc cùng class. Trên bus i2c, `i2c-2` có type adapter còn `2-0048` có type client. Trong class block, `mmcblk0` có type disk còn `mmcblk0p1` có type partition |
| `of_node` | Node Device Tree mô tả device này |

Nói cách khác, loại thiết bị trong Linux không phải là một struct khác mà là cùng một `struct device` được đặt các trường khác nhau.

Để thấy từng trường đóng góp gì, hãy đăng ký một device không đặt trường nào cả:

```c
static void my_dev_release(struct device *dev) { }

static struct device my_dev = {
    .init_name = "my_dev",
    .release   = my_dev_release,
};

device_register(&my_dev);
device_unregister(&my_dev);
```

Device này không có `parent`, `bus`, `class` lẫn `devt`:

```bash
# Bản thật nằm ngay dưới /sys/devices vì parent == NULL
ls /sys/devices/my_dev/
# power  uevent

# File uevent có mặt nhưng rỗng
cat /sys/devices/my_dev/uevent
#                           <- không in gì

# Không xuất hiện ở ba góc nhìn còn lại
ls /sys/bus/*/devices/ | grep my_dev   # không có  (dev->bus   == NULL)
ls /sys/class/         | grep my_dev   # không có  (dev->class == NULL)
ls /dev/my_dev                         # không có  (dev->devt  == 0)
```

So với kobject trần ở mục 2.1 ta được thêm thư mục `power/` cho runtime PM và file `uevent`. Nhưng `uevent` rỗng là có lý do: kernel chỉ phát uevent cho device thuộc một bus hoặc một class, device này không thuộc cái nào nên udev hoàn toàn không biết nó tồn tại. Một `struct device` không `bus` và không `class` vì vậy gần như vô dụng, nó chỉ là chỗ để treo attribute. Đặt `bus` hay `class` vào chính là nội dung hai mục tiếp theo.

### 3.2. struct bus_type

Bus là trung tâm của device model. Mỗi bus giữ hai danh sách là device đang có và driver đã đăng ký, đồng thời cung cấp hàm để ghép chúng:

```c
struct bus_type {
    const char *name;                    /* "platform", "i2c", "spi"... */
    int (*match)(struct device *dev, struct device_driver *drv);
    int (*probe)(struct device *dev);
    int (*remove)(struct device *dev);
    int (*uevent)(struct device *dev, struct kobj_uevent_env *env);
    ...
};
```

`match()` là thứ quyết định device này có phải của driver kia không và mỗi bus trả lời theo cách riêng: i2c so theo `compatible`/địa chỉ, usb so theo vendor/product ID, platform so theo `compatible` trong Device Tree. Cơ chế chung ở mục 6.

### 3.3. struct device_driver

```c
struct device_driver {
    const char *name;
    struct bus_type *bus;             /* driver này thuộc bus nào */
    int  (*probe)(struct device *dev);
    void (*remove)(struct device *dev);
    const struct of_device_id *of_match_table; /* bảng compatible cho DT */
    ...
};
```

Driver không tự tìm thiết bị. Nó khai báo "tôi lái được những thứ khớp bảng này" rồi đăng ký vào bus, còn việc ghép là của bus.

### 3.4. struct class

Bus trả lời câu hỏi: phần cứng này được kết nối thế nào và driver nào điều khiển nó? Nhưng user space thường không quan tâm điều đó. Một ứng dụng muốn bật đèn chỉ cần biết đây là một cái đèn, không quan tâm đèn đó nối vào GPIO của SoC, nằm trên chip mở rộng I2C hay được điều khiển bằng PWM.

Class là góc nhìn theo chức năng: gom tất cả thiết bị cùng chức năng vào một chỗ và cho chúng cùng một giao diện, bất kể phần cứng bên dưới.

Đây chính là lý do `class_create()` xuất hiện trong bài [Character Driver](../4.%20char_driver/README.md): nó đăng ký thiết bị vào một nhóm chức năng để udev biết cần tạo node nào trong `/dev`.

Lấy lại device ở mục 3.1 nhưng lần này gắn `class` và `devt` vào:

```c
static dev_t devno;
static struct class  *my_class;
static struct device *my_dev;

alloc_chrdev_region(&devno, 0, 1, "mydev");
my_class = class_create("myclass");
my_dev   = device_create(my_class, NULL, devno, NULL, "mydev0");
```

`class_create()` tạo ra thư mục nhóm, lúc này còn rỗng:

```bash
ls /sys/class/myclass/
# (trống, chưa có thành viên)
```

`device_create()` tạo thành viên đầu tiên. Vì `parent` là `NULL` nhưng `class` khác `NULL`, kernel đặt bản thật vào nhánh `virtual`:

```bash
# Bản thật
ls /sys/devices/virtual/myclass/mydev0/
# dev  power  subsystem  uevent

# Các góc nhìn khác đều là symlink trỏ về bản thật
ls -l /sys/class/myclass/mydev0
# -> ../../devices/virtual/myclass/mydev0
ls -l /sys/dev/char/240:0
# -> ../../devices/virtual/myclass/mydev0
ls -l /sys/devices/virtual/myclass/mydev0/subsystem
# -> ../../../../class/myclass
```

`devt` khác 0 nên device có thêm file `dev`, có entry trong `/sys/dev/char` và uevent mang đủ thông tin để udev `mknod`:

```bash
cat /sys/devices/virtual/myclass/mydev0/dev
# 240:0

cat /sys/devices/virtual/myclass/mydev0/uevent
# MAJOR=240
# MINOR=0
# DEVNAME=mydev0

ls -l /dev/mydev0
# crw------- 1 root root 240, 0 Jan  1 00:00 /dev/mydev0
```

Đổi lại so với mục 3.1: cùng một `struct device`, chỉ thêm hai trường mà userspace đã mở được thiết bị. Nhưng vẫn không có driver nào bind, vì `dev->bus` là `NULL` nên device không đi qua match/probe:

```bash
ls /sys/devices/virtual/myclass/mydev0/driver
# ls: cannot access ...: No such file or directory
```

### 3.5.Phân biệt bus device và class device

Vì `bus` và `class` là hai trường quyết định, dựa vào việc device sinh ra từ đâu và có cần driver hay không, có thể chia device thành hai loại.

**Loại 1: bus device, được tạo từ mô tả phần cứng và chờ driver probe**

Kernel biết có thiết bị này nhờ mô tả phần cứng (Device Tree, ACPI) hoặc nhờ bus tự dò ra (USB, PCI). Device được tạo trước, gắn vào một bus và lúc đầu chưa có ai điều khiển. Nó nằm chờ bus tìm được driver phù hợp để gọi `probe()`.

Với Device Tree, quá trình diễn ra theo từng tầng. Ví dụ cảm biến nhiệt độ TMP102 nối vào I2C2 của AM335x:

```
Boot: kernel đọc DTB
  |
  v
of_platform_populate()
  |   tạo platform_device cho node con của / và của simple-bus
  v
platform_device "4819c000.i2c"
  |   platform bus match compatible -> omap_i2c probe()
  v
omap_i2c đăng ký adapter i2c-2
  |   i2c core duyệt node con của controller trong DT
  v
i2c_client "2-0048"
  |   i2c bus match compatible -> tmp102 probe()
  v
tmp102 đã điều khiển chip
```

Không phải node DT nào cũng thành platform device. Node nằm dưới một I2C hay SPI controller sẽ thành `i2c_client` hay `spi_device` và chỉ được tạo sau khi chính controller đó probe xong.

Để quan sát loại này mà không cần sửa Device Tree, có thể tự đăng ký một platform device bằng code:

```c
static struct platform_device my_pdev = {
    .name = "my-led",
    .id   = 0,                 /* -> tên device là "my-led.0" */
};

platform_device_register(&my_pdev);
```

```bash
ls /sys/devices/platform/my-led.0/
# driver_override  modalias  power  subsystem  uevent

# Có bus -> xuất hiện trong /sys/bus, subsystem trỏ về bus chứ không phải class
ls -l /sys/bus/platform/devices/my-led.0
# -> ../../../devices/platform/my-led.0
ls -l /sys/devices/platform/my-led.0/subsystem
# -> ../../../bus/platform

cat /sys/devices/platform/my-led.0/modalias
# platform:my-led

# Chưa driver nào đăng ký -> nằm chờ, chưa bind
ls /sys/devices/platform/my-led.0/driver
# ls: cannot access ...: No such file or directory
```

Đến đây device đã có mặt đầy đủ trong `/sys` nhưng chưa hoạt động. Load tiếp module driver:

```c
static struct platform_driver my_drv = {
    .probe  = my_probe,
    .driver = { .name = "my-led" },
};

platform_driver_register(&my_drv);
```

Bus match theo tên, `probe()` chạy và hai bên được nối bằng một cặp symlink đối xứng:

```bash
# Chiều device -> driver
ls -l /sys/devices/platform/my-led.0/driver
# -> ../../../bus/platform/drivers/my-led

# Chiều driver -> device
ls /sys/bus/platform/drivers/my-led/
# bind  my-led.0  uevent  unbind
ls -l /sys/bus/platform/drivers/my-led/my-led.0
# -> ../../../../devices/platform/my-led.0

# uevent giờ có thêm DRIVER
cat /sys/devices/platform/my-led.0/uevent
# DRIVER=my-led
# MODALIAS=platform:my-led
```

Cặp symlink này là dấu hiệu duy nhất đáng tin để biết một bus device đã được driver nhận hay chưa.

**Loại 2: class device, do driver hoặc subsystem tạo ra**

Device loại này không có trong Device Tree và cũng không do bus dò ra. Nó được tạo bên trong code của driver, thường là trong `probe()` của một bus device để đưa chức năng của phần cứng ra cho user space. Trong ví dụ trên, driver `tmp102` tạo ra `hwmon0` để user space đọc nhiệt độ. Đặc điểm:

- `dev->class` có giá trị, còn `dev->bus` là NULL nên không đi qua match/probe và không có driver nào bind.
- Thường có `devt` nên udev tạo được node trong `/dev`.
- Thường lấy bus device làm parent nên nằm ngay dưới nó trong `/sys/devices`.

| Loại | Driver tạo bằng | Trong `/sys/class` | Node `/dev` |
|---|---|---|---|
| Character device | `device_create()` | `/sys/class/<class>/mydev` | `/dev/mydev` |
| misc | `misc_register()` | `/sys/class/misc/watchdog` | `/dev/watchdog` |
| tty | `uart_add_one_port()` | `/sys/class/tty/ttyS0` | `/dev/ttyS0` |
| input | `input_register_device()` | `/sys/class/input/event0` | `/dev/input/event0` |
| block | `add_disk()` | `/sys/class/block/mmcblk0` | `/dev/mmcblk0` |
| net | `register_netdev()` | `/sys/class/net/eth0` | không có |
| led | `led_classdev_register()` | `/sys/class/leds/<tên>` | không có |
| hwmon | `hwmon_device_register_with_info()` | `/sys/class/hwmon/hwmon0` | không có |

Ví dụ ở mục 3.4 là class device nhưng còn thiếu một thứ: nó truyền `parent` là `NULL` nên nằm trong `virtual`. Khi được tạo trong `probe()` của bus device vừa nói ở trên thì chỉ cần đổi đúng một tham số:

```c
/* trong probe() của platform driver my-led, pdev là bus device */
my_dev = device_create(my_class, &pdev->dev, devno, NULL, "mydev0");
```

```bash
ls -d /sys/devices/platform/my-led.0/mydev0
# /sys/devices/platform/my-led.0/mydev0

ls /sys/devices/virtual/ | grep myclass
# không có

ls -l /sys/class/myclass/mydev0
# -> ../../devices/platform/my-led.0/mydev0

ls /dev/mydev0
# /dev/mydev0
```

### 3.6. Quan hệ giữa chúng

```
          bus_type "i2c"                      class "hwmon"
                |                                   |
        +-------+--------+                          |
   device_driver     bus device               class device
    "tmp102"          "2-0048"  <--- parent ---  "hwmon0"
        |                |                          ^
   of_match_table    parent = i2c adapter           |
        +---- match -----+                          |
              probe()  ------------ tạo ------------+
```

- Một bus device thuộc đúng một bus, còn giao diện cho user space là một class device khác thuộc một class.
- Một driver thuộc đúng một bus và điều khiển được nhiều device cùng lúc.
- Một device tại một thời điểm được bind bởi nhiều nhất một driver.

Chuỗi sự kiện điển hình nối tất cả lại với nhau: bus device xuất hiện, bus match và gọi `probe()` của driver, trong `probe()` driver tạo class device, kernel phát uevent và udev tạo node trong `/dev` cho ứng dụng dùng.

## 4. Cây /sys

Sysfs là một virtual filesystem trong linux kernel, được dùng để user space có thể tương tác với các đối tượng trong kernel như device, driver, subsystem và bus.

Sysfs giúp user:
- Xem trạng thái của kernel, thiết bị, hoặc driver.
- Điều khiển cấu hình phần cứng khi runtime
- Debug

### 4.1. Nhìn tổng quan LDM từ /sys

Cách nhanh nhất để thấy LDM là nhìn vào `/sys` vì sysfs chính là cây đối tượng của LDM được in ra thành thư mục:

```bash
ls /sys
# block  bus  class  dev  devices  firmware  fs  kernel  module  power
```

Các thư mục cần biết:

| Thư mục | Nội dung |
|---|---|
| `/sys/devices` | Mọi device, theo đúng quan hệ parent/child |
| `/sys/bus/<bus>/devices` | Symlink tới các bus device nằm trên bus đó |
| `/sys/bus/<bus>/drivers` | Driver đã đăng ký vào bus, kèm symlink tới device đã bind |
| `/sys/class/<class>` | Symlink tới các class device cùng chức năng |
| `/sys/dev/char`, `/sys/dev/block` |  Symlink tới device có node trong `/dev` |
| `/sys/module` | Module đang load, và tham số của chúng |
| `/sys/firmware/devicetree` | Device Tree đang chạy, dạng cây thư mục |

Bốn thư mục đầu là bốn góc nhìn vào cùng một tập device và điểm dễ nhầm nhất là: chỉ `/sys/devices` là cây thật, tất cả chỗ khác chỉ là symlink trỏ về đó. Cùng một thiết bị xuất hiện ở nhiều nơi không phải vì có nhiều bản sao mà vì có nhiều cách tra cứu.

Lấy lại ví dụ TMP102 ở mục 3.5. Trong `/sys/devices` chỉ có một bản thật:

```
/sys/devices/platform/ocp/
+-- 4819c000.i2c/                  <- I2C controller (bus device, bus platform)
    +-- driver -> omap_i2c
    +-- i2c-2/                     <- I2C adapter
        +-- 2-0048/                <- chip TMP102 (bus device, bus i2c)
            +-- driver -> tmp102
            +-- hwmon/
                +-- hwmon0/        <- class device, do tmp102 tạo
                    +-- temp1_input
```

Các góc nhìn còn lại chỉ là symlink trỏ về cây trên:

```bash
ls -l /sys/bus/platform/devices/4819c000.i2c
# -> ../../../devices/platform/ocp/4819c000.i2c

ls -l /sys/bus/i2c/devices/2-0048
# -> ../../../devices/platform/ocp/4819c000.i2c/i2c-2/2-0048

ls -l /sys/class/hwmon/hwmon0
# -> ../../devices/platform/ocp/4819c000.i2c/i2c-2/2-0048/hwmon/hwmon0

# /dev/ttyS0 có major:minor là 4:64
ls -l /sys/dev/char/4:64
# -> ../../devices/platform/ocp/44e09000.serial/tty/ttyS0
```

Đọc đường dẫn là đọc được quan hệ phần cứng: `hwmon0` là giao diện hwmon của chip `2-0048`, chip này nằm trên adapter `i2c-2` của controller `4819c000.i2c`, controller nằm trên `ocp`, `ocp` nằm trên `platform`. Bus device có symlink `driver` và xuất hiện trong `/sys/bus`, còn class device thì không có `driver` và được tra cứu qua `/sys/class`.

### 4.2. Đi từ device sang driver và ngược lại

```bash
# Device này đang được driver nào điều khiển?
ls -l /sys/devices/platform/ocp/44e09000.serial/driver
# -> ../../../../bus/platform/drivers/omap_serial

# Hoặc đọc gọn hơn
cat /sys/devices/platform/ocp/44e09000.serial/uevent
# DRIVER=omap_serial
# OF_NAME=serial
# OF_FULLNAME=/ocp/serial@44e09000
# OF_COMPATIBLE_0=ti,am3352-uart

# Ngược lại: driver này đang điều khiển những device nào?
ls /sys/bus/platform/drivers/omap_serial/
# 44e09000.serial  48022000.serial  bind  unbind  uevent
```

Các entry dạng `44e09000.serial` là device đã match thành công. Nếu một device có mặt trong `/sys/devices` nhưng không có symlink `driver` nghĩa là chưa driver nào nhận nó. Đây là triệu chứng số một khi driver không chạy.

### 4.3. Một vài file luôn có trong mỗi thư mục device

```bash
ls /sys/devices/platform/ocp/44e09000.serial/
# driver  driver_override  modalias  of_node  power  subsystem  tty  uevent
```

| File | Ý nghĩa |
|---|---|
| `uevent` | Thông tin device dạng `KEY=value`; ghi vào đây để phát lại uevent |
| `subsystem` | Symlink tới bus hoặc class mà device thuộc về |
| `driver` | Symlink tới driver đang bind (không có nếu chưa bind) |
| `modalias` | Chuỗi để udev tra ra module cần load (mục 7) |
| `power/` | Trạng thái runtime PM |
| `of_node` | Symlink tới node Device Tree sinh ra device này (bài 6) |

## 5. Sysfs attribute

### 5.1. Cơ chế show/store hoạt động như thế nào

Khi user đọc file bằng `cat`, sysfs gọi:

```
show() -> ghi dữ liệu vào buffer (buf)
```

Khi user ghi file bằng `echo`, sysfs gọi:

```
store() -> nhận buffer (buf) chứa dữ liệu
```

Ngoài ra:
- Kích thước buffer mặc định ~ PAGE_SIZE (4KB).
- Giá trị trả về là số byte đã đọc/ghi.

**Khai báo attribute bằng macro**

Viết tay `struct device_attribute` khá rườm, nên kernel có macro. Ba macro hay dùng nhất:

| Macro | Quyền file | Hàm phải viết |
|---|---|---|
| `DEVICE_ATTR_RO(name)` | 0444 | `name_show()` |
| `DEVICE_ATTR_WO(name)` | 0200 | `name_store()` |
| `DEVICE_ATTR_RW(name)` | 0644 | `name_show()` và `name_store()` |

Tên hàm phải đúng quy ước `<name>_show` / `<name>_store`, vì macro ghép tên hộ:

```c
/* Tạo ra file "brightness" đọc/ghi được */
static ssize_t brightness_show(struct device *dev, struct device_attribute *attr, char *buf)
{
    struct led_dev *led = dev_get_drvdata(dev);

    return sysfs_emit(buf, "%d\n", led->brightness);
}

static ssize_t brightness_store(struct device *dev,
                                struct device_attribute *attr,
                                const char *buf, size_t count)
{
    struct led_dev *led = dev_get_drvdata(dev);
    int val, ret;

    ret = kstrtoint(buf, 0, &val);     /* parse chuỗi -> số */
    if (ret) return ret;               /* chuỗi rác -> trả lỗi */

    if (val < 0 || val > 255) return -EINVAL;

    led->brightness = val;
    return count;                      /* trả về số byte đã nhận */
}

static DEVICE_ATTR_RW(brightness);
```

Hai điểm hay sai:

- `store()` phải trả về `count` khi thành công, không phải 0. Trả 0 làm `echo` bị treo trong vòng lặp ghi lại.
- Dùng `sysfs_emit()` thay cho `sprintf()`. Nó nhận biết `buf` là trang 4KB của sysfs và tự chặn tràn.

### 5.2. Quản lý nhóm attribute

Khi có nhiều file, thay vì gọi `sysfs_create_file` nhiều lần, ta dùng nhóm:

```c
static struct attribute *my_attrs[] = {
    &my_attribute1.attr,
    &my_attribute2.attr,
    NULL,
};

static const struct attribute_group my_attr_group = {
    .attrs = my_attrs,
};
```

Rồi đăng ký:

```c
sysfs_create_group(my_kobj, &my_attr_group);
```

$\rightarrow$ Tạo đồng loạt nhiều file.

Cách trên vẫn phải tự gọi `sysfs_remove_group()` khi gỡ. Với driver bind vào device, có cách sạch hơn: khai báo nhóm vào `struct device_driver` và để kernel tự tạo/tự xoá đúng lúc:

```c
static struct attribute *led_attrs[] = {
    &dev_attr_brightness.attr,     /* DEVICE_ATTR_RW(brightness) sinh ra tên này */
    NULL,
};
ATTRIBUTE_GROUPS(led);             /* tạo biến led_groups */

static struct platform_driver led_driver = {
    .driver = {
        .name       = "my-led",
        .dev_groups = led_groups,  /* kernel tạo file sau probe, xoá trước remove */
    },
    ...
};
```

### 5.3. Quy ước khi thêm attribute mới

sysfs là ABI: một khi file đã có tên và định dạng, script của người dùng sẽ phụ thuộc vào nó, và kernel không được phá vỡ. Vì vậy có vài quy ước cứng:

- **Một file một giá trị.** Không nhồi nhiều trường vào một file, không in bảng, không JSON. Cần nhiều giá trị thì tạo nhiều file.
- **Không log, không in câu giải thích.** `cat` ra đúng con số hoặc đúng chuỗi, kèm `\n`.
- **Dùng đơn vị chuẩn của subsystem.** Ví dụ hwmon quy định nhiệt độ tính bằng milli-độ C; tự đổi đơn vị là làm hỏng mọi tool đang có.
- **Attribute mới cần được mô tả trong `Documentation/ABI/`** nếu định đưa driver lên mainline.
- Những thứ không ổn định, mang tính chẩn đoán, thuộc về `debugfs`, không phải sysfs.

## 6. Cơ chế match và probe tổng quát

Device và driver xuất hiện độc lập và không theo thứ tự nào: device có thể có trước (gắn cứng trong Device Tree, kernel tạo lúc boot) hoặc driver có trước (module load sẵn rồi mới cắm USB). Device model xử lý bằng cách thử ghép ở cả hai chiều:

```
device_register(dev)                  driver_register(drv)
       |                                      |
       v                                      v
thêm vào danh sách device         thêm vào danh sách driver
của bus                           của bus
       |                                      |
       +--> duyệt mọi driver            duyệt mọi device chưa bind
            của bus này                 của bus này
                    |                           |
                    +------- bus->match() ------+
                                   | match
                                   v
                          driver->probe(dev)
```

Nghĩa là dù thứ tự thế nào, hễ có một bên mới xuất hiện là kernel lại thử ghép với toàn bộ bên kia. Không có đăng ký muộn thì mất lượt.

**`match()` của từng bus**

Mỗi bus tự định nghĩa thế nào là khớp:

| Bus | Căn cứ để match |
|---|---|
| `platform` | `compatible` trong Device Tree so với `of_match_table`, hoặc so tên driver |
| `i2c` | `compatible`/`id_table`, cộng địa chỉ slave trên bus |
| `spi` | `compatible`/`id_table`, cộng chip select |
| `usb` | vendor ID, product ID, class/subclass |
| `pci` | vendor ID, device ID |

**Khi match thành công**

Kernel gọi `probe()` của driver, truyền vào `struct device`. Đây là nơi driver xin tài nguyên và đăng ký interface cho user space. `probe()` trả `0` là thành công và trả mã lỗi âm thì kernel coi như không bind.

Khi device bị gỡ hoặc driver bị unload, `remove()` chạy để tháo ngược.

**Bind và unbind thủ công**

Mọi bus đều cho can thiệp bằng tay qua sysfs, điều này cực kỳ hữu ích khi debug vì nó cho phép chạy lại `probe()` mà không cần reboot:

```bash
# Gỡ driver khỏi một device cụ thể
echo 44e09000.serial > /sys/bus/platform/drivers/omap_serial/unbind

# Bind lại
echo 44e09000.serial > /sys/bus/platform/drivers/omap_serial/bind

# Ép bus thử match lại toàn bộ device chưa bind
echo 1 > /sys/bus/platform/drivers_probe
```

Một device cũng có thể bị ép dùng driver khác qua `driver_override` nhưng chỉ nên dùng khi thật sự hiểu mình đang làm gì:

```bash
echo my-led > /sys/devices/platform/ocp/leds/driver_override
```

Cách platform bus match bằng `compatible` và chuyện gì xảy ra khi driver chưa thể probe vì thiếu clock hay regulator thì ở bài [Platform Driver](../7.%20platform_driver/README.md).

## 7. uevent và udev

Kernel tạo device trong `/sys` nhưng không tự tạo node trong `/dev`. Việc đó do user space làm và cầu nối giữa hai bên là **uevent**.

```
kernel: device xuất hiện/biến mất
   |
   |  uevent qua netlink socket
   v
udev (systemd-udevd)
   +- tạo/xoá node trong /dev, đặt owner và quyền
   +- tạo symlink, ví dụ /dev/serial/by-id/...
   +- chạy rule trong /etc/udev/rules.d/
   +- load module theo MODALIAS nếu chưa có driver
```

Một uevent là một tập biến `KEY=value`. Đọc file `uevent` của device là thấy phần thông tin do chính device cung cấp:

```bash
cat /sys/class/tty/ttyS0/uevent
# MAJOR=4
# MINOR=64
# DEVNAME=ttyS0
```

Các biến quan trọng:

| Biến | Dùng để |
|---|---|
| `ACTION` | `add`, `remove`, `change`, `bind`, `unbind` |
| `DEVPATH` | đường dẫn trong `/sys`, cho udev biết nói về device nào |
| `SUBSYSTEM` | bus hoặc class, để rule lọc |
| `DEVNAME`, `MAJOR`, `MINOR` | udev cần ba thứ này để `mknod` đúng node trong `/dev` |
| `MODALIAS` | chuỗi mô tả device, udev tra ngược ra tên module để `modprobe` |

`MODALIAS` chính là cơ chế autoload module: kernel sinh chuỗi mô tả device, mỗi module khai báo các chuỗi nó hỗ trợ qua `MODULE_DEVICE_TABLE`, `depmod` gom lại thành `modules.alias` và udev chỉ việc tra bảng.

```bash
# Chuỗi modalias của một device platform sinh từ Device Tree
cat /sys/devices/platform/ocp/44e09000.serial/modalias
# of:NserialT(null)Cti,am3352-uart

# Module nào khai báo hỗ trợ chuỗi này?
modinfo -F alias omap_serial
```

**Theo dõi uevent khi debug**

```bash
# Xem uevent chảy qua ngay lúc cắm/rút thiết bị
udevadm monitor --udev --property

# Toàn bộ thuộc tính của một device, kèm cả chuỗi parent - dùng để viết rule
udevadm info -a -p /sys/class/tty/ttyS0

# Thử xem rule nào sẽ khớp, không thực sự thi hành
udevadm test /sys/class/tty/ttyS0

# Phát lại uevent (ví dụ sau khi sửa rule)
udevadm trigger --subsystem-match=tty
```

## 8. Debug device model

Khi driver không chạy, gần như luôn truy được bằng bốn câu hỏi theo thứ tự. Dừng lại ở câu đầu tiên có câu trả lời là không, vì mỗi bước đều cần bước trước đã đúng.

| Bước | Câu hỏi | Kiểm tra | Nếu không |
| --- | --- | --- | --- |
| 1 | Device có tồn tại? | `ls /sys/bus/<bus>/devices/` | khai báo trong Device Tree sai hoặc thiết bị không được phát hiện |
| 2 | Driver đã đăng ký? | `ls /sys/bus/<bus>/drivers/` | module chưa load hoặc `CONFIG_*` chưa bật |
| 3 | Hai bên đã bind? | `ls -l /sys/bus/<bus>/devices/<dev>/driver` | match thất bại, `compatible` hoặc `id_table` không khớp |
| 4 | `probe()` thành công? | `dmesg \| grep <tên driver>` | đọc mã lỗi trong log, `-EPROBE_DEFER` là đang chờ provider khác |

Các lệnh hay dùng:

```bash
# Toàn bộ device của một bus và driver của bus đó
ls /sys/bus/platform/devices/
ls /sys/bus/platform/drivers/

# Device nào đang chờ probe lại (thường vì -EPROBE_DEFER)
cat /sys/kernel/debug/devices_deferred

# Ép thử match lại toàn bus
echo 1 > /sys/bus/platform/drivers_probe

# Chạy lại probe cho đúng một device
echo <dev> > /sys/bus/<bus>/drivers/<drv>/unbind
echo <dev> > /sys/bus/<bus>/drivers/<drv>/bind

# Thuộc tính đầy đủ của device, gồm cả chuỗi parent
udevadm info -a -p /sys/class/<class>/<dev>

# Theo dõi device xuất hiện/biến mất theo thời gian thực
udevadm monitor --kernel --udev
```

Vài triệu chứng và nguyên nhân thường gặp:

| Triệu chứng | Nguyên nhân thường gặp |
|---|---|
| Không có thư mục device trong `/sys/bus/*/devices` | Node DT bị `status = "disabled"` hoặc chưa khai báo |
| Có device nhưng không có symlink `driver` | `compatible` không khớp `of_match_table` hoặc module chưa load |
| Có bind nhưng thiết bị không hoạt động | `probe()` chạy nhưng cấu hình hardware sai -> debug bằng log trong probe |
| Device nằm trong `devices_deferred` | Chờ clock/regulator/gpio provider chưa probe xong |
| `cat` file sysfs ra lỗi `-EIO` | `show()` trả về mã lỗi hoặc hardware không phản hồi |
| Oops khi `rmmod` | Thiếu `cancel_work_sync`/`del_timer_sync` hoặc tự `kfree` device |
