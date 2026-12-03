# PWM Subsystem

## 1. Mở đầu

PWM (Pulse Width Modulation) là tín hiệu xung vuông có chu kỳ và độ rộng xung điều khiển được. Bằng cách thay đổi tỉ lệ thời gian ở mức cao trong mỗi chu kỳ, một chân số có thể điều khiển những thứ mang tính "tương tự": độ sáng LED và đèn nền, tốc độ quạt và động cơ, góc servo, âm thanh qua buzzer, thậm chí điện áp đầu ra của một bộ nguồn.

```
            |<------------- period ------------->|
            |<-- duty_cycle -->|                 |
             _________________                    _________________
polarity    |                 |                  |
normal  ____|                 |__________________|

        ____                   __________________
inversed    |                 |                  |
            |_________________|                  |_________________
```

Ba tham số của mọi PWM:

- `period`: chu kỳ, tính bằng nanosecond. Tần số bằng `10⁹ / period`.
- `duty_cycle`: thời gian ở mức tích cực trong một chu kỳ, cũng tính bằng nanosecond. Phần trăm là `duty_cycle / period`.
- `polarity`: `normal` thì mức tích cực là mức cao, `inversed` thì ngược lại.

Mỗi SoC có khối PWM riêng với thanh ghi riêng, độ phân giải riêng, giới hạn riêng. PWM subsystem (`drivers/pwm/`) cho mọi người dùng PWM một giao diện chung tính bằng nanosecond, không cần biết bộ đếm bên dưới chạy bằng clock bao nhiêu.

## 2. Kiến trúc tổng thể

### 2.1. Mô hình provider và consumer

PWM theo cùng mô hình với GPIO, clock và regulator:

```mermaid
flowchart TD
    US["User space<br/>/sys/class/pwm/pwmchipN"]
    CONS["Consumer trong kernel<br/>pwm-leds, pwm-backlight, pwm-fan,<br/>pwm-beeper, pwm-regulator"]
    CORE["PWM core<br/>drivers/pwm/core.c<br/>- quản lý chip và kênh<br/>- tra kênh từ DT<br/>- kiểm tra trạng thái hợp lệ"]
    PROV["Provider<br/>pwm-tiehrpwm, pwm-tiecap,<br/>pwm-imx27, pwm-stm32..."]
    HW["Khối PWM trong SoC<br/>hoặc chip PWM ngoài (PCA9685)"]

    US -->|"export, period, duty_cycle"| CORE
    CONS -->|"pwm_apply_might_sleep()"| CORE
    CORE -->|"ops->apply()"| PROV
    PROV --> HW
```

| Vai trò | Là ai | Việc |
| --- | --- | --- |
| **Provider** | driver của khối PWM | khai báo một `pwm_chip` gồm N kênh, biết cách ghi thanh ghi |
| **Core** | `drivers/pwm/core.c` | giữ danh sách chip, cấp kênh cho consumer, kiểm tra tham số, sysfs |
| **Consumer** | driver khác trong kernel, hoặc user space qua sysfs | xin một kênh và đặt trạng thái cho nó |

Một kênh tại một thời điểm chỉ có một consumer. Kênh đã được `pwm-backlight` giữ thì user space không `export` được, và ngược lại.

### 2.2. Tổ chức mã nguồn

```
linux/
├── drivers/pwm/
│   ├── core.c              # core: đăng ký chip, tra kênh, apply, sysfs, chardev
│   ├── pwm-tiehrpwm.c      # eHRPWM của AM335x
│   ├── pwm-tiecap.c        # eCAP ở chế độ PWM của AM335x
│   ├── pwm-pca9685.c       # chip PWM 16 kênh qua I2C
│   ├── pwm-gpio.c          # PWM phần mềm bằng GPIO và hrtimer
│   └── pwm-*.c
├── drivers/leds/leds-pwm.c           # ─┐
├── drivers/video/backlight/pwm_bl.c  #  │
├── drivers/hwmon/pwm-fan.c           #  ├─ consumer
├── drivers/input/misc/pwm-beeper.c   #  │
├── drivers/regulator/pwm-regulator.c # ─┘
└── include/
    ├── linux/pwm.h         # pwm_chip, pwm_ops, pwm_state, API consumer
    └── dt-bindings/pwm/pwm.h   # PWM_POLARITY_INVERTED
```

## 3. Các khái niệm cốt lõi

### 3.1. Trạng thái là một khối

Trạng thái của một kênh được mô tả bằng `struct pwm_state`:

```c
struct pwm_state {
    u64 period;                 /* ns */
    u64 duty_cycle;             /* ns */
    enum pwm_polarity polarity; /* PWM_POLARITY_NORMAL, PWM_POLARITY_INVERSED */
    bool enabled;
    bool usage_power;           /* chỉ cần đúng công suất trung bình, cho phép dịch pha */
};
```

PWM subsystem hiện đại xem trạng thái của một kênh là **một khối nguyên tử**: consumer dựng đủ cả bốn giá trị rồi áp dụng một lần. Kernel cũ có bộ hàm riêng lẻ `pwm_config()`, `pwm_enable()`, `pwm_set_polarity()`, gọi lần lượt từng hàm sẽ tạo ra trạng thái trung gian ngoài ý muốn: đổi period trước rồi mới đổi duty thì có một khoảnh khắc duty lớn hơn period, hoặc động cơ nhận một xung sai. API dựa trên `pwm_state` loại bỏ vấn đề này.

### 3.2. Chip và kênh

Một khối PWM được mô tả bằng `struct pwm_chip`, mỗi kênh của nó là một `struct pwm_device`:

```c
struct pwm_chip {
    struct device dev;
    const struct pwm_ops *ops;
    unsigned int npwm;          /* số kênh */
    bool atomic;                /* apply() không sleep, cho phép pwm_apply_atomic() */
    struct pwm_device * (*of_xlate)(struct pwm_chip *chip,
                                    const struct of_phandle_args *args);
    struct pwm_device pwms[];   /* mảng kênh */
    ...
};

struct pwm_device {
    const char *label;          /* tên consumer đang giữ */
    unsigned int hwpwm;         /* chỉ số kênh trong chip */
    struct pwm_chip *chip;
    struct pwm_state state;     /* trạng thái lần apply gần nhất */
    struct pwm_args args;       /* period và polarity mặc định lấy từ DT */
    ...
};
```

`pwm_chip` là một khối PWM với N kênh, `pwm_device` là một kênh. Consumer chỉ cầm con trỏ `pwm_device`.

### 3.3. Các thao tác driver cung cấp

Provider cung cấp các thao tác với phần cứng qua `struct pwm_ops`:

```c
struct pwm_ops {
    int  (*request)(struct pwm_chip *chip, struct pwm_device *pwm);
    void (*free)(struct pwm_chip *chip, struct pwm_device *pwm);

    /* đặt trạng thái mới, phần quan trọng nhất */
    int (*apply)(struct pwm_chip *chip, struct pwm_device *pwm,
                 const struct pwm_state *state);

    /* đọc trạng thái hiện tại từ phần cứng */
    int (*get_state)(struct pwm_chip *chip, struct pwm_device *pwm,
                     struct pwm_state *state);

    /* đo tín hiệu vào, chỉ một số phần cứng có */
    int (*capture)(struct pwm_chip *chip, struct pwm_device *pwm,
                   struct pwm_capture *result, unsigned long timeout);
    ...
};
```

`get_state` được gọi khi chip đăng ký, để core biết bootloader đã để PWM ở trạng thái nào. Nhờ đó đèn nền đã bật từ U-Boot không bị tắt rồi bật lại khi kernel boot.

Kernel mới bổ sung thêm nhóm callback dạng "waveform" (`round_waveform_tohw`, `write_waveform`...) cho phép hỏi trước phần cứng sẽ làm tròn thế nào. Driver dùng `apply` vẫn được hỗ trợ đầy đủ.

### 3.4. Phần cứng không làm được đúng giá trị yêu cầu

Bộ đếm PWM chạy theo clock rời rạc, nên period và duty chỉ nhận được các bội số của chu kỳ clock. Yêu cầu period 1 000 000 ns với clock 13 MHz cho 13 000 xung, đúng tròn. Nhưng yêu cầu 1 000 001 ns thì phải làm tròn.

Quy ước của PWM subsystem là **làm tròn xuống**:

1. Chọn period lớn nhất mà phần cứng làm được và không vượt giá trị yêu cầu.
2. Với period đó, chọn duty lớn nhất không vượt giá trị yêu cầu.
3. Nếu không có giá trị nào không vượt (yêu cầu nhỏ hơn mức tối thiểu của phần cứng), trả lỗi.

Bật `CONFIG_PWM_DEBUG` thì sau mỗi `apply`, core gọi `get_state` và in cảnh báo nếu driver làm tròn sai quy ước. Đây là công cụ rất tốt khi viết provider.

### 3.5. Kênh dùng chung tài nguyên

Nhiều khối PWM có nhiều kênh nhưng chỉ một bộ đếm. Các kênh khi đó **bắt buộc cùng period**, chỉ duty là riêng. eHRPWM của AM335x là ví dụ: hai kênh A và B dùng chung time-base. Đặt period khác nhau cho hai kênh đang chạy thì driver từ chối. Khi thiết kế board, cần nhóm các tải cùng tần số (hai LED, hai quạt) vào cùng một khối, tải khác tần số (servo 50 Hz và LED 1 kHz) vào các khối khác nhau.

## 4. Viết provider driver

Ví dụ một khối PWM giả định trong SoC: 4 kênh, mỗi kênh có bộ đếm 16 bit riêng chạy theo một clock chung.

```c
#include <linux/clk.h>
#include <linux/io.h>
#include <linux/math64.h>
#include <linux/module.h>
#include <linux/platform_device.h>
#include <linux/pwm.h>

#define FOO_PWM_CTRL(ch)    (0x00 + (ch) * 0x10)
#define FOO_PWM_PERIOD(ch)  (0x04 + (ch) * 0x10)
#define FOO_PWM_DUTY(ch)    (0x08 + (ch) * 0x10)
#define FOO_CTRL_EN         BIT(0)
#define FOO_CTRL_INV        BIT(1)
#define FOO_MAX_CYCLES      0xffff

struct foo_pwm {
    void __iomem *base;
    unsigned long rate;            /* tần số clock của bộ đếm, Hz */
};

static int foo_pwm_apply(struct pwm_chip *chip, struct pwm_device *pwm,
                         const struct pwm_state *state)
{
    struct foo_pwm *p = pwmchip_get_drvdata(chip);
    unsigned int ch = pwm->hwpwm;
    u64 period_cycles, duty_cycles;
    u32 ctrl = 0;

    if (!state->enabled) {
        writel(0, p->base + FOO_PWM_CTRL(ch));
        return 0;
    }

    /* làm tròn xuống: cycles = ns × rate / 10^9 */
    period_cycles = mul_u64_u64_div_u64(state->period, p->rate, NSEC_PER_SEC);
    if (period_cycles < 2)
        return -EINVAL;                       /* nhỏ hơn mức phần cứng làm được */
    period_cycles = min_t(u64, period_cycles, FOO_MAX_CYCLES);

    duty_cycles = mul_u64_u64_div_u64(state->duty_cycle, p->rate, NSEC_PER_SEC);
    duty_cycles = min(duty_cycles, period_cycles);

    if (state->polarity == PWM_POLARITY_INVERSED)
        ctrl |= FOO_CTRL_INV;

    writel(period_cycles, p->base + FOO_PWM_PERIOD(ch));
    writel(duty_cycles, p->base + FOO_PWM_DUTY(ch));
    writel(ctrl | FOO_CTRL_EN, p->base + FOO_PWM_CTRL(ch));

    return 0;
}

static int foo_pwm_get_state(struct pwm_chip *chip, struct pwm_device *pwm,
                             struct pwm_state *state)
{
    struct foo_pwm *p = pwmchip_get_drvdata(chip);
    unsigned int ch = pwm->hwpwm;
    u32 ctrl = readl(p->base + FOO_PWM_CTRL(ch));
    u32 period = readl(p->base + FOO_PWM_PERIOD(ch));
    u32 duty = readl(p->base + FOO_PWM_DUTY(ch));

    state->enabled  = ctrl & FOO_CTRL_EN;
    state->polarity = (ctrl & FOO_CTRL_INV) ? PWM_POLARITY_INVERSED
                                            : PWM_POLARITY_NORMAL;
    /* làm tròn lên khi đổi ngược, để apply(get_state()) cho lại đúng trạng thái */
    state->period     = DIV64_U64_ROUND_UP((u64)period * NSEC_PER_SEC, p->rate);
    state->duty_cycle = DIV64_U64_ROUND_UP((u64)duty * NSEC_PER_SEC, p->rate);

    return 0;
}

static const struct pwm_ops foo_pwm_ops = {
    .apply     = foo_pwm_apply,
    .get_state = foo_pwm_get_state,
};

static int foo_pwm_probe(struct platform_device *pdev)
{
    struct device *dev = &pdev->dev;
    struct pwm_chip *chip;
    struct foo_pwm *p;
    struct clk *clk;

    chip = devm_pwmchip_alloc(dev, 4, sizeof(*p));     /* 4 kênh */
    if (IS_ERR(chip))
        return PTR_ERR(chip);
    p = pwmchip_get_drvdata(chip);

    p->base = devm_platform_ioremap_resource(pdev, 0);
    if (IS_ERR(p->base))
        return PTR_ERR(p->base);

    clk = devm_clk_get_enabled(dev, NULL);
    if (IS_ERR(clk))
        return PTR_ERR(clk);
    p->rate = clk_get_rate(clk);

    chip->ops = &foo_pwm_ops;
    chip->atomic = true;            /* apply chỉ ghi MMIO, không sleep */

    return devm_pwmchip_add(dev, chip);
}
```

Những điểm cần chú ý:

- `devm_pwmchip_alloc()` cấp phát `pwm_chip` kèm vùng dữ liệu riêng phía sau, lấy ra bằng `pwmchip_get_drvdata()`. Kernel trước 6.8 làm khác: driver nhúng `struct pwm_chip` vào struct riêng, tự đặt `chip->dev` và `chip->npwm` rồi gọi `devm_pwmchip_add()`. Đọc driver cũ sẽ thấy kiểu đó.
- `apply` nhận toàn bộ trạng thái và phải làm cho phần cứng đạt trạng thái đó trong một lần, càng tránh được glitch càng tốt. Nhiều khối PWM có thanh ghi "shadow" chỉ nạp vào bộ đếm ở cuối chu kỳ, driver nên tận dụng để không cắt xung giữa chừng.
- `atomic = true` chỉ đặt khi `apply` thật sự không sleep. Provider nằm sau I2C như PCA9685 phải để `false`.
- Phép nhân `ns × rate` dễ tràn 64 bit, nên dùng `mul_u64_u64_div_u64()` thay vì tự nhân chia.

Phía DT của provider:

```dts
pwm: pwm@48000000 {
    compatible = "vendor,foo-pwm";
    reg = <0x48000000 0x100>;
    clocks = <&pwm_clk>;
    #pwm-cells = <3>;      /* kênh, period mặc định, cờ */
};
```

## 5. Consumer trong kernel

### 5.1. Khai báo trong Device Tree

```dts
#include <dt-bindings/pwm/pwm.h>

backlight {
    compatible = "pwm-backlight";
    pwms = <&ehrpwm1 0 5000000 0>;
    /*       |        |  |       |
             |        |  |       +-- cờ: 0 normal, PWM_POLARITY_INVERTED
             |        |  +---------- period mặc định, 5000000 ns = 200 Hz
             |        +------------- kênh 0 của provider
             +---------------------- phandle tới provider */
    brightness-levels = <0 8 32 64 128 255>;
    default-brightness-level = <4>;
};

motor {
    compatible = "vendor,foo-motor";
    pwms = <&ehrpwm2 0 50000 0>, <&ehrpwm2 1 50000 0>;
    pwm-names = "forward", "reverse";
};
```

Period và cờ trong `pwms` chỉ là giá trị mặc định, consumer đọc chúng qua `pwm_init_state()` rồi có thể đổi.

### 5.2. API

```c
#include <linux/pwm.h>

struct pwm_device *pwm;
struct pwm_state state;
int ret;

pwm = devm_pwm_get(dev, "forward");       /* NULL nếu chỉ có một pwms */
if (IS_ERR(pwm))
    return dev_err_probe(dev, PTR_ERR(pwm), "failed to get pwm\n");

/* điền state từ period và polarity trong DT, duty = 0, enabled = false */
pwm_init_state(pwm, &state);

state.period = 50000;                          /* 20 kHz */
pwm_set_relative_duty_cycle(&state, 30, 100);  /* 30% */
state.enabled = true;

ret = pwm_apply_might_sleep(pwm, &state);
```

| Hàm | Việc |
| --- | --- |
| `devm_pwm_get(dev, con_id)` | xin kênh theo `pwm-names`, tự trả khi driver gỡ |
| `pwm_init_state(pwm, &state)` | dựng state ban đầu từ giá trị DT |
| `pwm_get_state(pwm, &state)` | lấy state đã apply gần nhất |
| `pwm_set_relative_duty_cycle(&state, n, scale)` | đặt duty theo tỉ lệ `n / scale` của period |
| `pwm_apply_might_sleep(pwm, &state)` | áp dụng, có thể sleep |
| `pwm_apply_atomic(pwm, &state)` | áp dụng từ context nguyên tử, chỉ khi provider có `atomic = true` |
| `pwm_disable(pwm)` | tắt kênh |

:::tip Tên hàm qua các phiên bản
`pwm_apply_might_sleep()` có từ 6.8, trước đó tên là `pwm_apply_state()`. Cùng một hàm, tên mới nói rõ là có thể sleep.
:::

:::warning Kênh đã tắt không có mức đầu ra xác định
Khi `enabled = false`, PWM API không bảo đảm chân ra ở mức nào: tuỳ phần cứng có thể giữ mức thấp, mức cao, hoặc mức của lúc tắt. Consumer cần chân ra chắc chắn ở mức không tích cực (ví dụ động cơ phải dừng) thì đặt `duty_cycle = 0` và giữ `enabled = true`, thay vì tắt kênh.
:::

### 5.3. Các consumer có sẵn

| Driver | Compatible | Ánh xạ | User space thấy |
| --- | --- | --- | --- |
| `leds-pwm` | `pwm-leds` | độ sáng LED → duty | `/sys/class/leds/` |
| `pwm_bl` | `pwm-backlight` | mức đèn nền → duty theo bảng | `/sys/class/backlight/` |
| `pwm-fan` | `pwm-fan` | tốc độ quạt → duty, đọc vòng quay qua chân tach | `/sys/class/hwmon/`, thermal cooling device |
| `pwm-beeper` | `pwm-beeper` | tần số âm → period | sự kiện `EV_SND` của input |
| `pwm-regulator` | `pwm-regulator` | điện áp → duty | regulator cho driver khác |
| `pwm-vibrator` | `pwm-vibrator` | cường độ rung → duty | force feedback của input |
| `pwm-ir-tx` | `pwm-ir-tx` | phát mã hồng ngoại | `/dev/lircN` |

Ví dụ quạt điều khiển theo nhiệt độ, không một dòng code:

```dts
fan: pwm-fan {
    compatible = "pwm-fan";
    pwms = <&ehrpwm2 0 40000 0>;           /* 25 kHz, tần số chuẩn của quạt 4 dây */
    cooling-levels = <0 102 170 255>;      /* các mức duty, trên thang 255 */
    #cooling-cells = <2>;
};
```

Thermal zone trỏ tới `&fan` làm cooling device, kernel tự tăng tốc quạt khi nhiệt độ vượt ngưỡng. Xem thêm bài hwmon.

## 6. Giao diện user space

### 6.1. Sysfs

```
/sys/class/pwm/
└── pwmchip0/
    ├── device -> ../../../48302200.pwm     # provider nào
    ├── npwm                                # số kênh
    ├── export                              # ghi số kênh để xin
    ├── unexport
    └── pwm0/                               # xuất hiện sau khi export 0
        ├── period
        ├── duty_cycle
        ├── polarity                        # normal hoặc inversed
        ├── enable
        └── capture                         # chỉ provider có capture
```

```bash
cd /sys/class/pwm/pwmchip0
cat npwm                      # 2

echo 0 > export
cd pwm0

echo 20000000 > period        # 20 ms, tức 50 Hz
echo 1500000  > duty_cycle    # 1.5 ms
echo normal   > polarity
echo 1        > enable

echo 0 > enable
cd .. && echo 0 > unexport
```

:::warning Thứ tự ghi period và duty_cycle
Mỗi lần ghi một file sysfs là một lần `apply` riêng, và core từ chối trạng thái có `duty_cycle > period`. Vì vậy:

- Tăng period: ghi `period` trước, rồi `duty_cycle`.
- Giảm period: ghi `duty_cycle` trước (xuống dưới period mới), rồi `period`.

Lần đầu export, period đang là 0, nên ghi `duty_cycle` trước sẽ báo `Invalid argument`. Đây là lỗi hay gặp nhất khi thử PWM từ shell, và cũng chính là vấn đề trạng thái trung gian mà API `pwm_state` trong kernel tránh được.
:::

Nhiều driver chỉ cho đổi `polarity` khi `enable = 0`.

### 6.2. Tìm đúng pwmchip

Số N trong `pwmchipN` không gắn với tên khối PWM trong datasheet. Trên kernel cũ N là số thứ tự kênh toàn cục của kênh đầu tiên (nên hay thấy `pwmchip0`, `pwmchip2`, `pwmchip4`), trên kernel mới N là số thứ tự chip. Cách chắc chắn là nhìn symlink:

```bash
ls -l /sys/class/pwm/
# pwmchip0 -> ../../devices/platform/ocp/48300000.target-module/48300000.epwmss/48300200.pwm/pwm/pwmchip0
# pwmchip2 -> ../../devices/platform/ocp/48302000.target-module/48302000.epwmss/48302200.pwm/pwm/pwmchip2

# Tìm chip theo địa chỉ thanh ghi
for c in /sys/class/pwm/pwmchip*; do
    readlink -f $c | grep -q 48302200 && echo $c
done
```

### 6.3. Character device

Các kernel 6.1x gần đây thêm `/dev/pwmchipN` với ioctl, cho phép xin kênh và đặt period, duty, phase trong một lệnh thay vì nhiều lần ghi file, đi kèm thư viện `libpwm`. Với hệ thống đang dùng kernel LTS cũ hơn thì sysfs vẫn là giao diện duy nhất.

## 7. Ví dụ thực hành: AM335x trên BeagleBone Black

### 7.1. Các khối PWM của AM335x

AM335x có 3 khối PWMSS, mỗi khối gồm một eHRPWM, một eCAP và một eQEP:

| Khối | Driver | Số kênh | Đặc điểm |
| --- | --- | --- | --- |
| eHRPWM0, 1, 2 | `pwm-tiehrpwm` (`ti,am3352-ehrpwm`) | 2 kênh A, B | hai kênh **chung period**, bộ đếm 16 bit |
| eCAP0, 1, 2 | `pwm-tiecap` (`ti,am3352-ecap`) | 1 | khối capture dùng ở chế độ APWM, bộ đếm 32 bit nên period dài được |

Chân ra trên header của BBB:

| Kênh | Chân | Pad | Mode |
| --- | --- | --- | --- |
| EHRPWM1A | P9_14 | `GPMC_A2` | 6 |
| EHRPWM1B | P9_16 | `GPMC_A3` | 6 |
| EHRPWM2A | P8_19 | `GPMC_AD8` | 4 |
| EHRPWM2B | P8_13 | `GPMC_AD9` | 4 |
| EHRPWM0A | P9_22 | `SPI0_SCLK` | 3 |
| EHRPWM0B | P9_21 | `SPI0_D0` | 3 |
| ECAP0 | P9_42 | `ECAP0_IN_PWM0_OUT` | 0 |

EHRPWM0 dùng chung chân với SPI0, nên nếu cần cả SPI lẫn PWM thì chọn EHRPWM1, EHRPWM2 hoặc ECAP0.

### 7.2. Device Tree

```dts
&am33xx_pinmux {
    ehrpwm1_pins: ehrpwm1-pins {
        pinctrl-single,pins = <
            AM33XX_PADCONF(AM335X_PIN_GPMC_A2, PIN_OUTPUT, MUX_MODE6)   /* P9_14, EHRPWM1A */
            AM33XX_PADCONF(AM335X_PIN_GPMC_A3, PIN_OUTPUT, MUX_MODE6)   /* P9_16, EHRPWM1B */
        >;
    };
};

&epwmss1 {
    status = "okay";           /* bật clock cho cả khối PWMSS1 */
};

&ehrpwm1 {
    status = "okay";
    pinctrl-names = "default";
    pinctrl-0 = <&ehrpwm1_pins>;
};
```

Phải bật cả `epwmss1` (khối cha cấp clock) lẫn `ehrpwm1`. Chỉ bật `ehrpwm1` thì driver không probe được.

### 7.3. Điều khiển servo

Servo RC tiêu chuẩn nhận xung 50 Hz, độ rộng 1 ms là một đầu, 1.5 ms là giữa, 2 ms là đầu kia. Nối dây tín hiệu servo vào P9_14, nguồn servo lấy từ nguồn ngoài 5 V (không lấy từ BBB vì dòng khởi động của servo lớn), nối chung GND.

```bash
#!/bin/sh
# servo.sh <góc 0..180>
CHIP=$(for c in /sys/class/pwm/pwmchip*; do
           readlink -f $c | grep -q 48302200 && echo $c; done)
PWM=$CHIP/pwm0

[ -d $PWM ] || echo 0 > $CHIP/export

ANGLE=${1:-90}
DUTY=$(( 1000000 + ANGLE * 1000000 / 180 ))   # 1 ms tới 2 ms

echo 20000000 > $PWM/period
echo $DUTY    > $PWM/duty_cycle
echo 1        > $PWM/enable
```

```bash
./servo.sh 0
./servo.sh 90
./servo.sh 180
```

### 7.4. Hai kênh chung period

```bash
cd $CHIP
echo 0 > export; echo 1 > export

echo 20000000 > pwm0/period; echo 1500000 > pwm0/duty_cycle; echo 1 > pwm0/enable

# Kênh B cùng khối: period khác sẽ bị từ chối
echo 1000000 > pwm1/period
# -bash: echo: write error: Invalid argument
# dmesg: ehrpwm ... period value conflicts with channel 0

echo 20000000 > pwm1/period    # cùng period thì được
```

Đây là ràng buộc ở mục 3.5 nhìn từ shell. Muốn servo 50 Hz và LED 1 kHz thì đặt chúng ở hai khối khác nhau, ví dụ EHRPWM1A cho servo và EHRPWM2A cho LED.

### 7.5. Điều chỉnh độ sáng LED từ C

```c
#include <stdio.h>
#include <unistd.h>

static void pwm_write(const char *pwm, const char *attr, long val)
{
    char path[128];
    FILE *f;

    snprintf(path, sizeof(path), "%s/%s", pwm, attr);
    f = fopen(path, "w");
    if (!f) {
        perror(path);
        return;
    }
    fprintf(f, "%ld", val);
    fclose(f);
}

int main(void)
{
    const char *pwm = "/sys/class/pwm/pwmchip4/pwm0";   /* EHRPWM2A, tìm theo mục 6.2 */
    const long period = 1000000;                         /* 1 kHz */
    long duty;

    pwm_write(pwm, "period", period);
    pwm_write(pwm, "enable", 1);

    for (;;) {
        for (duty = 0; duty <= period; duty += period / 50) {
            pwm_write(pwm, "duty_cycle", duty);
            usleep(20000);
        }
        for (duty = period; duty >= 0; duty -= period / 50) {
            pwm_write(pwm, "duty_cycle", duty);
            usleep(20000);
        }
    }
}
```

Với LED thật nên dùng `pwm-leds` thay vì tự viết vòng lặp: LED subsystem có trigger `pattern` làm hiệu ứng "thở" trong kernel, không cần process nào.

## 8. Debug

### 8.1. debugfs

```bash
cat /sys/kernel/debug/pwm
# platform/48302200.pwm, 2 PWM devices
#  pwm-0   (sysfs               ): requested enabled period: 20000000 ns duty: 1500000 ns polarity: normal
#  pwm-1   ((null)              ):
#
# platform/48304200.pwm, 2 PWM devices
#  pwm-0   (backlight           ): requested enabled period: 5000000 ns duty: 2500000 ns polarity: normal
```

File này trả lời ngay: kênh nào đang bị ai giữ (`sysfs`, `backlight`...), trạng thái thật là gì. Kênh bị một driver khác giữ thì `export` từ sysfs sẽ trả `Device or resource busy`.

### 8.2. Lỗi thường gặp

| Hiện tượng | Nguyên nhân |
| --- | --- |
| Không có `/sys/class/pwm/pwmchipN` | provider chưa bật trong DT (với AM335x: thiếu `epwmss`), thiếu `CONFIG_PWM_TIEHRPWM` |
| `echo ... > duty_cycle` báo `Invalid argument` | duty lớn hơn period hiện tại, xem mục 6.1 |
| `export` báo `Device or resource busy` | kênh đã có consumer khác, xem debugfs |
| Mọi thứ đặt thành công nhưng chân không có tín hiệu | pinmux chưa chuyển chân về chức năng PWM |
| Period của kênh B bị từ chối | chung period với kênh A cùng khối, mục 3.5 |
| Tần số đo được lệch nhẹ so với yêu cầu | làm tròn xuống theo clock của bộ đếm, mục 3.4, kiểm tra bằng debugfs |
| Servo rung, giật | nguồn servo yếu hoặc chung nguồn với board |
| LED sáng mạnh nhất khi duty bằng 0 | LED nối active-low, đặt polarity `inversed` |

## 9. Tổng kết

### 9.1. Luồng hoạt động

Với `pwm-backlight` trên EHRPWM1A:

1. DT bật `epwmss1`, `ehrpwm1` và mux chân P9_14.
2. Driver `pwm-tiehrpwm` probe, đăng ký `pwm_chip` 2 kênh. Core gọi `get_state` để biết trạng thái bootloader để lại.
3. Driver `pwm_bl` probe, gọi `devm_pwm_get()`. Core đọc `pwms = <&ehrpwm1 0 5000000 0>`, tra ra chip và kênh 0, ghi nhận period mặc định.
4. User space ghi `/sys/class/backlight/.../brightness`, `pwm_bl` tính duty theo bảng `brightness-levels`, dựng `pwm_state` và gọi `pwm_apply_might_sleep()`.
5. Core kiểm tra state hợp lệ rồi gọi `apply()` của provider, provider đổi ns thành số xung clock và ghi thanh ghi.

### 9.2. Checklist

| Việc | Ghi chú |
| --- | --- |
| 1. Chọn khối PWM theo tần số | các kênh cùng khối thường chung period |
| 2. Bật provider và pinmux | với AM335x bật cả `epwmss` |
| 3. Có consumer chung chưa? | `pwm-leds`, `pwm-backlight`, `pwm-fan`, `pwm-beeper`... |
| 4. Consumer dùng `pwm_state` | `pwm_init_state`, sửa, rồi `pwm_apply_might_sleep` |
| 5. Muốn chân về mức không tích cực thì duty = 0 | không dựa vào `enabled = false` |
| 6. Thử từ shell: period trước, duty sau | khi tăng period |
| 7. Provider: làm tròn xuống | bật `CONFIG_PWM_DEBUG` để kiểm tra |
| 8. Provider: cài `get_state` | giữ trạng thái từ bootloader, không glitch lúc boot |
| 9. Đo bằng oscilloscope | xác nhận tần số và duty thật |

## Tham khảo

- `Documentation/driver-api/pwm.rst`: API cho consumer và provider, quy tắc làm tròn.
- `Documentation/devicetree/bindings/pwm/pwm.yaml`: binding chung.
- `drivers/pwm/pwm-tiehrpwm.c`: provider eHRPWM của AM335x.
- `drivers/video/backlight/pwm_bl.c`: consumer tiêu biểu.
