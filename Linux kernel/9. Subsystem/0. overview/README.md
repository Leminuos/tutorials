# Tổng quan về Subsystem

## 1. Subsystem là gì

Bài Linux Device Model đã nói kernel quản lý device và driver theo bus. Nhưng bus chỉ trả lời câu hỏi thiết bị được tìm thấy thế nào, nó không nói gì về việc thiết bị đó dùng để làm gì.

Vì vậy kernel phân loại thiết bị theo hai trục độc lập, mỗi trục là một loại subsystem:
- **Bus subsystem** (I2C, SPI, USB, platform) cho biết chip được nối thế nào: tìm thấy chip ra sao, truyền dữ liệu tới chip bằng cách nào. Trong sysfs nằm ở `/sys/bus/<tên bus>/`.
- **Class subsystem** (RTC, IIO, hwmon, input, LED...) cho biết chip dùng để làm gì: quy định struct mà driver phải điền, callback phải cài và giao diện chuẩn mà user space dùng. Phần lớn nằm ở `/sys/class/<tên class>/`, riêng IIO nằm ở `/sys/bus/iio/`.

Một driver chip nằm trên một bus subsystem và đăng ký lên một class subsystem. Driver DS1307 nằm trên bus I2C và đăng ký lên RTC nên user space thấy `/dev/rtc0` chứ không thấy thứ gì mang dáng dấp I2C. Bus chỉ là con đường để driver nói chuyện với chip còn chip được expose ra userspace thế nào là việc của class subsystem.

GPIO và PWM không hoàn toàn thuộc loại nào: chúng có class trong sysfs giống class subsystem, nhưng vai trò chính là cung cấp tài nguyên (chân vào ra, kênh xung) cho driver khác theo mô hình provider và consumer.

Class subsystem là nơi gom thiết bị theo chức năng. Mọi cảm biến ánh sáng, bất kể nối qua I2C, SPI hay ADC trong SoC đều được đăng ký lên cùng một class subsystem và được expose ra userspace theo cùng một cách. Nhờ đó:

- Ứng dụng viết một lần, chạy với mọi chip cùng loại. Đổi cảm biến nhiệt độ từ TMP102 sang LM75 không cần sửa app.
- Driver ngắn hơn nhiều, vì phần giao tiếp với user space đã có sẵn.
- Có sẵn tool dòng lệnh và thư viện cho từng subsystem.

```
                +-------------------------------------------+
User space      |  app, libgpiod, libiio, i2c-tools, ...    |
                +-------------------------------------------+
                                |  ABI chuẩn của subsystem
                                |  /dev/..., /sys/class/...
                +-------------------------------------------+
Class subsystem |  gpio | iio | input | leds | pwm | hwmon  |
                +-------------------------------------------+
                                |  API đăng ký của subsystem
                +-------------------------------------------+
Driver          |  driver cho một chip cụ thể               |
                +-------------------------------------------+
                                |  i2c_transfer, spi_sync, readl
                +-------------------------------------------+
Bus subsystem   |  i2c | spi | platform | usb               |
                +-------------------------------------------+
```

Hai trục này độc lập: một chip nằm trên bus subsystem I2C (trục detect) và đăng ký lên class subsystem IIO (trục function). Các bài trong chuỗi dùng đúng hai thuật ngữ này.

## 2. Mô hình chung của mọi subsystem

Học subsystem thứ nhất mất nhiều thời gian, từ cái thứ hai trở đi thì nhanh vì tất cả đều theo cùng một khuôn:

| Thành phần | Vai trò | Ví dụ với iio |
| --- | --- | --- |
| Struct mô tả thiết bị | driver khai báo năng lực của chip | `struct iio_dev`, `iio_chan_spec` |
| Callback | subsystem gọi xuống driver khi user space yêu cầu | `read_raw`, `write_raw` |
| Hàm đăng ký | driver nộp mình cho subsystem, thường trong `probe()` | `devm_iio_device_register()` |
| ABI với user space | nơi user space nhìn thấy thiết bị | `/sys/bus/iio/devices/`, `/dev/iio:deviceN` |
| Tool và thư viện | có sẵn, không phải viết | `libiio`, `iio_info` |

Vì vậy khi đọc một bài subsystem, bốn câu hỏi cần trả lời là: khai báo gì, hiện thực callback nào, đăng ký bằng hàm nào và user space thấy gì.

## 3. Các subsystem phổ biến

Bảng dưới là toàn bộ subsystem mà một người làm embedded Linux sẽ gặp, kèm thứ tự nên học.

| # | Subsystem | Dùng cho | User space thấy gì | Mức |
| --- | --- | --- | --- | --- |
| 1 | [GPIO](../1.%20gpio/README.md) | chân vào ra số | `/dev/gpiochipN`, `/sys/class/gpio` | cơ bản |
| 2 | [I2C](../2.%20i2c/README.md) | bus I2C và chip trên bus | `/dev/i2c-N`, `/sys/bus/i2c` | cơ bản |
| 3 | [IIO](../3.%20iio/README.md) | cảm biến và ADC/DAC | `/sys/bus/iio/devices/`, `/dev/iio:deviceN` | cơ bản |
| 4 | [SPI](../4.%20spi/README.md) | bus SPI và chip trên bus | `/dev/spidevB.C`, `/sys/bus/spi` | cơ bản |
| 5 | [Input](../5.%20input/README.md) | nút bấm, bàn phím, cảm ứng, chuột | `/dev/input/eventN` | cơ bản |
| 6 | [LED](../6.%20leds/README.md) | đèn báo | `/sys/class/leds/` | cơ bản |
| 7 | [PWM](../7.%20pwm/README.md) | điều chế độ rộng xung | `/sys/class/pwm/` | cơ bản |
| 8 | [Hwmon](../8.%20hwmon/README.md) | nhiệt độ, điện áp, quạt của hệ thống | `/sys/class/hwmon/` | trung bình |
| 9 | [RTC](../9.%20rtc/README.md) | đồng hồ thời gian thực, alarm | `/dev/rtcN`, `hwclock` | trung bình |
| 10 | [Watchdog](../10.%20watchdog/README.md) | tự reset khi hệ thống treo | `/dev/watchdogN` | trung bình |

Những subsystem sau chưa có bài riêng trong chuỗi này nhưng nên biết là chúng tồn tại và khi nào cần tới:

| Subsystem | Dùng cho | Khi nào cần |
| --- | --- | --- |
| MMC và block | eMMC, SD card | khi làm việc với storage và partition |
| Net và PHY | Ethernet, WiFi | thiết bị có mạng |
| V4L2 | camera và video | xử lý hình ảnh |
| ALSA | âm thanh | codec audio |
| USB gadget | thiết bị đóng vai USB device | board giả làm USB serial, Ethernet, mass storage |

## 4. Quy tắc chọn subsystem

Khi viết driver cho một chip mới, câu hỏi đầu tiên không phải là viết thế nào mà là chip này thuộc subsystem nào. Trả lời sai thì driver vẫn chạy nhưng user space phải viết lại từ đầu và không dùng được tool nào sẵn có.

| Chip làm gì | Subsystem |
| --- | --- |
| Đo một đại lượng vật lý: nhiệt độ, gia tốc, ánh sáng, điện áp | iio hoặc hwmon nếu là nhiệt độ và điện áp của chính hệ thống |
| Báo một sự kiện người dùng tạo ra: nhấn, chạm, xoay | input |
| Phát sáng | leds |
| Tạo xung điều khiển độ sáng hay tốc độ | pwm |
| Giữ thời gian khi mất điện | rtc |
| Mở rộng số chân vào ra | gpio |
| Lưu dữ liệu | mtd, mmc, hoặc block |
| Không giống gì ở trên | character device |

Dòng cuối là lựa chọn cuối cùng chứ không phải lựa chọn đầu tiên. Tự tạo một `/dev` riêng cho một cảm biến nhiệt độ là làm lại việc iio và hwmon đã làm xong.
