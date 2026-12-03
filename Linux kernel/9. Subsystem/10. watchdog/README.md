# Watchdog Subsystem

## 1. Mở đầu

Watchdog là một bộ đếm ngược trong phần cứng. Nếu không có ai nạp lại giá trị cho nó (gọi là "ping", "kick" hay "feed") trước khi đếm về 0, nó reset cả hệ thống. Mục đích là cứu thiết bị khỏi tình trạng treo khi không có ai ở đó để cắt điện.

Đây là subsystem nhỏ nhất trong chuỗi nhưng gần như bắt buộc với sản phẩm chạy ngoài hiện trường. Một thiết bị đặt trên cột điện mà treo vì một bug xảy ra mỗi ba tháng thì watchdog chính là thứ quyết định nó tự sống lại hay phải cử người tới.

Điểm quan trọng nhất phải hiểu ngay: **watchdog chỉ chứng minh rằng thứ đang ping nó còn sống**. Nó không biết hệ thống có đang làm đúng việc hay không. Kernel còn chạy nhưng ứng dụng chính đã treo thì một script ping vô điều kiện vẫn giữ watchdog yên lặng. Vì vậy chỗ đặt lệnh ping quyết định watchdog có ý nghĩa gì, và đây là chủ đề của mục 9.

### 1.1. Watchdog phần cứng và lockup detector

Kernel có một thứ khác cũng tên là "watchdog": lockup detector, điều khiển qua `/proc/sys/kernel/watchdog`, `softlockup_panic`, `nmi_watchdog`. Đó là cơ chế phần mềm phát hiện CPU bị kẹt trong kernel quá lâu, rồi in cảnh báo hoặc panic. Nó không reset được hệ thống khi cả kernel đã chết. Bài này nói về watchdog phần cứng, thứ nằm ngoài CPU và vẫn hoạt động khi mọi phần mềm đã chết.

Hai thứ bổ sung cho nhau: lockup detector biến một lần treo âm thầm thành panic có log, watchdog phần cứng biến panic hay treo cứng thành một lần reboot.

## 2. Kiến trúc tổng thể

### 2.1. Mô hình

```mermaid
flowchart TD
    APP["User space<br/>systemd, watchdog daemon, busybox watchdog"]
    DEV["/dev/watchdogN<br/>write, ioctl"]
    SYS["/sys/class/watchdog/watchdogN/"]
    CORE["Watchdog core<br/>- một người mở tại một thời điểm<br/>- nowayout, magic close<br/>- tự ping khi phần cứng có timeout ngắn<br/>- tự ping khi bootloader đã bật<br/>- pretimeout governor"]
    DRV["Watchdog driver<br/>omap_wdt, imx2_wdt, gpio_wdt, softdog..."]
    HW["Bộ đếm watchdog<br/>trong SoC, PMIC hoặc chip rời"]
    RST["Reset hệ thống"]

    APP -->|"ping"| DEV
    APP --> SYS
    DEV --> CORE
    SYS --> CORE
    CORE -->|"start(), ping(), stop()"| DRV
    DRV --> HW
    HW -->|"đếm về 0"| RST
```

Watchdog core đứng giữa và làm khá nhiều việc để driver đơn giản và hành vi thống nhất giữa các SoC:

- Chỉ cho một process mở `/dev/watchdogN` tại một thời điểm, process thứ hai nhận `-EBUSY`.
- Thực thi quy tắc nowayout và magic close (mục 3.4).
- Tự ping thay user space trong hai trường hợp: phần cứng có timeout ngắn hơn mức user space muốn, và watchdog đã được bootloader bật từ trước khi user space kịp mở.
- Gọi governor khi có pretimeout.
- Đăng ký watchdog làm cách reboot hệ thống nếu driver hỗ trợ.

### 2.2. Tổ chức mã nguồn

```
linux/
├── drivers/watchdog/
│   ├── watchdog_core.c          # đăng ký, đọc timeout từ DT, restart handler
│   ├── watchdog_dev.c           # /dev/watchdogN, ioctl, sysfs, worker tự ping
│   ├── watchdog_pretimeout.c    # khung pretimeout
│   ├── pretimeout_noop.c        # governor: chỉ in log
│   ├── pretimeout_panic.c       # governor: panic
│   ├── softdog.c                # watchdog thuần phần mềm, dùng để thử
│   ├── gpio_wdt.c               # chip watchdog rời nối GPIO
│   ├── omap_wdt.c               # watchdog của AM335x và các SoC TI
│   └── *_wdt.c
└── include/
    ├── linux/watchdog.h         # watchdog_device, watchdog_ops, API
    └── uapi/linux/watchdog.h    # WDIOC_*, WDIOF_*, struct watchdog_info
```

## 3. Các khái niệm cốt lõi

### 3.1. Thiết bị watchdog

Mỗi watchdog được mô tả bằng `struct watchdog_device`:

```c
struct watchdog_device {
    int id;                              /* N của watchdogN */
    struct device *parent;
    const struct watchdog_info *info;
    const struct watchdog_ops *ops;
    const struct watchdog_governor *gov; /* governor pretimeout */

    unsigned int bootstatus;             /* lý do của lần reset trước */
    unsigned int timeout;                /* giây, giá trị hiện tại */
    unsigned int pretimeout;             /* giây trước timeout thì cảnh báo */
    unsigned int min_timeout;
    unsigned int max_timeout;
    unsigned int min_hw_heartbeat_ms;    /* khoảng cách tối thiểu giữa hai lần ping */
    unsigned int max_hw_heartbeat_ms;    /* timeout tối đa của phần cứng, ms */

    unsigned long status;                /* WDOG_ACTIVE, WDOG_HW_RUNNING, WDOG_NO_WAY_OUT... */
    ...
};
```

Ba nhóm trường về thời gian dễ nhầm:

| Trường | Ý nghĩa |
| --- | --- |
| `timeout` | khoảng thời gian user space được phép im lặng trước khi hệ thống bị reset. Đây là thứ user space đặt |
| `min_timeout`, `max_timeout` | khoảng giá trị `timeout` mà driver chấp nhận |
| `max_hw_heartbeat_ms` | khả năng thật của bộ đếm phần cứng. Nếu nhỏ hơn `timeout`, core tự ping phần cứng ở giữa để giả lập timeout dài hơn |
| `min_hw_heartbeat_ms` | một số phần cứng không chịu ping quá dày, core tự giãn ra |

Ví dụ: phần cứng chỉ đếm được tối đa 2 giây, user space muốn timeout 60 giây. Driver đặt `max_hw_heartbeat_ms = 2000` và `max_timeout = 3600`. Core ping phần cứng mỗi khoảng 1 giây, và chỉ ngừng ping khi user space im lặng quá 60 giây. User space không biết gì về giới hạn 2 giây.

### 3.2. Các thao tác driver cung cấp

Driver cung cấp các thao tác với phần cứng qua `struct watchdog_ops`:

```c
struct watchdog_ops {
    struct module *owner;
    int (*start)(struct watchdog_device *wdd);          /* bắt buộc */
    int (*stop)(struct watchdog_device *wdd);
    int (*ping)(struct watchdog_device *wdd);
    unsigned int (*status)(struct watchdog_device *wdd);
    int (*set_timeout)(struct watchdog_device *wdd, unsigned int timeout);
    int (*set_pretimeout)(struct watchdog_device *wdd, unsigned int timeout);
    unsigned int (*get_timeleft)(struct watchdog_device *wdd);
    int (*restart)(struct watchdog_device *wdd, unsigned long action, void *data);
    long (*ioctl)(struct watchdog_device *wdd, unsigned int cmd, unsigned long arg);
};
```

| Callback | Ý nghĩa |
| --- | --- |
| `start` | bắt đầu đếm. Bắt buộc |
| `stop` | dừng đếm. Không có callback này nghĩa là phần cứng không dừng được một khi đã chạy |
| `ping` | nạp lại bộ đếm. Không có thì core gọi `start` thay thế |
| `set_timeout` | đổi timeout. Driver phải cập nhật `wdd->timeout` thành giá trị thực tế đã đặt |
| `get_timeleft` | trả về số giây còn lại trước khi reset. User space đọc giá trị này qua file `timeleft` trong sysfs |
| `restart` | dùng watchdog để reboot ngay lập tức, cho lệnh `reboot` |

### 3.3. Thông tin nhận dạng và năng lực

Driver khai báo tên và năng lực của watchdog trong `struct watchdog_info`:

```c
static const struct watchdog_info foo_info = {
    .options  = WDIOF_SETTIMEOUT | WDIOF_KEEPALIVEPING | WDIOF_MAGICCLOSE,
    .identity = "foo watchdog",
};
```

`options` khai báo năng lực cho user space qua ioctl `WDIOC_GETSUPPORT`:

| Cờ | Ý nghĩa |
| --- | --- |
| `WDIOF_KEEPALIVEPING` | hỗ trợ ping qua ioctl `WDIOC_KEEPALIVE` |
| `WDIOF_SETTIMEOUT` | đổi được timeout |
| `WDIOF_MAGICCLOSE` | hỗ trợ magic close |
| `WDIOF_PRETIMEOUT` | có pretimeout |
| `WDIOF_CARDRESET` | dùng trong `bootstatus`: lần reset trước do watchdog |
| `WDIOF_OVERHEAT`, `WDIOF_POWERUNDER`... | dùng trong `bootstatus`: các lý do reset khác |
| `WDIOF_ALARMONLY` | chỉ báo động, không reset được |

### 3.4. nowayout và magic close

Hai cơ chế này trả lời câu hỏi: khi process đang ping đóng `/dev/watchdog`, watchdog nên dừng hay tiếp tục đếm?

| Tình huống | Không nowayout | Có nowayout |
| --- | --- | --- |
| Ghi ký tự `V` rồi đóng file (magic close) | watchdog dừng | vẫn đếm, sẽ reset |
| Đóng file không ghi `V` (process chết, bị kill) | vẫn đếm, in `watchdog did not stop!` | vẫn đếm |
| Ghi `V` khi driver không có `WDIOF_MAGICCLOSE` | đóng file là dừng | vẫn đếm |

Magic close tồn tại để một process bị kill không vô tình tắt lớp bảo vệ: chỉ process "chủ ý" dừng mới ghi `V` trước khi đóng. Nowayout còn chặt hơn: một khi đã bắt đầu, không có cách nào dừng ngoài reboot. Sản phẩm thật nên bật nowayout để một lệnh gõ nhầm hay một bug trong daemon cũng không tắt được watchdog.

Nowayout bật bằng `CONFIG_WATCHDOG_NOWAYOUT=y`, bằng tham số module `nowayout=1` của từng driver, hoặc ghi `1` vào file `nowayout` trong sysfs (chỉ bật được, không tắt được).

### 3.5. Trạng thái của watchdog

| Cờ trong `status` | Ý nghĩa |
| --- | --- |
| `WDOG_ACTIVE` | user space đang giữ và chịu trách nhiệm ping |
| `WDOG_HW_RUNNING` | bộ đếm phần cứng đang chạy, dù user space có mở hay không |
| `WDOG_NO_WAY_OUT` | nowayout đã bật |
| `WDOG_STOP_ON_REBOOT` | dừng watchdog khi reboot có trật tự |
| `WDOG_STOP_ON_UNREGISTER` | dừng watchdog khi gỡ driver |

Khác biệt giữa `ACTIVE` và `HW_RUNNING` là chìa khoá cho mục 8: phần cứng có thể đang chạy (bootloader đã bật) trước khi user space nhận trách nhiệm. Trong khoảng đó core tự ping thay.

## 4. Viết watchdog driver

Ví dụ watchdog giả định trong SoC: bộ đếm 16 bit chạy ở 1 kHz (tức tối đa khoảng 65 giây), có thanh ghi lý do reset, và có thể ra lệnh reset ngay.

```c
#include <linux/delay.h>
#include <linux/io.h>
#include <linux/module.h>
#include <linux/platform_device.h>
#include <linux/watchdog.h>

#define FOO_WDT_CTRL        0x00
#define FOO_WDT_LOAD        0x04
#define FOO_WDT_KICK        0x08
#define FOO_WDT_COUNT       0x0c
#define FOO_WDT_RSTSRC      0x10
#define FOO_CTRL_EN         BIT(0)
#define FOO_CTRL_RESET_NOW  BIT(31)
#define FOO_KICK_MAGIC      0x5555aaaa
#define FOO_RSTSRC_WDT      BIT(1)
#define FOO_TICKS_PER_SEC   1000
#define FOO_MAX_TICKS       0xffff

static bool nowayout = WATCHDOG_NOWAYOUT;
module_param(nowayout, bool, 0);
MODULE_PARM_DESC(nowayout, "Watchdog cannot be stopped once started");

struct foo_wdt {
    struct watchdog_device wdd;
    void __iomem *base;
};

static int foo_wdt_ping(struct watchdog_device *wdd)
{
    struct foo_wdt *w = watchdog_get_drvdata(wdd);

    writel(FOO_KICK_MAGIC, w->base + FOO_WDT_KICK);
    return 0;
}

static int foo_wdt_set_timeout(struct watchdog_device *wdd, unsigned int t)
{
    struct foo_wdt *w = watchdog_get_drvdata(wdd);
    unsigned int hw_t = min(t, wdd->max_hw_heartbeat_ms / 1000);

    /* t có thể lớn hơn khả năng phần cứng: nạp mức tối đa, core tự ping ở giữa */
    writel(hw_t * FOO_TICKS_PER_SEC, w->base + FOO_WDT_LOAD);
    wdd->timeout = t;                     /* giá trị user space thấy */
    return foo_wdt_ping(wdd);             /* áp dụng ngay */
}

static int foo_wdt_start(struct watchdog_device *wdd)
{
    struct foo_wdt *w = watchdog_get_drvdata(wdd);

    foo_wdt_set_timeout(wdd, wdd->timeout);
    writel(FOO_CTRL_EN, w->base + FOO_WDT_CTRL);
    return 0;
}

static int foo_wdt_stop(struct watchdog_device *wdd)
{
    struct foo_wdt *w = watchdog_get_drvdata(wdd);

    writel(0, w->base + FOO_WDT_CTRL);
    return 0;
}

static unsigned int foo_wdt_get_timeleft(struct watchdog_device *wdd)
{
    struct foo_wdt *w = watchdog_get_drvdata(wdd);

    return readl(w->base + FOO_WDT_COUNT) / FOO_TICKS_PER_SEC;
}

static int foo_wdt_restart(struct watchdog_device *wdd,
                           unsigned long action, void *data)
{
    struct foo_wdt *w = watchdog_get_drvdata(wdd);

    writel(FOO_CTRL_EN | FOO_CTRL_RESET_NOW, w->base + FOO_WDT_CTRL);
    mdelay(1000);                         /* chờ phần cứng reset */
    return 0;
}

static const struct watchdog_info foo_wdt_info = {
    .options  = WDIOF_SETTIMEOUT | WDIOF_KEEPALIVEPING | WDIOF_MAGICCLOSE,
    .identity = "foo watchdog",
};

static const struct watchdog_ops foo_wdt_ops = {
    .owner        = THIS_MODULE,
    .start        = foo_wdt_start,
    .stop         = foo_wdt_stop,
    .ping         = foo_wdt_ping,
    .set_timeout  = foo_wdt_set_timeout,
    .get_timeleft = foo_wdt_get_timeleft,
    .restart      = foo_wdt_restart,
};

static int foo_wdt_probe(struct platform_device *pdev)
{
    struct device *dev = &pdev->dev;
    struct watchdog_device *wdd;
    struct foo_wdt *w;

    w = devm_kzalloc(dev, sizeof(*w), GFP_KERNEL);
    if (!w)
        return -ENOMEM;

    w->base = devm_platform_ioremap_resource(pdev, 0);
    if (IS_ERR(w->base))
        return PTR_ERR(w->base);

    wdd = &w->wdd;
    wdd->info        = &foo_wdt_info;
    wdd->ops         = &foo_wdt_ops;
    wdd->parent      = dev;
    wdd->min_timeout = 1;
    wdd->max_timeout = 3600;                          /* user space được đặt tới 1 giờ */
    wdd->max_hw_heartbeat_ms = FOO_MAX_TICKS * 1000 / FOO_TICKS_PER_SEC;
    wdd->timeout     = 30;                            /* mặc định */
    watchdog_set_drvdata(wdd, w);

    /* timeout-sec trong DT, hoặc tham số module, ghi đè mặc định */
    watchdog_init_timeout(wdd, 0, dev);
    watchdog_set_nowayout(wdd, nowayout);
    watchdog_stop_on_reboot(wdd);
    watchdog_set_restart_priority(wdd, 128);          /* dùng làm cách reboot chuẩn */

    /* lần reset trước có phải do watchdog? */
    if (readl(w->base + FOO_WDT_RSTSRC) & FOO_RSTSRC_WDT)
        wdd->bootstatus = WDIOF_CARDRESET;

    /* bootloader đã bật watchdog: báo core để core ping tới khi user space nhận */
    if (readl(w->base + FOO_WDT_CTRL) & FOO_CTRL_EN) {
        foo_wdt_set_timeout(wdd, wdd->timeout);
        set_bit(WDOG_HW_RUNNING, &wdd->status);
    }

    return devm_watchdog_register_device(dev, wdd);
}
```

Những điểm cần chú ý:

- **`max_hw_heartbeat_ms`** tách khả năng phần cứng ra khỏi lời hứa với user space. Driver không cần tự tạo timer ping.
- **`WDOG_HW_RUNNING`** phải được đặt khi phát hiện watchdog đã chạy từ trước. Thiếu bước này, hệ thống reset giữa lúc boot vì không ai ping trong khoảng từ khi driver probe tới khi user space mở `/dev/watchdog`.
- **`bootstatus`** đọc từ thanh ghi lý do reset của SoC. User space dựa vào nó để biết thiết bị vừa tự cứu mình. Driver không đọc được thông tin này thì để 0.
- **`watchdog_stop_on_reboot()`** dừng watchdog khi reboot có trật tự, tránh reset giữa chừng nếu quá trình tắt chậm. Ngược lại, nếu muốn watchdog bảo vệ cả quá trình reboot (systemd `RebootWatchdogSec`), đừng gọi hàm này.
- **`restart`** cùng độ ưu tiên 128 làm watchdog thành cách reboot mặc định. Rất nhiều SoC ARM reboot bằng chính watchdog vì không có thanh ghi reset riêng.

## 5. Device Tree

Watchdog trong SoC thường đã có node sẵn, chỉ cần bật và đặt timeout:

```dts
&wdt2 {
    status = "okay";
    timeout-sec = <30>;
};
```

Với chip watchdog rời nối qua GPIO, ví dụ TPS3823 hay MAX6369, kernel có `gpio-wdt`:

```dts
watchdog {
    compatible = "linux,wdt-gpio";
    gpios = <&gpio1 15 GPIO_ACTIVE_HIGH>;
    hw_algo = "toggle";           /* đảo mức chân mỗi lần ping; "level" cho chip bật bằng mức */
    hw_margin_ms = <1600>;        /* timeout phần cứng của chip */
    always-running;               /* chip không dừng được, core phải ping từ lúc probe */
};
```

Chip rời có ưu điểm lớn: hoàn toàn độc lập với SoC, nên cứu được cả những trường hợp watchdog nội bị firmware tắt nhầm hay khối clock của SoC bị treo.

## 6. Giao diện user space

### 6.1. Character device

```bash
ls -l /dev/watchdog*
# crw------- 1 root root  10, 130 /dev/watchdog
# crw------- 1 root root 248,   0 /dev/watchdog0
```

`/dev/watchdog` là tên cũ, luôn trỏ tới watchdog đăng ký đầu tiên. `/dev/watchdogN` là tên theo từng thiết bị. Hệ thống có nhiều watchdog (nội và rời) thì dùng tên có số.

Quy tắc dùng:

1. `open()` là bắt đầu đếm. Từ lúc này phải ping định kỳ.
2. Mỗi lần `write()` bất kỳ dữ liệu nào là một lần ping. `ioctl(WDIOC_KEEPALIVE)` cũng vậy.
3. Muốn dừng: ghi `V` rồi `close()` (nếu không nowayout).
4. Chỉ một process mở được tại một thời điểm.

```bash
# Thử nhanh từ shell: mở là bắt đầu đếm, đóng mà không ghi V thì vẫn đếm
echo 1 > /dev/watchdog
# dmesg: watchdog: watchdog0: watchdog did not stop!
# sau timeout giây, hệ thống reset

# Dừng đúng cách
echo V > /dev/watchdog
```

### 6.2. ioctl

| ioctl | Việc |
| --- | --- |
| `WDIOC_GETSUPPORT` | lấy `struct watchdog_info`: options, identity |
| `WDIOC_GETSTATUS`, `WDIOC_GETBOOTSTATUS` | trạng thái hiện tại, lý do lần reset trước |
| `WDIOC_KEEPALIVE` | ping |
| `WDIOC_SETTIMEOUT`, `WDIOC_GETTIMEOUT` | đặt và đọc timeout, giây |
| `WDIOC_SETPRETIMEOUT`, `WDIOC_GETPRETIMEOUT` | đặt và đọc pretimeout |
| `WDIOC_GETTIMELEFT` | số giây còn lại |
| `WDIOC_SETOPTIONS` | `WDIOS_DISABLECARD` dừng, `WDIOS_ENABLECARD` chạy |

`WDIOC_SETTIMEOUT` trả lại giá trị thật sự được đặt qua chính đối số, vì driver có thể làm tròn. Luôn đọc lại sau khi đặt.

### 6.3. Daemon ping viết bằng C

```c
#include <fcntl.h>
#include <linux/watchdog.h>
#include <stdio.h>
#include <sys/ioctl.h>
#include <unistd.h>

static int app_is_healthy(void)
{
    /* kiểm tra thật: ứng dụng chính còn phản hồi, hàng đợi không kẹt,
       vòng xử lý chính đã chạy trong N giây gần đây... */
    return 1;
}

int main(void)
{
    struct watchdog_info info;
    int fd, timeout = 30, boot;

    fd = open("/dev/watchdog0", O_WRONLY);
    if (fd < 0) {
        perror("open");              /* EBUSY nếu systemd đã giữ */
        return 1;
    }

    ioctl(fd, WDIOC_GETSUPPORT, &info);
    ioctl(fd, WDIOC_GETBOOTSTATUS, &boot);
    printf("%s, last reset %s watchdog\n", info.identity,
           (boot & WDIOF_CARDRESET) ? "by" : "not by");

    ioctl(fd, WDIOC_SETTIMEOUT, &timeout);
    printf("timeout = %d s\n", timeout);   /* giá trị thật đã đặt */

    for (;;) {
        if (app_is_healthy())
            ioctl(fd, WDIOC_KEEPALIVE, 0);
        /* không khoẻ: ngừng ping, để watchdog reset */
        sleep(timeout / 3);
    }
}
```

Nhịp ping nên khoảng một phần ba tới một nửa timeout, đủ dư cho lúc hệ thống bận mà không làm watchdog phản ứng quá chậm.

### 6.4. Sysfs

```
/sys/class/watchdog/watchdog0/
├── identity        # tên driver
├── state           # active hoặc inactive
├── status          # bitmask trạng thái
├── bootstatus      # lý do lần reset trước, theo WDIOF_*
├── timeout         # giây
├── min_timeout, max_timeout
├── timeleft        # nếu driver có get_timeleft
├── nowayout        # ghi 1 để bật, không tắt lại được
├── pretimeout
├── pretimeout_governor
└── pretimeout_available_governors
```

`bootstatus` rất hữu ích: thiết bị đọc nó lúc khởi động để ghi lại số lần tự phục hồi, gửi về server, thay vì âm thầm bỏ qua. Một thiết bị reset bởi watchdog mỗi đêm là dấu hiệu của bug cần sửa, không phải dấu hiệu watchdog đang làm tốt việc.

## 7. Pretimeout

Khi watchdog reset, mọi thông tin về lý do treo đều mất. Pretimeout cho một cơ hội cuối: phần cứng báo ngắt trước khi reset một khoảng thời gian, kernel ghi log hoặc panic có trật tự (để kdump hay pstore lưu lại call trace), rồi mới để watchdog reset.

```bash
cd /sys/class/watchdog/watchdog0
cat pretimeout_available_governors    # noop panic
echo panic > pretimeout_governor
echo 5 > pretimeout                   # cảnh báo 5 giây trước khi reset
```

| Governor | Làm gì khi pretimeout |
| --- | --- |
| `noop` | in một dòng log |
| `panic` | gọi `panic()`: in call trace, kích kdump hoặc pstore nếu được cấu hình |

Phía driver: khai báo `WDIOF_PRETIMEOUT` trong `options`, cài `set_pretimeout`, và trong handler ngắt pretimeout gọi `watchdog_notify_pretimeout(wdd)`. Chỉ phần cứng có ngắt cảnh báo sớm mới làm được. Kết hợp với pstore (ramoops), log của lần treo sẽ còn lại sau khi reboot trong `/sys/fs/pstore/`.

## 8. Bàn giao từ bootloader

Khoảng thời gian nguy hiểm nhất là lúc boot: kernel giải nén, mount rootfs, fsck chạy lâu, systemd khởi động hàng trăm service. Treo trong khoảng này thì không ai ping, nhưng cũng chưa ai bật watchdog.

Giải pháp là để bootloader bật watchdog từ sớm, rồi kernel và user space lần lượt nhận lại:

```
U-Boot bật watchdog, ping trong lúc chạy
   │
   ▼
Kernel boot. Driver probe, thấy phần cứng đang chạy, đặt WDOG_HW_RUNNING
   │   core tự ping (watchdog.handle_boot_enabled=1, mặc định)
   ▼
User space mở /dev/watchdog (systemd), core ngừng tự ping
   │   từ đây user space chịu trách nhiệm
   ▼
```

| Tham số kernel | Ý nghĩa |
| --- | --- |
| `watchdog.handle_boot_enabled=1` | core tự ping watchdog đã chạy từ bootloader. Đặt 0 để không ping, khi đó user space phải mở kịp trong timeout |
| `watchdog.open_timeout=<giây>` | core chỉ tự ping tối đa chừng này giây. Quá hạn mà user space chưa mở thì để watchdog reset. 0 là ping mãi |

`open_timeout` là thiết lập đáng làm với sản phẩm: nó bảo đảm hệ thống bị reset nếu boot kẹt ở đâu đó trước khi tới user space, ví dụ kernel không mount được rootfs và đứng chờ mãi. Đặt nó bằng thời gian boot bình thường nhân hai là hợp lý.

Phía U-Boot, bật bằng `CONFIG_WDT` cùng driver watchdog tương ứng, và `CONFIG_WATCHDOG_AUTOSTART`. Lệnh `wdt` trong U-Boot cho phép kiểm tra thủ công.

## 9. Thiết kế: ping ở đâu cho có ý nghĩa

### 9.1. Chuỗi giám sát

Ping vô điều kiện từ một script chỉ phát hiện được kernel chết. Cách làm đúng là xây một chuỗi, mỗi tầng giám sát tầng dưới:

```
Watchdog phần cứng
      ▲  ping, nếu PID 1 còn chạy
systemd (PID 1)                  RuntimeWatchdogSec
      ▲  sd_notify("WATCHDOG=1"), nếu service còn khoẻ
Service quan trọng               WatchdogSec trong unit file
      ▲  chỉ notify khi vòng xử lý chính thật sự chạy
Logic ứng dụng
```

- Service treo: systemd không nhận được notify, kill và khởi động lại service. Không cần reset cả hệ thống.
- Service liên tục chết: `StartLimitBurst` vượt ngưỡng, systemd reboot có trật tự.
- systemd hoặc kernel treo: không ai ping phần cứng, watchdog reset.

### 9.2. Cấu hình systemd

```ini
# /etc/systemd/system.conf
[Manager]
RuntimeWatchdogSec=30         # systemd giữ /dev/watchdog0, ping mỗi 15 giây
RebootWatchdogSec=10min       # nếu quá trình reboot kẹt quá 10 phút thì reset cứng
WatchdogDevice=/dev/watchdog0
```

```ini
# /etc/systemd/system/myapp.service
[Service]
ExecStart=/usr/bin/myapp
Type=notify
WatchdogSec=20s               # myapp phải notify ít nhất mỗi 20 giây
Restart=on-failure            # hết hạn watchdog cũng tính là failure

[Unit]
StartLimitIntervalSec=10min
StartLimitBurst=5
StartLimitAction=reboot       # chết 5 lần trong 10 phút thì reboot
```

Trong ứng dụng, gọi notify ngay trong vòng xử lý chính, không đặt trong một thread riêng chỉ để ping:

```c
#include <systemd/sd-daemon.h>

for (;;) {
    process_next_job();               /* nếu kẹt ở đây, notify không được gọi */
    sd_notify(0, "WATCHDOG=1");
}
```

Biến môi trường `WATCHDOG_USEC` cho ứng dụng biết chu kỳ, nên ping với nhịp bằng một nửa giá trị đó.

### 9.3. Hệ thống không có systemd

| Công cụ | Cách dùng |
| --- | --- |
| busybox `watchdog` | `watchdog -T 30 -t 10 /dev/watchdog0`: timeout 30 giây, ping mỗi 10 giây. Chỉ chứng minh kernel còn sống |
| Gói `watchdog` (watchdogd) | `/etc/watchdog.conf` cho phép kiểm tra tải, bộ nhớ trống, file còn được cập nhật, ping một địa chỉ mạng, chạy script test. Ngừng ping khi một kiểm tra thất bại |

### 9.4. Watchdog và cập nhật firmware

Watchdog là mắt xích cuối của cơ chế cập nhật A/B an toàn:

1. Bản cập nhật được ghi vào slot B, bootloader chuyển sang boot slot B và tăng `bootcount`.
2. Bản mới có lỗi làm hệ thống treo lúc boot, watchdog reset.
3. Mỗi lần reset, `bootcount` tăng. Vượt `bootlimit` thì U-Boot chạy `altbootcmd`, quay về slot A.
4. Nếu bản mới boot tốt, user space xác nhận bằng cách đặt lại `bootcount = 0`.

Không có watchdog, bước 2 sẽ là một thiết bị treo vĩnh viễn. RAUC, SWUpdate và Mender đều dựa trên chuỗi này.

## 10. Ví dụ thực hành: BeagleBone Black

### 10.1. Watchdog của AM335x

AM335x có watchdog WDT1, driver `omap_wdt` (compatible `ti,omap3-wdt`). Watchdog này được bật sẵn sau reset, và U-Boot SPL thường tắt nó đi trong lúc khởi động trừ khi được cấu hình giữ lại.

```bash
ls /dev/watchdog*
cat /sys/class/watchdog/watchdog0/identity      # OMAP Watchdog
cat /sys/class/watchdog/watchdog0/timeout
cat /sys/class/watchdog/watchdog0/state
cat /sys/class/watchdog/watchdog0/bootstatus
```

Trên một số cấu hình DT, `omap_wdt` không đọc được lý do reset từ khối PRM của SoC, nên `bootstatus` có thể luôn là 0 dù vừa bị watchdog reset. Khi đó cách chắc chắn là đọc thanh ghi `PRM_RSTST` trực tiếp hoặc dựa vào log của bootloader.

### 10.2. Kiểm tra watchdog có thật sự reset

```bash
# 1. Cho systemd giữ watchdog
sed -i 's/^#\?RuntimeWatchdogSec=.*/RuntimeWatchdogSec=20/' /etc/systemd/system.conf
systemctl daemon-reexec
cat /sys/class/watchdog/watchdog0/state     # active

# 2. Không cho kernel tự reboot sau panic, để chỉ watchdog cứu được
sysctl -w kernel.panic=0

# 3. Làm kernel chết
echo 1 > /proc/sys/kernel/sysrq
echo c > /proc/sysrq-trigger
# console in Oops/panic rồi đứng im
# khoảng 20 giây sau, board tự reset
```

Thử thêm trường hợp treo trong user space thay vì kernel panic, ví dụ dừng PID 1 không làm được, nhưng có thể chạy một vòng lặp vô hạn ở độ ưu tiên real-time cao nhất trên CPU duy nhất của AM335x để systemd không còn được chạy:

```bash
# Mặc định kernel chừa 5% CPU cho task thường dù có task real-time chiếm CPU,
# nên phải tắt cơ chế này thì systemd mới thật sự bị đói
echo -1 > /proc/sys/kernel/sched_rt_runtime_us
chrt -f 99 sh -c 'while :; do :; done'
# systemd không ping được, watchdog reset sau 20 giây
```

Test này quan trọng hơn test panic, vì nó cho thấy watchdog cứu được cả trường hợp kernel còn sống nhưng user space bị đói CPU.

### 10.3. Thử khi chưa có phần cứng: softdog

```bash
modprobe softdog soft_margin=10
ls /dev/watchdog*
```

`softdog` là watchdog thuần phần mềm, dùng hrtimer trong kernel. Nó đủ để thử daemon ping và cấu hình systemd, nhưng không cứu được trường hợp kernel treo cứng với ngắt bị tắt, vì chính timer của nó cũng không chạy. Sản phẩm thật luôn dùng watchdog phần cứng.

## 11. Debug

| Hiện tượng | Nguyên nhân |
| --- | --- |
| Không có `/dev/watchdog` | driver chưa bật trong DT hoặc kernel config, thiếu `CONFIG_WATCHDOG` |
| `open` báo `Device or resource busy` | process khác đang giữ, thường là systemd với `RuntimeWatchdogSec` |
| Hệ thống reset giữa lúc boot | bootloader bật watchdog nhưng driver không đặt `WDOG_HW_RUNNING`, hoặc `handle_boot_enabled=0`, hoặc `open_timeout` quá ngắn |
| Reset ngay sau khi daemon ping bị kill | đúng thiết kế: không ghi `V` trước khi đóng |
| Không dừng được watchdog | nowayout đang bật, hoặc phần cứng không có `stop` |
| Reset trong lúc reboot chậm | watchdog vẫn chạy khi tắt máy, tăng `RebootWatchdogSec` hoặc dùng `watchdog_stop_on_reboot` |
| Treo nhưng không reset | còn một thứ đang ping vô điều kiện (core tự ping với `open_timeout=0`, script cũ), hoặc chỉ dùng softdog |
| `bootstatus` luôn bằng 0 | driver không đọc được thanh ghi lý do reset |

```bash
dmesg | grep -i watchdog
cat /sys/class/watchdog/watchdog0/timeleft      # đang giảm và được nạp lại?
fuser -v /dev/watchdog0                          # ai đang giữ
```

## 12. Tổng kết

### 12.1. Luồng hoạt động

1. DT bật node watchdog, driver probe, đọc `timeout-sec`, kiểm tra bootloader đã bật chưa, đọc lý do reset vào `bootstatus`, đăng ký với core.
2. Nếu phần cứng đang chạy, core tự ping trong khi chờ user space.
3. systemd mở `/dev/watchdog0`, đặt timeout bằng `WDIOC_SETTIMEOUT`, core chuyển trạng thái sang `ACTIVE` và ngừng tự ping.
4. systemd ping định kỳ bằng `WDIOC_KEEPALIVE`, core gọi `ping` của driver (hoặc tự ping phần cứng dày hơn nếu `max_hw_heartbeat_ms` nhỏ).
5. Hệ thống treo, không còn ping, bộ đếm phần cứng về 0, SoC reset.
6. Lần boot sau, driver đọc thấy lý do reset là watchdog và báo qua `bootstatus`.

### 12.2. Checklist

| Việc | Ghi chú |
| --- | --- |
| 1. Bật watchdog phần cứng | không dùng softdog cho sản phẩm |
| 2. Bật nowayout | `CONFIG_WATCHDOG_NOWAYOUT=y` hoặc tham số module |
| 3. Bootloader bật watchdog sớm | bảo vệ cả quá trình boot |
| 4. Đặt `watchdog.open_timeout` | reset nếu boot không tới được user space |
| 5. systemd giữ watchdog | `RuntimeWatchdogSec`, `RebootWatchdogSec` |
| 6. Service quan trọng có `WatchdogSec` | notify từ vòng xử lý chính |
| 7. Đọc `bootstatus` lúc khởi động | ghi lại và báo về server |
| 8. Cân nhắc pretimeout và pstore | giữ lại log của lần treo |
| 9. Thử cả kernel panic lẫn user space đói CPU | chắc chắn watchdog thật sự reset |
| 10. Gắn với cơ chế cập nhật A/B | bootcount và rollback |

## Tham khảo

- `Documentation/watchdog/watchdog-api.rst`: giao diện user space.
- `Documentation/watchdog/watchdog-kernel-api.rst`: API cho driver, ý nghĩa các trường thời gian.
- `Documentation/watchdog/watchdog-parameters.rst`: tham số module của từng driver.
- `man systemd-system.conf`, `man systemd.service` phần `WatchdogSec`.
- `drivers/watchdog/omap_wdt.c`, `drivers/watchdog/gpio_wdt.c`.
