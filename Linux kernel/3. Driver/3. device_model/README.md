## 1. Vấn đề

Trên MCU không có khái niệm quản lý thiết bị. Ta biết chip nào nối vào đâu ngay lúc viết code và gọi thẳng hàm của nó.

Linux thì khác: một hệ thống có thể có hàng trăm thiết bị nằm trên nhiều loại bus khác nhau (platform, i2c, spi, pci, usb, mmc), xuất hiện và biến mất bất kỳ lúc nào. Kernel luôn phải trả lời được ba câu hỏi:

1. **Hiện có những thiết bị nào?** Thiết bị gắn cứng trong SoC thì biết từ Device Tree nhưng thiết bị USB thì chỉ biết khi người dùng cắm vào.
2. **Thiết bị này do driver nào điều khiển?** Driver có thể được build-in hoặc là module chỉ load khi cần.
3. **Làm sao cho user space biết?** Node trong `/dev` phải được tạo, quyền phải được đặt, ứng dụng phải biết thiết bị vừa xuất hiện.

Nếu mỗi bus tự giải quyết ba việc này theo cách riêng thì kernel sẽ có hàng chục cơ chế trùng lặp và mỗi lần thêm một bus mới lại phải viết lại từ đầu. Vì vậy kernel có **Linux Device Model**: một cây đối tượng chung, vài struct chung và một filesystem (`sysfs`) để expose cây đó ra user space.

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

Dùng `struct device` thì được: thư mục trong sysfs, cơ chế match với driver, uevent, power management, devres. Tự tạo `kobject` trần thì chỉ được một thư mục rỗng và phải tự làm mọi thứ còn lại.

Lưu ý `container_of` ở bài [Lập trình trong Kernel Space](../1.%20kernel_programming/README.md) mục 5 chính là cách kernel đi từ `kobject` nhúng bên trong ra `struct device` chứa nó.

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

| Loại đối tượng   | Cấu trúc đại diện trong kernel  | Mô tả                                             |
| ---------------- | ------------------------------- | ------------------------------------------------- |
| **Device**       | `struct device`                 | Thiết bị vật lý hoặc logic                        |
| **Driver**       | `struct device_driver`          | Trình điều khiển cho thiết bị                     |
| **Bus**          | `struct bus_type`               | Kiểu bus kết nối (I2C, SPI, platform, PCI,...)    |
| **Class**        | `struct class`                  | Nhóm logic của các thiết bị (net, leds, input,...)|

**`struct bus_type` - nơi device và driver gặp nhau**

Bus là trung tâm của device model. Mỗi bus giữ hai danh sách là device đang có và driver đã đăng ký và cung cấp hàm để ghép chúng:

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

**`struct device` - một thiết bị**

Mỗi `struct device` là một node trong cây `/sys/devices`. Hai trường quan trọng nhất:

- `parent`: thiết bị cha. Chip nhiệt độ trên bus I2C có parent là I2C controller, controller lại có parent là bus nội của SoC.
- `bus` và `driver`: device này nằm trên bus nào và hiện đang được driver nào bind.

**`struct device_driver` - driver đăng ký vào một bus**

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

Driver không tự tìm thiết bị. Nó khai báo "tôi lái được những thứ khớp bảng này" rồi đăng ký vào bus còn việc ghép là của bus.

**`struct class` - nhóm theo chức năng**

Ở phần trước, bus trả lời câu hỏi: phần cứng này được kết nối thế nào và driver nào điều khiển nó? Nhưng user space thường không quan tâm điều đó. Một ứng dụng muốn bật đèn chỉ cần biết đây là một cái đèn, không quan tâm đèn đó nối vào GPIO của SoC, nằm trên chip mở rộng I2C hay được điều khiển bằng PWM.

Class là góc nhìn theo chức năng: gom tất cả thiết bị cùng chức năng vào một chỗ và cho chúng cùng một giao diện, bất kể phần cứng bên dưới.

Đây chính là lý do `class_create()` xuất hiện trong bài [Character Driver](../4.%20char_driver/README.md): nó đăng ký thiết bị vào một nhóm chức năng để udev biết cần tạo node nào trong `/dev`.

**Bus device và class device**

Cách hiểu thường gặp là driver tạo ra device rồi quản lý device đó. Trên Linux câu này chỉ đúng một nửa vì có hai loại device khác nhau:

- Bus device là phần cứng thật: một con chip trên bus I2C, một khối IP trong SoC. Nó do bus hoặc Device Tree tạo ra, có trước driver và kernel bind driver vào nó. Đây là device tham gia matching.
- Class device là giao diện để user space dùng chức năng, ví dụ `/dev/rtc0` hay `/sys/class/leds/`. Nó do driver tạo ra trong `probe()`, không tham gia matching, và không có driver nào bind vào nó.

Ví dụ với một cảm biến nhiệt độ TMP102 ở địa chỉ `0x48` trên bus I2C 1:

```bash
# Bus device
ls -l /sys/bus/i2c/devices/1-0048/driver
# -> ../../../../bus/i2c/drivers/tmp102

# Class device
ls /sys/class/hwmon/hwmon0/
# device  name  power  subsystem  temp1_input  temp1_max  uevent
```

```
Device Tree  --tạo-->  BUS DEVICE  --match-->  DRIVER
                                                  |
                                               probe()
                                                  |
                                                  v
                                            CLASS DEVICE  -->  user space
```

Một câu để nhớ: bus device là thứ driver được bind vào, class device là thứ driver tạo ra. Cách hiểu ban đầu đúng với class device, còn với bus device thì ngược lại, và đó là nửa quyết định driver có chạy hay không.

**Quan hệ giữa chúng**

```
          bus_type "i2c"                      class "hwmon"
                |                                   |
        +-------+--------+                          |
   device_driver     bus device               class device
    "tmp102"          "1-0048"  <--- parent ---  "hwmon0"
        |                |                          ^
   of_match_table    parent = i2c controller        |
        +---- match -----+                          |
              probe()  ------------ tạo ------------+
```

- Một bus device thuộc đúng một bus, còn giao diện cho user space là một device khác thuộc một class.
- Một driver thuộc đúng một bus và điều khiển được nhiều device cùng lúc.
- Một device tại một thời điểm được bind bởi nhiều nhất một driver.

## 4. Cây /sys

Sysfs là một virtual filesystem trong linux kernel, được dùng để user space có thể tương tác với các đối tượng trong kernel như device, driver, subsystem và bus.

Sysfs giúp user:
- Xem trạng thái của kernel, thiết bị, hoặc driver.
- Điều khiển cấu hình phần cứng khi runtime
- Debug

**Các thư mục gốc cần biết**

| Thư mục | Nội dung |
|---|---|
| `/sys/devices` | Cây thật của mọi device, theo đúng quan hệ parent/child |
| `/sys/bus/<bus>/devices` | Symlink tới các device nằm trên bus đó |
| `/sys/bus/<bus>/drivers` | Driver đã đăng ký vào bus, kèm symlink tới device đã bind |
| `/sys/class/<class>` | Symlink tới các device cùng chức năng |
| `/sys/module` | Module đang load, và tham số của chúng |
| `/sys/firmware/devicetree` | Device Tree đang chạy, dạng cây thư mục (bài 6) |

Điểm dễ nhầm nhất: chỉ `/sys/devices` là cây thật, tất cả chỗ khác chỉ là symlink trỏ về đó. Cùng một thiết bị xuất hiện ở nhiều nơi không phải vì có nhiều bản sao mà vì có nhiều cách tra cứu.

```bash
ls -l /sys/class/tty/ttyS0
# lrwxrwxrwx ... /sys/class/tty/ttyS0 -> ../../devices/platform/ocp/44e09000.serial/tty/ttyS0

ls /sys/devices/platform/ocp/44e09000.serial/
# driver  driver_override  modalias  of_node  power  subsystem  tty  uevent
```

Đọc đường dẫn là có thể đọc được mối quan hệ phần cứng: `ttyS0` là một tty, thuộc device `44e09000.serial`, nằm trên `ocp` (bus nội của AM335x), nằm trên `platform`.

**Đi từ device sang driver và ngược lại**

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

**Một vài file luôn có trong mỗi thư mục device**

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
static ssize_t brightness_show(struct device *dev,
                               struct device_attribute *attr, char *buf)
{
    struct led_dev *led = dev_get_drvdata(dev);

    /* sysfs_emit biết giới hạn PAGE_SIZE của buf -> an toàn hơn sprintf */
    return sysfs_emit(buf, "%d\n", led->brightness);
}

static ssize_t brightness_store(struct device *dev,
                                struct device_attribute *attr,
                                const char *buf, size_t count)
{
    struct led_dev *led = dev_get_drvdata(dev);
    int val, ret;

    ret = kstrtoint(buf, 0, &val);     /* parse chuỗi -> số */
    if (ret)
        return ret;                    /* chuỗi rác -> trả lỗi, không im lặng bỏ qua */

    if (val < 0 || val > 255)
        return -EINVAL;

    led->brightness = val;
    return count;                      /* trả về số byte đã nhận */
}

static DEVICE_ATTR_RW(brightness);
```

Hai điểm hay sai:

- `store()` phải trả về **`count`** khi thành công, không phải 0. Trả 0 làm `echo` bị treo trong vòng lặp ghi lại.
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
   +- tạo symlink thân thiện, ví dụ /dev/serial/by-id/...
   +- chạy rule trong /etc/udev/rules.d/
   +- load module theo MODALIAS nếu chưa có driver
```

Một uevent là một tập biến `KEY=value`. Đọc file `uevent` của device là thấy đúng những gì kernel gửi đi:

```bash
cat /sys/class/tty/ttyS0/uevent
# MAJOR=4
# MINOR=64
# DEVNAME=ttyS0
# DEVTYPE=
# SUBSYSTEM=tty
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

Đây là hậu trường của `class_create()` và `device_create()` mà bài [Character Driver](../4.%20char_driver/README.md) sẽ dùng: driver chỉ đăng ký device vào một class, kernel phát uevent, và udev là bên thật sự tạo ra file trong `/dev`.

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
