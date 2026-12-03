# Hwmon Subsystem

## 1. Mở đầu

Hwmon (hardware monitoring) là subsystem cho các đại lượng giám sát sức khoẻ của chính hệ thống: nhiệt độ CPU và board, điện áp các đường nguồn, dòng và công suất tiêu thụ, tốc độ quạt. Nó là nơi `lm-sensors` lấy dữ liệu, và là nguồn nhiệt độ cho thermal subsystem quyết định khi nào bật quạt, khi nào hạ xung, khi nào tắt máy.

Hwmon ra đời từ thế giới PC, nơi mainboard có chip giám sát (LM78, IT87...) đo hàng chục đại lượng. Trên hệ nhúng, hwmon gặp ở cảm biến nhiệt trên board (TMP102, LM75), chip đo công suất (INA219, INA226), PMIC, và quạt.

Giá trị lớn nhất của hwmon là **ABI cố định**: tên file và đơn vị trong sysfs được chuẩn hoá chặt chẽ. `temp1_input` luôn là milli độ C, `in0_input` luôn là millivolt, của mọi chip. Nhờ đó một công cụ duy nhất (`sensors`) đọc được mọi chip mà không cần biết chip là gì.

### 1.1. Hwmon hay IIO

Hai subsystem dễ nhầm vì cả hai đều đọc cảm biến:

| | Hwmon | IIO |
| --- | --- | --- |
| Mục đích | giám sát chính hệ thống | đo đại lượng vật lý làm dữ liệu cho ứng dụng |
| Tần số đọc | thấp, vài lần một giây | có thể rất cao, kèm buffer và timestamp |
| Đơn vị | cố định, driver phải đổi sẵn | user space tự tính từ `raw`, `scale`, `offset` |
| Ngưỡng cảnh báo | có sẵn trong ABI: `max`, `crit`, `alarm` | qua event |
| Liên kết thermal | trực tiếp | qua cầu nối |
| Công cụ | `sensors`, `fancontrol` | `libiio`, `iio_info` |
| Ví dụ | nhiệt độ CPU, điện áp nguồn, quạt, công suất board | gia tốc, ánh sáng, ADC đa dụng |

Cùng một con chip TMP102 có thể là hwmon (giám sát nhiệt board) hoặc IIO (đo nhiệt môi trường cho ứng dụng), tuỳ mục đích sản phẩm. Kernel có cầu nối `iio-hwmon` để expose một kênh IIO ra hwmon khi cần cả hai.

## 2. Kiến trúc tổng thể

### 2.1. Mô hình

```mermaid
flowchart TD
    APP["User space<br/>sensors, fancontrol, ứng dụng"]
    LIB["libsensors<br/>/etc/sensors3.conf"]
    SYS["/sys/class/hwmon/hwmonN/"]
    THERM["Thermal subsystem<br/>thermal zone, trip, cooling device"]
    CORE["Hwmon core<br/>drivers/hwmon/hwmon.c<br/>- sinh file sysfs từ bảng năng lực<br/>- gọi read/write của driver<br/>- đăng ký thermal zone"]
    DRV["Hwmon driver<br/>tmp102, lm75, ina2xx, pwm-fan, iio_hwmon..."]
    BUS["I2C, SPI, MMIO, IIO"]

    APP --> LIB --> SYS
    APP --> SYS
    SYS --> CORE
    THERM -->|"get_temp()"| CORE
    CORE -->|"ops->read(), ops->write()"| DRV
    DRV --> BUS
```

Hwmon là subsystem đơn giản: không có buffer, không có trigger, không có character device. Toàn bộ giao diện là các file sysfs, mỗi file là một giá trị.

### 2.2. Tổ chức mã nguồn

```
linux/
├── drivers/hwmon/
│   ├── hwmon.c             # core: đăng ký, sinh sysfs, thermal
│   ├── lm75.c, tmp102.c    # cảm biến nhiệt I2C
│   ├── ina2xx.c, ina3221.c # đo áp, dòng, công suất
│   ├── pwm-fan.c           # quạt điều khiển bằng PWM
│   ├── gpio-fan.c          # quạt bật tắt hoặc vài mức bằng GPIO
│   ├── iio_hwmon.c         # cầu nối từ IIO
│   ├── ntc_thermistor.c    # NTC qua kênh ADC
│   └── pmbus/              # chip nguồn theo chuẩn PMBus
└── include/linux/hwmon.h   # hwmon_chip_info, hwmon_ops, HWMON_T_*, HWMON_I_*...
```

## 3. ABI sysfs

Phần này là cốt lõi của hwmon. Driver đúng hay sai được đánh giá trước hết ở việc tuân thủ ABI.

### 3.1. Quy tắc đặt tên

```
/sys/class/hwmon/hwmon0/
├── name                  # tên chip, ví dụ tmp102
├── temp1_input
├── temp1_max
├── temp1_max_hyst
├── temp1_max_alarm
├── in0_input
├── in0_label
├── update_interval
└── device -> ../../../2-0048
```

```
temp1_max_alarm
│   │ │   └──── loại thông tin con (alarm của ngưỡng max)
│   │ └──────── thuộc tính (max)
│   └────────── số kênh
└────────────── loại cảm biến
```

Số kênh của `in` bắt đầu từ 0, mọi loại khác bắt đầu từ 1. Đây là quy ước lịch sử từ chip PC, và hwmon core tự xử lý khi sinh tên.

### 3.2. Loại cảm biến và đơn vị

| Tiền tố | Đại lượng | Đơn vị của `_input` |
| --- | --- | --- |
| `temp` | nhiệt độ | milli độ C |
| `in` | điện áp | millivolt |
| `curr` | dòng điện | milliampere |
| `power` | công suất | microwatt |
| `energy` | năng lượng | microjoule |
| `humidity` | độ ẩm | milli phần trăm |
| `fan` | tốc độ quạt | vòng mỗi phút |
| `pwm` | điều khiển quạt | 0 tới 255 |
| `intrusion` | mở vỏ máy | 0 hoặc 1 |

Đơn vị là cố định và driver không được tự đổi, vì mọi tool đều dựa vào đó. Chip trả nhiệt độ theo bước 0.0625 °C thì driver phải nhân thành milli độ C trước khi trả ra.

### 3.3. Thuộc tính của một kênh

| Hậu tố | Quyền | Ý nghĩa |
| --- | --- | --- |
| `_input` | R | giá trị đo hiện tại |
| `_min`, `_max` | RW | ngưỡng dưới, ngưỡng trên |
| `_crit`, `_lcrit` | RW | ngưỡng nguy hiểm trên, dưới |
| `_emergency` | RW | ngưỡng khẩn cấp, cao hơn `crit` |
| `_max_hyst`, `_crit_hyst` | RW | mức phải xuống dưới để alarm tự xoá. Là **giá trị tuyệt đối**, không phải độ chênh |
| `_alarm` | R | có ngưỡng nào đang bị vượt |
| `_min_alarm`, `_max_alarm`, `_crit_alarm` | R | ngưỡng cụ thể nào đang bị vượt |
| `_label` | R | tên dễ đọc của kênh, ví dụ `VDD_CORE` |
| `_fault` | R | cảm biến hỏng, ví dụ diode nhiệt hở mạch |
| `_enable` | RW | bật tắt kênh |
| `_offset` | RW | hiệu chỉnh cộng vào giá trị đo |
| `_lowest`, `_highest` | R | giá trị thấp nhất, cao nhất từng ghi nhận |
| `_reset_history` | W | xoá `_lowest`, `_highest` |
| `_type` | RW | loại cảm biến nhiệt: diode, thermistor... |

Thuộc tính cấp chip:

| File | Ý nghĩa |
| --- | --- |
| `name` | tên chip. Không được chứa dấu gạch ngang, khoảng trắng, dấu sao |
| `update_interval` | khoảng thời gian giữa hai lần chip tự đo, ms |

Thuộc tính của quạt:

| File | Ý nghĩa |
| --- | --- |
| `fanN_input` | tốc độ đo được, RPM |
| `fanN_min` | tốc độ tối thiểu, dưới mức này báo alarm |
| `pwmN` | duty cycle 0 tới 255 |
| `pwmN_enable` | 0 chạy hết tốc độ, 1 điều khiển tay qua `pwmN`, 2 trở lên chip tự điều khiển theo nhiệt độ |

### 3.4. Đọc giá trị

```bash
cd /sys/class/hwmon/hwmon0
cat name
# tmp102

cat temp1_input           # 23500 nghĩa là 23.5 °C
cat temp1_max             # ngưỡng cảnh báo
echo 60000 > temp1_max    # đặt ngưỡng 60 °C
cat temp1_max_alarm       # 0: chưa vượt
```

Giống `iio:deviceN`, số N trong `hwmonN` đổi được giữa các lần boot. Tìm chip theo `name` hoặc theo symlink `device`, không theo N.

## 4. Viết hwmon driver

### 4.1. Mô hình khai báo năng lực

Driver hwmon hiện đại không tạo file sysfs bằng tay. Nó khai báo một bảng "chip có những kênh nào, mỗi kênh có thuộc tính nào", và ba callback. Core sinh toàn bộ file và gọi callback khi user space đọc ghi.

```c
#include <linux/hwmon.h>

static const struct hwmon_channel_info * const foo_info[] = {
    HWMON_CHANNEL_INFO(chip,
                       HWMON_C_REGISTER_TZ | HWMON_C_UPDATE_INTERVAL),
    HWMON_CHANNEL_INFO(temp,
                       HWMON_T_INPUT | HWMON_T_MAX | HWMON_T_MAX_HYST |
                       HWMON_T_MAX_ALARM),                          /* temp1 */
    HWMON_CHANNEL_INFO(in,
                       HWMON_I_INPUT | HWMON_I_LABEL,               /* in0 */
                       HWMON_I_INPUT | HWMON_I_LABEL),              /* in1 */
    NULL
};
```

Mỗi đối số sau loại cảm biến là một kênh. Ví dụ trên sinh ra:

```
update_interval
temp1_input  temp1_max  temp1_max_hyst  temp1_max_alarm
in0_input    in0_label
in1_input    in1_label
```

`HWMON_C_REGISTER_TZ` yêu cầu core đăng ký mỗi kênh nhiệt độ thành một cảm biến của thermal subsystem, xem mục 6.

### 4.2. Callback

```c
struct hwmon_ops {
    /* quyền của từng file: 0 để ẩn, 0444, 0644 */
    umode_t (*is_visible)(const void *drvdata, enum hwmon_sensor_types type,
                          u32 attr, int channel);
    int (*read)(struct device *dev, enum hwmon_sensor_types type,
                u32 attr, int channel, long *val);
    int (*read_string)(struct device *dev, enum hwmon_sensor_types type,
                       u32 attr, int channel, const char **str);
    int (*write)(struct device *dev, enum hwmon_sensor_types type,
                 u32 attr, int channel, long val);
};
```

Ba tham số `type`, `attr`, `channel` xác định đúng một file: `type = hwmon_temp`, `attr = hwmon_temp_max`, `channel = 0` là `temp1_max`. Lưu ý `channel` luôn đếm từ 0 trong code, kể cả khi tên file của `temp` bắt đầu từ 1.

`is_visible` cho phép một bảng năng lực dùng chung cho nhiều biến thể chip: biến thể không có kênh thứ hai thì trả 0 cho kênh đó, file không được tạo.

### 4.3. Ví dụ hoàn chỉnh

Cảm biến nhiệt giả định `foo` trên I2C, cấu trúc thanh ghi giống TMP102: nhiệt độ 12 bit căn trái trong thanh ghi 16 bit, mỗi bước 0.0625 °C, có ngưỡng cao và ngưỡng trễ, chân ALERT báo khi vượt ngưỡng.

```c
#include <linux/hwmon.h>
#include <linux/i2c.h>
#include <linux/interrupt.h>
#include <linux/module.h>
#include <linux/regmap.h>

#define FOO_REG_TEMP    0x00
#define FOO_REG_CONF    0x01
#define FOO_REG_THYST   0x02
#define FOO_REG_TMAX    0x03
#define FOO_CONF_ALERT  BIT(5)

#define FOO_MIN_MC      (-55000)
#define FOO_MAX_MC      125000

struct foo {
    struct regmap *map;
    struct device *hwmon;
};

/* 12 bit căn trái, 0.0625 °C mỗi bước -> milli độ C */
static long foo_reg_to_mc(unsigned int reg)
{
    return ((s16)reg >> 4) * 625 / 10;
}

static unsigned int foo_mc_to_reg(long mc)
{
    mc = clamp_val(mc, FOO_MIN_MC, FOO_MAX_MC);
    return (u16)((mc * 10 / 625) << 4);
}

static umode_t foo_is_visible(const void *data, enum hwmon_sensor_types type,
                              u32 attr, int channel)
{
    switch (type) {
    case hwmon_chip:
        if (attr == hwmon_chip_update_interval)
            return 0444;
        break;
    case hwmon_temp:
        switch (attr) {
        case hwmon_temp_input:
        case hwmon_temp_max_alarm:
            return 0444;
        case hwmon_temp_max:
        case hwmon_temp_max_hyst:
            return 0644;
        }
        break;
    default:
        break;
    }
    return 0;
}

static int foo_read(struct device *dev, enum hwmon_sensor_types type,
                    u32 attr, int channel, long *val)
{
    struct foo *d = dev_get_drvdata(dev);
    unsigned int reg;
    int ret;

    if (type == hwmon_chip) {
        *val = 250;                    /* chip tự đo mỗi 250 ms */
        return 0;
    }

    switch (attr) {
    case hwmon_temp_input:
        ret = regmap_read(d->map, FOO_REG_TEMP, &reg);
        break;
    case hwmon_temp_max:
        ret = regmap_read(d->map, FOO_REG_TMAX, &reg);
        break;
    case hwmon_temp_max_hyst:
        ret = regmap_read(d->map, FOO_REG_THYST, &reg);
        break;
    case hwmon_temp_max_alarm:
        ret = regmap_read(d->map, FOO_REG_CONF, &reg);
        if (ret)
            return ret;
        *val = !!(reg & FOO_CONF_ALERT);
        return 0;
    default:
        return -EOPNOTSUPP;
    }
    if (ret)
        return ret;

    *val = foo_reg_to_mc(reg);
    return 0;
}

static int foo_write(struct device *dev, enum hwmon_sensor_types type,
                     u32 attr, int channel, long val)
{
    struct foo *d = dev_get_drvdata(dev);

    switch (attr) {
    case hwmon_temp_max:
        return regmap_write(d->map, FOO_REG_TMAX, foo_mc_to_reg(val));
    case hwmon_temp_max_hyst:
        return regmap_write(d->map, FOO_REG_THYST, foo_mc_to_reg(val));
    default:
        return -EOPNOTSUPP;
    }
}

static const struct hwmon_ops foo_hwmon_ops = {
    .is_visible = foo_is_visible,
    .read       = foo_read,
    .write      = foo_write,
};

static const struct hwmon_channel_info * const foo_info[] = {
    HWMON_CHANNEL_INFO(chip, HWMON_C_REGISTER_TZ | HWMON_C_UPDATE_INTERVAL),
    HWMON_CHANNEL_INFO(temp, HWMON_T_INPUT | HWMON_T_MAX |
                             HWMON_T_MAX_HYST | HWMON_T_MAX_ALARM),
    NULL
};

static const struct hwmon_chip_info foo_chip_info = {
    .ops  = &foo_hwmon_ops,
    .info = foo_info,
};

static irqreturn_t foo_alert_irq(int irq, void *data)
{
    struct foo *d = data;

    /* báo user space đang poll() file alarm, và báo thermal subsystem */
    hwmon_notify_event(d->hwmon, hwmon_temp, hwmon_temp_max_alarm, 0);
    return IRQ_HANDLED;
}

static const struct regmap_config foo_regmap_config = {
    .reg_bits = 8,
    .val_bits = 16,          /* regmap I2C mặc định big-endian, khớp với chip */
    .max_register = FOO_REG_TMAX,
};

static int foo_probe(struct i2c_client *client)
{
    struct device *dev = &client->dev;
    struct foo *d;
    int ret;

    d = devm_kzalloc(dev, sizeof(*d), GFP_KERNEL);
    if (!d)
        return -ENOMEM;

    d->map = devm_regmap_init_i2c(client, &foo_regmap_config);
    if (IS_ERR(d->map))
        return PTR_ERR(d->map);

    d->hwmon = devm_hwmon_device_register_with_info(dev, "foo", d,
                                                    &foo_chip_info, NULL);
    if (IS_ERR(d->hwmon))
        return PTR_ERR(d->hwmon);

    if (client->irq > 0) {
        ret = devm_request_threaded_irq(dev, client->irq, NULL, foo_alert_irq,
                                        IRQF_ONESHOT, "foo-alert", d);
        if (ret)
            return ret;
    }

    return 0;
}
```

Những điểm cần chú ý:

- Đổi đơn vị trong `read` là phần quan trọng nhất và hay sai nhất: giá trị thô phải được chuyển về milli độ C trước khi trả ra.
- `write` phải `clamp` giá trị vào khoảng chip làm được thay vì trả lỗi. Đây là quy ước của hwmon: người dùng ghi 200000 vào `temp1_max` thì chip nhận mức tối đa nó hỗ trợ.
- Đối số thứ hai của `devm_hwmon_device_register_with_info()` là giá trị file `name`, không được có dấu gạch ngang. Core in cảnh báo nếu tên không hợp lệ.
- `drvdata` truyền vào lúc đăng ký sẽ được trả lại qua `dev_get_drvdata(dev)` trong callback, với `dev` là hwmon device.
- Một lần đọc file kéo theo một giao dịch I2C. Chip chậm hoặc nhiều kênh thì driver nên cache giá trị và chỉ đọc lại sau `update_interval`.

:::tip Khoá
Các callback có thể được gọi đồng thời từ nhiều process và từ thermal subsystem. Driver cần mutex riêng nếu một thao tác gồm nhiều giao dịch phải đi liền nhau (đọc sửa ghi thanh ghi cấu hình). Kernel mới có xu hướng để hwmon core tự khoá quanh callback, nhưng driver tự khoá vẫn luôn đúng.
:::

### 4.4. API cũ: nhận ra khi đọc driver cũ

Trước khi có `register_with_info`, driver tự định nghĩa attribute:

```c
static SENSOR_DEVICE_ATTR_RO(temp1_input, temp, 0);
static SENSOR_DEVICE_ATTR_RW(temp1_max, temp_max, 0);

static struct attribute *foo_attrs[] = {
    &sensor_dev_attr_temp1_input.dev_attr.attr,
    &sensor_dev_attr_temp1_max.dev_attr.attr,
    NULL
};
ATTRIBUTE_GROUPS(foo);

hwmon = devm_hwmon_device_register_with_groups(dev, "foo", d, foo_groups);
```

Cách này vẫn chạy, nhưng mỗi file phải tự viết hàm `show`/`store`, tự format chuỗi, và không có tích hợp thermal tự động. Driver mới phải dùng `register_with_info`. Đối số `extra_groups` cuối cùng của `register_with_info` vẫn cho phép thêm vài file riêng ngoài chuẩn khi thật cần.

## 5. Device Tree

Chip hwmon nằm trên bus nào thì khai báo như mọi chip trên bus đó:

```dts
&i2c2 {
    temp_board: temperature-sensor@48 {
        compatible = "ti,tmp102";
        reg = <0x48>;
        interrupt-parent = <&gpio1>;
        interrupts = <17 IRQ_TYPE_LEVEL_LOW>;   /* chân ALERT, tuỳ chọn */
        #thermal-sensor-cells = <1>;
    };

    power-monitor@40 {
        compatible = "ti,ina219";
        reg = <0x40>;
        shunt-resistor = <100000>;               /* micro ohm: 0.1 ohm */
    };
};
```

Hwmon không có property chung bắt buộc. Những property hay gặp là `#thermal-sensor-cells` để thermal zone tham chiếu, `shunt-resistor` cho chip đo dòng, `label` để đặt tên kênh.

## 6. Liên kết với thermal subsystem

Hwmon chỉ đo và báo. Phản ứng với nhiệt độ (bật quạt, hạ xung, tắt máy) là việc của thermal subsystem. Hai subsystem nối với nhau qua `HWMON_C_REGISTER_TZ`.

### 6.1. Khái niệm thermal

| Khái niệm | Ý nghĩa |
| --- | --- |
| Thermal zone | một vùng nhiệt, đọc nhiệt độ từ một cảm biến |
| Trip point | một ngưỡng nhiệt độ kèm loại hành động: `active` (bật làm mát chủ động), `passive` (hạ hiệu năng), `hot`, `critical` (tắt máy) |
| Cooling device | thứ làm mát được: quạt, CPU frequency, độ sáng màn hình |
| Cooling map | gắn trip point với cooling device |

### 6.2. Ví dụ: quạt và tắt máy theo nhiệt độ board

```dts
fan: pwm-fan {
    compatible = "pwm-fan";
    pwms = <&ehrpwm1 0 40000 0>;
    cooling-levels = <0 102 170 255>;
    #cooling-cells = <2>;
};

thermal-zones {
    board-thermal {
        polling-delay = <2000>;          /* ms, đọc cảm biến mỗi 2 giây */
        polling-delay-passive = <1000>;
        thermal-sensors = <&temp_board 0>;

        trips {
            board_warm: trip-warm {
                temperature = <50000>;
                hysteresis = <2000>;
                type = "active";
            };
            board_hot: trip-hot {
                temperature = <65000>;
                hysteresis = <2000>;
                type = "active";
            };
            board_crit: trip-crit {
                temperature = <85000>;
                hysteresis = <2000>;
                type = "critical";       /* kernel tự tắt máy */
            };
        };

        cooling-maps {
            map-warm {
                trip = <&board_warm>;
                cooling-device = <&fan 1 1>;     /* mức 1 = duty 102 */
            };
            map-hot {
                trip = <&board_hot>;
                cooling-device = <&fan 2 3>;     /* mức 2 tới 3 */
            };
        };
    };
};
```

Không cần dòng code nào: khi board vượt 50 °C quạt quay nhẹ, vượt 65 °C quạt quay mạnh, vượt 85 °C kernel tắt máy có trật tự. Quan sát qua:

```bash
cat /sys/class/thermal/thermal_zone0/type      # board-thermal
cat /sys/class/thermal/thermal_zone0/temp      # 47250
cat /sys/class/thermal/thermal_zone0/trip_point_0_temp
cat /sys/class/thermal/cooling_device0/type    # pwm-fan
cat /sys/class/thermal/cooling_device0/cur_state
```

`pwm-fan` vừa là cooling device vừa là driver hwmon, nên `sensors` cũng thấy `pwm1` và (nếu nối chân tach) `fan1_input`.

## 7. Driver cầu nối có sẵn

| Driver | Compatible | Việc |
| --- | --- | --- |
| `iio_hwmon` | `iio-hwmon` | expose các kênh IIO thành `inN`, `tempN`, `currN`... |
| `ntc_thermistor` | `murata,ncp15wb473`, `epcos,b57330v2103`... | đổi điện áp trên NTC (qua kênh ADC) thành nhiệt độ |
| `pwm-fan` | `pwm-fan` | quạt PWM, có đọc tốc độ |
| `gpio-fan` | `gpio-fan` | quạt bật tắt hoặc vài mức tốc độ bằng GPIO |

Ví dụ đọc điện áp pin bằng ADC của SoC và cho `sensors` thấy:

```dts
vbat-monitor {
    compatible = "iio-hwmon";
    io-channels = <&am335x_adc 4>;
};
```

Ví dụ NTC 10k nối cầu chia với điện trở kéo lên 10k, đọc qua ADC:

```dts
thermistor {
    compatible = "epcos,b57330v2103";
    io-channels = <&am335x_adc 5>;
    pullup-uv = <1800000>;       /* nguồn của cầu chia */
    pullup-ohm = <10000>;
    pulldown-ohm = <0>;
    #thermal-sensor-cells = <0>;
};
```

Driver tra bảng đặc tuyến của NTC đó và cho ra `temp1_input` theo milli độ C.

## 8. User space

### 8.1. lm-sensors

```bash
apt install lm-sensors

sensors
# tmp102-i2c-2-48
# Adapter: OMAP I2C adapter
# temp1:        +23.5°C  (high = +60.0°C, hyst = +55.0°C)
#
# ina219-i2c-2-40
# Adapter: OMAP I2C adapter
# in0:          18.00 mV
# in1:           5.04 V
# power1:      560.00 mW
# curr1:       110.00 mA

sensors -u        # giá trị thô, đủ mọi thuộc tính
sensors -j        # JSON, tiện cho script
```

Tên chip trong `sensors` theo dạng `<name>-<bus>-<số bus>-<địa chỉ>`.

### 8.2. File cấu hình của lm-sensors

File `/etc/sensors3.conf` (hoặc các file trong `/etc/sensors.d/`) cho phép đặt nhãn, sửa giá trị và đặt ngưỡng mà không đụng tới driver:

```
chip "tmp102-i2c-2-48"
    label temp1 "Board"
    set temp1_max      60
    set temp1_max_hyst 55

chip "ina219-*"
    label in1    "VIN"
    label curr1  "Board current"
    # điện áp đo sau cầu chia 1/2: nhân 2 khi đọc, chia 2 khi ghi ngưỡng
    compute in1  @*2, @/2

chip "lm75-*"
    ignore temp2
```

Lệnh `set` chỉ được áp khi chạy `sensors -s`, thường đặt trong một service lúc boot. `compute` chỉ ảnh hưởng tới cách `libsensors` hiển thị, file sysfs không đổi.

### 8.3. Chờ cảnh báo thay vì đọc liên tục

Khi driver gọi `hwmon_notify_event()`, file alarm tương ứng được đánh dấu có thay đổi. User space chờ bằng `poll()` thay vì đọc vòng:

```c
#include <fcntl.h>
#include <poll.h>
#include <stdio.h>
#include <unistd.h>

int main(void)
{
    const char *path = "/sys/class/hwmon/hwmon0/temp1_max_alarm";
    char buf[8];
    struct pollfd pfd;
    int fd = open(path, O_RDONLY);

    pfd.fd = fd;
    pfd.events = POLLPRI | POLLERR;

    for (;;) {
        lseek(fd, 0, SEEK_SET);
        read(fd, buf, sizeof(buf));          /* phải đọc trước khi poll */
        printf("alarm = %c\n", buf[0]);
        poll(&pfd, 1, -1);                   /* ngủ tới khi driver báo */
    }
}
```

Cùng lúc đó kernel cũng phát uevent, nên một luật udev cũng phản ứng được với cảnh báo.

## 9. Ví dụ thực hành: TMP102 trên BeagleBone Black

TMP102 là cảm biến nhiệt I2C phổ biến, độ chính xác ±0.5 °C. Module breakout thường có sẵn điện trở pull-up, chân ADD0 nối GND cho địa chỉ `0x48`.

Dùng bus I2C2 trên header P9 (P9_19 là SCL, P9_20 là SDA). Bus này đã được bật sẵn trong DTS của BBB vì dùng để đọc EEPROM của cape.

### 9.1. Thử nhanh không cần sửa DT

```bash
i2cdetect -y -r 2
#      0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
# 40: -- -- -- -- -- -- -- -- 48 -- -- -- -- -- -- --
# 50: -- -- -- -- UU UU UU UU -- -- -- -- -- -- -- --

echo tmp102 0x48 > /sys/bus/i2c/devices/i2c-2/new_device
dmesg | tail -1
# i2c i2c-2: new_device: Instantiated device tmp102 at 0x48

sensors tmp102-*
```

Đây là cách dùng `new_device` ở bài I2C mục 6.5, rất tiện để thử driver hwmon trước khi sửa DT.

### 9.2. Khai báo cố định trong DT

```dts
&i2c2 {
    temp_board: temperature-sensor@48 {
        compatible = "ti,tmp102";
        reg = <0x48>;
        #thermal-sensor-cells = <1>;
    };
};
```

### 9.3. Script giám sát

```bash
#!/bin/sh
# Tìm hwmon của tmp102 theo name, không dựa vào số N
for h in /sys/class/hwmon/hwmon*; do
    [ "$(cat $h/name)" = "tmp102" ] && HW=$h
done

echo 45000 > $HW/temp1_max
echo 43000 > $HW/temp1_max_hyst

while true; do
    t=$(cat $HW/temp1_input)
    a=$(cat $HW/temp1_max_alarm 2>/dev/null || echo "?")
    printf "%s  %d.%03d °C  alarm=%s\n" "$(date +%T)" $((t/1000)) $((t%1000)) "$a"
    sleep 2
done
```

Giữ ngón tay lên chip để nhiệt độ vượt 45 °C và xem alarm bật, thả ra để thấy alarm chỉ tắt khi nhiệt độ xuống dưới 43 °C, đó là tác dụng của hysteresis.

## 10. Debug

| Hiện tượng | Nguyên nhân |
| --- | --- |
| Không có `hwmonN` cho chip | probe lỗi, xem bài I2C mục 11.2 |
| Nhiệt độ sai gấp 1000 | driver trả độ C thay vì milli độ C |
| Nhiệt độ âm vô lý khi trời nóng | quên sign extend giá trị có dấu, hoặc sai thứ tự byte |
| `sensors` không hiện chip | `name` có ký tự không hợp lệ, hoặc libsensors quá cũ không biết loại cảm biến |
| Ghi ngưỡng báo `Invalid argument` | driver trả lỗi thay vì clamp, hoặc file không có quyền ghi |
| `set` trong `sensors3.conf` không có tác dụng | chưa chạy `sensors -s` |
| Thermal zone không tạo | thiếu `HWMON_C_REGISTER_TZ` trong driver, hoặc `thermal-sensors` trỏ sai cell |
| Quạt không quay theo trip | `cooling-maps` trỏ sai mức, hoặc `polling-delay = 0` mà cảm biến không có ngắt |

Xem cấu trúc thực tế:

```bash
ls -l /sys/class/hwmon/
grep . /sys/class/hwmon/hwmon*/name
grep . /sys/class/hwmon/hwmon0/*_input
```

## 11. Tổng kết

### 11.1. Luồng hoạt động

1. DT khai báo `temperature-sensor@48` dưới `&i2c2`, I2C core tạo client, driver `tmp102` probe.
2. Driver khai báo bảng năng lực và gọi `devm_hwmon_device_register_with_info()`.
3. Hwmon core sinh `/sys/class/hwmon/hwmonN/` với `name`, `temp1_input`, `temp1_max`... và nếu có `HWMON_C_REGISTER_TZ` thì đăng ký cảm biến với thermal subsystem.
4. `sensors` đọc `temp1_input`, core gọi `read(dev, hwmon_temp, hwmon_temp_input, 0)`, driver đọc thanh ghi qua I2C và đổi sang milli độ C.
5. Thermal zone đọc nhiệt độ theo `polling-delay` qua cùng callback, so với trip point và điều khiển cooling device.

### 11.2. Checklist

| Việc | Ghi chú |
| --- | --- |
| 1. Chip thuộc hwmon hay IIO? | giám sát hệ thống là hwmon |
| 2. Kiểm tra kernel đã có driver | `drivers/hwmon/` có hàng trăm chip |
| 3. Dùng `register_with_info` | không tự tạo attribute |
| 4. Đổi đúng đơn vị chuẩn | bảng mục 3.2 |
| 5. `write` thì clamp, không báo lỗi | quy ước hwmon |
| 6. Hysteresis là giá trị tuyệt đối | không phải độ chênh |
| 7. Có chân alert thì gọi `hwmon_notify_event()` | user space và thermal phản ứng ngay |
| 8. Cảm biến nhiệt dùng cho thermal: `HWMON_C_REGISTER_TZ` | kèm `#thermal-sensor-cells` trong DT |
| 9. Đặt nhãn cho kênh | `_label` hoặc `sensors3.conf` |
| 10. Kiểm tra bằng `sensors -u` | |

## Tham khảo

- `Documentation/hwmon/sysfs-interface.rst`: ABI đầy đủ, đơn vị và ý nghĩa mọi file.
- `Documentation/hwmon/hwmon-kernel-api.rst`: API cho driver.
- `Documentation/hwmon/<tên chip>.rst`: tài liệu từng driver.
- `Documentation/driver-api/thermal/`: thermal subsystem.
- `drivers/hwmon/tmp102.c`, `drivers/hwmon/lm75.c`: driver mẫu dùng `register_with_info`.
