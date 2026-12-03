## 1. Tại sao lại có Kernel Module?

Với MCU, khi muốn thêm tính năng mới, ví dụ như hỗ trợ thêm một loại cảm biến thì ta phải làm gì? Sửa code, biên dịch lại toàn bộ firmware, flash lại chip. Nếu sản phẩm đang chạy ngoài hiện trường thì đây là một vấn đề rất khó khăn.

Linux kernel ban đầu được thiết kế theo kiến trúc **monolithic**, tức là toàn bộ kernel (scheduler, memory manager, driver, filesystem...) được biên dịch thành một binary duy nhất chạy trong kernel space. Về lý thuyết, điều này có nghĩa là mỗi khi muốn thêm driver mới, ta phải biên dịch lại toàn bộ kernel và reboot hệ thống.

Thực tế, điều này là không thể chấp nhận được trong môi trường production, server không thể reboot mỗi khi cần thêm driver card mạng mới hay thiết bị nhúng không thể reflash mỗi khi cần hỗ trợ thêm một peripheral.

$\rightarrow$ Giải pháp: **Loadable Kernel Module**

## 2. Kernel module là gì?

### 2.1. Định nghĩa

Kernel module là cơ chế cho phép biên dịch một tính năng kernel thành file binary riêng (`.ko`) và nạp vào kernel đang chạy mà không cần reboot.

Ví dụ:

```bash
# Nạp module vào kernel
sudo insmod my_driver.ko

# Gỡ module khỏi kernel
sudo rmmod my_driver
```

Đây không phải là một process mới được tạo ra. Module được ánh xạ trực tiếp vào kernel image đang chạy trong RAM - code của module chạy trong cùng không gian địa chỉ với kernel, với cùng mức quyền hạn.

$\rightarrow$ **Hệ quả: Một bug trong kernel module = một bug trong kernel.**

### 2.2. File `.ko` là gì?

Khi ta biên dịch một ứng dụng userspace, kết quả là một ELF binary có thể chạy độc lập. Kernel module cũng là ELF nhưng có những section đặc biệt mà binary userspace không có:

- **`.modinfo`** - chứa metadata: tên module, license, author, và quan trọng nhất là vermagic
- **`.gnu.linkonce.this_module`** - struct mô tả module với kernel
- **`Module.symvers`** - bảng các symbol mà module export ra cho module khác dùng

Ta có thể kiểm tra bằng:

```bash
modinfo my_driver.ko
```

```
filename:       my_driver.ko
license:        GPL
author:         Peizzon
vermagic:       6.1.0 SMP mod_unload ARMv7
```

### 2.3. Lệnh thường dùng

- Nạp kernel module vào kernel: `sudo insmod mydriver.ko`
- Gỡ kernel module khỏi kernel: `sudo rmmod mydriver`
- Liệt kê các kernel module đang chạy trong kernel: `lsmod`

Khi sử dụng `lsmode` để liệt kê các kernel module theo thứ tự được load gần nhất và nó sẽ hiển thị như hình minh hoạ sau:

![lsmode](img/lsmode.png)

Trong đó:
- `module` có ý nghĩa là tên của module.
- `size` là kích thước của file `.ko` chứ không phải kích thước của kernel module đang sử dụng.
- `Used by` có ý nghĩa là số thread hoặc driver đang sử dụng tài nguyên của kernel module.

Ta không thể remove một kernel module khi trường `Used by` khác 0 vì có kernel module hoặc thread đang dùng tài nguyên của kernel module.

### 2.4. Cơ chế bảo vệ version

Khi `insmod` được gọi, kernel sẽ kiểm tra vermagic trong `.modinfo` của file `.ko` với vermagic của kernel đang chạy. Nếu không match, kernel từ chối load:

```
ERROR: could not insert module my_driver.ko: Invalid module format
```

vermagic bao gồm: **kernel version + cấu hình biên dịch** (SMP, preempt, ARMv7...). Đây là lý do tại sao file `.ko` biên dịch cho kernel 6.1.0 sẽ không load được trên kernel 6.1.1 dù chỉ khác nhau một con số nhỏ.

:::warning Lưu ý
Khi cross-compile kernel module cho board, ta phải dùng đúng kernel source tree tương ứng với kernel đang chạy trên board, không phải kernel source bất kỳ cùng version.
:::

## 3. Symbol linking

Khi ta gọi `printk()` hay `request_irq()` trong module, compiler không biết địa chỉ thực của các hàm này tại thời điểm biên dịch. Địa chỉ chỉ được cấp phát tại thời điểm module được load vào kernel.

Kernel duy trì một bảng symbol toàn cục:

```bash
# Xem tất cả symbol đang có trong kernel
cat /proc/kallsyms | grep request_irq
```

```
c0521234 T request_irq
```

Chỉ những hàm được kernel export bằng macro `EXPORT_SYMBOL()` mới có thể được module gọi. Đây là API boundary giữa kernel core và module.

```c
/* Trong kernel source - hàm này module mới gọi được */
EXPORT_SYMBOL(request_irq);

/* Hàm internal - module không gọi được */
static void internal_irq_setup(void) { ... }
```

:::tip Mở rộng
Ta cũng có thể sử dụng macro `EXPORT_SYMBOL` để lưu các biến định danh và chia sẻ biến cho các driver khác.
:::

## 4. Cấu trúc kernel module

Cấu trúc source code của một kernel module sẽ như sau:

```c
#include <linux/module.h>

/* This is module initialization entry point */
static int __init my_kernel_module_init(void)
{
    /* kernel's printf */
    pr_info("Hello World!\n");
    return 0;
}

/* This is module clean-up entry point */
static void __exit my_kernel_module_exit(void)
{
    pr_info("Good bye World\n");
}

/* This is registration of above entry points with kernel */
module_init(my_kernel_module_init);
module_exit(my_kernel_module_exit);

/* This is descriptive information about the module */
MODULE_LICENSE("GPL");               /* This module adheres to GPL licensing */
MODULE_AUTHOR("www.fastbitlab.com");
MODULE_DESCRIPTION("A kernel module to print some messages");
```

Tại header section, ta cần include các kernel header phù hợp cho kernel module. Ta có thể tìm thấy tất cả các kernel header tại đường dẫn `/include/linux`.

Khi viết kernel module, ta cần quan tâm đến hai entry point:
- Init function: đây là hàm sẽ được invoke khi module được load vào kernel, hàm này thường đi kèm với macro `__init`, đây là macro chỉ thị cho compiler rằng phần code của hàm sẽ được đặt vào section `.init` của kernel image. Section này sẽ được kernel giải phóng khỏi bộ nhớ khi các hàm khởi tạo được thực thi.
- Clean function: đây là hàm sẽ được invoke khi module được remove khỏi kernel, hàm này thường đi kèm với macro `__exit`, đây là macro chỉ thị cho compiler rằng phần code của hàm sẽ được đặt vào section `.exit` của kernel image. Build system sẽ loại bỏ các hàm này khỏi kernel image cuối cùng.

Macro `__init` và `__exit` là các macro được định nghĩa trong `include/linux/init.h`. Các macro này là tùy chọn nhưng nó có thể giảm đáng kể bộ nhớ.

```c
#define __init          __section(.init.text)
#define __initdata      __section(.init.data)
#define __initconst     __section(.init.rodata)
#define __exit          __section(.exit.text)
```

Để hai entry point có thể chạy thì ta cần đăng ký nó với kernel thông qua hai macro:
- `module_init` cho init function
- `module_exit` cho clean function

Ngoài ra, một macro kernel đặc biệt là `MODULE_LICENSE` được dùng để báo cho kernel biết rằng là module này có free license, nếu không có dòng này thì kernel sẽ báo lỗi khi module được load.

Hàm `printk` được định nghĩa trong linux kernel và được cung cấp cho các module. Nó hoạt động như hàm `printf` trong thư viện C chuẩn. Log sẽ được in trong file `var/log/messages`.

## 5. Kernel header

Kernel Header được hiểu là thư viện chứa tập hợp các file header chứa khai báo về các hàm, cấu trúc dữ liệu, macro, và hằng số cần thiết để biên dịch các kernel module hoặc phần mềm tương tác với Linux Kernel.

Mỗi hệ điều hành lại có kernel header khác nhau, ví dụ như raspberry, beaglebone black, udoo,...

Kernel Header nằm trong thư mục `/usr/src/linux-headers-$(uname -r)/` hoặc `/lib/modules/$(uname -r)/build/include/`.

## 6. Build kernel module

Một driver có thể được build theo hai cách và hai cách này khác nhau ở chỗ source code nằm ở đâu:
- In-tree: source nằm trong source tree của linux kernel, được khai báo vào build system của kernel.
- Out-of-tree: source nằm ở thư mục riêng bên ngoài, chỉ đi mượn build system của kernel để compile.

Cả hai đều dùng `kbuild` và đều có thể cho ra file `.ko`.

### 6.1. Biến của kbuild

Dù build theo cách nào thì khai báo cho kbuild cũng có dạng:

```bash
obj-<X> := <module_name>.o
```

Trong đó, X có thể là:
- X = n: không compile module này.
- X = y: compile module và link vào kernel image.
- X = m: compile loadable kernel module, cho ra file `.ko`.

Khác biệt giữa hai cách build chính là ai quyết định giá trị X:
- Out-of-tree: ta tự fix cứng `obj-m` trong Makefile.
- In-tree: X lấy từ `.config`, tức là từ lựa chọn trong `menuconfig`.

Nếu module có nhiều file source thì khai báo thêm danh sách object:

```bash
obj-$(CONFIG_MY_DRIVER) += my_driver.o
my_driver-y := core.o hw.o sysfs.o
```

Tên biến phải match với tên module, ở đây là `my_driver`.

### 6.2. Build out-of-tree

Để thực hiện build loadable kernel module, ta thực hiện lệnh `make -C` để thực hiện lệnh make từ build system của linux kernel hay `kbuild`.

Đây là ví dụ về file local make để có thể build loadable kernel module:

```bash
# Tên module (tạo ra file my_module.ko)
obj-m := my_module.o

# Đường dẫn tới thư mục chứa file source linux kernel
KDIR := /lib/modules/$(shell uname -r)/build

# Đường dẫn tới thư mục chứa file source của kernel module
PWD := $(shell pwd)

all:
	make -C $(KDIR) M=$(PWD) modules

clean:
	make -C $(KDIR) M=$(PWD) clean
```

Cách trên là build một loadable kernel module trực tiếp trên một board, khi ta muốn build một loadable kernel module cho một board khác gọi là target thì ta cần cross compiler, lúc này lệnh `make` cần như sau:

```bash
ARCH := arm
obj-m := misc_driver.o
PWD := $(shell pwd)
KDIR := /home/nguyenbui/tutorial/bbb/bb-kernel/KERNEL
CROSS := /home/nguyenbui/tutorial/bbb/bb-kernel/dl/gcc-8.5.0-nolibc/arm-linux-gnueabi/bin/arm-linux-gnueabi-

all:
	make ARCH=$(ARCH) CROSS_COMPILE=$(CROSS) -C $(KDIR) M=$(PWD) modules

clean:
	make -C $(KDIR) M=$(PWD) clean
```

Lúc này, `$(KDIR)` cần trỏ đúng tới đường dẫn chứa source linux kernel tương ứng với board. 

### 6.3. Build in-tree

Build in-tree nghĩa là đưa source driver vào thẳng source tree của kernel để nó trở thành một lựa chọn trong `menuconfig` như mọi driver khác. Bốn việc cần làm.

**Bước 1: đặt file source vào đúng thư mục subsystem**

Kernel chia driver theo loại thiết bị. Đặt sai thư mục thì vẫn build được nhưng người khác sẽ không tìm ra:

| Thư mục | Loại driver |
|---|---|
| `drivers/char/` | character device nói chung |
| `drivers/misc/` | thiết bị nhỏ, không thuộc subsystem nào |
| `drivers/gpio/` | GPIO controller |
| `drivers/i2c/busses/` | I2C controller |
| `drivers/leds/` | LED |
| `drivers/iio/` | sensor |

Ví dụ ta đặt file tại `drivers/misc/my_driver.c`.

**Bước 2: khai báo trong Kconfig của thư mục đó**

Mở `drivers/misc/Kconfig` và thêm một entry:

```kconfig
config MY_DRIVER
	tristate "My example driver for BBB"
	depends on OF
	default n
	help
	  Driver ví dụ cho bài học về kernel module.
	  Chọn M để build thành loadable module, chọn Y để link vào kernel image.
```

Trong đó:
- `config MY_DRIVER` -> sinh ra biến `CONFIG_MY_DRIVER` trong file `.config`.
- `tristate` -> cho phép chọn cả ba giá trị y, m, n. Nếu khai báo là `bool` thì chỉ còn y và n, tức là không build được thành loadable module.
- `depends on OF` -> entry chỉ hiện ra khi kernel đã bật Device Tree. Khai báo `depends on` sai là lý do phổ biến khiến driver không xuất hiện trong menuconfig dù đã thêm đúng.
- Phần `help` là nội dung hiện ra khi bấm `?` trong menuconfig.

**Bước 3: khai báo trong Makefile của thư mục đó**

Mở `drivers/misc/Makefile` và thêm:

```bash
obj-$(CONFIG_MY_DRIVER) += my_driver.o
```

Đây là chỗ hai thứ nối với nhau: `menuconfig` ghi `CONFIG_MY_DRIVER=m` vào `.config`, Makefile đọc biến đó ra thành `obj-m += my_driver.o`, và kbuild làm phần còn lại.

**Bước 4: chọn trong menuconfig rồi build**

```bash
# Mở menu cấu hình
make ARCH=arm CROSS_COMPILE=$CROSS menuconfig

# Trong menuconfig, bấm '/' rồi nhập MY_DRIVER để tìm nhanh tới entry
# Device Drivers  >  Misc devices  >  <M> My example driver for BBB

# Kiểm tra lựa chọn đã được ghi vào .config
grep MY_DRIVER .config
# CONFIG_MY_DRIVER=m

# Build kernel image, module và dtb
make ARCH=arm CROSS_COMPILE=$CROSS zImage modules dtbs
```

Kết quả phụ thuộc lựa chọn ở menuconfig:
- `CONFIG_MY_DRIVER=y` -> code được link thẳng vào `zImage`, không sinh ra file `.ko`, driver có mặt ngay khi kernel vừa boot.
- `CONFIG_MY_DRIVER=m` -> sinh ra `drivers/misc/my_driver.ko`, nạp bằng `insmod` hoặc `modprobe` như module thường.

Khi build in-tree thành module thì nên dùng `modules_install` để đưa module vào rootfs thay vì copy tay:

```bash
make ARCH=arm CROSS_COMPILE=$CROSS INSTALL_MOD_PATH=<đường dẫn rootfs> modules_install
```

Lệnh này đặt file vào `<rootfs>/lib/modules/$(kernel version)/` và chạy `depmod` để sinh bảng phụ thuộc, nhờ đó `modprobe` mới hoạt động. Nếu copy tay thì chỉ `insmod` chạy được.

### 6.4. Chọn cách nào

| | In-tree | Out-of-tree |
|---|---|---|
| Vị trí source | trong cây source kernel | thư mục riêng bên ngoài |
| Khai báo | Kconfig và Makefile của subsystem | Makefile riêng với `obj-m` |
| Bật tắt driver | qua menuconfig | luôn build |
| Kết quả | link vào `zImage` (y) hoặc `.ko` (m) | `.ko` |
| Build lần đầu | lâu, phải build cả kernel | nhanh, chỉ compile file của mình |
| Khi kernel cập nhật | tự build lại theo cây | phải build lại tay, dễ lệch `vermagic` |
| Có mặt lúc boot | được, nếu chọn y | không, phải chờ rootfs mount xong |

Chọn in-tree khi:
- Driver cần hoạt động ngay lúc boot, ví dụ driver cho storage chứa rootfs. Module không thể load trước khi có rootfs nên loại driver này buộc phải để `=y`.
- Driver sẽ được đưa lên mainline hoặc được maintain lâu dài cùng kernel của sản phẩm.
- Muốn bật tắt driver qua cấu hình kernel thay vì sửa code.

Chọn out-of-tree khi:
- Đang phát triển và cần vòng lặp sửa, build, thử thật nhanh.
- Không muốn vá vào cây source kernel, ví dụ khi dùng kernel do vendor cung cấp.
- Driver chỉ dành cho một sản phẩm và được đóng gói riêng.

Thực tế hay làm cả hai: phát triển out-of-tree cho nhanh, khi ổn định thì chuyển vào in-tree. File source không phải sửa gì khi chuyển, chỉ cần thêm entry Kconfig và một dòng trong Makefile.

## Tham khảo

[Building a linux kernel module](https://fastbitlab.com/building-a-linux-kernel-module/)
[Compilation and testing of an lkm](https://fastbitlab.com/compilation-and-testing-of-an-lkm/)
[Testing of an lkm on target](https://fastbitlab.com/testing-of-an-lkm-on-target/)
[How to create makefile](https://fastbitlab.com/how-to-create-makefile/)
