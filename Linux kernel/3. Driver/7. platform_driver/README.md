# Platform driver

## 1. Platform bus là gì?

Trong Device Model, bus không phải là một sợi dây mà là một vùng ghép nối: mỗi bus giữ danh sách device của nó, danh sách driver của nó và một hàm `match()` riêng. Linux có `platform`, `i2c`, `spi`, `usb`, `pci`, `mmc` và một số bus khác.

Phân biệt chúng bằng một câu hỏi: bus có tự biết được thiết bị nào đang nối vào nó không?

| Bus | Tự dò thiết bị | Kernel biết thiết bị bằng cách nào |
|---|---|---|
| `pci`, `usb` | Có | Bus có cơ chế enumerate: đọc vendor/product ID từ chính thiết bị |
| `i2c`, `spi` | Một phần | Biết controller nhưng chip trên bus phải được khai báo (I2C dò được địa chỉ nhưng không biết đó là chip gì) |
| `platform` | Không | Phải được khai báo từ bên ngoài, không có cách nào dò |

UART, I2C controller, GPIO bank, PWM, timer, Ethernet MAC trong AM335x đều nằm ở một địa chỉ vật lý do nhà sản xuất SoC quy định. Không có thanh ghi nào để hỏi có bao nhiêu UART, ở đâu. Thông tin đó chỉ có trong datasheet. Đọc thanh ghi ở địa chỉ không có thiết bị thì tuỳ kiến trúc mà nhận giá trị rác hoặc bus fault nên kernel cũng không thể dò bằng cách thử.

**Platform bus là một bus ảo** dành cho đúng những những thiết bị như vậy: không nằm trên một bus có khả năng tự phát hiện, chủ yếu là các khối ngoại vi tích hợp trong SoC mà CPU truy cập trực tiếp qua địa chỉ bộ nhớ memory-mapped I/O.

Nó không ứng với một giao thức phần cứng cụ thể nào như I2C hay USB. Nó là một khái niệm phần mềm để những thiết bị này vẫn có chỗ đứng trong Device Model.

```bash
# Tất cả thiết bị trong SoC đều ở đây
ls /sys/bus/platform/devices/
# 44e07000.gpio  44e09000.serial  4802a000.i2c  48030000.spi  ocp ...
```

**Cần phân biệt rõ controller và bus**

I2C xuất hiện ở cả hai chỗ trong bảng trên và đó là nguồn nhầm lẫn phổ biến nhất. Cần tách rạch ròi:

- **I2C controller** là một khối IP bên trong SoC, memory-mapped, khai báo trong Device Tree. Nó là một **platform device** và driver của nó là một **platform driver**.
- Các chip treo trên bus I2C đó là **i2c device** do i2c core tạo ra từ các node con của controller và driver của chúng là **i2c driver**.

Nói cách khác: i2c không phải là một platform bus. Chỉ riêng cái controller của nó là một platform device.

Device Tree thể hiện đúng quan hệ này bằng cách lồng node:

```dts
/ {
    ocp {                                /* bus nội của SoC */
        serial@44e09000 { ... };         /* -> platform device */

        i2c@4802a000 {                   /* -> platform device, đây là controller */
            tmp102@48 { ... };           /* -> i2c device, chip treo trên bus */
        };
    };
};
```

Sysfs cho thấy hai chip này nằm ở hai bus khác nhau:

```bash
# Controller nằm trên bus platform
ls /sys/bus/platform/devices/ | grep i2c
# 4802a000.i2c

# Chip treo trên bus đó nằm ở bus i2c, không phải platform
ls /sys/bus/i2c/devices/
# 1-0048  i2c-1

# Đường dẫn thật cho thấy quan hệ lồng nhau
readlink -f /sys/bus/i2c/devices/1-0048
# /sys/devices/platform/ocp/4802a000.i2c/i2c-1/1-0048
#                           |            |     |
#                           |            |     +-- i2c device, chip 0x48
#                           |            +-------- adapter, tức bus i2c số 1
#                           +--------------------- platform device, controller
```

Quy tắc chung: một controller của bus bất kỳ luôn là device của bus cấp trên nó. Controller I2C là platform device, controller USB cũng là platform device, và chính CPU bus `ocp` cũng xuất hiện như một platform device.

## 2. Thiết bị trên platform bus

Mỗi thiết bị trên platform bus được kernel biểu diễn bằng một `struct platform_device`:

```c
struct platform_device {
    const char      *name;          /* tên device, ví dụ "44e09000.serial" */
    int              id;
    struct device    dev;           /* struct device nhúng bên trong */
    u32              num_resources;
    struct resource *resource;      /* mảng tài nguyên: vùng nhớ, irq */
};
```

Hai phần cần để ý:

- **`dev`** là `struct device` nhúng vào. Đây là cầu nối với toàn bộ device model: `&pdev->dev` là thứ ta truyền vào mọi hàm `devm_*`, mọi hàm log `dev_info()` và là nơi `dev->of_node` trỏ tới node Device Tree sinh ra device này.
- **`resource`** là mảng mô tả tài nguyên phần cứng mà thiết bị chiếm:

```c
struct resource {
    resource_size_t start;      /* địa chỉ vật lý đầu hoặc số IRQ */
    resource_size_t end;        /* địa chỉ vật lý cuối */
    const char     *name;
    unsigned long   flags;      /* IORESOURCE_MEM, IORESOURCE_IRQ... */
};
```

Driver gần như không bao giờ tự tạo `platform_device`. Việc đó do kernel làm dựa trên mô tả có sẵn (mục 7). Nhiệm vụ của driver chỉ là đọc tài nguyên trong đó ra mà dùng.

## 3. Khung của một platform driver

Phía driver, khung tối thiểu dựng quanh `struct platform_driver` như sau:

```c
#include <linux/platform_device.h>
#include <linux/of.h>
#include <linux/mod_devicetable.h>

static int my_probe(struct platform_device *pdev);
static void my_remove(struct platform_device *pdev);

static const struct of_device_id my_of_match[] = {
    { .compatible = "mycompany,my-device" },
    { }
};
MODULE_DEVICE_TABLE(of, my_of_match);

static struct platform_driver my_driver = {
    .probe  = my_probe,
    .remove = my_remove,
    .driver = {
        .name           = "my-device",
        .of_match_table = my_of_match,
    },
};

module_platform_driver(my_driver);

MODULE_LICENSE("GPL");
```

Ba chi tiết quan trọng:

- **`module_platform_driver()`** thay cho cặp `module_init`/`module_exit`. Macro này tự sinh hàm init gọi `platform_driver_register()` và hàm exit gọi `platform_driver_unregister()`. Driver không còn `module_init` riêng vì không còn việc gì để làm ở đó - mọi thứ chuyển vào `probe()`.
- **Phần tử rỗng cuối `of_match_table`** là dấu hiệu kết thúc bảng. Thiếu nó thì kernel đọc tràn qua vùng nhớ kế tiếp.
- **`MODULE_DEVICE_TABLE(of, ...)`** không ảnh hưởng gì khi module đã load nhưng nó nhúng danh sách `compatible` vào metadata của file `.ko`. `depmod` gom lại thành `modules.alias`, nhờ đó udev tự `modprobe` đúng module khi thấy device xuất hiện. Thiếu dòng này, driver vẫn chạy nếu `insmod` tay nhưng không bao giờ tự load.

## 4. Vòng đời: probe và remove

```
    Driver được load                 Device xuất hiện
(platform_driver_register)       (kernel tạo platform_device)
         +--------------+--------------+
                        v
                 platform bus match
            compatible  <->  of_match_table
                        | match
                        v
                    probe(pdev)
         +--------------+---------------+
         | 0: bind thành công            | lỗi: không bind,
         | device hoạt động              | devres được tháo tự động
         v                               v
   (device chạy)                   (thử lại nếu -EPROBE_DEFER)
         |
   rmmod / unbind / device bị gỡ
         v
    remove(pdev)
```

`probe()` là toàn bộ phần khởi tạo của driver và luôn làm bốn việc theo thứ tự này:

```c
static int my_probe(struct platform_device *pdev)
{
    struct device *dev = &pdev->dev;
    struct my_data *data;
    int ret;

    /* 1. Cấp phát struct context của driver */
    data = devm_kzalloc(dev, sizeof(*data), GFP_KERNEL);
    if (!data) return -ENOMEM;

    /* 2. Lấy tài nguyên phần cứng */
    data->base = devm_platform_ioremap_resource(pdev, 0);
    if (IS_ERR(data->base)) return PTR_ERR(data->base);

    /* 3. Cấu hình hardware về trạng thái đã biết */
    writel(0, data->base + CTRL_REG);

    /* 4. Lưu context và đăng ký interface cho userspace */
    platform_set_drvdata(pdev, data);

    dev_info(dev, "probed\n");
    return 0;
}
```

`remove()` chỉ cần tháo những thứ không do `devm_*` quản và quan trọng nhất là dừng mọi thứ đang chạy nền:

```c
static void my_remove(struct platform_device *pdev)
{
    struct my_data *data = platform_get_drvdata(pdev);

    del_timer_sync(&data->timer);
    cancel_work_sync(&data->work);
}
```

Thứ tự trong `remove()` phải ngược với `probe()`: ngắt kết nối với user space trước rồi mới tắt hardware. Nếu làm ngược, userspace vẫn còn đường gọi vào driver trong khi hardware đã tắt.

> Lưu ý về prototype: kernel trước 6.11 dùng `int (*remove)(struct platform_device *)`, từ 6.11 chuyển sang `void (*remove)(...)` vì mã lỗi trả về ở đây không ai xử lý được. Khi đọc code cũ sẽ thấy `return 0;` ở cuối `remove()`.

**Báo lỗi trong probe**

Dùng `dev_err_probe()` thay cho cặp `dev_err()` + `return ret`:

```c
data->clk = devm_clk_get(dev, "fck");
if (IS_ERR(data->clk))
    return dev_err_probe(dev, PTR_ERR(data->clk), "failed to get fck\n");
```

Nó in lỗi, trả về đúng mã lỗi và im lặng khi lỗi là `-EPROBE_DEFER` - tránh làm `dmesg` đầy thông báo của những lần probe bị hoãn hợp lệ.

## 5. Lấy tài nguyên trong probe

Đây là phần việc chính của `probe()` và mỗi loại tài nguyên có một hàm riêng. Bảng dưới là thứ cần tra khi viết driver:

| Tài nguyên | API nên dùng | Mô tả trong DT bởi |
|---|---|---|
| Vùng thanh ghi | `devm_platform_ioremap_resource(pdev, 0)` | `reg` |
| Vùng thanh ghi theo tên | `devm_platform_ioremap_resource_byname(pdev, "cfg")` | `reg` + `reg-names` |
| Số IRQ | `platform_get_irq(pdev, 0)` | `interrupts` |
| Đăng ký IRQ | `devm_request_irq(dev, irq, handler, 0, name, data)` | - |
| Clock | `devm_clk_get_enabled(dev, "fck")` | `clocks` + `clock-names` |
| GPIO | `devm_gpiod_get(dev, "led", GPIOD_OUT_LOW)` | `led-gpios` |
| Regulator | `devm_regulator_get(dev, "vdd")` | `vdd-supply` |
| Reset | `devm_reset_control_get(dev, NULL)` | `resets` |
| Giá trị tự định nghĩa | `device_property_read_u32(dev, "max-speed", &v)` | property cùng tên |

Clock, regulator và reset có nhiều thứ phải nói riêng, từ thứ tự bật cho tới cách tắt lại khi thiết bị rảnh. Phần đó ở bài [Clock, Regulator, Reset và Power Management](../8.%20power_management/README.md).

Ví dụ đầy đủ cho hai thứ hay dùng nhất:

```c
    /* Cách cũ, vẫn gặp nhiều trong kernel source */
    struct resource *res;

    res = platform_get_resource(pdev, IORESOURCE_MEM, 0);
    if (!res) return -ENODEV;
    data->base = devm_ioremap_resource(dev, res);
    if (IS_ERR(data->base)) return PTR_ERR(data->base);

    /* Cách gọn hơn, tương đương hai bước trên */
    data->base = devm_platform_ioremap_resource(pdev, 0);
    if (IS_ERR(data->base)) return PTR_ERR(data->base);

    /* Interrupt: lấy số rồi đăng ký handler */
    data->irq = platform_get_irq(pdev, 0);
    if (data->irq < 0) return data->irq;

    ret = devm_request_irq(dev, data->irq, my_isr, 0, dev_name(dev), data);
    if (ret) return dev_err_probe(dev, ret, "cannot request irq %d\n", data->irq);
```

Hai điều cần nhớ:

- **Luôn ưu tiên bản `devm_`.** Toàn bộ lý do ở bài [Lập trình trong Kernel Space](../1.%20kernel_programming/README.md) mục 6: mỗi `return` giữa `probe()` tự tháo sạch những gì đã xin.
- **`devm_ioremap_resource()` làm nhiều hơn `ioremap()`**: nó gọi `request_mem_region()` trước nên nếu một driver khác đã chiếm vùng nhớ đó thì ta nhận `-EBUSY` ngay thay vì âm thầm ghi đè lên thanh ghi của người khác.

## 6. Private data: mỗi device một context

Một driver lái được nhiều device cùng lúc nên không được dùng biến global cho trạng thái thiết bị. Mỗi device phải có `struct` context riêng, cấp phát trong `probe()` và gắn vào `platform_device`:

```c
struct my_data {
    void __iomem      *base;
    int                irq;
    struct timer_list  timer;      /* nhúng vào -> dùng container_of ở callback */
    struct miscdevice  misc;
};

/* Trong probe: lưu lại */
platform_set_drvdata(pdev, data);

/* Trong remove hoặc callback khác có pdev: lấy ra */
struct my_data *data = platform_get_drvdata(pdev);

/* Khi chỉ có struct device, ví dụ trong show()/store() của sysfs */
struct my_data *data = dev_get_drvdata(dev);

/* Khi callback chỉ đưa cho ta một member nhúng bên trong */
static void my_timer_fn(struct timer_list *t)
{
    struct my_data *data = container_of(t, struct my_data, timer);
    ...
}
```

Ba cách lấy lại context đó: `drvdata`, `container_of` và tham số `void *dev_id` truyền vào `request_irq` là toàn bộ công cụ cần thiết.

Trong driver nên dùng họ log `dev_*` thay cho `pr_*` vì nó tự thêm tên device vào đầu dòng:

```c
dev_info(dev, "ready\n");
/* -> my-device 44e07000.leds: ready   (biết ngay instance nào) */
```

## 7. Device được tạo ra từ đâu

Platform bus không dò được thiết bị, vậy ai tạo ra `platform_device`? Có ba nguồn, theo đúng thứ tự lịch sử:

**Board file (cách cũ, trước 2011)**

Mỗi board có một file C trong `arch/arm/mach-*/` khai báo cứng mọi thiết bị:

```c
static struct resource my_resources[] = {
    {
        .start = 0x44E07000,
        .end   = 0x44E07FFF,
        .flags = IORESOURCE_MEM,
    },
};

static struct platform_device my_device = {
    .name          = "my-device",
    .id            = -1,
    .num_resources = ARRAY_SIZE(my_resources),
    .resource      = my_resources,
};

/* Gọi trong hàm init của board */
platform_device_register(&my_device);
```

Cách này hoạt động, nhưng mỗi board mới là thêm một file C vào kernel, và mỗi lần đổi chân là build lại kernel. ARM tích tụ hàng nghìn file như vậy - đó chính là lý do Device Tree ra đời.

**Device Tree (cách hiện nay)**

Thông tin phần cứng tách khỏi code, nằm trong một file `.dts` được biên dịch thành `.dtb` và bootloader nạp cho kernel. Kernel đọc cây đó và tự tạo `platform_device` cho các node có `compatible`:

```
sample_led1@44E07000 {              ->   platform_device "44e07000.sample_led1"
    compatible = "led-example1";         +- dev.of_node  -> node này
    reg = <0x44E07000 0x1000>;           +- resource[0]  = MEM 0x44E07000..0x44E07FFF
    status = "okay";
};
```

Cách viết, đọc và debug cây này là nội dung của bài [Device Tree](../6.%20device_tree/README.md).

**ACPI**

Trên x86 và một số server ARM, vai trò mô tả phần cứng do firmware ACPI đảm nhiệm. Driver dùng API `device_property_*` thì chạy được cả hai, vì lớp đó trừu tượng hoá cả DT lẫn ACPI.

## 8. Matching: driver nhận device bằng cách nào

`platform_match()` thử các cách sau theo thứ tự:

1. **`driver_override`** - nếu device bị ép dùng một driver cụ thể (bài [Linux Device Model](../3.%20device_model/README.md) mục 6), chỉ driver đó được nhận.
2. **`of_match_table`** - so từng chuỗi trong property `compatible` của device với từng entry trong bảng. Đây là đường đi của mọi driver hiện đại.
3. **`acpi_match_table`** - tương tự, cho ACPI.
4. **`id_table`** - so `pdev->name` với danh sách `platform_device_id`, dùng cho device tạo từ board file.
5. **Tên driver** - cuối cùng, so `pdev->name` với `driver.name`. Đây là lý do một số driver cũ chạy được mà không cần bảng nào.

**Một driver, nhiều variant**

Entry trong `of_match_table` mang theo được một con trỏ `.data`. Nhờ đó một driver phục vụ được nhiều biến thể hardware mà không cần `if` rải khắp code:

```c
struct my_variant {
    u32 fifo_size;
    bool has_dma;
};

static const struct my_variant v1 = { .fifo_size = 16, .has_dma = false };
static const struct my_variant v2 = { .fifo_size = 64, .has_dma = true  };

static const struct of_device_id my_of_match[] = {
    { .compatible = "mycompany,uart-v1", .data = &v1 },
    { .compatible = "mycompany,uart-v2", .data = &v2 },
    { }
};

static int my_probe(struct platform_device *pdev)
{
    const struct my_variant *variant;

    variant = of_device_get_match_data(&pdev->dev);
    if (!variant)
        return -EINVAL;

    dev_info(&pdev->dev, "fifo %u bytes\n", variant->fifo_size);
    ...
}
```

`of_device_get_match_data()` là cách gọn nhất: nó tự tìm entry đã khớp và trả về `.data`. Code cũ hay dùng `of_match_device()` rồi tự đọc `of_id->data` - kết quả như nhau, chỉ dài hơn hai dòng.

**Kiểm tra match có xảy ra không**

```bash
# Driver đã đăng ký chưa?
ls /sys/bus/platform/drivers/ | grep my-device

# Device có không, và đã bind chưa?
ls -l /sys/bus/platform/devices/44e07000.sample_led1/driver

# Không có symlink driver -> compatible không khớp of_match_table,
# hoặc module chưa được load
```

Đến đây khung driver đã đủ. Chương 9 đi qua một ví dụ hoàn chỉnh, từ node trong DTS tới LED nháy trên board.

## 9. Ví dụ end-to-end

Hai thư mục `example/led_solution_1` và `example/led_solution_2` giải cùng một bài: nháy hai LED trên BeagleBone Black, mỗi LED một chu kỳ khác nhau. Cùng `compatible`, cùng dùng timer nhưng khác nhau ở chỗ quan trọng nhất - **ai là người lái chân GPIO**. Đọc hai bản cạnh nhau là thấy được toàn bộ mạch của bài này.

### 9.1. Giải pháp 1

Node trong `am335x-boneblack.dts`:

```dts
sample_led1@44E07000 {
    compatible = "led-example1";
    reg = <0x44E07000 0x1000>;    /* toàn bộ bank GPIO0 của AM335x */
    status = "okay";
};

sample_led2@4804C000 {
    compatible = "led-example2";
    reg = <0x4804C000 0x1000>;    /* bank GPIO1 */
    status = "okay";
};
```

Kernel đọc hai node này, thấy có `compatible` nên tạo hai `platform_device`, mỗi device mang một resource `IORESOURCE_MEM` lấy từ `reg` (chương 8 bài Device Tree).

Phía driver, `probe()` đi đúng bốn bước ở mục 4:

```c
/* 1. Context riêng cho từng device - hai LED là hai instance */
led_data = devm_kzalloc(&pdev->dev, sizeof(struct led_driver_data), GFP_KERNEL);

/* 2. Lấy vùng thanh ghi từ resource rồi map ra địa chỉ ảo */
res = platform_get_resource(pdev, IORESOURCE_MEM, 0);
led_data->base_addr = ioremap(res->start, res->end - res->start);

/* 3. Lấy cấu hình theo variant: compatible nào thì LED nào, chu kỳ bao nhiêu */
of_id = of_match_device(blink_led_of_match, &pdev->dev);
led_data->led_config = of_id->data;

/* 4. Cấu hình hardware: xoá bit tương ứng trong OE -> chân thành output */
reg_data = readl_relaxed(led_data->base_addr + GPIO_OE_OFFSET);
reg_data &= led_data->led_config->led;
writel_relaxed(reg_data, led_data->base_addr + GPIO_OE_OFFSET);

platform_set_drvdata(pdev, led_data);
timer_setup(&(led_data->my_timer), timer_function, 0);
mod_timer(&(led_data->my_timer), jiffies + HZ);
```

Bảng match mang theo cấu hình cho từng biến thể, đúng pattern ở mục 8:

```c
static const struct of_device_id blink_led_of_match[] = {
    { .compatible = "led-example1", .data = &led_gpio30_config },
    { .compatible = "led-example2", .data = &led_gpio03_config },
    {},
};
```

Và timer callback lấy lại context bằng `container_of` vì kernel chỉ đưa cho nó con trỏ `struct timer_list`:

```c
static void timer_function(struct timer_list *timer)
{
    struct led_driver_data *led_data = container_of(timer, struct led_driver_data, my_timer);

    if ((led_data->count % 2) == 0)
        writel_relaxed(led_data->led_config->data_out, led_data->base_addr + GPIO_SETDATAOUT_OFFSET);
    else
        writel_relaxed(led_data->led_config->data_out, led_data->base_addr + GPIO_CLEARDATAOUT_OFFSET);

    (led_data->count)++;
    mod_timer(&(led_data->my_timer), jiffies + led_data->led_config->time * HZ);
}
```

Chạy thử:

```bash
insmod led.ko
dmesg | tail
# +++ 44e07000.sample_led1
# start address: 0x44E07000, end address: 0x44E07FFF
# led: 0xBFFFFFFF

# Device đã được tạo và đã bind
ls -l /sys/bus/platform/devices/44e07000.sample_led1/driver
# -> ../../../bus/platform/drivers/blink_led
```

**Bản này chạy nhưng có bốn vấn đề**

1. Xung đột với driver GPIO của kernel. `0x44E07000` là bank GPIO0, và `gpio-omap` đã quản vùng này. Hai driver cùng ghi vào thanh ghi `GPIO_OE` mà không bên nào biết bên nào - một bên đổi hướng chân, bên kia không hay. Dùng `devm_ioremap_resource()` thay cho `ioremap()` sẽ phát hiện ngay vì nó gọi `request_mem_region()` trước và nhận `-EBUSY`.
2. Driver bị khoá vào một SoC. Các offset `0x134`, `0x190`, `0x194` là của AM335x. Đổi SoC là viết lại driver dù việc cần làm vẫn chỉ là bật/tắt một chân.
3. Mô tả trong DT sai bản chất. `reg` nghĩa là thiết bị này chiếm vùng địa chỉ này. Nhưng node ở đây không phải một thiết bị memory-mapped mà nó là một cái LED nối vào một chân. Vùng thanh ghi thuộc về GPIO controller, không thuộc về LED.
4. `ioremap(res->start, res->end - res->start)` thiếu một byte. `resource` là khoảng đóng ở hai đầu nên kích thước đúng là `end - start + 1`. Kernel có helper cho việc này: `resource_size(res)`. Ở đây không lộ ra lỗi vì byte cuối không được dùng nhưng là bug chờ sẵn.

Ba vấn đề đầu đều có cùng một gốc: driver tự đi lái phần cứng của người khác thay vì nhờ người đang quản phần cứng đó.

### 9.2. Giải pháp 2: driver là consumer của GPIO provider

Node được viết lại, không còn `reg`:

```dts
sample_led1 {
    compatible = "led-example1";
    gpios = <&gpio0 30 GPIO_ACTIVE_HIGH>;
    default-state = "off";
    status = "okay";
};

sample_led2 {
    compatible = "led-example2";
    gpios = <&gpio0 03 GPIO_ACTIVE_HIGH>;
    default-state = "off";
    status = "okay";
};
```

Ba thay đổi, và cả ba đều có lý do:

- **Không còn `reg`** nên tên node cũng không còn unit address `@44E07000` - đúng quy ước ở mục 3.4 bài Device Tree: unit address chỉ xuất hiện khi node có `reg`.
- **`gpios = <&gpio0 30 ...>`** là một tham chiếu phandle tới GPIO controller, kèm số chân và cờ. Đây chính là cơ chế provider - consumer ở chương 7 bài Device Tree: node LED *mượn* chân từ `gpio0`.
- **`default-state`** là property do driver tự định nghĩa, mô tả trạng thái mong muốn lúc khởi tạo.

Phía driver, toàn bộ phần ioremap và offset thanh ghi biến mất:

```c
/* Xin chân GPIO từ provider - con_id NULL ứng với property "gpios" */
led_data->gpiod = devm_gpiod_get(&pdev->dev, NULL, GPIOD_OUT_LOW);
if (IS_ERR(led_data->gpiod))
    return PTR_ERR(led_data->gpiod);

/* Đọc property tự định nghĩa */
init_on = of_get_default_state(&pdev->dev, pdev->dev.of_node);
gpiod_set_value(led_data->gpiod, init_on);
```

và callback chỉ còn một dòng mỗi nhánh:

```c
if ((led_data->count % 2) == 0)  gpiod_set_value(led_data->gpiod, 1);
else                             gpiod_set_value(led_data->gpiod, 0);
```

Chuyện xảy ra bên trong `devm_gpiod_get()` là toàn bộ chương 7 bài Device Tree cộng lại: kernel đọc property `gpios` của node, phân giải phandle `&gpio0` ra `device_node` của GPIO controller, tìm `gpiochip` mà controller đó đã đăng ký, kiểm tra chân 30 chưa bị ai chiếm, rồi trả về một `struct gpio_desc`. Nếu `gpio0` chưa probe xong, hàm trả `-EPROBE_DEFER` và kernel sẽ gọi lại `probe()` sau (mục 7.8 bài Device Tree).

Chạy thử và kiểm tra bằng chính hạ tầng của kernel:

```bash
insmod led.ko
dmesg | tail
# +++ sample_led1
# --- sample_led1

# Chân đã được claim, và claim bởi ai
cat /sys/kernel/debug/gpio
# gpiochip0: GPIOs 0-31, parent: platform/44e07000.gpio, gpio-0-31:
#  gpio-3  (                    |sample_led1         ) out hi
#  gpio-30 (                    |sample_led1         ) out lo
```

Dòng cuối là thứ bản 1 không bao giờ có: kernel biết chân này đang được ai dùng. Nếu một driver khác xin cùng chân, nó nhận `-EBUSY` thay vì âm thầm tranh chấp.

### 9.3. So sánh hai cách

| | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Mô tả trong DT | `reg` = vùng thanh ghi của GPIO controller | `gpios` = tham chiếu tới một chân |
| Driver cần biết | Offset thanh ghi của AM335x | Không gì về SoC |
| Xung đột tài nguyên | Không phát hiện được | `-EBUSY` ngay khi xin |
| Chạy trên SoC khác | Phải viết lại | Chỉ sửa DTS |
| Dòng code lái hardware | ~15 (ioremap, OE, SET/CLEAR) | 1 (`gpiod_set_value`) |
| Thấy được từ user space | Không | `/sys/kernel/debug/gpio` |

Quy tắc rút ra: chỉ ioremap khi ta chính là driver của khối phần cứng đó. Nếu thứ ta cần đã có subsystem quản (GPIO, clock, regulator, PWM, I2C), hãy làm consumer. Giải pháp 1 vẫn đáng viết một lần để hiểu bên dưới có gì, nhưng driver đưa vào sản phẩm là giải pháp 2.
