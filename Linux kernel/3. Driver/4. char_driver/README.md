## 1. Vấn đề

Trên MCU, khi muốn điều khiển một ngoại vi, ví dụ như UART:

```c
// STM32 HAL
HAL_UART_Transmit(&huart1, data, len, HAL_MAX_DELAY);
```

Không có lớp trung gian. Code chạy trực tiếp trên phần cứng, không có process khác tranh chấp, không có memory protection. Đây là mô hình bare-metal: một chương trình, một CPU, toàn quyền.

Khi chuyển sang Linux, developer thường hỏi: *"Tại sao không làm vậy được?"*

Câu trả lời nằm ở hai điểm:

**Thứ nhất: Linux là hệ thống đa tiến trình.** Có thể có 5 process cùng muốn ghi UART một lúc. Nếu mỗi process tự gọi thẳng vào hardware register, dữ liệu sẽ xen lẫn nhau và không process nào nhận được output đúng.

**Thứ hai: Linux có memory protection.** User space process không được phép truy cập physical address của hardware register trực tiếp. Kernel chặn điều này thông qua MMU.

## 2. Các loại device trong linux

Trong Linux, tất cả thiết bị phần cứng đều được quản lý thông qua device driver và các thiết bị này thường thuộc một trong ba loại chính:

| Loại | Đặc điểm | Ví dụ |
|---|---|---|
| **Character device** | Truy cập tuần tự, từng byte | UART, GPIO, sensor |
| **Block device** | Truy cập theo block, có buffer | eMMC, SD card |
| **Network device** | Không có file trong `/dev`, dùng socket | eth0, wlan0 |

Mỗi loại device có cách truy cập dữ liệu khác nhau, ảnh hưởng đến cách hệ điều hành xử lý I/O.

Ba loại này là ba kiểu interface mà user space dùng để giao tiếp với kernel. Chúng mô tả cách ứng dụng truy cập dữ liệu, không liên quan tới việc kernel tìm ra thiết bị và gắn driver cho nó bằng cách nào.

### 2.1. Block device

Block device là các thiết bị đọc/ghi dữ liệu theo từng block (thường là 512KB hoặc 4KB) và có cơ chế caching/buffering để tối ưu hiệu suất.

Ví dụ:
- Ổ cứng (/dev/sda)
- Thẻ nhớ (/dev/mmcblk0)
- Ổ USB (/dev/sdb)

**Luồng xử lý của block device**

```
+--------------------------------------------+
|                User Space                  |
|  e.g. dd if=/dev/sda of=file.img           |
+--------------------------------------------+
                    |
                    v
+--------------------------------------------+
|              VFS Layer (Generic)           |
|  -> gọi read/write/lseek qua fs layer      |
+--------------------------------------------+
                    |
                    v
+--------------------------------------------+
|         Page Cache / Buffer Cache          |
|  -> Kernel lưu dữ liệu vào cache page      |
|  -> Gom các yêu cầu nhỏ thành khối lớn     |
+--------------------------------------------+
                    |
                    v
+--------------------------------------------+
|         Block Layer (I/O Scheduler)        |
|  -> Quyết định thứ tự truy cập block       |
|  -> Gom nhóm request theo sector           |
+--------------------------------------------+
                    |
                    v
+--------------------------------------------+
|       Block Device Driver (e.g. NVMe)      |
|  struct block_device_operations { ... }    |
|  -> Nhận request (bio, blk_mq), xử lý I/O  |
+--------------------------------------------+
                    |
                    v
+--------------------------------------------+
|              Hardware Device               |
|     (HDD, SSD, eMMC, SD card, etc.)        |
|  -> Thực hiện đọc/ghi theo sector/block    |
+--------------------------------------------+
```

### 2.2. Network device

Network device là thiết bị giao tiếp với mạng, không sử dụng cơ chế đọc/ghi theo byte hoặc block như hai loại trên.

Ví dụ:
- Card mạng Ethernet (eth0, wlan0)
- Adapter Wi-Fi (wlan0)
- Interface loopback (lo)
- Virtual network interfaces (tun0, tap0)

Network devices không có file trong /dev/, thay vào đó, chúng xuất hiện trong danh sách giao diện mạng: `ip link show`

### 2.3. Character device

Character device là loại thiết bị truy cập dữ liệu theo từng byte, không có cache hoặc buffer trung gian.

Ví dụ: Khi gõ phím, ký tự ngay lập tức được gửi đi mà không cần chờ bộ đệm đầy.

Một số character device tiêu biểu:
- Bàn phím (/dev/input/eventX)
- Chuột (/dev/input/mice)
- Serial ports (/dev/ttyS0)
- GPIO (/dev/gpiochipX)
- I2C, SPI

**Luồng xử lý của character device**

```
+--------------------------------------------+
|                User Space                  |
|  e.g. cat /dev/ttyS0  or  write(fd, buf)   |
+--------------------------------------------+
                    |
                    v
+--------------------------------------------+
|              VFS Layer (Generic)           |
|  -> Gọi file_operations->read()/write()    |
+--------------------------------------------+
                    |
                    v
+--------------------------------------------+
|           Character Device Driver          |
|  struct file_operations {                  |
|     .read = my_read, .write = my_write     |
|  }                                         |
|  -> Driver thao tác trực tiếp với HW       |
+--------------------------------------------+
                    |
                    v
+--------------------------------------------+
|              Hardware Device               |
|    (UART, GPIO, LED, I2C, SPI, etc.)       |
|  -> Gửi/nhận byte, điều khiển chân I/O     |
+--------------------------------------------+
```

Với embedded developer, character device là loại phổ biến nhất. Hầu hết ngoại vi giao tiếp tuần tự (UART, I2C, SPI, GPIO) đều được implement dưới dạng character device.

## 3. Device file

Device file hay device node là một file đặc biệt nằm trong folder `/dev` được kernel tạo ra nhằm mục đích cho phép tầng user giao tiếp với driver thông qua file.

Nó không phải là file thật chứa dữ liệu mà chỉ là interface để chuyển system call từ user xuống driver.

Ví dụ:

```bash
echo 1 > /dev/led
```

Kernel sẽ thực hiện chuỗi sau:

```
user-space
   v
sys_write()
   v
vfs_write()
   v
file->f_op->write()   <- gọi tới hàm write trong driver
```

$\rightarrow$ Tức là `/dev/led` chỉ là một entry để kernel biết lệnh `write` này thuộc driver nào.

Khi tạo ra device file thì OS cho phép driver được phép đăng ký các hàm đọc, ghi, mở, đóng,...cho device file đấy. Khi thực hiện các hàm này trên tầng user thì những hàm tương ứng ở driver sẽ được gọi $\rightarrow$ cơ chế này được gọi là device file operation.

Các hàm prototype sẽ như sau:

```c
static int dev_open(struct inode *, struct file *);
static int dev_close(struct inode *, struct file *);
static ssize_t dev_read(struct file*filep, char __user *buf, size_t len, loff_t *offset);
static ssize_t dev_write(struct file*filep, const char __user *buf, size_t len, loff_t *offset);
```

## 4. Device number

Device file sẽ được đại diện bởi hai con số:
- Major number sẽ cho biết driver nào sẽ xử lý request.
- Minor number dùng để phân biệt giữa các device khác nhau do cùng một driver quản lý.

![device-number](img/device-number.png)

Ví dụ:

Giả sử ta có 2 LED do cùng một driver điều khiển:

| Device file | Major | Minor | Driver |
|-------------|-------|-------|--------|
| `/dev/led0` | 240   | 0     | `led_driver` |
| `/dev/led1` | 240   | 1     | `led_driver` |

Cả hai node này đều trỏ về cùng driver (major=240), nhưng khác minor (để phân biệt từng thiết bị vật lý).

OS sẽ quản lý việc driver sẽ điều khiển device nào thông qua bộ số này => driver tạo ra device file thì phải đăng ký bộ số device number.

**Khi mà OS nhận được lời gọi đọc ghi vào một device file bất kỳ thì nó sẽ lấy ra bộ số device number và compare với các driver nào đã đăng ký với VFS, từ đó xem các driver nào có bộ số device number trùng với nó thì nó sẽ chuyển lời gọi đọc ghi cho driver đấy.**

## 5. Tạo device file

Kernel tạo device file bằng cách:

**Tạo bằng udev**

- khi driver gọi `device_create`
- kernel gửi sự kiện udev lên user space
- Tiến trình `udevd` nhận event đó, đọc thông tin: major, minor và name.
- Tự động gọi `mknod` để tạo `/dev/xxx`

Đây là cách chuẩn trên desktop Linux và các embedded distro đầy đủ như Yocto.

**Tạo bằng command line mknod**

```bash
mknod /dev/led c 240 0
```

Dùng để test nhanh hoặc trong môi trường embedded tối giản không có udev. Nhược điểm: phải tạo tay mỗi lần, không tự động mất đi khi driver unload.

**Driver tự tạo**

Trong môi trường không có udev (busybox init, initramfs đơn giản), driver phải tự gọi `device_create()` và đảm bảo `/dev` đã được mount. Ít phổ biến hơn nhưng hay gặp trong firmware nhỏ.

## 6. Đăng ký một character device

### 6.1. Cấp phát và đăng ký bộ số driver number

Để cấp pháp bộ số driver number, ta sử dụng API `alloc_chrdev_region`.

Nguyên mẫu hàm của nó như sau:

```c
int alloc_chrdev_region(dev_t *dev, unsigned int firstminor, unsigned int count, char *name);
```

Trong đó:
- `dev`: struct lưu bộ số major và minor được cấp phát
- `count`: số lượng minor được yêu cầu.
- `name`: Tên cho bộ số device number.

Major sẽ được chọn tự động và được trả về cùng với minor trong dev. Để tạo ra major, ta có thể sử dụng macro `MAJOR`:

```c
int dev_major = MAJOR(dev);
```

### 6.2. Khởi tạo một character device

Ta có thể khởi tạo một character device mới và đăng ký struct `file_operations` thông qua hàm `cdev_init`.

Nguyên mẫu hàm của nó như sau:

```c
void cdev_init(struct cdev *cdev, const struct file_operations *fops);
```

Trong đó:
- struct `cdev` đại diện cho một character device và được cấp phát qua hàm này.

Sau đó, ta sẽ đăng ký device này vào trong system thông qua API `cdev_add`.

Hàm prototype của nó như sau:

```c
int cdev_add(struct cdev *p, dev_t dev, unsigned count);
```

### 6.3. Tạo device file

Để tạo một device file và đăng ký nó với sysfs, ta sử dụng API `device_create`.

Hàm prototype của nó như sau:

```c
struct device * device_create(struct class *class, struct device *parent, dev_t devt, const char *fmt, ...);
```

Trong đó:
- `class` được lấy từ giá trị trả về của hàm `class_create`:

```c
struct class *class_create(struct module *owner, const char *name)
```

Nếu thành công sẽ có một device file với tên là tham số cuối cùng truyền vào hàm `device_create` và device file này sẽ nằm trong thư mục `/dev/`.

### 6.4. Giải phóng một character device

Khi gỡ kernel module khởi kernel, ta cần phải xoá tất cả các tài nguyên đã yêu cầu từ kernel.

Nhìn vào hình sau, tương ứng với việc tạo thì ta cần dùng API tương ứng để xoá.

![api-create-and-delete](img/api-create-and-delete.png)

## 7. Misc device

### 7.1. Misc device là gì?

Thay vì đi qua toàn bộ quy trình đăng ký character driver thủ công `alloc_chrdev_region`, `cdev_init`, `cdev_add`, `class_create`, `device_create` thì kernel cung cấp một shortcut gọi là **misc device**.

Misc device là một wrapper của character driver với một số đặc điểm cố định:
- Major number luôn là **10** (xem trong `/proc/devices` với tên `misc`)
- Minor number được kernel cấp động
- Device file được tạo tự động trong `/dev`

Toàn bộ quá trình đăng ký rút gọn xuống còn hai bước: khai báo `struct miscdevice` và gọi `misc_register()`.

```c
#include <linux/miscdevice.h>

static struct miscdevice my_misc = {
    .minor = MISC_DYNAMIC_MINOR,  // kernel tự cấp minor number
    .name  = "mydevice",          // tạo ra /dev/mydevice
    .fops  = &my_fops,            // file_operations đã định nghĩa
};
```

### 7.2. Sequence khởi tạo và cleanup

**init:**

```c
static int __init my_init(void)
{
    int ret;

    ret = misc_register(&my_misc);
    if (ret) {
        pr_err("misc_register failed: %d\n", ret);
        return ret;
    }

    pr_info("mydevice registered at /dev/%s\n", my_misc.name);
    return 0;
}
```

**exit:**

```c
static void __exit my_exit(void)
{
    misc_deregister(&my_misc);
    pr_info("mydevice unregistered\n");
}
```

So sánh với character driver truyền thống thì driver dùng misc tiết kiệm khoảng 20 dòng. Phần còn lại implement `file_operations` hoàn toàn giống nhau.

## 8. Read/write device file

Trên MCU, khi muốn copy dữ liệu từ buffer này sang buffer khác thì dùng `memcpy` là chuyện bình thường. Nhưng trong Linux kernel, copy giữa kernel space và user space không thể dùng `memcpy` vì ba lý do:

**Thứ nhất: con trỏ user space có thể không hợp lệ.** User space application có thể truyền vào một con trỏ NULL, một địa chỉ chưa được map, hoặc cố tình truyền địa chỉ của kernel space. Nếu kernel dereference thẳng con trỏ đó, kết quả là kernel panic.

**Thứ hai: page có thể chưa có trong RAM.** Linux dùng lazy allocation - page của user space có thể đang bị swap ra disk. `copy_from_user` xử lý page fault một cách an toàn còn `memcpy` thì không.

**Thứ ba: kiến trúc có thể yêu cầu cơ chế đặc biệt.** Trên một số kiến trúc, user space và kernel space dùng segment register khác nhau - copy trực tiếp bằng `memcpy` sẽ copy sai vùng nhớ.

### 8.1. Read device file

Khi process từ user space thực hiện lệnh đọc tới một device file thì driver sẽ đọc thông tin này từ phần cứng và sao chép dữ liệu này sang phía user.

![copy-to-user](img/copy-to-user.png)

Nguyên mẫu hàm của nó như sau:

```c
unsigned long copy_to_user(void __user *to, const void *from, unsigned long n);
```

### 8.2. Write device file

Khi process từ user space thực hiện lệnh ghi tới device file thì sẽ ngược lại, driver thực hiện sao chép dữ này cần ghi từ user vào kernel và ghi dữ liệu này tới phần cứng.

![copy-from-user](img/copy-from-user.png)

Nguyên mẫu hàm của nó như sau:

```c
unsigned long copy_from_user(void *to, const void __user *from, unsigned long n);
```

## 9. I/O Control

### 9.1. Vấn đề

Thông thường, khi giao tiếp với device sẽ thông qua hai hàm sau:

```
read     -> đọc dữ liệu từ thiết bị
write    -> ghi dữ liệu ra thiết bị
```

Nhưng những hàm này chỉ phù hợp cho truyền nhận dữ liệu tuần tự, kiểu như:

- UART: `read` nhận byte, `write` gửi byte.
- ADC: `read` lấy mẫu giá trị.

Vậy nếu muốn thực hiện hành động đặc biệt mà không phải đọc/ghi dữ liệu, ví dụ:
- Bật/tắt LED
- Đặt tốc độ baudrate của UART
- Reset thiết bị
- Chọn chế độ hoạt động (MODE_1, MODE_2, MODE_3)

Dùng `write` để truyền lệnh control là có thể nhưng phải tự định nghĩa protocol, tự parse và điều này rất dễ lỗi và khó maintain. `ioctl` giải quyết bài toán này bằng cách cung cấp một kênh giao tiếp có cấu trúc giữa user space và driver.

**Ví dụ:**

Giả sử có led driver:

| Lệnh            | Ý nghĩa                 |
|-----------------|-------------------------|
| `LED_ON`        | Bật LED                 |
| `LED_OFF`       | Tắt LED                 |
| `LED_TOGGLE`    |	Đảo trạng thái          |
| `LED_GET_STATE` |	Đọc trạng thái hiện tại |

Nếu dùng `write`, ta phải gửi chuỗi “on/off/toggle". Điều này rất rườm rà, không chuẩn còn nếu dùng `ioctl` thì ta chỉ việc:

```c
ioctl(fd, LED_ON);
```

và driver hiểu ngay là cần bật LED.

### 9.2. IO control command

Mỗi ioctl command là một số nguyên 32-bit được encode theo quy ước của kernel:

```
 31      30-29    28-16      15-8     7-0
+------+--------+---------+--------+--------+
| (1b) |  dir   |  size   |  type  | number |
|unused| (2 bit)| (13 bit)| (8 bit)| (8 bit)|
+------+--------+---------+--------+--------+
```

- **type**: một ký tự ASCII định danh cho driver, ví dụ `'E'` cho echo_demo
- **number**: số thứ tự của command trong driver đó
- **size**: kích thước data truyền
- **dir**: hướng truyền dữ liệu

Kernel cung cấp 4 macro để tạo command:

| Macro                       | Hướng dữ liệu     | Ý nghĩa |
|-----------------------------|-------------------|---------|
| `_IO(type, nr)`	          | Không có dữ liệu  | Gửi lệnh đơn giản |
| `_IOR(type, nr, data_type)` | Read	          | Driver gửi dữ liệu về user |
| `_IOW(type, nr, data_type)` | Write             | User gửi dữ liệu xuống driver |
| `_IOWR(type, nr, data_type)`| Read/Write        | Hai chiều |

## 10. Chọn interface nào cho user space

### 10.1. Các lựa chọn

| Cách | Hình thức | Phù hợp cho | Không phù hợp cho |
|---|---|---|---|
| `read`/`write` trên `/dev` | luồng byte | dữ liệu liên tục: âm thanh, ảnh, log, byte từ UART | đọc hoặc đặt một giá trị cấu hình |
| `ioctl` | lệnh có cấu trúc | lệnh điều khiển nhiều tham số, thao tác cần atomic, truyền struct | những thứ chỉ là một con số |
| sysfs | mỗi file một giá trị, dạng text | cấu hình và trạng thái đơn giản, đọc ghi từ shell hoặc script | dữ liệu nhị phân, dữ liệu lớn, luồng liên tục |
| debugfs | tự do | thông tin debug, dump trạng thái nội bộ | ABI chính thức vì debugfs có thể đổi hoặc bị tắt |
| `mmap` | share memory | buffer lớn cần zero-copy: framebuffer, video | dữ liệu nhỏ |
| `poll`, `epoll` | chờ sự kiện | app cần chờ dữ liệu sẵn sàng mà không busy-wait | - |
| subsystem có sẵn | ABI chuẩn của subsystem | thiết bị thuộc loại đã có subsystem | thiết bị không giống gì đã có |

### 10.2. Thứ tự cân nhắc

Bước 1: kiểm tra đã có subsystem chuẩn cho loại thiết bị này chưa.

| Loại thiết bị | Subsystem | User space thấy gì |
|---|---|---|
| Cảm biến (nhiệt độ, gia tốc, ADC) | iio | `/sys/bus/iio/devices/iio:deviceN/` |
| Nhiệt độ, quạt, điện áp hệ thống | hwmon | `/sys/class/hwmon/` |
| Nút bấm, cảm ứng, bàn phím | input | `/dev/input/eventN` |
| LED | leds | `/sys/class/leds/` |
| GPIO | gpio | `/dev/gpiochipN` |
| PWM | pwm | `/sys/class/pwm/` |
| RTC | rtc | `/dev/rtcN` |

Dùng subsystem có sẵn thì mọi tool và app đang có chạy được ngay mà không phải viết thêm gì và driver cũng ngắn hơn vì phần giao tiếp với user space đã có sẵn. Tự tạo `/dev` riêng cho một cảm biến nhiệt độ là làm lại việc iio đã làm.

Bước 2: nếu phải tự làm interface thì chọn theo bản chất dữ liệu.

- Một giá trị đọc ghi được từ shell thì dùng sysfs. Bật tắt, đặt độ sáng, đọc trạng thái. Không cần viết app, `cat` và `echo` là đủ.
- Có luồng dữ liệu thì dùng device file với `read`/`write`, kèm `poll` nếu app cần chờ dữ liệu.
- Lệnh điều khiển không phải luồng dữ liệu thì dùng `ioctl`. Khi một thao tác cần nhiều tham số cùng lúc hoặc phải thực hiện nguyên tử thì sysfs không làm được vì mỗi file là một lần ghi riêng và không có cách nào ghi hai file cùng lúc.
- Thông tin chỉ để debug thì để trong debugfs, đừng đưa vào sysfs vì sysfs là cam kết lâu dài với user space.

### 10.3. Ví dụ cụ thể

| Việc cần làm | Nên dùng |
|---|---|
| Bật tắt một LED | leds subsystem, hoặc một file sysfs nếu tự viết |
| Đọc nhiệt độ từ chip I2C | iio hoặc hwmon |
| Báo một nút bấm được nhấn | input subsystem |
| Đọc byte liên tục từ ngoại vi tự viết | device file với `read` cộng `poll` |
| Đặt vùng vẽ rồi đẩy khung hình lên LCD | `ioctl` để đặt vùng, `write` hoặc `mmap` cho dữ liệu ảnh |
| Đặt baudrate và chế độ hoạt động cùng lúc | `ioctl` vì nhiều tham số phải vào cùng một lần |
| Đặt một ngưỡng cảnh báo | sysfs |
| Xem số lần ngắt đã xảy ra, trạng thái FIFO | debugfs |

### 10.4. Cái giá của ioctl

`ioctl` linh hoạt nên dễ bị lạm dụng. Ba điểm phải biết trước khi thêm một command mới:

- Mỗi command là một ABI phải giữ mãi. Đặt sai struct thì phải sống với nó, hoặc thêm command mới và giữ luôn cả command cũ.
- Struct truyền qua `ioctl` phải cố định kích thước trên mọi kiến trúc. Dùng `__u32`, `__u64` thay cho `int`, `long`, `size_t` và tự kiểm soát padding. Nếu không thì app 32 bit chạy trên kernel 64 bit sẽ đọc sai dữ liệu và driver phải viết thêm `compat_ioctl` để chữa.
- Không gọi được từ shell. Muốn test một command phải viết một app nhỏ, trong khi sysfs chỉ cần `echo`.

Quy tắc thực tế: cái gì diễn đạt được bằng sysfs thì đừng đưa vào `ioctl`.

Cuối cùng, một driver hoàn toàn có thể dùng nhiều interface cùng lúc và tổ hợp hay gặp nhất là device file cho dữ liệu, sysfs cho cấu hình, debugfs cho chẩn đoán.

## Tham khảo

[Dynamically allocating char device numbers](https://fastbitlab.com/dynamically-allocating-char-device-numbers/)

[Character device registration](https://fastbitlab.com/character-device-registration/)

[Character device registration contd](https://fastbitlab.com/linux-device-driver-programming-lecture-32-character-device-registration-contd/)

[Character driver file operation methods](https://fastbitlab.com/character-driver-file-operation-methods/)

[Creating device files](https://fastbitlab.com/creating-device-files/)

[Character driver cleanup function implementation](https://fastbitlab.com/character-driver-cleanup-function-implementation/)
