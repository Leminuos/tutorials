# RTC Subsystem

## 1. Mở đầu

RTC (Real Time Clock) là phần cứng giữ thời gian thực, tiếp tục chạy khi hệ thống tắt nhờ pin hoặc siêu tụ nuôi riêng. RTC subsystem (`drivers/rtc/`) cho mọi chip RTC một giao diện chung, và trả lời hai nhu cầu:

- **Biết đúng giờ ngay khi boot**, trước khi có mạng để đồng bộ NTP. Thiết bị ghi log, đo đạc, xác thực chứng chỉ TLS đều cần điều này.
- **Đánh thức hệ thống vào một thời điểm định trước.** Thiết bị chạy pin hay dùng mẫu: ngủ sâu, tự thức dậy mỗi giờ để đo và gửi dữ liệu, rồi ngủ tiếp.

### 1.1. System time và RTC time

Hai thứ hay bị gọi chung là "đồng hồ" nhưng khác nhau hoàn toàn:

| | System time | RTC time |
| --- | --- | --- |
| Nằm ở | biến trong RAM do kernel giữ, đếm bằng timer của CPU | thanh ghi trong chip RTC |
| Khi tắt máy | mất | vẫn chạy nhờ pin |
| Độ phân giải | nanosecond | thường là giây |
| Độ chính xác | được NTP hiệu chỉnh liên tục | phụ thuộc thạch anh, trôi vài giây mỗi ngày |
| Ứng dụng đọc bằng | `date`, `clock_gettime()` | `hwclock`, `/dev/rtcN` |

Hai đồng hồ được đồng bộ ở hai thời điểm:

```
boot      : RTC  ──đọc──>  system time       (hctosys)
đang chạy : NTP  ──chỉnh──> system time
            system time ──ghi định kỳ──> RTC (systohc, mỗi 11 phút khi NTP đã đồng bộ)
```

Ứng dụng không bao giờ cần đọc RTC để biết giờ, chỉ cần đọc system time. RTC chỉ là chỗ cất thời gian qua những lúc mất điện.

### 1.2. Các loại RTC trên hệ nhúng

| Loại | Ví dụ | Ghi chú |
| --- | --- | --- |
| RTC tích hợp trong SoC | `rtc-omap` của AM335x, `rtc-stm32` | thường cần một chân nguồn riêng có pin, nhiều board không đi dây pin nên mất giờ khi rút điện |
| RTC trong PMIC | `rtc-tps65910`, `rtc-rk808` | dùng chung pin của PMIC |
| Chip RTC rời | DS1307, DS3231, PCF8563, RV-3028 | trên I2C hoặc SPI, có pin CR2032 hoặc siêu tụ |

Một hệ thống có thể có nhiều RTC cùng lúc, mỗi cái là một `/dev/rtcN`.

## 2. Kiến trúc tổng thể

### 2.1. Mô hình

```mermaid
flowchart TD
    APP["User space<br/>hwclock, timedatectl, rtcwake"]
    DEV["/dev/rtcN<br/>ioctl, read() chờ ngắt"]
    SYS["/sys/class/rtc/rtcN/"]
    KTIME["Kernel time<br/>hctosys lúc boot, systohc khi NTP đồng bộ"]
    ALARMT["alarmtimer<br/>CLOCK_*_ALARM, đánh thức khỏi suspend"]
    CORE["RTC core<br/>drivers/rtc/interface.c, class.c<br/>- kiểm tra thời gian hợp lệ, range<br/>- gộp nhiều yêu cầu alarm vào một alarm phần cứng<br/>- giả lập ngắt mỗi giây"]
    DRV["RTC driver<br/>rtc-ds1307, rtc-omap, rtc-pcf8563..."]
    HW["Chip RTC"]

    APP --> DEV
    APP --> SYS
    DEV --> CORE
    SYS --> CORE
    KTIME --> CORE
    ALARMT --> CORE
    CORE -->|"read_time(), set_alarm()"| DRV
    DRV -->|"rtc_update_irq()"| CORE
    DRV --> HW
```

RTC core làm nhiều việc hơn vẻ ngoài. Chip RTC thường chỉ có **một** alarm phần cứng, nhưng có nhiều bên muốn đặt alarm: user space qua `wakealarm`, alarmtimer của kernel, giả lập ngắt mỗi giây. Core giữ một hàng đợi thời điểm (timerqueue) và luôn nạp thời điểm gần nhất vào alarm phần cứng. Khi alarm bắn, core xử lý mục đến hạn rồi nạp mục kế tiếp. Driver chỉ thấy một alarm duy nhất.

### 2.2. Tổ chức mã nguồn

```
linux/
├── drivers/rtc/
│   ├── class.c          # đăng ký rtc_device, đánh số rtcN, range
│   ├── interface.c      # rtc_read_time, rtc_set_time, alarm, timerqueue
│   ├── dev.c            # /dev/rtcN và ioctl
│   ├── sysfs.c          # /sys/class/rtc/rtcN/
│   ├── proc.c           # /proc/driver/rtc
│   ├── hctosys.c        # đặt system time từ RTC lúc boot
│   ├── systohc.c        # ghi system time xuống RTC khi NTP đồng bộ
│   ├── nvmem.c          # expose vùng nhớ có pin nuôi của chip
│   ├── lib.c            # rtc_time64_to_tm, rtc_valid_tm, bcd...
│   ├── rtc-ds1307.c     # họ DS1307, DS1337, DS1339, DS3231...
│   ├── rtc-omap.c       # RTC trong AM335x
│   ├── rtc-pcf8563.c
│   └── rtc-*.c
├── kernel/time/alarmtimer.c   # CLOCK_REALTIME_ALARM, CLOCK_BOOTTIME_ALARM
└── include/
    ├── linux/rtc.h            # rtc_device, rtc_class_ops, API
    └── uapi/linux/rtc.h       # struct rtc_time, rtc_wkalrm, ioctl RTC_*
```

## 3. Các khái niệm cốt lõi

### 3.1. Biểu diễn thời gian

Kernel biểu diễn một thời điểm bằng `struct rtc_time`:

```c
struct rtc_time {
    int tm_sec;     /* 0..59 */
    int tm_min;     /* 0..59 */
    int tm_hour;    /* 0..23 */
    int tm_mday;    /* 1..31 */
    int tm_mon;     /* 0..11    <- đếm từ 0 */
    int tm_year;    /* năm - 1900 */
    int tm_wday;    /* 0..6, chủ nhật = 0 */
    int tm_yday;
    int tm_isdst;   /* không dùng */
};
```

Đây là bố cục của `struct tm` trong C, và mang theo hai cái bẫy:

- `tm_mon` đếm từ 0, trong khi chip RTC đếm tháng từ 1.
- `tm_year` là số năm kể từ 1900. Năm 2025 là `tm_year = 125`. Chip RTC thường chỉ lưu hai chữ số cuối, `25`.

RTC luôn giữ giờ **UTC** trên Linux. Múi giờ là việc của user space. Giữ giờ địa phương trong RTC (kiểu Windows) gây rối khi đổi giờ mùa hè và khi dual-boot.

### 3.2. Thiết bị RTC

Mỗi RTC được mô tả bằng `struct rtc_device`:

```c
struct rtc_device {
    struct device dev;
    int id;                              /* N của rtcN */
    const struct rtc_class_ops *ops;
    time64_t range_min;                  /* thời điểm sớm nhất chip biểu diễn được */
    timeu64_t range_max;                 /* muộn nhất */
    unsigned long features[];            /* RTC_FEATURE_ALARM, RTC_FEATURE_UPDATE_INTERRUPT... */
    ...
};
```

`range_min` và `range_max` cho core biết chip biểu diễn được khoảng thời gian nào. Core từ chối ghi thời gian nằm ngoài khoảng đó, thay vì để chip lưu sai âm thầm. Các hằng số có sẵn: `RTC_TIMESTAMP_BEGIN_2000`, `RTC_TIMESTAMP_END_2099`, `RTC_TIMESTAMP_END_2199`...

Bitmap `features` khai báo chip làm được gì:

| Feature | Ý nghĩa |
| --- | --- |
| `RTC_FEATURE_ALARM` | có alarm. Core tự đặt khi driver có `set_alarm`, driver xoá nếu chip có alarm nhưng không nối chân ngắt |
| `RTC_FEATURE_ALARM_RES_MINUTE` | alarm chỉ chính xác tới phút, không có giây |
| `RTC_FEATURE_ALARM_WAKEUP_ONLY` | alarm chỉ dùng để đánh thức, không báo ngắt khi hệ thống đang chạy |
| `RTC_FEATURE_UPDATE_INTERRUPT` | chip có ngắt mỗi giây. Không có thì core giả lập bằng alarm |
| `RTC_FEATURE_CORRECTION` | có thanh ghi hiệu chỉnh tần số thạch anh |
| `RTC_FEATURE_BACKUP_SWITCH_MODE` | cấu hình được cách chuyển sang pin dự phòng |

### 3.3. Các thao tác driver cung cấp

Driver cung cấp các thao tác với chip qua `struct rtc_class_ops`:

```c
struct rtc_class_ops {
    int (*read_time)(struct device *dev, struct rtc_time *tm);
    int (*set_time)(struct device *dev, struct rtc_time *tm);

    int (*read_alarm)(struct device *dev, struct rtc_wkalrm *alrm);
    int (*set_alarm)(struct device *dev, struct rtc_wkalrm *alrm);
    int (*alarm_irq_enable)(struct device *dev, unsigned int enabled);

    int (*read_offset)(struct device *dev, long *offset);   /* ppb */
    int (*set_offset)(struct device *dev, long offset);

    int (*param_get)(struct device *dev, struct rtc_param *param);
    int (*param_set)(struct device *dev, struct rtc_param *param);

    int (*ioctl)(struct device *dev, unsigned int cmd, unsigned long arg);
    int (*proc)(struct device *dev, struct seq_file *seq);
};
```

| Callback | Bắt buộc | Ý nghĩa |
| --- | --- | --- |
| `read_time` | có | đọc giờ từ chip vào `rtc_time` |
| `set_time` | gần như luôn có | ghi giờ xuống chip. `tm` đã được core kiểm tra hợp lệ và nằm trong range |
| `read_alarm`, `set_alarm` | nếu có alarm | đọc ghi thời điểm alarm và cờ bật |
| `alarm_irq_enable` | nếu có alarm | bật tắt ngắt alarm mà không đổi thời điểm |
| `read_offset`, `set_offset` | tuỳ chọn | hiệu chỉnh tần số, đơn vị phần tỉ |
| `param_get`, `param_set` | tuỳ chọn | tham số mở rộng qua ioctl `RTC_PARAM_GET/SET` |

### 3.4. Alarm

```c
struct rtc_wkalrm {
    unsigned char enabled;   /* alarm có được bật */
    unsigned char pending;   /* alarm đã bắn nhưng chưa được xử lý */
    struct rtc_time time;    /* thời điểm */
};
```

Khi alarm phần cứng bắn, driver báo cho core bằng `rtc_update_irq(rtc, 1, RTC_AF | RTC_IRQF)`. Core xử lý hàng đợi: đánh thức process đang chờ trên `/dev/rtcN`, kích alarmtimer, nạp alarm kế tiếp.

Nếu alarm được dùng để đánh thức hệ thống khỏi suspend, chân ngắt của chip phải nối vào một nguồn đánh thức mà SoC còn nghe được trong lúc ngủ, và driver phải đánh dấu thiết bị là wakeup source.

## 4. Viết RTC driver

Ví dụ một chip `foo` trên I2C có bố cục thanh ghi giống DS3231: giờ lưu dạng BCD, một alarm có giây, thanh ghi điều khiển và trạng thái, cờ OSF báo thạch anh từng dừng.

```c
#include <linux/bcd.h>
#include <linux/i2c.h>
#include <linux/module.h>
#include <linux/pm_wakeirq.h>
#include <linux/regmap.h>
#include <linux/rtc.h>

#define FOO_REG_SECONDS     0x00    /* 7 thanh ghi: giây, phút, giờ, thứ, ngày, tháng, năm */
#define FOO_REG_ALARM1      0x07    /* 4 thanh ghi: giây, phút, giờ, ngày */
#define FOO_REG_CONTROL     0x0e
#define FOO_REG_STATUS      0x0f

#define FOO_CONTROL_A1IE    BIT(0)  /* cho phép ngắt alarm 1 */
#define FOO_CONTROL_INTCN   BIT(2)  /* chân INT dùng cho alarm thay vì xung vuông */
#define FOO_STATUS_A1F      BIT(0)  /* alarm 1 đã bắn */
#define FOO_STATUS_OSF      BIT(7)  /* thạch anh từng dừng: giờ không đáng tin */
#define FOO_MONTH_CENTURY   BIT(7)

struct foo_rtc {
    struct regmap *map;
    struct rtc_device *rtc;
};

static int foo_read_time(struct device *dev, struct rtc_time *tm)
{
    struct foo_rtc *d = dev_get_drvdata(dev);
    unsigned int status;
    u8 buf[7];
    int ret;

    /* Thạch anh từng dừng (mất pin, lần đầu cấp nguồn): giờ trong chip là rác */
    ret = regmap_read(d->map, FOO_REG_STATUS, &status);
    if (ret)
        return ret;
    if (status & FOO_STATUS_OSF)
        return -EINVAL;

    /* đọc cả 7 thanh ghi trong một giao dịch để không bị lệch giữa chừng */
    ret = regmap_bulk_read(d->map, FOO_REG_SECONDS, buf, sizeof(buf));
    if (ret)
        return ret;

    tm->tm_sec  = bcd2bin(buf[0] & 0x7f);
    tm->tm_min  = bcd2bin(buf[1] & 0x7f);
    tm->tm_hour = bcd2bin(buf[2] & 0x3f);           /* giả định chế độ 24 giờ */
    tm->tm_wday = bcd2bin(buf[3] & 0x07) - 1;       /* chip 1..7, kernel 0..6 */
    tm->tm_mday = bcd2bin(buf[4] & 0x3f);
    tm->tm_mon  = bcd2bin(buf[5] & 0x1f) - 1;       /* chip 1..12, kernel 0..11 */
    tm->tm_year = bcd2bin(buf[6]) + 100;            /* chip 00..99 nghĩa là 2000..2099 */
    if (buf[5] & FOO_MONTH_CENTURY)
        tm->tm_year += 100;                          /* 2100..2199 */

    return 0;
}

static int foo_set_time(struct device *dev, struct rtc_time *tm)
{
    struct foo_rtc *d = dev_get_drvdata(dev);
    u8 buf[7];
    int ret;

    buf[0] = bin2bcd(tm->tm_sec);
    buf[1] = bin2bcd(tm->tm_min);
    buf[2] = bin2bcd(tm->tm_hour);
    buf[3] = bin2bcd(tm->tm_wday + 1);
    buf[4] = bin2bcd(tm->tm_mday);
    buf[5] = bin2bcd(tm->tm_mon + 1);
    buf[6] = bin2bcd(tm->tm_year % 100);
    if (tm->tm_year >= 200)
        buf[5] |= FOO_MONTH_CENTURY;

    ret = regmap_bulk_write(d->map, FOO_REG_SECONDS, buf, sizeof(buf));
    if (ret)
        return ret;

    /* giờ đã đúng: xoá cờ OSF để read_time tin lại */
    return regmap_update_bits(d->map, FOO_REG_STATUS, FOO_STATUS_OSF, 0);
}

static int foo_read_alarm(struct device *dev, struct rtc_wkalrm *alrm)
{
    struct foo_rtc *d = dev_get_drvdata(dev);
    unsigned int ctrl, status;
    u8 buf[4];
    int ret;

    ret = regmap_bulk_read(d->map, FOO_REG_ALARM1, buf, sizeof(buf));
    if (ret)
        return ret;

    alrm->time.tm_sec  = bcd2bin(buf[0] & 0x7f);
    alrm->time.tm_min  = bcd2bin(buf[1] & 0x7f);
    alrm->time.tm_hour = bcd2bin(buf[2] & 0x3f);
    alrm->time.tm_mday = bcd2bin(buf[3] & 0x3f);
    /* chip không lưu tháng, năm của alarm: để -1, core tự suy ra */
    alrm->time.tm_mon  = -1;
    alrm->time.tm_year = -1;

    regmap_read(d->map, FOO_REG_CONTROL, &ctrl);
    regmap_read(d->map, FOO_REG_STATUS, &status);
    alrm->enabled = !!(ctrl & FOO_CONTROL_A1IE);
    alrm->pending = !!(status & FOO_STATUS_A1F);

    return 0;
}

static int foo_alarm_irq_enable(struct device *dev, unsigned int enabled)
{
    struct foo_rtc *d = dev_get_drvdata(dev);

    return regmap_update_bits(d->map, FOO_REG_CONTROL, FOO_CONTROL_A1IE,
                              enabled ? FOO_CONTROL_A1IE : 0);
}

static int foo_set_alarm(struct device *dev, struct rtc_wkalrm *alrm)
{
    struct foo_rtc *d = dev_get_drvdata(dev);
    u8 buf[4];
    int ret;

    /* tắt ngắt và xoá cờ cũ trước khi đổi thời điểm */
    ret = foo_alarm_irq_enable(dev, 0);
    if (ret)
        return ret;
    regmap_update_bits(d->map, FOO_REG_STATUS, FOO_STATUS_A1F, 0);

    /* bit 7 của mỗi byte = 0: khớp cả giây, phút, giờ, ngày */
    buf[0] = bin2bcd(alrm->time.tm_sec);
    buf[1] = bin2bcd(alrm->time.tm_min);
    buf[2] = bin2bcd(alrm->time.tm_hour);
    buf[3] = bin2bcd(alrm->time.tm_mday);

    ret = regmap_bulk_write(d->map, FOO_REG_ALARM1, buf, sizeof(buf));
    if (ret)
        return ret;

    return foo_alarm_irq_enable(dev, alrm->enabled);
}

static const struct rtc_class_ops foo_rtc_ops = {
    .read_time        = foo_read_time,
    .set_time         = foo_set_time,
    .read_alarm       = foo_read_alarm,
    .set_alarm        = foo_set_alarm,
    .alarm_irq_enable = foo_alarm_irq_enable,
};

static irqreturn_t foo_irq(int irq, void *data)
{
    struct foo_rtc *d = data;
    unsigned int status;

    if (regmap_read(d->map, FOO_REG_STATUS, &status))
        return IRQ_NONE;
    if (!(status & FOO_STATUS_A1F))
        return IRQ_NONE;

    regmap_update_bits(d->map, FOO_REG_STATUS, FOO_STATUS_A1F, 0);
    rtc_update_irq(d->rtc, 1, RTC_AF | RTC_IRQF);

    return IRQ_HANDLED;
}

static const struct regmap_config foo_regmap_config = {
    .reg_bits = 8,
    .val_bits = 8,
    .max_register = FOO_REG_STATUS,
};

static int foo_probe(struct i2c_client *client)
{
    struct device *dev = &client->dev;
    struct foo_rtc *d;
    int ret;

    d = devm_kzalloc(dev, sizeof(*d), GFP_KERNEL);
    if (!d)
        return -ENOMEM;
    dev_set_drvdata(dev, d);

    d->map = devm_regmap_init_i2c(client, &foo_regmap_config);
    if (IS_ERR(d->map))
        return PTR_ERR(d->map);

    /* chân INT dùng cho alarm, tắt sẵn ngắt alarm */
    regmap_update_bits(d->map, FOO_REG_CONTROL,
                       FOO_CONTROL_INTCN | FOO_CONTROL_A1IE, FOO_CONTROL_INTCN);

    d->rtc = devm_rtc_allocate_device(dev);
    if (IS_ERR(d->rtc))
        return PTR_ERR(d->rtc);

    d->rtc->ops       = &foo_rtc_ops;
    d->rtc->range_min = RTC_TIMESTAMP_BEGIN_2000;
    d->rtc->range_max = RTC_TIMESTAMP_END_2199;

    if (client->irq > 0) {
        ret = devm_request_threaded_irq(dev, client->irq, NULL, foo_irq,
                                        IRQF_ONESHOT, "foo-rtc", d);
        if (ret)
            return ret;
        device_init_wakeup(dev, true);
        dev_pm_set_wake_irq(dev, client->irq);
    } else {
        /* chip có alarm nhưng chân ngắt không nối: đừng hứa với user space */
        clear_bit(RTC_FEATURE_ALARM, d->rtc->features);
    }

    return devm_rtc_register_device(d->rtc);
}
```

Những điểm cần chú ý:

- **Kiểm tra giờ có đáng tin.** Hầu hết chip RTC có một cờ báo thạch anh từng dừng (OSF, CH, VL tuỳ hãng). Khi cờ bật, `read_time` phải trả `-EINVAL` thay vì trả giờ rác. Core và `hwclock` hiểu mã lỗi này là "RTC chưa được đặt giờ". Trả rác thì hệ thống boot với năm 2000 và mọi chứng chỉ TLS đều hết hạn.
- **Đọc ghi giờ trong một giao dịch.** Đọc lẻ từng thanh ghi có thể dính lúc chip đang chuyển từ 59 giây sang phút mới và ra một thời điểm sai cả phút.
- **Range.** Khai báo đúng `range_min`, `range_max` để core từ chối giờ ngoài khả năng của chip. `set_time` khi đó không phải tự kiểm tra năm.
- **Alarm không đủ trường.** Chip chỉ so khớp ngày, giờ, phút, giây thì đặt `tm_mon`, `tm_year` là -1 trong `read_alarm`. Core tự điền phần còn lại.
- **Wakeup.** `device_init_wakeup()` cùng `dev_pm_set_wake_irq()` làm cho ngắt alarm tự được cấu hình làm nguồn đánh thức khi suspend.
- `devm_rtc_register_device()` là bước cuối. Từ đó `/dev/rtcN` đã dùng được.

### 4.1. Vùng nhớ có pin nuôi

Nhiều chip RTC có vài chục byte RAM được pin nuôi (DS1307 có 56 byte). Đây là chỗ tốt để lưu trạng thái qua những lần mất điện: bộ đếm số lần reboot, cờ cập nhật firmware, lý do tắt máy. Driver expose vùng này qua nvmem:

```c
#include <linux/nvmem-provider.h>

static int foo_nvram_read(void *priv, unsigned int off, void *val, size_t bytes)
{
    struct foo_rtc *d = priv;

    return regmap_bulk_read(d->map, FOO_REG_NVRAM + off, val, bytes);
}

/* trong probe, sau devm_rtc_allocate_device */
struct nvmem_config nvmem_cfg = {
    .name      = "foo_nvram",
    .type      = NVMEM_TYPE_BATTERY_BACKED,
    .word_size = 1,
    .stride    = 1,
    .size      = 56,
    .reg_read  = foo_nvram_read,
    .reg_write = foo_nvram_write,
    .priv      = d,
};
devm_rtc_nvmem_register(d->rtc, &nvmem_cfg);
```

User space đọc ghi qua `/sys/bus/nvmem/devices/foo_nvram0/nvmem` như một file nhị phân.

## 5. Device Tree

```dts
/ {
    aliases {
        rtc0 = &ext_rtc;      /* để chip rời là rtc0, được hctosys dùng */
        rtc1 = &rtc;          /* RTC trong SoC */
    };
};

&i2c2 {
    ext_rtc: rtc@68 {
        compatible = "maxim,ds3231";
        reg = <0x68>;
        interrupt-parent = <&gpio0>;
        interrupts = <30 IRQ_TYPE_EDGE_FALLING>;   /* chân INT/SQW */
        wakeup-source;
    };
};
```

| Property | Ý nghĩa |
| --- | --- |
| `interrupts` | chân báo alarm |
| `wakeup-source` | alarm được phép đánh thức hệ thống |
| `aux-voltage-chargeable` | cho phép chip sạc pin hoặc siêu tụ dự phòng |
| `trickle-resistor-ohms` | điện trở sạc nhỏ giọt |
| `quartz-load-femtofarads` | tụ tải của thạch anh, ảnh hưởng tới độ trôi |
| `start-year` | dịch khoảng năm mà chip biểu diễn, cho chip chỉ có hai chữ số năm |

Alias `rtcN` quyết định số của `/dev/rtcN`. Không có alias thì số theo thứ tự probe, và RTC mà kernel đọc lúc boot (mục 7.1) có thể không phải chip có pin.

## 6. Giao diện user space

### 6.1. hwclock và timedatectl

```bash
hwclock -r                   # đọc giờ từ /dev/rtc0
hwclock -w                   # ghi system time xuống RTC
hwclock -s                   # đặt system time theo RTC
hwclock -r -f /dev/rtc1      # chọn RTC khác

timedatectl
#                Local time: Wed 2025-03-12 10:15:02 +07
#            Universal time: Wed 2025-03-12 03:15:02 UTC
#                  RTC time: Wed 2025-03-12 03:15:02
#                 Time zone: Asia/Ho_Chi_Minh (+07, +0700)
# System clock synchronized: yes
#               NTP service: active
#           RTC in local TZ: no
```

`RTC in local TZ: no` là cấu hình đúng. Nếu là `yes`, chuyển về bằng `timedatectl set-local-rtc 0`.

### 6.2. Sysfs và procfs

```
/sys/class/rtc/rtc0/
├── name            # tên driver và thiết bị, ví dụ "rtc-ds1307 2-0068"
├── date            # ngày theo UTC
├── time            # giờ theo UTC
├── since_epoch     # số giây kể từ 1970
├── hctosys         # 1 nếu RTC này được dùng đặt system time lúc boot
├── wakealarm       # đặt alarm đánh thức, số giây kể từ 1970
├── max_user_freq   # tần số tối đa của ngắt định kỳ cho user thường
├── offset          # hiệu chỉnh tần số (ppb), nếu driver hỗ trợ
└── device -> ../../../2-0068
```

```bash
cat /proc/driver/rtc
# rtc_time        : 03:15:02
# rtc_date        : 2025-03-12
# alrm_time       : 04:00:00
# alrm_date       : 2025-03-12
# alarm_IRQ       : yes
# alrm_pending    : no
# update IRQ enabled : no
# periodic IRQ enabled : no
# 24hr            : yes
```

`/proc/driver/rtc` chỉ hiển thị `rtc0`.

### 6.3. Alarm đánh thức

```bash
# Cách thủ công
echo 0 > /sys/class/rtc/rtc0/wakealarm                         # xoá alarm cũ
echo $(( $(date +%s) + 60 )) > /sys/class/rtc/rtc0/wakealarm   # 60 giây nữa
echo mem > /sys/power/state                                    # suspend

# Cách gọn: rtcwake trong util-linux
rtcwake -m mem -s 60                  # suspend, tự thức sau 60 giây
rtcwake -m no -t $(date -d 'tomorrow 06:00' +%s)   # chỉ đặt alarm, không suspend
rtcwake -m show                       # xem alarm hiện tại
rtcwake -d rtc1 -m mem -s 60          # dùng RTC khác
```

Ghi vào `wakealarm` khi đã có alarm đang bật sẽ báo `Device or resource busy`, phải ghi `0` để xoá trước. Đây là lý do có dòng đầu tiên.

### 6.4. ioctl trên character device

| ioctl | Việc |
| --- | --- |
| `RTC_RD_TIME`, `RTC_SET_TIME` | đọc ghi giờ, dùng `struct rtc_time` |
| `RTC_WKALM_RD`, `RTC_WKALM_SET` | đọc ghi alarm đầy đủ ngày tháng, kèm cờ bật |
| `RTC_ALM_READ`, `RTC_ALM_SET` | kiểu cũ, chỉ giờ phút giây trong 24 giờ tới |
| `RTC_AIE_ON`, `RTC_AIE_OFF` | bật tắt ngắt alarm |
| `RTC_UIE_ON`, `RTC_UIE_OFF` | ngắt mỗi giây, core giả lập nếu chip không có |
| `RTC_PARAM_GET`, `RTC_PARAM_SET` | tham số mở rộng: features, correction... |

Sau khi bật ngắt, `read()` trên `/dev/rtcN` sẽ chặn cho tới khi có ngắt. Giá trị đọc được là một `unsigned long`: byte thấp là loại ngắt (`RTC_AF` cho alarm, `RTC_UF` cho update), phần còn lại là số ngắt kể từ lần đọc trước.

Ví dụ chờ alarm sau 10 giây:

```c
#include <fcntl.h>
#include <linux/rtc.h>
#include <stdio.h>
#include <sys/ioctl.h>
#include <time.h>
#include <unistd.h>

int main(void)
{
    struct rtc_wkalrm alarm = { 0 };
    struct rtc_time now;
    unsigned long data;
    time_t t;
    int fd;

    fd = open("/dev/rtc0", O_RDONLY);
    if (fd < 0) {
        perror("open");
        return 1;
    }

    ioctl(fd, RTC_RD_TIME, &now);
    printf("RTC: %04d-%02d-%02d %02d:%02d:%02d UTC\n",
           now.tm_year + 1900, now.tm_mon + 1, now.tm_mday,
           now.tm_hour, now.tm_min, now.tm_sec);

    /* alarm = bây giờ + 10 giây, dùng timegm để cộng cho đúng qua phút, giờ */
    t = timegm((struct tm *)&now) + 10;
    gmtime_r(&t, (struct tm *)&alarm.time);
    alarm.enabled = 1;

    if (ioctl(fd, RTC_WKALM_SET, &alarm) < 0) {
        perror("RTC_WKALM_SET");
        return 1;
    }

    read(fd, &data, sizeof(data));        /* chặn tới khi alarm bắn */
    printf("alarm fired, irq type 0x%02lx\n", data & 0xff);

    alarm.enabled = 0;
    ioctl(fd, RTC_WKALM_SET, &alarm);
    close(fd);
    return 0;
}
```

`struct rtc_time` có cùng bố cục đầu với `struct tm` nên ép kiểu qua lại được, đây là cách các công cụ trong util-linux vẫn làm.

### 6.5. Timer đánh thức không cần đụng RTC

Kernel có hai đồng hồ đặc biệt `CLOCK_REALTIME_ALARM` và `CLOCK_BOOTTIME_ALARM`. Timer tạo trên hai đồng hồ này sẽ đánh thức hệ thống nếu đang suspend: trước khi ngủ, alarmtimer lấy thời điểm gần nhất và nạp vào alarm của một RTC có khả năng wakeup.

```c
int fd = timerfd_create(CLOCK_BOOTTIME_ALARM, 0);   /* cần CAP_WAKE_ALARM */
struct itimerspec its = { .it_value = { .tv_sec = 3600 } };
timerfd_settime(fd, 0, &its, NULL);
/* hệ thống có thể suspend, sẽ tự thức sau 1 giờ */
```

systemd timer với `WakeSystem=true` dùng chính cơ chế này. Đây là cách hiện đại để "ngủ và thức dậy theo lịch": nhiều chương trình đặt timer cùng lúc mà không giẫm lên alarm của nhau, vì core RTC gộp tất cả vào một alarm phần cứng.

## 7. Đồng bộ thời gian trong kernel

### 7.1. Lúc boot: hctosys

Với `CONFIG_RTC_HCTOSYS=y`, ở cuối quá trình khởi tạo kernel đọc RTC chỉ định trong `CONFIG_RTC_HCTOSYS_DEVICE` (mặc định `rtc0`) và đặt system time:

```bash
dmesg | grep -i rtc
# rtc-ds1307 2-0068: registered as rtc0
# rtc-ds1307 2-0068: setting system clock to 2025-03-12T03:15:02 UTC (1741749302)
```

:::warning Driver RTC phải built-in nếu muốn hctosys
hctosys chạy ở `late_initcall`, trước khi user space nạp module. Driver RTC build thành module sẽ đăng ký quá muộn, kernel bỏ qua và hệ thống boot với giờ 1970 cho tới khi user space chạy `hwclock -s`. Muốn kernel tự đặt giờ thì build driver RTC (và driver bus I2C bên dưới) thành built-in.
:::

Nếu `read_time` trả `-EINVAL` vì thạch anh từng dừng, dmesg báo `hctosys: unable to read the hardware clock` và system time giữ nguyên giá trị mặc định.

### 7.2. Khi đang chạy: systohc và NTP

Với `CONFIG_RTC_SYSTOHC=y`, khi một dịch vụ NTP báo cho kernel rằng system time đã đồng bộ (qua `adjtimex`), kernel tự ghi system time xuống RTC mỗi 11 phút. Nhờ vậy RTC luôn đúng mà không cần cron chạy `hwclock -w`.

| Dịch vụ | Cách làm |
| --- | --- |
| `systemd-timesyncd` | báo đồng bộ cho kernel, để kernel tự ghi RTC |
| `chrony` | cần dòng `rtcsync` trong cấu hình để bật chế độ 11 phút |
| `ntpd` | bật chế độ 11 phút khi đồng bộ |

Thiết bị không bao giờ có mạng thì không có NTP, RTC trôi tự do. Khi đó cân nhắc chip RTC bù nhiệt như DS3231 (sai số khoảng 2 ppm, tức dưới một phút mỗi năm) thay vì DS1307 (thạch anh rời, có thể trôi vài giây mỗi ngày), và dùng `offset` để hiệu chỉnh nếu chip hỗ trợ.

## 8. Ví dụ thực hành: DS3231 trên BeagleBone Black

RTC trong AM335x không có pin nuôi trên BBB nên mất giờ mỗi khi rút nguồn. Thêm một module DS3231 lên bus I2C2 (P9_19 SCL, P9_20 SDA), địa chỉ `0x68`.

:::tip Module DS3231 giá rẻ
Nhiều module DS3231 bán sẵn có mạch sạc pin nối với VCC. Dùng pin CR2032 không sạc được với mạch này có thể làm phồng pin. Gỡ điện trở hoặc diode sạc trên module, hoặc dùng pin LIR2032 sạc được.
:::

### 8.1. Thử nhanh

```bash
i2cdetect -y -r 2              # thấy 68
echo ds3231 0x68 > /sys/bus/i2c/devices/i2c-2/new_device
ls /dev/rtc*
# /dev/rtc0  /dev/rtc1          rtc0 là RTC nội, rtc1 là DS3231

hwclock -r -f /dev/rtc1
# hwclock: ioctl(RTC_RD_TIME) to /dev/rtc1 to read the time failed: Invalid argument
```

Lỗi `Invalid argument` ở lần đầu là bình thường: chip mới lắp pin, cờ OSF đang bật. Đặt giờ một lần:

```bash
timedatectl set-ntp true       # chờ system time đồng bộ qua mạng
hwclock -w -f /dev/rtc1        # ghi xuống DS3231, OSF được xoá
hwclock -r -f /dev/rtc1
```

### 8.2. Khai báo cố định

```dts
/ {
    aliases {
        rtc0 = &ext_rtc;
        rtc1 = &rtc;
    };
};

&am33xx_pinmux {
    rtc_int_pins: rtc-int-pins {
        pinctrl-single,pins = <
            AM33XX_PADCONF(AM335X_PIN_GPMC_WAIT0, PIN_INPUT_PULLUP, MUX_MODE7)  /* P9_11, gpio0_30 */
        >;
    };
};

&i2c2 {
    ext_rtc: rtc@68 {
        compatible = "maxim,ds3231";
        reg = <0x68>;
        pinctrl-names = "default";
        pinctrl-0 = <&rtc_int_pins>;
        interrupt-parent = <&gpio0>;
        interrupts = <30 IRQ_TYPE_EDGE_FALLING>;
        wakeup-source;
    };
};
```

Chân INT của DS3231 là open-drain, cần pull-up. Nối vào P9_11 (GPIO0_30) thay vì một chân GPIO1 bất kỳ vì trên AM335x, ở các chế độ ngủ sâu chỉ bank GPIO0 nằm trong miền đánh thức. Nếu không cần đánh thức bằng DS3231, có thể để DS3231 giữ giờ và dùng RTC nội (`rtc1`) để đánh thức.

Build `rtc-ds1307` và `i2c-omap` thành built-in để hctosys đặt giờ lúc boot.

### 8.3. Kiểm tra

```bash
dmesg | grep rtc
# rtc-ds1307 2-0068: registered as rtc0
# rtc-ds1307 2-0068: setting system clock to ...

cat /sys/class/rtc/rtc0/hctosys      # 1
cat /sys/class/rtc/rtc0/name

# Rút nguồn, chờ vài phút, cắm lại, ngắt mạng: giờ vẫn đúng
date

# Thử đánh thức
rtcwake -m mem -s 30
```

## 9. Những bài toán về thời gian

| Vấn đề | Bản chất | Cách xử lý |
| --- | --- | --- |
| Năm 2038 | `time_t` 32 bit có dấu tràn vào 03:14:07 UTC ngày 19/01/2038 | kernel dùng `time64_t` nội bộ. User space 32 bit phải build với `time_t` 64 bit (glibc 2.34 trở lên, `_TIME_BITS=64`) |
| Năm 2100 | chip chỉ lưu hai chữ số năm, không có bit thế kỷ | khai báo `range_max` đúng, dùng bit thế kỷ nếu có, hoặc `start-year` |
| Giờ rác sau khi thay pin | thạch anh dừng, thanh ghi giữ giá trị ngẫu nhiên | driver kiểm tra cờ dừng, trả `-EINVAL` |
| Giờ nhảy lùi khi boot | RTC chậm hơn thời điểm tắt máy, hoặc RTC trống | lưu mốc thời gian cuối vào file (`systemd-timesyncd` làm điều này với `/var/lib/systemd/timesync/clock`) |

## 10. Debug

| Hiện tượng | Nguyên nhân |
| --- | --- |
| Không có `/dev/rtcN` | probe lỗi, thiếu `CONFIG_RTC_DRV_*`, hoặc thiếu `CONFIG_RTC_INTF_DEV` |
| `hwclock` báo `Invalid argument` | cờ dừng thạch anh đang bật: chạy `hwclock -w` một lần |
| Boot với năm 1970 hoặc 2000 | driver là module nên hctosys bỏ qua, alias `rtc0` trỏ sai chip, hoặc RTC chưa đặt giờ |
| Giờ lệch đúng số giờ của múi giờ | RTC đang giữ giờ địa phương: `timedatectl set-local-rtc 0` rồi `hwclock -w` |
| `wakealarm` báo `Device or resource busy` | đã có alarm, ghi `0` trước |
| Alarm đặt được nhưng không đánh thức | thiếu `wakeup-source`, chân INT không nằm trong miền đánh thức, hoặc thiếu pull-up |
| `rtcwake` báo `not enabled for wakeup events` | `power/wakeup` của thiết bị là `disabled` |
| Giờ trôi vài giây mỗi ngày | thạch anh rời kém, sai tụ tải, hoặc không có NTP hiệu chỉnh |

```bash
cat /sys/class/rtc/rtc0/device/power/wakeup   # enabled?
cat /proc/interrupts | grep rtc               # alarm có tạo ngắt?
echo 'file drivers/rtc/* +p' > /sys/kernel/debug/dynamic_debug/control
```

## 11. Tổng kết

### 11.1. Luồng hoạt động

1. DT khai báo `rtc@68` dưới `&i2c2` với alias `rtc0`. Driver `rtc-ds1307` (built-in) probe.
2. Driver cấp phát `rtc_device`, đặt `ops` và range, đăng ký. Core tạo `/dev/rtc0` và `/sys/class/rtc/rtc0`.
3. Cuối quá trình boot, hctosys gọi `rtc_read_time()`, core gọi `read_time` của driver, system time được đặt.
4. User space đồng bộ NTP, kernel ghi system time xuống RTC mỗi 11 phút qua `set_time`.
5. `rtcwake` ghi `wakealarm`, core thêm vào timerqueue và nạp alarm gần nhất qua `set_alarm`. Hệ thống suspend.
6. Chip kéo chân INT, hệ thống thức dậy, driver gọi `rtc_update_irq()`, core xử lý alarm đến hạn.

### 11.2. Checklist

| Việc | Ghi chú |
| --- | --- |
| 1. RTC có pin nuôi thật không | RTC trong SoC thường không có trên board |
| 2. Đặt alias `rtc0` cho RTC có pin | để hctosys đọc đúng chip |
| 3. Build driver RTC và driver bus là built-in | để kernel tự đặt giờ lúc boot |
| 4. Driver: kiểm tra cờ dừng thạch anh | trả `-EINVAL` khi giờ không đáng tin |
| 5. Driver: tháng từ 0, năm từ 1900, BCD | `bcd2bin`, `bin2bcd` |
| 6. Driver: khai báo range | core từ chối giờ ngoài khả năng chip |
| 7. Alarm: chân INT, pull-up, `wakeup-source` | nằm trong miền đánh thức của SoC |
| 8. RTC giữ UTC | `RTC in local TZ: no` |
| 9. Bật NTP và chế độ 11 phút | `rtcsync` với chrony |
| 10. Kiểm tra bằng `hwclock`, `rtcwake` | thử rút nguồn và ngắt mạng |

## Tham khảo

- `Documentation/admin-guide/rtc.rst`: giao diện user space, ioctl.
- `Documentation/devicetree/bindings/rtc/rtc.yaml`: property chung.
- `tools/testing/selftests/rtc/rtctest.c`: chương trình test đầy đủ mọi ioctl, đáng đọc làm mẫu.
- `drivers/rtc/rtc-ds1307.c`: driver cho cả họ chip Maxim, có alarm, nvmem, trickle charge.
- `drivers/rtc/interface.c`: timerqueue và cách core gộp alarm.
