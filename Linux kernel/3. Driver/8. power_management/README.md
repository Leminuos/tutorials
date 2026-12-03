# Clock, Regulator, Reset và Power Management

Bài [Platform Driver](../7.%20platform_driver/README.md) đã lấy được hai thứ cơ bản từ Device Tree là vùng thanh ghi và số IRQ. Nhưng với phần lớn ngoại vi thật, ghi vào thanh ghi ngay lúc đó sẽ không có tác dụng, hoặc tệ hơn là làm CPU treo. Thiết bị còn cần có nguồn, có xung nhịp và được deassert tín hiệu reset.

Bài này nói về ba framework lo phần đó, cộng với câu hỏi ngược lại: khi không dùng thì tắt những gì để tiết kiệm pin. Cả ba framework đều theo mô hình provider và consumer của Device Tree, driver luôn ở vai consumer.

## 1. Thứ tự bật một thiết bị

Trên MCU, bật một ngoại vi thường chỉ là ghi một bit vào thanh ghi clock enable. Trên SoC chạy Linux, một ngoại vi có thể phụ thuộc vào nhiều thứ nằm ngoài nó:

```
+-----------------------+
|   LDO/DC-DC (PMIC)    |  cấp điện cho khối IP
+-----------------------+
            |
            v
+-----------------------+
|   Clock (PLL, gate)   |  cấp xung nhịp
+-----------------------+
            |
            v
+-----------------------+
|   Reset line          |  giữ khối IP ở trạng thái reset
+-----------------------+
            |
            v
+-----------------------+
|   Thanh ghi của IP    |  chỉ truy cập được khi ba thứ trên đã xong
+-----------------------+
```

Thứ tự bật gần như luôn là: nguồn, clock, deassert reset rồi mới cấu hình thanh ghi. Thứ tự tắt thì ngược lại.

Lý do thứ tự này quan trọng vì trên nhiều SoC, đọc hay ghi thanh ghi của một khối IP chưa được cấp clock không trả về dữ liệu rác mà gây lỗi bus, biểu hiện là `imprecise external abort` hoặc hệ thống treo cứng. Đây là một trong những lỗi khó tìm nhất với người mới vì code trông hoàn toàn hợp lý.

Khung `probe()` cho một thiết bị cần cả ba tài nguyên:

```c
static int my_probe(struct platform_device *pdev)
{
    struct device *dev = &pdev->dev;
    struct my_data *d;
    int ret;

    d = devm_kzalloc(dev, sizeof(*d), GFP_KERNEL);
    if (!d)
        return -ENOMEM;

    d->base = devm_platform_ioremap_resource(pdev, 0);
    if (IS_ERR(d->base))
        return PTR_ERR(d->base);

    /* 1. Power */
    d->vdd = devm_regulator_get(dev, "vdd");
    if (IS_ERR(d->vdd))
        return dev_err_probe(dev, PTR_ERR(d->vdd), "failed to get vdd supply\n");

    ret = regulator_enable(d->vdd);
    if (ret)
        return ret;

    /* 2. Clock */
    d->clk = devm_clk_get(dev, NULL);
    if (IS_ERR(d->clk))
        return dev_err_probe(dev, PTR_ERR(d->clk), "failed to get clock\n");

    ret = clk_prepare_enable(d->clk);
    if (ret)
        return ret;

    /* 3. Deassert tín hiệu reset */
    d->rst = devm_reset_control_get_optional_exclusive(dev, NULL);
    if (IS_ERR(d->rst))
        return PTR_ERR(d->rst);

    reset_control_deassert(d->rst);
    usleep_range(100, 200);        /* chờ theo datasheet */

    /* 4. Tới đây mới được ghi thanh ghi */
    writel(0, d->base + CTRL_REG);

    platform_set_drvdata(pdev, d);
    return 0;
}
```

Đoạn trên đúng về thứ tự nhưng chưa hoàn chỉnh. Các hàm `devm_` chỉ tự trả lại tài nguyên chứ không tự tắt, nên nếu bước clock lỗi thì regulator đã bật sẽ vẫn còn bật. Mục 2.2 và 3.2 có cách viết gọn hơn để tránh hẳn chuyện này.

## 2. Clock framework

### 2.1. Mô hình

Clock trong SoC là một cây. Gốc là bộ dao động thạch anh, qua PLL để nhân tần, qua các bộ chia và mux, cuối cùng tới một cổng gate cấp xung cho từng ngoại vi.

```
osc 24MHz --> PLL --> div --> mux --> gate --> UART0
                                |
                                +---> gate --> I2C0
```

Driver của thiết bị không cần biết cây đó, nó chỉ cần nói "cho tôi clock mà Device Tree đã gán cho tôi". Khai báo trong DT như sau:

```dts
uart0: serial@44e09000 {
    compatible = "ti,am3352-uart";
    reg = <0x44e09000 0x1000>;
    clocks = <&l4_per_clkctrl AM3_L4_PER_UART1_CLKCTRL 0>;
    clock-names = "fck";
};
```

`clocks` trỏ tới provider, `clock-names` đặt tên để driver xin theo tên. Thiết bị chỉ có một clock thì có thể bỏ `clock-names` và driver xin với `NULL`.

### 2.2. API consumer

| Hàm | Việc |
|---|---|
| `devm_clk_get(dev, "fck")` | lấy handle, trả `ERR_PTR` nếu không có |
| `devm_clk_get_optional(dev, "fck")` | như trên nhưng trả `NULL` nếu DT không khai báo |
| `devm_clk_get_enabled(dev, "fck")` | lấy và bật luôn, tự tắt khi device detach (có từ kernel 6.0) |
| `clk_prepare_enable(clk)` | chuẩn bị và bật, chỉ gọi được ở process context |
| `clk_disable_unprepare(clk)` | tắt, ngược với hàm trên |
| `clk_get_rate(clk)` | đọc tần số hiện tại, đơn vị Hz |
| `clk_set_rate(clk, hz)` | đặt tần số, provider chọn giá trị gần nhất làm được |
| `clk_round_rate(clk, hz)` | hỏi trước xem provider sẽ cho tần số nào |

Cách viết gọn nhất là `devm_clk_get_enabled()` vì nó bỏ được cả phần tắt clock trong error path và trong `remove()`:

```c
d->clk = devm_clk_get_enabled(dev, NULL);
if (IS_ERR(d->clk))
    return dev_err_probe(dev, PTR_ERR(d->clk), "failed to get clock\n");

/* Clock đã bật và sẽ tự tắt khi device detach */
dev_info(dev, "clock %lu Hz\n", clk_get_rate(d->clk));
```

Trên kernel cũ hơn thì phải tự làm hai bước và nhớ tắt trong `remove()`:

```c
d->clk = devm_clk_get(dev, NULL);
if (IS_ERR(d->clk))
    return PTR_ERR(d->clk);

ret = clk_prepare_enable(d->clk);
if (ret)
    return ret;

/* ... trong remove() ... */
clk_disable_unprepare(d->clk);
```

### 2.3. Vì sao tách prepare và enable

Tên hàm có hai phần vì hai việc có ràng buộc khác nhau:

- `clk_prepare()` được phép sleep. Chuẩn bị một clock có thể là bật PLL rồi chờ nó lock hoặc nói chuyện với một chip clock qua I2C.
- `clk_enable()` không được sleep, vì nó phải gọi được từ atomic context, kể cả trong interrupt handler.

`clk_prepare_enable()` gộp cả hai nên chỉ gọi được ở process context, tức là trong `probe()`, trong `open()`, hoặc trong runtime PM callback. Nếu cần bật clock từ interrupt context thì phải `clk_prepare()` trước ở process context rồi chỉ gọi `clk_enable()` trong handler.

### 2.4. Clock được đếm tham chiếu

Một clock có thể bị nhiều consumer dùng chung, ví dụ một clock gate cấp cho cả hai kênh của một khối IP. Kernel đếm số lần enable và chỉ thật sự tắt clock khi số đếm về 0.

Hệ quả thực tế:

- Mỗi `clk_prepare_enable()` phải có đúng một `clk_disable_unprepare()` tương ứng. Gọi disable nhiều hơn enable là tắt clock của người khác, và kernel sẽ in cảnh báo.
- Thiết bị của ta không chạy không có nghĩa là clock đã tắt. Muốn biết ai đang giữ clock thì xem debugfs ở mục 2.5.

### 2.5. Debug clock

```bash
# Toàn cây clock: tần số, số consumer đang prepare và đang enable
cat /sys/kernel/debug/clk/clk_summary

#    clock              enable_cnt  prepare_cnt      rate
#    dpll_per_m2_ck              2            2  192000000
#       uart1_fck                1            1   48000000
```

Hai cột `enable_cnt` và `prepare_cnt` là thứ cần xem nhất. Thiết bị không hoạt động mà clock của nó có `enable_cnt = 0` thì vấn đề nằm ở chỗ driver chưa bật clock, không phải ở thanh ghi.

## 3. Regulator framework

### 3.1. Mô hình

Regulator là bộ cấp nguồn điều khiển được: một LDO hay DC-DC trong PMIC hoặc đơn giản là một MOSFET đóng ngắt bằng chân GPIO. Trên BeagleBone Black, PMIC là TPS65217 và nó cấp nhiều đường nguồn cho cả SoC lẫn ngoại vi.

Khai báo trong DT theo quy ước `<tên>-supply`:

```dts
sensor@48 {
    compatible = "mycompany,sensor";
    reg = <0x48>;
    vdd-supply = <&ldo3>;         /* nguồn chính */
    vddio-supply = <&ldo4>;       /* nguồn cho phần I/O */
};
```

Driver xin bằng đúng phần tên nằm trước chữ `-supply`:

```c
d->vdd = devm_regulator_get(dev, "vdd");
```

### 3.2. API consumer

| Hàm | Việc |
|---|---|
| `devm_regulator_get(dev, "vdd")` | lấy handle |
| `devm_regulator_get_optional(dev, "vdd")` | trả `-ENODEV` nếu DT không khai báo |
| `devm_regulator_get_enable(dev, "vdd")` | lấy và bật luôn, tự tắt khi device detach |
| `regulator_enable(reg)` | bật |
| `regulator_disable(reg)` | tắt |
| `regulator_set_voltage(reg, min_uV, max_uV)` | đặt điện áp, đơn vị microvolt |
| `regulator_get_voltage(reg)` | đọc điện áp hiện tại |

```c
d->vdd = devm_regulator_get(dev, "vdd");
if (IS_ERR(d->vdd))
    return dev_err_probe(dev, PTR_ERR(d->vdd), "failed to get vdd supply\n");

ret = regulator_set_voltage(d->vdd, 3300000, 3300000);   /* 3.3V */
if (ret)
    return ret;

ret = regulator_enable(d->vdd);
if (ret)
    return ret;

msleep(10);     /* chờ nguồn ổn định, theo datasheet */
```

Điện áp tính bằng microvolt nên 3.3V là 3300000. Đây là chỗ rất hay viết thiếu hoặc thừa số 0.

Khi driver chỉ cần bật nguồn rồi để đó suốt đời thiết bị thì dùng `devm_regulator_get_enable()`, tương tự `devm_clk_get_enabled()`.

### 3.3. Cái bẫy dummy regulator

Nếu DT không khai báo `vdd-supply` mà driver vẫn gọi `devm_regulator_get(dev, "vdd")` thì hàm này không trả lỗi. Kernel trả về một regulator giả gọi là dummy, vì nhiều thiết bị được cấp nguồn cố định không qua PMIC nào và kernel không muốn chặn chúng. Trong `dmesg` sẽ thấy:

```
sensor 1-0048: supply vdd not found, using dummy regulator
```

Hậu quả là `regulator_enable()` trả về thành công trong khi thiết bị có thể đang không có nguồn thật. Khi thiết bị im lặng mà code trông đúng thì đây là dòng log cần tìm trong `dmesg`.

Khi nguồn là bắt buộc và ta muốn biết ngay nếu DT thiếu, dùng bản `_optional` vì nó trả `-ENODEV` thay vì dummy:

```c
d->vdd = devm_regulator_get_optional(dev, "vdd");
if (IS_ERR(d->vdd))
    return dev_err_probe(dev, PTR_ERR(d->vdd), "no vdd-supply specified in DT\n");
```

### 3.4. Đếm tham chiếu và always-on

Giống clock, regulator được đếm tham chiếu vì một LDO thường cấp cho nhiều thiết bị. Nguyên tắc vẫn vậy: mỗi `regulator_enable()` đúng một `regulator_disable()`.

Hai property hay gặp phía provider trong DT:

- `regulator-always-on` -> nguồn này không bao giờ bị tắt, kể cả khi không ai dùng.
- `regulator-boot-on` -> bootloader đã bật, kernel coi như nó đang bật sẵn.

Những đường nguồn quan trọng như nguồn cho DDR hay cho chính SoC thường có `regulator-always-on`, để không bị tắt vì một driver nào đó gọi disable thiếu cân bằng.

### 3.5. Debug regulator

```bash
# Toàn bộ regulator, điện áp và số consumer đang dùng
cat /sys/kernel/debug/regulator/regulator_summary

# Từng regulator qua sysfs
cat /sys/class/regulator/regulator.5/name
cat /sys/class/regulator/regulator.5/microvolts
cat /sys/class/regulator/regulator.5/num_users
cat /sys/class/regulator/regulator.5/state
```

## 4. Reset controller

### 4.1. Mô hình

Sau khi có điện, nhiều khối IP trong SoC vẫn nằm ở trạng thái reset và chỉ chạy khi tín hiệu reset được bỏ khỏi mức tích cực. Tín hiệu reset đó do một khối reset controller quản lý, và driver xin nó giống như xin clock.

Hai động từ dùng xuyên suốt framework này lấy đúng từ datasheet:

- assert reset -> đưa tín hiệu reset về mức tích cực, khối IP bị giữ trong trạng thái reset và không hoạt động.
- deassert reset -> bỏ mức tích cực đó, khối IP bắt đầu chạy.

Mức tích cực là mức cao hay mức thấp thì tuỳ phần cứng và đó là việc của reset controller. Driver chỉ nói assert hoặc deassert, không cần biết mức điện áp thật.

```dts
ethernet@5800a000 {
    compatible = "st,stm32-dwmac";
    resets = <&rcc ETHMAC_R>;
    reset-names = "stmmaceth";
};
```

### 4.2. API consumer

| Hàm | Việc |
|---|---|
| `devm_reset_control_get_exclusive(dev, "name")` | lấy reset line, chỉ driver này được dùng |
| `devm_reset_control_get_optional_exclusive(dev, "name")` | trả `NULL` nếu DT không khai báo |
| `devm_reset_control_get_shared(dev, "name")` | reset line dùng chung với driver khác |
| `reset_control_deassert(rst)` | deassert tín hiệu reset, thiết bị bắt đầu hoạt động được |
| `reset_control_assert(rst)` | assert tín hiệu reset, đưa thiết bị về trạng thái reset |
| `reset_control_reset(rst)` | assert rồi deassert thành một nhịp, theo timing của provider |

```c
d->rst = devm_reset_control_get_optional_exclusive(dev, NULL);
if (IS_ERR(d->rst))
    return dev_err_probe(dev, PTR_ERR(d->rst), "failed to get reset control\n");

ret = reset_control_deassert(d->rst);
if (ret)
    return ret;

usleep_range(100, 200);     /* thời gian khối IP cần để sẵn sàng sau deassert */
```

Các hàm reset chịu được handle `NULL`, nên khi dùng bản `_optional` thì không cần kiểm tra `if (d->rst)` trước mỗi lần gọi.

### 4.3. exclusive và shared

Phân biệt này hay bị bỏ qua nhưng nó quyết định hành vi:

- `exclusive` -> chỉ một consumer giữ reset line, `assert` có hiệu lực ngay. Dùng khi tín hiệu reset chỉ dành riêng cho thiết bị này.
- `shared` -> nhiều consumer cùng giữ. `deassert` của consumer đầu tiên đưa khối IP ra khỏi reset, còn `assert` chỉ thật sự có hiệu lực khi tất cả consumer đều đã assert. Dùng khi một tín hiệu reset nối tới nhiều khối.

Xin `exclusive` cho một reset line đang được chia sẻ sẽ bị kernel từ chối. Đó cũng là cách phát hiện mô tả trong DT không khớp với phần cứng.

### 4.4. Thời gian chờ sau khi deassert

Datasheet gần như luôn quy định một khoảng thời gian tối thiểu giữa lúc deassert reset và lúc truy cập thanh ghi đầu tiên. Bỏ qua khoảng này tạo ra loại bug tệ nhất: chạy được trên bàn nhưng lỗi ngẫu nhiên khi nhiệt độ hay điện áp thay đổi. Dùng `usleep_range()` ở process context, chỉ dùng `udelay()` nếu buộc phải chờ trong atomic context.

## 5. System suspend và resume

### 5.1. Các mức ngủ của hệ thống

```bash
# Các mức mà kernel hiện tại hỗ trợ
cat /sys/power/state
# freeze mem

# Đưa hệ thống vào suspend-to-RAM
echo mem > /sys/power/state
```

| Mức | Tên khác | Mô tả |
|---|---|---|
| `freeze` | s2idle | đóng băng mọi process, CPU vào idle sâu, không cần hỗ trợ từ firmware |
| `standby` | power-on suspend | tắt nhiều hơn freeze, thức dậy nhanh |
| `mem` | suspend-to-RAM, S3 | RAM còn được nuôi, phần lớn SoC tắt, mức dùng nhiều nhất trên embedded |
| `disk` | hibernate | lưu toàn bộ RAM xuống storage rồi tắt hẳn |

### 5.2. dev_pm_ops

Driver tham gia vào quá trình suspend bằng cách khai báo callback:

```c
static int my_suspend(struct device *dev)
{
    struct my_data *d = dev_get_drvdata(dev);

    /* 1. Không nhận việc mới, và chờ việc đang chạy xong */
    disable_irq(d->irq);
    cancel_delayed_work_sync(&d->poll);

    /* 2. Lưu trạng thái cần giữ */
    d->saved_ctrl = readl(d->base + CTRL_REG);

    /* 3. Tắt tài nguyên theo thứ tự ngược với probe */
    clk_disable_unprepare(d->clk);
    regulator_disable(d->vdd);

    return 0;
}

static int my_resume(struct device *dev)
{
    struct my_data *d = dev_get_drvdata(dev);
    int ret;

    ret = regulator_enable(d->vdd);
    if (ret)
        return ret;

    ret = clk_prepare_enable(d->clk);
    if (ret)
        return ret;

    /* Phần cứng vừa mất điện nên thanh ghi về mặc định, phải nạp lại */
    writel(d->saved_ctrl, d->base + CTRL_REG);

    enable_irq(d->irq);
    schedule_delayed_work(&d->poll, msecs_to_jiffies(1000));
    return 0;
}

static DEFINE_SIMPLE_DEV_PM_OPS(my_pm_ops, my_suspend, my_resume);

static struct platform_driver my_driver = {
    .probe  = my_probe,
    .driver = {
        .name           = "my-device",
        .of_match_table = my_of_match,
        .pm             = pm_sleep_ptr(&my_pm_ops),
    },
};
```

`DEFINE_SIMPLE_DEV_PM_OPS` khai báo cặp suspend và resume cho system sleep. `pm_sleep_ptr()` biến con trỏ thành `NULL` khi kernel không bật `CONFIG_PM_SLEEP`, nhờ đó code không cần `#ifdef`. Trên kernel cũ hơn, hai thứ tương ứng là `SIMPLE_DEV_PM_OPS` và `&my_pm_ops`, kèm `__maybe_unused` ở hàm callback để tránh warning.

### 5.3. Thứ tự kernel gọi callback

Kernel đi theo cây device trong `/sys/devices`:

```
suspend:  con  ->  cha      thiết bị con ngủ trước, bus hay controller ngủ sau
resume:   cha  ->  con      controller tỉnh trước, thiết bị con tỉnh sau
```

Nhờ vậy một cảm biến trên bus I2C được suspend trước khi I2C controller bị tắt và khi resume thì controller đã sẵn sàng trước lúc cảm biến cần dùng. Đây cũng là lý do trường `parent` trong device model không chỉ để trang trí.

Khi cần chen vào các pha hẹp hơn, `dev_pm_ops` còn có `suspend_late`, `suspend_noirq`, `resume_early`, `resume_noirq`. Các callback `*_noirq` chạy khi interrupt đã bị tắt nên không được sleep và không được chờ ngắt.

### 5.4. Wakeup source

Thiết bị muốn đánh thức hệ thống phải được đăng ký làm wakeup source:

```c
/* Trong probe */
device_init_wakeup(dev, true);

/* Trong suspend: cho ngắt này đánh thức hệ thống */
if (device_may_wakeup(dev))
    enable_irq_wake(d->irq);

/* Trong resume */
if (device_may_wakeup(dev))
    disable_irq_wake(d->irq);
```

```bash
# Cho phép hoặc chặn một thiết bị đánh thức hệ thống
cat /sys/devices/.../power/wakeup
echo enabled > /sys/devices/.../power/wakeup

# Thiết bị nào đã đánh thức hệ thống và bao nhiêu lần
cat /sys/kernel/debug/wakeup_sources
```

Hệ thống chạy pin mà cứ tỉnh liên tục thì `wakeup_sources` là chỗ đầu tiên cần xem, cột đếm số lần sẽ chỉ ra ngay thiết bị nào gây ra.

## 6. Runtime PM

### 6.1. Khác gì system suspend

| | System suspend | Runtime PM |
|---|---|---|
| Phạm vi | cả hệ thống ngủ cùng lúc | từng thiết bị riêng lẻ |
| Ai quyết định | user hoặc policy, qua `/sys/power/state` | kernel, dựa trên thiết bị có đang được dùng không |
| Khi nào xảy ra | máy đóng nắp, hết thời gian chờ | ngay khi thiết bị rảnh, hệ thống vẫn đang chạy |
| Ảnh hưởng tới pin | trong lúc máy ngủ | suốt thời gian máy thức, nên tác động lớn hơn nhiều |

Với thiết bị chạy pin, runtime PM là thứ quyết định thời lượng thật. Một hệ thống thức 16 tiếng mỗi ngày mà các ngoại vi không bao giờ tự ngủ sẽ hao pin hơn rất nhiều so với việc chỉ tối ưu lúc suspend.

### 6.2. Mô hình usage_count

Runtime PM làm việc bằng một bộ đếm trên mỗi device:

```
usage_count > 0    ->  thiết bị phải ở trạng thái active
usage_count == 0   ->  kernel được phép gọi runtime_suspend

pm_runtime_get_*   ->  tăng đếm, bảo đảm thiết bị active
pm_runtime_put_*   ->  giảm đếm, báo rằng ta đã dùng xong
```

Driver không tự quyết định khi nào ngủ. Nó chỉ khai báo "tôi đang cần thiết bị" và "tôi dùng xong rồi", phần quyết định là của kernel.

### 6.3. API

| Hàm | Việc |
|---|---|
| `pm_runtime_enable(dev)` | cho phép runtime PM, gọi trong `probe()` |
| `pm_runtime_disable(dev)` | tắt, gọi trong `remove()` |
| `pm_runtime_set_active(dev)` | khai báo thiết bị đang bật sẵn, dùng trong `probe()` |
| `pm_runtime_resume_and_get(dev)` | tăng đếm và đánh thức thiết bị, trả lỗi nếu không được |
| `pm_runtime_put(dev)` | giảm đếm |
| `pm_runtime_put_autosuspend(dev)` | giảm đếm nhưng hoãn suspend theo delay đã đặt |
| `pm_runtime_mark_last_busy(dev)` | đánh dấu vừa dùng, đi cùng autosuspend |
| `pm_runtime_use_autosuspend(dev)` | bật chế độ autosuspend |
| `pm_runtime_set_autosuspend_delay(dev, ms)` | đặt thời gian hoãn |

Về `pm_runtime_resume_and_get()`: trước đây mọi driver dùng `pm_runtime_get_sync()`, nhưng hàm đó tăng đếm cả khi lỗi nên người gọi vẫn phải `put` trên đường lỗi, và rất nhiều driver quên. `pm_runtime_resume_and_get()` tự `put` khi lỗi nên đường lỗi chỉ cần `return ret`. Code mới nên dùng bản này.

### 6.4. Ví dụ đầy đủ

Callback chỉ làm một việc là tắt và bật tài nguyên:

```c
static int my_runtime_suspend(struct device *dev)
{
    struct my_data *d = dev_get_drvdata(dev);

    d->saved_ctrl = readl(d->base + CTRL_REG);
    clk_disable_unprepare(d->clk);
    return regulator_disable(d->vdd);
}

static int my_runtime_resume(struct device *dev)
{
    struct my_data *d = dev_get_drvdata(dev);
    int ret;

    ret = regulator_enable(d->vdd);
    if (ret)
        return ret;

    ret = clk_prepare_enable(d->clk);
    if (ret) {
        regulator_disable(d->vdd);
        return ret;
    }

    writel(d->saved_ctrl, d->base + CTRL_REG);
    return 0;
}

static const struct dev_pm_ops my_pm_ops = {
    RUNTIME_PM_OPS(my_runtime_suspend, my_runtime_resume, NULL)
    SYSTEM_SLEEP_PM_OPS(pm_runtime_force_suspend, pm_runtime_force_resume)
};
```

Trên kernel trước 5.19, hai macro này mang tên `SET_RUNTIME_PM_OPS` và `SET_SYSTEM_SLEEP_PM_OPS`.

Phần cuối của `probe()`:

```c
    /* Phần cứng đang bật vì probe vừa bật nó lên */
    pm_runtime_set_active(dev);
    pm_runtime_use_autosuspend(dev);
    pm_runtime_set_autosuspend_delay(dev, 2000);    /* rảnh 2 giây thì ngủ */
    pm_runtime_enable(dev);
```

Trong đường dữ liệu, ví dụ hàm `read` của một character device:

```c
static ssize_t my_read(struct file *filp, char __user *buf,
                       size_t len, loff_t *off)
{
    struct my_data *d = filp->private_data;
    u32 val;
    int ret;

    ret = pm_runtime_resume_and_get(d->dev);
    if (ret < 0)
        return ret;

    /* Tới đây thiết bị chắc chắn đang active */
    val = readl(d->base + DATA_REG);

    pm_runtime_mark_last_busy(d->dev);
    pm_runtime_put_autosuspend(d->dev);

    return copy_to_user(buf, &val, sizeof(val)) ? -EFAULT : sizeof(val);
}
```

Và trong `remove()`:

```c
    pm_runtime_disable(dev);
```

### 6.5. Những lỗi hay gặp

- Get và put không cân bằng. Đếm không bao giờ về 0 thì thiết bị không bao giờ ngủ, và nhìn từ bên ngoài chỉ thấy pin hao chứ không thấy lỗi gì.
- Quên `pm_runtime_disable()` trong `remove()`. Kernel sẽ cảnh báo, và lần probe sau có thể lệch trạng thái.
- Gọi `pm_runtime_resume_and_get()` từ atomic context. Hàm này có thể sleep. Trong interrupt handler phải dùng `pm_runtime_get_if_in_use()` hoặc đặt device ở chế độ `irq_safe`.
- Gọi `pm_runtime_*` của chính device đó bên trong callback `runtime_suspend` hay `runtime_resume`, dẫn tới deadlock.
- Đặt autosuspend delay bằng 0 cho thiết bị có chi phí bật tắt cao. Bật tắt liên tục còn tốn điện hơn là để nó active, và làm chậm hẳn đường dữ liệu.

### 6.6. Quan hệ với system suspend

Hai cơ chế dùng chung tài nguyên nên phải nhất quán. Cách gọn nhất là cho system suspend tái sử dụng callback của runtime PM:

```c
SYSTEM_SLEEP_PM_OPS(pm_runtime_force_suspend, pm_runtime_force_resume)
```

`pm_runtime_force_suspend()` gọi `runtime_suspend` nếu thiết bị đang active, và không làm gì nếu nó đã ngủ sẵn. Nhờ vậy không có chuyện tắt clock hai lần, là lỗi dẫn tới cảnh báo về đếm tham chiếu âm.

### 6.7. Debug runtime PM

```bash
cd /sys/devices/platform/ocp/44e09000.serial/power

cat control                   # "auto" là cho phép runtime PM, "on" là ép luôn active
cat runtime_status            # active, suspended, suspending, resuming
cat runtime_active_time       # tổng thời gian active, ms
cat runtime_suspended_time    # tổng thời gian đã ngủ, ms
cat autosuspend_delay_ms

# Ép thiết bị luôn bật, dùng khi cần loại runtime PM khỏi danh sách nghi vấn
echo on > control

# Trả lại cho kernel tự quyết
echo auto > control
```

Cách đọc nhanh: `runtime_suspended_time` gần như không tăng trong khi thiết bị không được dùng nghĩa là có ai đó đang giữ `usage_count`, và thường chính driver quên `put`.

## 7. Tổng hợp

### 7.1. Bảng tra nhanh

| Tài nguyên | Property trong DT | API xin | Bật | Tắt |
|---|---|---|---|---|
| Clock | `clocks`, `clock-names` | `devm_clk_get_enabled` | `clk_prepare_enable` | `clk_disable_unprepare` |
| Nguồn | `<tên>-supply` | `devm_regulator_get` | `regulator_enable` | `regulator_disable` |
| Reset | `resets`, `reset-names` | `devm_reset_control_get_optional_exclusive` | `reset_control_deassert` | `reset_control_assert` |
| Pin | `pinctrl-names`, `pinctrl-0` | kernel tự apply trước `probe()` | | |

### 7.2. Checklist

`probe()`:
- xin nguồn, clock, reset theo đúng thứ tự đó, deassert reset, rồi mới truy cập thanh ghi
- trả nguyên `-EPROBE_DEFER` ra ngoài khi provider chưa sẵn sàng, dùng `dev_err_probe()` để không làm bẩn log
- bật runtime PM ở cuối, sau khi phần cứng đã ở trạng thái biết trước

`remove()`:
- tắt theo thứ tự ngược: `pm_runtime_disable`, reset, clock, nguồn

suspend:
- dừng việc đang chạy và chờ xong, lưu thanh ghi, tắt tài nguyên
- gọi `enable_irq_wake` nếu thiết bị cần đánh thức hệ thống

resume:
- bật tài nguyên, nạp lại thanh ghi, vì phần cứng vừa mất điện

### 7.3. Deferred probe

Clock, regulator và reset đều là provider có thể chưa probe xong vào lúc thiết bị của ta được probe. Khi đó hàm xin tài nguyên trả `-EPROBE_DEFER`, và driver phải trả nguyên giá trị đó ra ngoài để kernel thử lại sau.

```bash
# Thiết bị nào đang chờ provider
cat /sys/kernel/debug/devices_deferred
```

### 7.4. Các đường debug

| Cần xem | Ở đâu |
|---|---|
| Cây clock, ai đang giữ clock nào | `/sys/kernel/debug/clk/clk_summary` |
| Regulator, điện áp, số consumer | `/sys/kernel/debug/regulator/regulator_summary` |
| Thiết bị đang chờ provider | `/sys/kernel/debug/devices_deferred` |
| Trạng thái runtime PM của một thiết bị | `/sys/devices/.../power/runtime_status` |
| Thiết bị nào đánh thức hệ thống | `/sys/kernel/debug/wakeup_sources` |
| Thời gian từng pha suspend | `/sys/power/pm_print_times` rồi đọc `dmesg` |
