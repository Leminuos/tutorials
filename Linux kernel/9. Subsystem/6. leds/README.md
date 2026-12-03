# LED Subsystem

## 1. Mở đầu

LED subsystem quản lý mọi thứ phát sáng mà hệ thống điều khiển được: đèn báo trạng thái trên board, đèn nút bấm, LED RGB, đèn báo link của cổng Ethernet, đèn flash camera. Nó che đi việc LED được nối thế nào, nên user space điều khiển một LED nối trực tiếp vào GPIO giống y như một LED nối qua chip driver I2C hay một kênh PWM.

Nếu không có subsystem, mỗi board phải tự viết code bật tắt đèn, thường là một script ghi vào GPIO. Cách đó có ba vấn đề:

- Ứng dụng phải biết LED nằm ở chân nào, đổi board là đổi code.
- Không làm được những thứ cần tốc độ hay cần kernel: nháy theo hoạt động thẻ nhớ, theo gói mạng, báo kernel panic.
- Cần một process chạy nền chỉ để nhấp nháy đèn.

Điểm đáng giá nhất của LED subsystem là **trigger**: LED có thể được giao cho một nguồn sự kiện trong kernel (thẻ nhớ, mạng, CPU, timer, panic) và tự nhấp nháy theo nó, không cần process nào ở user space.

## 2. Kiến trúc tổng thể

### 2.1. Mô hình

```mermaid
flowchart TD
    US["User space<br/>/sys/class/leds/&lt;name&gt;/"]
    TRIG["Trigger<br/>heartbeat, timer, netdev,<br/>mmc0, cpu, panic..."]
    SRC["Nguồn sự kiện trong kernel<br/>block layer, network, scheduler"]
    CORE["LED core<br/>- đăng ký led_classdev<br/>- gắn/tháo trigger<br/>- nháy phần mềm khi phần cứng không nháy được<br/>- chuyển sang workqueue khi driver cần sleep"]
    DRV["LED driver<br/>leds-gpio, leds-pwm, leds-pca963x..."]
    HW["LED"]

    US -->|"brightness, trigger"| CORE
    SRC --> TRIG
    TRIG -->|"led_trigger_event()"| CORE
    CORE -->|"brightness_set(), blink_set()"| DRV
    DRV --> HW
```

| Thành phần | Struct | Vai trò |
| --- | --- | --- |
| **LED class device** | `struct led_classdev` | đại diện cho một LED, do driver khai báo. Mỗi LED đăng ký thành công có một thư mục `/sys/class/leds/<tên LED>` để user space điều khiển |
| **LED core** | | quản lý danh sách LED, xử lý sysfs, gọi xuống driver |
| **Trigger** | `struct led_trigger` | một nguồn điều khiển LED. Mỗi LED gắn với tối đa một trigger tại một thời điểm |
| **LED driver** | | biết cách đặt độ sáng cho phần cứng cụ thể |

Quan hệ giữa LED và trigger là nhiều-một: một trigger như `heartbeat` có thể điều khiển nhiều LED cùng lúc, nhưng mỗi LED chỉ nghe một trigger.

### 2.2. Tổ chức mã nguồn

```
linux/
├── drivers/leds/
│   ├── led-core.c                 # đặt độ sáng, nháy phần mềm, workqueue
│   ├── led-class.c                # đăng ký led_classdev, sysfs brightness, max_brightness
│   ├── led-triggers.c             # đăng ký trigger, file sysfs trigger
│   ├── led-class-multicolor.c     # LED RGB
│   ├── led-class-flash.c          # LED flash camera
│   ├── leds-gpio.c                # LED nối GPIO
│   ├── leds-pwm.c                 # LED điều khiển bằng PWM
│   ├── leds-pca963x.c, leds-is31fl319x.c, leds-lp55xx-*.c ...   # chip driver LED
│   ├── rgb/                       # driver multicolor: leds-pwm-multicolor.c...
│   └── trigger/
│       ├── ledtrig-timer.c
│       ├── ledtrig-heartbeat.c
│       ├── ledtrig-netdev.c
│       ├── ledtrig-pattern.c
│       ├── ledtrig-oneshot.c
│       ├── ledtrig-activity.c, ledtrig-cpu.c, ledtrig-disk.c, ledtrig-panic.c ...
├── drivers/video/backlight/       # backlight subsystem, khác LED, xem mục 9
└── include/
    ├── linux/leds.h               # led_classdev, led_trigger, API
    ├── linux/led-class-multicolor.h
    └── dt-bindings/leds/common.h  # LED_COLOR_ID_*, LED_FUNCTION_*
```

## 3. Các khái niệm cốt lõi

### 3.1. Đối tượng LED

Mỗi LED được mô tả bằng `struct led_classdev`:

```c
struct led_classdev {
    const char *name;
    unsigned int brightness;            /* độ sáng hiện tại */
    unsigned int max_brightness;        /* 1 cho LED bật/tắt, 255 cho LED chỉnh được */
    int color;                          /* LED_COLOR_ID_* */
    unsigned long flags;                /* LED_CORE_SUSPENDRESUME, LED_RETAIN_AT_SHUTDOWN... */

    /* đặt độ sáng: chọn một trong hai */
    void (*brightness_set)(struct led_classdev *led_cdev,
                           enum led_brightness brightness);          /* không được sleep */
    int  (*brightness_set_blocking)(struct led_classdev *led_cdev,
                                    enum led_brightness brightness); /* được sleep */

    enum led_brightness (*brightness_get)(struct led_classdev *led_cdev);

    /* nháy bằng phần cứng, tuỳ chọn */
    int (*blink_set)(struct led_classdev *led_cdev,
                     unsigned long *delay_on, unsigned long *delay_off);

    /* chạy chuỗi độ sáng bằng phần cứng, tuỳ chọn */
    int (*pattern_set)(struct led_classdev *led_cdev,
                       struct led_pattern *pattern, u32 len, int repeat);
    int (*pattern_clear)(struct led_classdev *led_cdev);

    const char *default_trigger;        /* trigger gắn sẵn lúc đăng ký */
    struct led_trigger *trigger;        /* trigger đang gắn */
    struct device *dev;
    ...
};
```

### 3.2. Hai cách đặt độ sáng

Đây là chỗ quan trọng nhất khi viết LED driver. Trigger có thể gọi xuống driver từ context không được sleep: trigger `disk-activity` được gọi từ đường xử lý I/O, `netdev` từ đường mạng, `panic` từ lúc kernel đang chết. Vì vậy core phân biệt:

| Callback | Được sleep | Dùng khi | Core xử lý thế nào |
| --- | --- | --- | --- |
| `brightness_set` | không | LED nối thẳng vào thanh ghi SoC hoặc GPIO không sleep | gọi trực tiếp, ngay lập tức |
| `brightness_set_blocking` | có | LED nằm sau I2C, SPI, GPIO expander | nếu người gọi đang ở context nguyên tử, core đẩy việc sang workqueue và gọi sau |

Driver chỉ cần chọn đúng callback, core lo phần còn lại. Đặt hàm có sleep vào `brightness_set` sẽ sinh cảnh báo `BUG: sleeping function called from invalid context` ngay khi gắn một trigger như `disk-activity`.

`leds-gpio` tự chọn: nếu GPIO controller có thể sleep (`gpiod_cansleep()`), nó dùng `brightness_set_blocking`, nếu không thì dùng `brightness_set`.

### 3.3. Nháy: phần cứng và phần mềm

Khi cần nháy (trigger `timer`, hoặc trigger khác yêu cầu nháy), core gọi `blink_set` trước:

1. Driver có `blink_set` và phần cứng làm được chu kỳ yêu cầu: chip tự nháy, CPU không phải làm gì. Driver có thể sửa `delay_on`, `delay_off` thành giá trị gần nhất mà phần cứng hỗ trợ.
2. Driver không có `blink_set`, hoặc trả lỗi: core dùng timer phần mềm, cứ mỗi nửa chu kỳ lại gọi `brightness_set`.

Nháy bằng phần cứng tốt hơn ở hai điểm: không đánh thức CPU khi hệ thống rảnh, và LED vẫn nháy được khi CPU bận hoặc treo. Chip driver LED chuyên dụng (PCA963x, LP55xx...) hầu hết có khả năng này.

### 3.4. Trigger

Trigger là một nguồn điều khiển có tên. Khi gắn trigger vào LED, trigger được toàn quyền đặt độ sáng cho LED đó. Một số trigger thêm file sysfs riêng vào thư mục của LED để cấu hình, ví dụ `timer` thêm `delay_on` và `delay_off`, `netdev` thêm `device_name`, `rx`, `tx`.

Trigger có thể là:

- **Đơn giản**: một nguồn sự kiện gọi `led_trigger_event()` khi có gì xảy ra, mọi LED gắn vào đều sáng theo. Ví dụ `mmc0`, `disk-activity`.
- **Có trạng thái riêng cho từng LED**: có hàm `activate` và `deactivate`, giữ cấu hình riêng cho mỗi LED. Ví dụ `timer`, `netdev`, `pattern`.

### 3.5. Tên LED

Tên LED có dạng:

```
<device>:<color>:<function>
   │        │        └── chức năng: status, heartbeat, disk-activity, lan...
   │        └─────────── màu: green, red, white, rgb...
   └──────────────────── tên thiết bị chứa LED, tuỳ chọn
```

Ví dụ `green:status`, `mmc0::` (thiết bị mmc0, không màu, không chức năng), `tpacpi::kbd_backlight`. Quy ước này giúp user space tìm LED theo ý nghĩa thay vì theo tên board: một daemon tìm mọi LED có function `status` mà không cần biết board là gì.

Kernel hiện đại ghép tên tự động từ hai property `color` và `function` trong DT (mục 5). Property `label` vẫn được hỗ trợ nhưng đã bị đánh dấu là cũ.

## 4. Viết LED driver

Chỉ cần viết driver khi LED nối qua một chip chuyên dụng. LED nối GPIO hay PWM đã có driver chung ở mục 5.

### 4.1. Driver cho chip LED nhiều kênh trên I2C

Ví dụ một chip giả định `foo` có 4 kênh LED, mỗi kênh có thanh ghi độ sáng 8 bit và một bộ nháy phần cứng dùng chung.

```dts
&i2c1 {
    led-controller@60 {
        compatible = "vendor,foo-led";
        reg = <0x60>;
        #address-cells = <1>;
        #size-cells = <0>;

        led@0 {
            reg = <0>;
            color = <LED_COLOR_ID_GREEN>;
            function = LED_FUNCTION_STATUS;
            linux,default-trigger = "heartbeat";
        };

        led@1 {
            reg = <1>;
            color = <LED_COLOR_ID_RED>;
            function = LED_FUNCTION_FAULT;
        };
    };
};
```

```c
#include <linux/i2c.h>
#include <linux/leds.h>
#include <linux/module.h>
#include <linux/regmap.h>

#define FOO_REG_PWM(ch)     (0x02 + (ch))
#define FOO_REG_BLINK_ON    0x10
#define FOO_REG_BLINK_OFF   0x11
#define FOO_REG_MODE        0x12        /* 2 bit mỗi kênh: 0 tắt, 1 PWM, 2 nháy */
#define FOO_MAX_LEDS        4

struct foo_chip;

struct foo_led {
    struct led_classdev cdev;
    struct foo_chip *chip;
    unsigned int channel;
};

struct foo_chip {
    struct regmap *map;
    struct mutex lock;
    struct foo_led leds[FOO_MAX_LEDS];
};

static int foo_brightness_set(struct led_classdev *cdev,
                              enum led_brightness value)
{
    struct foo_led *led = container_of(cdev, struct foo_led, cdev);
    struct foo_chip *chip = led->chip;
    unsigned int shift = led->channel * 2;
    int ret;

    mutex_lock(&chip->lock);
    ret = regmap_write(chip->map, FOO_REG_PWM(led->channel), value);
    if (!ret)
        ret = regmap_update_bits(chip->map, FOO_REG_MODE, 3 << shift,
                                 (value ? 1 : 0) << shift);
    mutex_unlock(&chip->lock);

    return ret;
}

static int foo_blink_set(struct led_classdev *cdev,
                         unsigned long *delay_on, unsigned long *delay_off)
{
    struct foo_led *led = container_of(cdev, struct foo_led, cdev);
    struct foo_chip *chip = led->chip;
    unsigned int shift = led->channel * 2;
    int ret;

    /* core gọi với 0, 0 nghĩa là "tự chọn chu kỳ mặc định" */
    if (!*delay_on && !*delay_off)
        *delay_on = *delay_off = 500;

    /* phần cứng chỉ đếm theo bước 10 ms, tối đa 2550 ms */
    if (*delay_on > 2550 || *delay_off > 2550)
        return -EINVAL;                 /* core sẽ tự nháy bằng timer phần mềm */

    *delay_on  = roundup(*delay_on, 10);
    *delay_off = roundup(*delay_off, 10);

    mutex_lock(&chip->lock);
    regmap_write(chip->map, FOO_REG_BLINK_ON, *delay_on / 10);
    regmap_write(chip->map, FOO_REG_BLINK_OFF, *delay_off / 10);
    ret = regmap_update_bits(chip->map, FOO_REG_MODE, 3 << shift, 2 << shift);
    mutex_unlock(&chip->lock);

    return ret;
}

static int foo_probe(struct i2c_client *client)
{
    struct device *dev = &client->dev;
    struct foo_chip *chip;
    int ret;

    chip = devm_kzalloc(dev, sizeof(*chip), GFP_KERNEL);
    if (!chip)
        return -ENOMEM;

    chip->map = devm_regmap_init_i2c(client, &foo_regmap_config);   /* reg 8 bit, val 8 bit */
    if (IS_ERR(chip->map))
        return PTR_ERR(chip->map);

    ret = devm_mutex_init(dev, &chip->lock);
    if (ret)
        return ret;

    device_for_each_child_node_scoped(dev, child) {
        struct led_init_data init_data = {};
        struct foo_led *led;
        u32 reg;

        ret = fwnode_property_read_u32(child, "reg", &reg);
        if (ret || reg >= FOO_MAX_LEDS)
            return dev_err_probe(dev, -EINVAL, "invalid reg\n");

        led = &chip->leds[reg];
        led->chip    = chip;
        led->channel = reg;
        led->cdev.max_brightness          = 255;
        led->cdev.brightness_set_blocking = foo_brightness_set;
        led->cdev.blink_set               = foo_blink_set;

        init_data.fwnode = child;          /* core đọc color, function, default-trigger */
        init_data.devicename = NULL;       /* không thêm tên thiết bị vào tên LED */

        ret = devm_led_classdev_register_ext(dev, &led->cdev, &init_data);
        if (ret)
            return dev_err_probe(dev, ret, "failed to register LED %u\n", reg);
    }

    return 0;
}
```

Những điểm cần chú ý:

- `devm_led_classdev_register_ext()` cùng `init_data.fwnode` để core tự ghép tên từ `color` và `function`, tự đọc `linux,default-trigger` và `default-state`. Driver không phải tự parse.
- Mỗi kênh là một `led_classdev` riêng, nằm trong struct riêng để `container_of` tìm ngược lại kênh và chip.
- `blink_set` trả `-EINVAL` khi không làm được là cách lịch sự để nhường cho core nháy bằng phần mềm.
- `blink_set` cũng được phép sleep với LED dùng `brightness_set_blocking`, vì core gọi nó từ context có thể sleep.

### 4.2. Các cờ hay dùng

| Cờ | Ý nghĩa |
| --- | --- |
| `LED_CORE_SUSPENDRESUME` | core tự tắt LED khi suspend và bật lại khi resume |
| `LED_RETAIN_AT_SHUTDOWN` | giữ nguyên trạng thái LED khi tắt máy, ví dụ đèn báo nguồn |
| `LED_PANIC_INDICATOR` | LED này sẽ được trigger `panic` dùng khi kernel panic |
| `LED_BRIGHT_HW_CHANGED` | phần cứng tự đổi độ sáng (ví dụ phím tắt chỉnh đèn bàn phím), driver gọi `led_classdev_notify_brightness_hw_changed()` để báo user space |

## 5. Device Tree và driver chung

### 5.1. LED nối GPIO

LED nối GPIO dùng driver `leds-gpio` với compatible `gpio-leds`:

```dts
#include <dt-bindings/leds/common.h>

leds {
    compatible = "gpio-leds";

    led-status {
        color = <LED_COLOR_ID_GREEN>;
        function = LED_FUNCTION_STATUS;
        gpios = <&gpio1 21 GPIO_ACTIVE_HIGH>;
        linux,default-trigger = "heartbeat";
        default-state = "off";
    };

    led-power {
        color = <LED_COLOR_ID_RED>;
        function = LED_FUNCTION_POWER;
        gpios = <&gpio1 22 GPIO_ACTIVE_LOW>;     /* LED nối giữa 3V3 và chân */
        default-state = "on";
        retain-state-shutdown;
    };
};
```

### 5.2. LED điều khiển bằng PWM

LED điều khiển độ sáng bằng PWM dùng driver `leds-pwm` với compatible `pwm-leds`, khi đó `max_brightness` lớn hơn 1:

```dts
pwm-leds {
    compatible = "pwm-leds";

    led-backlight-kbd {
        color = <LED_COLOR_ID_WHITE>;
        function = LED_FUNCTION_KBD_BACKLIGHT;
        pwms = <&ehrpwm1 0 5000000 0>;      /* 200 Hz */
        max-brightness = <255>;
    };
};
```

Driver đổi độ sáng thành duty cycle tuyến tính: `duty = brightness × period / max_brightness`. Mắt người cảm nhận độ sáng theo kiểu logarit, nên ở mức thấp đổi một bậc thấy rõ còn ở mức cao gần như không thấy khác. Ứng dụng cần đường cong mượt thì tự áp bảng gamma khi ghi `brightness`.

### 5.3. Property chung của một LED

| Property | Ý nghĩa |
| --- | --- |
| `color` | `LED_COLOR_ID_RED`, `GREEN`, `BLUE`, `WHITE`, `AMBER`, `RGB`, `MULTI`... |
| `function` | `LED_FUNCTION_STATUS`, `POWER`, `HEARTBEAT`, `DISK_ACTIVITY`, `LAN`, `WLAN`, `INDICATOR`, `FAULT`... |
| `function-enumerator` | số thứ tự khi có nhiều LED cùng chức năng, sinh tên `green:status-1` |
| `label` | tên đầy đủ, kiểu cũ, ghi đè `color` và `function` |
| `linux,default-trigger` | trigger gắn sẵn lúc boot |
| `default-state` | `on`, `off`, hoặc `keep` (giữ trạng thái bootloader để lại) |
| `retain-state-suspended` | không tắt LED khi suspend |
| `retain-state-shutdown` | không tắt LED khi tắt máy |
| `panic-indicator` | dùng LED này để báo kernel panic |

`default-state = "keep"` hữu ích khi bootloader đã bật LED báo nguồn: kernel không tắt rồi bật lại, LED không chớp lúc boot.

## 6. Trigger

### 6.1. Các trigger có sẵn

| Trigger | Hoạt động | File cấu hình thêm |
| --- | --- | --- |
| `none` | không trigger, user space điều khiển | |
| `default-on` | bật sáng | |
| `timer` | nháy theo chu kỳ cố định | `delay_on`, `delay_off` (ms) |
| `oneshot` | nháy một lần mỗi khi ghi `shot` | `shot`, `delay_on`, `delay_off`, `invert` |
| `heartbeat` | nhịp đập đôi, tần số tăng theo tải hệ thống | `invert` |
| `activity` | sáng theo mức sử dụng CPU | `invert` |
| `cpu`, `cpu0`, `cpu1`... | sáng khi CPU đó không idle | |
| `mmc0`, `mmc1`... | nháy khi truy cập thẻ nhớ hoặc eMMC | |
| `disk-activity`, `disk-read`, `disk-write` | nháy khi có I/O đĩa | |
| `netdev` | theo trạng thái link và gói tin của một card mạng | `device_name`, `link`, `rx`, `tx`, `interval` |
| `pattern` | chạy chuỗi độ sáng tuỳ ý, có thể đẩy xuống phần cứng | `pattern`, `repeat`, `hw_pattern` |
| `transient` | bật một khoảng rồi tự tắt, giữ được qua suspend | `activate`, `duration`, `state` |
| `panic` | nháy khi kernel panic | |
| `kbd-capslock`, `kbd-numlock`... | theo trạng thái khoá bàn phím | |

Mỗi trigger phải được bật trong kernel config (`CONFIG_LEDS_TRIGGER_*`) mới xuất hiện trong danh sách.

### 6.2. Một vài trigger tiêu biểu

`netdev`, đèn link và hoạt động mạng:

```bash
cd /sys/class/leds/green:lan
echo netdev > trigger
echo eth0 > device_name
echo 1 > link        # sáng khi có link
echo 1 > rx          # nháy khi nhận gói
echo 1 > tx          # nháy khi gửi gói
echo 50 > interval   # độ dài mỗi lần nháy, ms
```

`pattern`, mỗi cặp số là độ sáng và thời gian (ms) để đi tới độ sáng đó:

```bash
echo pattern > trigger
echo "0 1000 255 1000" > pattern   # thở: sáng dần 1 giây, tối dần 1 giây
echo -1 > repeat                   # lặp mãi
```

`oneshot`, báo một sự kiện từ ứng dụng mà không phải tự lo thời gian tắt:

```bash
echo oneshot > trigger
echo 100 > delay_on
echo 100 > delay_off
echo 1 > shot          # nháy một lần, ứng dụng gọi mỗi khi có sự kiện
```

### 6.3. Viết trigger riêng

Driver muốn LED phản ánh một sự kiện của nó, ví dụ driver modem báo đang gửi dữ liệu, chỉ cần một trigger đơn giản:

```c
#include <linux/leds.h>

DEFINE_LED_TRIGGER(foo_led_trigger);

static int foo_probe(...)
{
    led_trigger_register_simple("foo-activity", &foo_led_trigger);
    ...
}

static void foo_remove(...)
{
    led_trigger_unregister_simple(foo_led_trigger);
}

/* mỗi khi có dữ liệu, kể cả trong ngắt */
led_trigger_blink_oneshot(foo_led_trigger, 30, 30, 0);   /* sáng 30 ms, nghỉ 30 ms */

/* hoặc đặt độ sáng trực tiếp */
led_trigger_event(foo_led_trigger, LED_FULL);
led_trigger_event(foo_led_trigger, LED_OFF);
```

Từ đây người dùng có thể `echo foo-activity > trigger` cho bất kỳ LED nào, hoặc khai báo `linux,default-trigger = "foo-activity"` trong DT. Driver không cần biết LED nào sẽ nghe nó.

:::tip Thay đổi chữ ký
Trên kernel cũ, `led_trigger_blink_oneshot()` và `led_trigger_blink()` nhận con trỏ tới `delay_on` và `delay_off`. Kernel mới nhận thẳng giá trị.
:::

Trigger cần cấu hình riêng cho từng LED thì dùng dạng đầy đủ với `activate`, `deactivate` và nhóm attribute sysfs:

```c
static int foo_trig_activate(struct led_classdev *led_cdev)
{
    struct foo_trig_data *data = kzalloc(sizeof(*data), GFP_KERNEL);

    if (!data)
        return -ENOMEM;
    led_set_trigger_data(led_cdev, data);
    return 0;
}

static void foo_trig_deactivate(struct led_classdev *led_cdev)
{
    kfree(led_get_trigger_data(led_cdev));
}

static struct led_trigger foo_trigger = {
    .name       = "foo",
    .activate   = foo_trig_activate,
    .deactivate = foo_trig_deactivate,
    .groups     = foo_trig_groups,     /* file sysfs riêng, hiện trong thư mục LED */
};
module_led_trigger(foo_trigger);
```

## 7. Giao diện user space

### 7.1. Sysfs

```
/sys/class/leds/green:status/
├── brightness            # đọc ghi độ sáng
├── max_brightness        # độ sáng tối đa
├── trigger               # danh sách trigger, cái đang dùng trong [ ]
├── brightness_hw_changed # chỉ có khi driver đặt LED_BRIGHT_HW_CHANGED
├── delay_on, delay_off   # chỉ có khi trigger là timer hoặc oneshot
├── device -> ...         # thiết bị cha (leds-gpio, chip I2C...)
└── power/
```

```bash
cd /sys/class/leds/green:status

cat max_brightness        # 1 với LED bật tắt, 255 nếu chỉnh được độ sáng
echo 1 > brightness       # bật
echo 0 > brightness       # tắt

cat trigger
# none rc-feedback kbd-scrolllock ... timer oneshot [heartbeat] ... mmc0 mmc1
echo timer > trigger
echo 200 > delay_on
echo 800 > delay_off
echo none > trigger       # trả quyền điều khiển lại cho user space
```

:::warning Ghi 0 vào `brightness` sẽ gỡ trigger
Ghi `0` vào `brightness` trong lúc đang có trigger thì core gỡ luôn trigger, LED về `none`. Đây là thiết kế cố ý để "tắt" nghĩa là tắt hẳn. Ghi giá trị khác 0 trong lúc trigger `timer` đang chạy thì chỉ đổi độ sáng khi nháy, trigger vẫn giữ.
:::

### 7.2. Quyền truy cập

File trong `/sys/class/leds` mặc định chỉ root ghi được. Ứng dụng chạy quyền thường thì thêm luật udev:

```
# /etc/udev/rules.d/90-leds.rules
SUBSYSTEM=="leds", ACTION=="add", RUN+="/bin/chgrp -R leds /sys%p", RUN+="/bin/chmod -R g+w /sys%p"
```

## 8. LED nhiều màu

LED RGB gồm ba LED đơn trong một vỏ. Khai báo thành ba `led_classdev` riêng thì ứng dụng phải ghi ba file và màu chớp lệch giữa các lần ghi. Class multicolor gom chúng thành một LED duy nhất.

### 8.1. Mô hình

```
brightness = 128 (độ sáng chung)
multi_index     = "red green blue"
multi_intensity = "255 128 0"         (tỉ lệ màu, mỗi màu 0..max_brightness)

độ sáng thực của từng màu = brightness × intensity / max_brightness
    red   = 128 × 255 / 255 = 128
    green = 128 × 128 / 255 = 64
    blue  = 0
```

`multi_intensity` chọn màu, `brightness` chọn độ sáng. Nhờ tách hai đại lượng, trigger như `heartbeat` vẫn dùng được với LED RGB: trigger chỉ đổi `brightness`, màu giữ nguyên.

### 8.2. Device Tree với PWM

```dts
multi-led {
    compatible = "pwm-leds-multicolor";

    multi-led {
        color = <LED_COLOR_ID_RGB>;
        function = LED_FUNCTION_INDICATOR;
        max-brightness = <255>;

        led-red {
            pwms = <&pwm0 0 1000000 0>;
            color = <LED_COLOR_ID_RED>;
        };
        led-green {
            pwms = <&pwm0 1 1000000 0>;
            color = <LED_COLOR_ID_GREEN>;
        };
        led-blue {
            pwms = <&pwm1 0 1000000 0>;
            color = <LED_COLOR_ID_BLUE>;
        };
    };
};
```

```bash
cd /sys/class/leds/rgb:indicator
cat multi_index              # red green blue
echo 255 0 255 > multi_intensity   # tím
echo 255 > brightness
echo heartbeat > trigger     # nhấp nhịp tim màu tím
```

### 8.3. Phía driver

Driver multicolor khai báo `struct led_classdev_mc` gồm một `led_classdev` và mảng `mc_subled`, đăng ký bằng `devm_led_classdev_multicolor_register_ext()`. Trong `brightness_set_blocking`, driver gọi `led_mc_calc_color_components(mc_cdev, brightness)` để core tính độ sáng từng màu theo công thức ở mục 8.1, rồi ghi `subled_info[i].brightness` xuống phần cứng.

## 9. LED và backlight

Đèn nền màn hình là một nguồn sáng, nhưng kernel có một subsystem riêng cho nó: backlight, ở `/sys/class/backlight/`.

| | LED | Backlight |
| --- | --- | --- |
| Gắn với | không gì cả | một màn hình cụ thể |
| Tắt khi | ứng dụng hoặc trigger quyết định | màn hình blank, panel tắt nguồn |
| Đường cong độ sáng | tuyến tính | khai báo bảng `brightness-levels` để đi theo cảm nhận mắt |
| User space | `/sys/class/leds/` | `/sys/class/backlight/`, desktop có thanh chỉnh độ sáng |
| Driver PWM chung | `pwm-leds` | `pwm-backlight` |

```dts
backlight: backlight {
    compatible = "pwm-backlight";
    pwms = <&ehrpwm1 0 50000 0>;
    brightness-levels = <0 4 8 16 32 64 128 255>;
    default-brightness-level = <6>;
    enable-gpios = <&gpio1 18 GPIO_ACTIVE_HIGH>;
};

panel {
    compatible = "...";
    backlight = <&backlight>;    /* DRM tự tắt đèn nền khi tắt panel */
};
```

Quy tắc: đèn nền của màn hình dùng backlight, mọi thứ khác dùng LED. Nếu phần cứng đèn nền lại nối qua một chip LED driver, kernel có cầu nối `led-backlight` để dựng backlight từ LED class.

## 10. Ví dụ thực hành: 4 LED user của BeagleBone Black

BBB có 4 LED xanh USR0 tới USR3 nối vào GPIO1_21 tới GPIO1_24, khai báo trong DTS chung của các board BeagleBone:

```dts
leds {
    pinctrl-names = "default";
    pinctrl-0 = <&user_leds_s0>;
    compatible = "gpio-leds";

    led2 {
        label = "beaglebone:green:heartbeat";
        gpios = <&gpio1 21 GPIO_ACTIVE_HIGH>;
        linux,default-trigger = "heartbeat";
        default-state = "off";
    };
    led3 {
        label = "beaglebone:green:mmc0";
        gpios = <&gpio1 22 GPIO_ACTIVE_HIGH>;
        linux,default-trigger = "mmc0";
        default-state = "off";
    };
    led4 {
        label = "beaglebone:green:usr2";
        gpios = <&gpio1 23 GPIO_ACTIVE_HIGH>;
        linux,default-trigger = "cpu0";
        default-state = "off";
    };
    led5 {
        label = "beaglebone:green:usr3";
        gpios = <&gpio1 24 GPIO_ACTIVE_HIGH>;
        linux,default-trigger = "mmc1";
        default-state = "off";
    };
};
```

Tên LED cụ thể khác nhau giữa DTS mainline và image của BeagleBoard.org (bản sau thường đặt `beaglebone:green:usr0` tới `usr3`), luôn kiểm tra bằng `ls`.

### 10.1. Thử từ shell

```bash
ls /sys/class/leds/
# beaglebone:green:usr0  beaglebone:green:usr1  beaglebone:green:usr2  beaglebone:green:usr3

# Tắt hết trigger, tự điều khiển
for i in 0 1 2 3; do
    echo none > /sys/class/leds/beaglebone:green:usr$i/trigger
done

# Đèn chạy
while true; do
    for i in 0 1 2 3; do
        echo 1 > /sys/class/leds/beaglebone:green:usr$i/brightness
        sleep 0.1
        echo 0 > /sys/class/leds/beaglebone:green:usr$i/brightness
    done
done
```

### 10.2. Gán ý nghĩa sản phẩm cho LED

Thay vì một script chạy nền, giao cho kernel:

```bash
L=/sys/class/leds/beaglebone:green

echo heartbeat > $L:usr0/trigger           # hệ thống còn sống

echo netdev > $L:usr1/trigger              # mạng
echo eth0 > $L:usr1/device_name
echo 1 > $L:usr1/link
echo 1 > $L:usr1/rx

echo mmc1 > $L:usr2/trigger                # eMMC

echo oneshot > $L:usr3/trigger             # ứng dụng báo đã gửi dữ liệu
echo 1 > $L:usr3/shot
```

Cấu hình này không cần process nào chạy nền, và LED heartbeat ngừng nhấp khi kernel treo, nên chỉ nhìn đèn là biết board còn sống hay không.

### 10.3. Từ C

```c
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

static int led_write(const char *led, const char *attr, const char *val)
{
    char path[128];
    int fd, ret;

    snprintf(path, sizeof(path), "/sys/class/leds/%s/%s", led, attr);
    fd = open(path, O_WRONLY);
    if (fd < 0)
        return -1;
    ret = write(fd, val, strlen(val));
    close(fd);
    return ret < 0 ? -1 : 0;
}

int main(void)
{
    led_write("beaglebone:green:usr3", "trigger", "timer");
    led_write("beaglebone:green:usr3", "delay_on", "100");
    led_write("beaglebone:green:usr3", "delay_off", "900");
    return 0;
}
```

## 11. Debug

| Hiện tượng | Nguyên nhân |
| --- | --- |
| Không thấy LED trong `/sys/class/leds/` | probe lỗi (xem dmesg), hoặc thiếu `CONFIG_LEDS_GPIO`, `CONFIG_LEDS_PWM` |
| Ghi `brightness` không có tác dụng | trigger khác đang điều khiển, hoặc pinmux chưa đưa chân về GPIO |
| LED sáng khi ghi 0, tắt khi ghi 1 | sai cờ `GPIO_ACTIVE_HIGH`/`LOW` |
| Trigger mất sau khi ghi `brightness` | ghi 0 gỡ trigger, xem mục 7.1 |
| Trigger không có trong danh sách | chưa bật `CONFIG_LEDS_TRIGGER_*` hoặc module chưa nạp |
| Cảnh báo `sleeping function called from invalid context` | driver đặt hàm có sleep vào `brightness_set` thay vì `brightness_set_blocking` |
| Hai LED cùng tên, cái sau không đăng ký được | trùng `color` và `function`, thêm `function-enumerator` |
| LED chớp một lần lúc boot | dùng `default-state = "keep"` nếu bootloader đã bật sẵn |

Xem mọi GPIO đang bị LED chiếm:

```bash
cat /sys/kernel/debug/gpio | grep -i led
```

## 12. Tổng kết

### 12.1. Luồng hoạt động

1. DT khai báo node `gpio-leds` với các node con.
2. Driver `leds-gpio` probe, với mỗi node con xin GPIO và đăng ký một `led_classdev`.
3. LED core ghép tên từ `color` và `function` (hoặc dùng `label`), tạo `/sys/class/leds/<tên>`, gắn trigger mặc định nếu có.
4. Trigger (ví dụ `mmc0`) nhận sự kiện từ subsystem MMC, gọi `led_trigger_event()` hoặc nháy oneshot.
5. Core gọi `brightness_set` của driver trực tiếp, hoặc qua workqueue nếu driver cần sleep và người gọi đang ở context nguyên tử.
6. User space ghi `trigger` hoặc `brightness` để đổi cách điều khiển.

### 12.2. Checklist

| Việc | Ghi chú |
| --- | --- |
| 1. LED nối GPIO hoặc PWM? | dùng `gpio-leds` hoặc `pwm-leds`, không viết driver |
| 2. Khai báo `color` và `function` | thay cho `label`, tên LED có ý nghĩa |
| 3. Chọn trigger mặc định | `heartbeat` cho LED trạng thái là lựa chọn tốt |
| 4. Kiểm tra cực tính | LED nối lên nguồn là active-low |
| 5. Driver chip: `brightness_set_blocking` nếu qua bus | I2C, SPI, GPIO expander đều có thể sleep |
| 6. Cài `blink_set` nếu chip nháy được | giảm tải CPU, LED vẫn nháy khi CPU bận |
| 7. LED RGB dùng multicolor | không tách thành ba LED |
| 8. Đèn nền màn hình dùng backlight | không dùng LED class |
| 9. Đèn báo nguồn: `retain-state-shutdown` | |
| 10. Một LED làm `panic-indicator` | dễ nhận biết board chết vì kernel panic |

## Tham khảo

- `Documentation/leds/leds-class.rst`: LED class và trigger.
- `Documentation/leds/leds-class-multicolor.rst`.
- `Documentation/leds/ledtrig-*.rst`: từng trigger.
- `Documentation/devicetree/bindings/leds/common.yaml`: property chung.
- `include/dt-bindings/leds/common.h`: danh sách màu và chức năng.
- `drivers/leds/leds-gpio.c`, `drivers/leds/leds-pwm.c`: driver chung, ngắn và dễ đọc.
