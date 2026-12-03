## 1. Build linux kernel

Trước khi viết driver, ta cần có kernel source và toolchain match với board. Có hai hướng:
- build ngay trên board -> gọi là Native Compilation, cách chậm và dễ quá nhiệt với kernel lớn.
- build từ máy tính khác rồi nạp image vào SD card -> gọi là Cross Compilation, cách này nhanh hơn nhưng phải thiết lập cross toolchain.

Phần thiết lập toolchain, cấu hình `.config` và build image đã nằm ở bài [Get started / Build image](../../1.%20Get%20started/4.%20build_image/README.md), ở đây chỉ cần nhớ: driver luôn phải build đúng với kernel source của board sẽ chạy nó.

## 2. Driver

Driver có thể được tích hợp vào trong OS thông qua hai cách:
- Build-in Driver (Driver tích hợp sẵn trong Kernel - Built-in Driver)
- Loadable Kernel Module (Driver có thể tải vào sau - Loadable Driver)

Cả hai loại này đều phục vụ mục đích điều khiển phần cứng nhưng cách thức biên dịch và nạp chúng vào Kernel khác nhau.

### 2.1. Built-in driver hay In box driver

Đây là các driver được build chung cùng với OS trong quá trình build kernel để tạo ra image và nạp vào thẻ SD.

$\rightarrow$ đơn giản là thêm driver vào kernel trong lúc build.

Đặc điểm của driver này là chúng luôn có mặt khi hệ thống khởi động, không thể gỡ bỏ trong lúc hệ thống đang chạy.

Các driver này được sử dụng cho các thiết bị cần thiết để khởi động hệ thống, như driver cho ổ cứng, hệ thống file, bộ nhớ.

Khi build kernel, trong file cấu hình `.config`, các driver được chọn là built-in khi có dấu `=y`.

```bash
CONFIG_EXT4_FS=y  # Driver cho hệ thống file ext4
CONFIG_USB_SUPPORT=y  # Driver hỗ trợ USB
```

### 2.2. Loadable driver hay loadable kernel module

Các driver được build riêng lẻ và có thể được load hoặc gỡ bỏ trong quá trình kernel runtime mà không cần hệ thống phải restart. Chúng có thể được gọi là kernel module và có định dạng file là `.ko` hay Kernel Object. 

![Kernel module](img/kernel-module.png)

Nhờ cơ chế này mà kernel có thể mở rộng được các tính năng hoặc load driver khi thiết bị cắm vào mà không cần reboot hoặc recompile (hay plug and play).

Khi kernel module được load vào kernel thì nó sẽ được kế thừa các tính chất của kernel như:
- Quyền truy cập vào toàn bộ nhớ.
- Nếu kernel module gặp lỗi $\rightarrow$ crash kernel.

**Tuy nhiên, không phải kernel module nào cũng là driver. Kernel module là một khái niệm rộng hơn.**

![Kernel module and driver](img/kernel-module-and-driver.png)

## 3. Phân loại driver

Driver được chia làm hai loại:
- Điều khiển phần cứng thông qua việc đọc, ghi trực tiếp vào thanh ghi của Soc thì được gọi là Platform driver.
- Điều khiển phần cứng thông qua các API của platform driver thì được gọi là device driver.

Khi làm mạch, ta mua SoC về và tải BSP từ hãng thì trong BSP đã có sẵn platform driver.

**BSP - Board Support Package**

Bộ software cho nhà phát triển sản phẩm embedded trên SoC đó, nó gồm:
- Kernel source code: Platform driver
- Bootloader: Uboot
- Hệ thống thư viện đi kèm
- Build system: Yocto
- IDE

## 4. Tại sao Linux kernel phải theo template driver?

Khi ta muốn viết driver cho device nào đó thì ta cần phải biết được cách giao tiếp với nó. Tuy nhiên, có rất nhiều loại device, mỗi device lại có cách thức giao tiếp và vendor khác nhau. Ta không thể viết được hết cho các device này. Giả sử ta viết được hết thì trong tương lai thì vendor sẽ cập nhập lại giao thức kiểu khác -> Ta phải build lại kernel, rất phức tạp.

Vì vậy, tất cả device thuộc cùng một loại thì phải tuân theo một template driver.

Để làm được điều này thì kernel sẽ cho ta một struct gồm các hàm callback. Ta phải đăng ký các hàm callback này khi viết driver -> Kernel chỉ quan tâm driver có đúng format API và trả kết quả đúng hay không, còn cách driver nói chuyện với hardware như thế nào là việc của developer.

Nếu viết driver mà không theo đúng template thì kernel sẽ không hiểu driver mà ta muốn viết thuộc loại nào.

## 5. Quy tắc tư duy viết driver trên Linux

Thói quen từ MCU development là nhận datasheet, mở IDE, bắt đầu gõ. Trên MCU điều này hoạt động vì môi trường đơn giản - một chương trình, một CPU, không có lớp trung gian.

Trên Linux, nhảy thẳng vào code driver mà không hiểu đủ context dẫn đến một vòng lặp quen thuộc: viết → build lỗi → sửa → kernel panic → reboot → lặp lại. Mỗi vòng lặp mất nhiều thời gian hơn MCU vì debug kernel khó hơn debug bare-metal.

Quy tắc dưới đây giúp phá vỡ vòng lặp đó.

**Bước 1 - Đọc hiểu tài liệu phần cứng**

Output cần đạt: hiểu hardware đến mức có thể code được trên MCU nếu cần.

Cụ thể: biết hardware giao tiếp qua giao thức gì (I2C, SPI, UART,...), biết các thanh ghi quan trọng và ý nghĩa từng bit, biết timing nếu có, biết interrupt hay polling.

Nếu chưa đạt output này, mọi code driver viết ra chỉ là đoán mò.

**Bước 2 - Tìm hiểu quy tắc giao tiếp giữa app và hardware**

Output cần đạt: biết cách test driver sau khi code xong - không cần viết application phức tạp.

Cụ thể: hardware này thường được user space truy cập qua interface nào? `/dev/i2c-X` và `ioctl` với `I2C_RDWR`? `/dev/spidevX.Y` và `SPI_IOC_MESSAGE`? Hay một device file custom với read/write đơn giản?

Biết interface trước giúp developer viết driver với đúng API ngay từ đầu, đồng thời biết ngay câu lệnh test sau khi `insmod`.

**Bước 3 - Tìm template driver cho loại device đó**

Output cần đạt: có một driver hoạt động được làm điểm xuất phát - không bắt đầu từ trang trắng.

Cụ thể: tìm trong kernel source một driver của device khác cùng loại - cùng bus, cùng loại sensor, cùng class. Copy skeleton đó, giữ nguyên phần đăng ký template, chỉ thay phần logic hardware. Kernel source trên GitHub là nguồn tham khảo tốt nhất: `drivers/i2c/`, `drivers/spi/`, `drivers/char/`.

Đây là cách kernel developer thực tế làm - không ai viết driver từ đầu nếu đã có driver tương tự.

**Bước 4 - Code driver**

Chỉ đến bước này mới bắt đầu viết code thực sự. Lúc này developer đã có:
- Hiểu biết đầy đủ về hardware
- Biết interface cần implement
- Có skeleton làm điểm xuất phát
- Biết cách verify kết quả

Code viết ra ở bước này thường đúng ngay lần đầu - hoặc ít nhất fail theo cách có thể debug được.
