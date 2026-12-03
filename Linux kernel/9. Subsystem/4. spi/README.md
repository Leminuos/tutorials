# SPI Subsystem

## 1. Mở đầu

SPI là bus nối tiếp đồng bộ dùng cho các chip cần tốc độ cao hơn I2C: flash NOR, ADC tốc độ cao, màn hình nhỏ, module LoRa, chip Ethernet, cảm biến IMU... Một bus SPI có thể chạy hàng chục MHz, gấp hàng chục lần I2C.

SPI subsystem (`drivers/spi/`) có cùng mục đích và cùng cách phân tầng với I2C: tách phần chung (core), phần riêng của controller trong SoC và phần riêng của từng chip. Bài này tập trung vào những chỗ SPI khác I2C.

| Đặc điểm | I2C | SPI | Hệ quả cho driver |
| --- | --- | --- | --- |
| Chọn chip | địa chỉ gửi trên bus | chân chip select (CS) riêng cho từng chip | `reg` trong DT là số CS, không phải địa chỉ |
| ACK | slave ACK từng byte | không có | kernel không biết chip có tồn tại hay không, không có công cụ kiểu `i2cdetect` |
| Chiều dữ liệu | bán song công | song công: mỗi byte gửi đi đồng thời nhận về một byte | `spi_transfer` có cả `tx_buf` lẫn `rx_buf` |
| Cấu hình | chỉ có tốc độ, chung cho bus | mode, tốc độ, số bit mỗi word riêng cho từng chip | mỗi `spi_device` mang cấu hình riêng, controller cấu hình lại trước mỗi giao dịch |
| Tốc độ | 100 kHz tới 1 MHz | tới hàng chục MHz | thường dùng DMA, buffer phải an toàn cho DMA |
| Chip trùng | trùng địa chỉ là xung đột | không có khái niệm trùng | không cần mux |

Dòng thứ hai là điểm đáng nhớ nhất: SPI không có ACK nên mọi lỗi phần cứng đều thành công ở mức bus. Chip không có nguồn thì driver vẫn đọc được, chỉ là đọc về toàn `0xFF` hoặc `0x00`. Vì vậy `probe()` của mọi driver SPI nên đọc thanh ghi ID để tự kiểm tra.

## 2. Kiến trúc tổng thể

### 2.1. Mô hình ba tầng

```mermaid
flowchart TD
    US["User space"]
    SPIDEV["spidev<br/>/dev/spidevB.C"]
    SUB["Class subsystem<br/>mtd, iio, net, drm..."]
    PROTO["Protocol driver<br/>enc28j60..."]
    CORE["SPI core<br/>drivers/spi/spi.c"]
    CTRL["Controller driver<br/>spi-imx, spi-gpio..."]
    HW["SPI controller<br/>(phần cứng SoC)"]

    US --> SUB
    US -->|"ioctl"| SPIDEV
    SUB --> PROTO
    PROTO -->|"spi_sync()"| CORE
    SPIDEV -->|"spi_sync()"| CORE
    CORE -->|"transfer_one()"| CTRL
    CTRL --> HW
```

| Tầng | Vai trò | Ai viết | User space nhìn thấy |
| --- | --- | --- | --- |
| **SPI core** | Đăng ký bus, tạo device từ DT, match driver, điều khiển chip select, chuẩn bị DMA | Kernel | thư mục `/sys/bus/spi/` chứa mọi chip và driver SPI |
| **Controller** | Điều khiển một controller SPI, đẩy từng `spi_transfer` ra dây | Nhà sản xuất SoC | mỗi controller có thư mục `/sys/class/spi_master/spiN`, với N là số bus |
| **Device** | Điều khiển một chip cụ thể, chỉ dùng API của core | Người viết driver thiết bị | mỗi chip có thư mục `/sys/bus/spi/devices/spiB.C`, với B là số bus và C là số chip select, ví dụ `spi1.0` |

Tài liệu kernel gọi driver của SoC là *protocol driver*, vì nó hiểu giao thức của SoC: byte lệnh nào, thanh ghi nào. Bài này dùng cả hai cách gọi device driver và protocol driver.

:::tip Tên gọi master và host
SPI từng dùng tên `spi_master` cho controller. Kernel hiện đại dùng `spi_controller` và các hàm cấp phát mới mang chữ `host`: `spi_alloc_host()`, `devm_spi_alloc_host()`. Tên cũ vẫn còn ở nhiều nơi, đáng chú ý nhất là thư mục `/sys/class/spi_master/` vẫn giữ nguyên để không phá userspace.
:::

### 2.2. Tổ chức mã nguồn

```
linux/
├── drivers/spi/
│   ├── spi.c                  # core: bus_type, controller, device, message queue
│   ├── spidev.c               # interface /dev/spidevB.C
│   ├── spi-mem.c              # lớp cho flash và bộ nhớ SPI (QSPI, OSPI)
│   ├── spi-bitbang.c          # thư viện cho controller bitbang
│   ├── spi-gpio.c             # controller bằng GPIO
│   ├── spi-loopback-test.c    # module test controller
│   ├── spi-omap2-mcspi.c      # ─┐
│   ├── spi-imx.c              #  ├─ controller driver cho từng SoC
│   ├── spi-stm32.c            #  │
│   └── ...                    # ─┘
├── drivers/mtd/spi-nor/       # protocol driver cho flash NOR
└── include/
    ├── linux/spi/spi.h        # spi_controller, spi_device, spi_driver, spi_transfer
    └── uapi/linux/spi/
        ├── spi.h              # SPI_MODE_*, SPI_CS_HIGH...
        └── spidev.h           # ioctl của spidev
```

| File | Thuộc tầng | Ý nghĩa |
| --- | --- | --- |
| `spi.c` | Core | Gần như toàn bộ core nằm trong một file: đăng ký controller, tạo device từ DT, match, `spi_sync()`, message pump, điều khiển CS, map DMA |
| `spidev.c` | Interface user space | Driver đặc biệt bind vào một `spi_device` và mở nó ra user space qua `ioctl` |
| `spi-mem.c` | Core mở rộng | API riêng cho flash SPI, cho phép controller QSPI tăng tốc thao tác đọc ghi bộ nhớ |
| `spi-*.c` | Controller | Mỗi file là driver cho một loại controller. `spi-omap2-mcspi.c` là controller McSPI của AM335x |
| Protocol driver | Device | Nằm trong thư mục của class subsystem mà chip đăng ký lên: `drivers/iio/adc/mcp320x.c`, `drivers/net/ethernet/microchip/enc28j60.c`, `drivers/mtd/spi-nor/` |

## 3. Ba tầng của SPI subsystem

### 3.1. SPI core

#### 3.1.1. Những gì core sở hữu

| Thành phần | Ý nghĩa |
| --- | --- |
| `spi_bus_type` | Kiểu bus SPI đăng ký với device model. Nhờ nó kernel tạo ra thư mục `/sys/bus/spi/`. Chỉ có `spi_device` nằm trên bus này, còn controller được đăng ký vào class `spi_master` nên nằm ở `/sys/class/spi_master/` |
| `struct spi_transfer` | Một đoạn dữ liệu song công: gửi `len` byte và đồng thời nhận `len` byte |
| `struct spi_message` | Một chuỗi `spi_transfer`, thực hiện nguyên khối trong một lần giữ CS |
| Message queue | Hàng đợi message của mỗi controller, có một kthread "pump" lấy message ra và đẩy xuống controller |
| Điều khiển CS | Core tự bật tắt CS quanh message, kể cả khi CS là GPIO |
| DMA mapping | Core map buffer của transfer thành scatterlist trước khi đưa xuống controller có DMA |

Khác với I2C, nơi mỗi adapter tự làm hết một giao dịch, SPI core làm nhiều việc hơn hẳn: nó đứng giữa quản lý hàng đợi, CS, DMA, runtime PM, chỉ đưa cho controller từng transfer một. Controller driver nhờ vậy rất gọn.

#### 3.1.2. Transfer và message

Dữ liệu được mô tả bằng hai struct: `spi_transfer` cho một đoạn dữ liệu, `spi_message` cho một chuỗi transfer:

```c
struct spi_transfer {
    const void *tx_buf;          /* dữ liệu gửi, NULL thì gửi 0 */
    void       *rx_buf;          /* chỗ nhận, NULL thì bỏ dữ liệu nhận */
    unsigned    len;             /* số byte, chung cho cả hai chiều */

    u32 speed_hz;                /* 0 là dùng spi->max_speed_hz */
    u8  bits_per_word;           /* 0 là dùng spi->bits_per_word */
    unsigned cs_change:1;        /* nhả CS sau transfer này */
    unsigned tx_nbits:4;         /* 1, 2, 4 dây cho dual/quad */
    unsigned rx_nbits:4;

    struct spi_delay delay;      /* chờ sau transfer, trước khi đổi CS */
    struct spi_delay word_delay; /* chờ giữa các word */
    ...
};

struct spi_message {
    struct list_head transfers;  /* danh sách spi_transfer */
    struct spi_device *spi;
    int status;                  /* kết quả, điền sau khi xong */
    unsigned actual_length;      /* số byte đã truyền */
    void (*complete)(void *context);   /* cho spi_async */
    void *context;
    ...
};
```

Quy tắc của một message:

```
CS   ‾‾‾‾\______________________________________/‾‾‾‾
         | transfer 0  | transfer 1  | transfer 2 |
MOSI      [cmd]          [0 0 0 0]     ...
MISO      [x]            [data...]     ...
```

- CS được kéo xuống trước transfer đầu và chỉ nhả sau transfer cuối. Chip thấy cả message là một lệnh liền mạch.
- Đặt `cs_change = 1` ở một transfer giữa message thì CS được nhả ra rồi kéo lại ngay sau transfer đó. Một số chip cần khe CS giữa lệnh và dữ liệu.
- Đặt `cs_change = 1` ở transfer cuối thì ngược lại: CS được giữ nguyên sau message. Hiếm dùng, chỉ khi chuỗi message phải liên tục.
- Mọi transfer trong message gửi tới cùng một `spi_device`. Message là đơn vị nguyên tử: core không xen message khác vào giữa.

Vì SPI song công, "đọc thanh ghi" thực chất là hai transfer: transfer đầu gửi lệnh đọc (bỏ qua dữ liệu nhận về), transfer sau gửi byte giả (thường là 0) để clock dữ liệu từ chip ra. Đó là lý do `tx_buf = NULL` nghĩa là gửi 0, còn `rx_buf = NULL` nghĩa là bỏ dữ liệu nhận.

#### 3.1.3. Khi controller đăng ký

Controller driver gọi `devm_spi_register_controller()`. Core làm lần lượt:

1. Chọn số bus: dùng alias `spiN` trong DT nếu có, nếu không cấp số động.
2. Kiểm tra cấu hình, lấy các chân `cs-gpios` nếu controller khai báo `use_gpio_descriptors`.
3. Đăng ký device `spiN` vào class `spi_master`.
4. Khởi tạo message queue và kthread pump, trừ khi controller tự xử lý message.
5. Duyệt node con trong DT, mỗi node thành một `spi_device` (mục 3.1.4).

#### 3.1.4. Khi một device được tạo

Với mỗi node con, core đọc:

| Property | Đi vào | Ý nghĩa |
| --- | --- | --- |
| `reg` | chip select | số chân CS trên controller, ví dụ `<0>` |
| `spi-max-frequency` | `spi->max_speed_hz` | tốc độ tối đa cho chip này |
| `spi-cpol`, `spi-cpha` | `spi->mode` | mode |
| `spi-cs-high` | `spi->mode` có `SPI_CS_HIGH` | CS tích cực mức cao |
| `spi-lsb-first` | `SPI_LSB_FIRST` | gửi bit thấp trước |
| `spi-3wire` | `SPI_3WIRE` | MOSI và MISO dùng chung một dây |
| `spi-tx-bus-width`, `spi-rx-bus-width` | `SPI_TX_DUAL`, `SPI_RX_QUAD`... | số dây dữ liệu |
| `interrupts` | `spi->irq` | chân ngắt của chip |

Rồi core đặt tên `spi<bus>.<cs>`, ví dụ `spi1.0`, gọi `spi_setup()` để controller kiểm tra cấu hình có làm được không, và đăng ký device. Nếu controller không hỗ trợ mode hoặc tốc độ yêu cầu, `spi_setup()` thất bại và device không được tạo. Dmesg sẽ có dòng `setup: unsupported mode bits` hoặc tương tự.

Khác với I2C, tốc độ là thuộc tính của từng chip chứ không của bus. Hai chip trên cùng bus có thể chạy 1 MHz và 20 MHz, controller tự đổi tốc độ khi chuyển chip.

#### 3.1.5. Match và probe

Thứ tự match giống I2C: `of_match_table`, ACPI, rồi `id_table` so với `modalias`. Trước khi gọi `probe()`, core phân giải `interrupts` vào `spi->irq` và gắn power domain.

:::warning Khai báo cả `id_table`
Với SPI, nên khai báo `id_table` song song với `of_match_table`, tên trong `id_table` là phần sau dấu phẩy của `compatible`. Core in cảnh báo `SPI driver ... has no spi_device_id for ...` khi thiếu, và một số đường nạp module tự động dựa vào bảng này.
:::

#### 3.1.6. Đường đi của một message

```mermaid
flowchart TD
    A["Protocol driver<br/>spi_sync(spi, &msg)"]
    V["__spi_validate()<br/>điền speed, bits_per_word mặc định<br/>kiểm tra controller hỗ trợ"]
    Q{"Hàng đợi<br/>đang trống?"}
    D["Chạy ngay trong context<br/>của người gọi"]
    P["Xếp vào hàng đợi<br/>kthread pump lấy ra sau"]
    M["prepare_message()<br/>map DMA, runtime PM resume"]
    CS1["Kéo CS"]
    T["transfer_one() cho từng spi_transfer"]
    CS2["Nhả CS"]
    F["Điền msg->status,<br/>đánh thức người gọi"]

    A --> V --> Q
    Q -->|có| D --> M
    Q -->|không| P --> M
    M --> CS1 --> T --> CS2 --> F
```

Vài điểm rút ra:

- Core tự điền các giá trị mặc định vào từng transfer, nên protocol driver chỉ cần đặt `tx_buf`, `rx_buf`, `len`.
- `spi_sync()` có đường tắt: khi hàng đợi trống, message chạy ngay trong thread của người gọi, không phải đánh thức kthread. Nhờ vậy độ trễ của giao dịch đơn lẻ rất thấp.
- Mọi việc giữa hai lần bật tắt CS thuộc về một message. Hai lần gọi `spi_sync()` liên tiếp là hai lần CS lên xuống, giống chuyện khe STOP ở I2C.
- Toàn bộ luồng có thể sleep, nên `spi_sync()` chỉ gọi được ở context cho phép sleep. Context nguyên tử phải dùng `spi_async()`, xem mục 5.4.

### 3.2. Controller

Mỗi controller SPI của SoC được đại diện bởi một `spi_controller`. Controller driver thường là `platform_driver`.

#### 3.2.1. Đối tượng đại diện cho một controller

Mỗi controller được mô tả bằng `struct spi_controller`:

```c
struct spi_controller {
    struct device dev;
    s16 bus_num;
    u16 num_chipselect;
    u32 mode_bits;              /* SPI_CPOL | SPI_CPHA | SPI_CS_HIGH... mà controller làm được */
    u32 bits_per_word_mask;     /* SPI_BPW_MASK(8) | SPI_BPW_MASK(16)... */
    u32 min_speed_hz;
    u32 max_speed_hz;
    bool use_gpio_descriptors;  /* để core lấy cs-gpios từ DT */
    bool auto_runtime_pm;       /* core tự resume controller trước mỗi message */

    int  (*setup)(struct spi_device *spi);
    void (*cleanup)(struct spi_device *spi);

    /* Cách 1: core lo hàng đợi và CS, controller chỉ làm từng transfer */
    void (*set_cs)(struct spi_device *spi, bool enable);
    int  (*transfer_one)(struct spi_controller *ctlr, struct spi_device *spi,
                         struct spi_transfer *xfer);
    int  (*prepare_message)(struct spi_controller *ctlr, struct spi_message *msg);
    void (*handle_err)(struct spi_controller *ctlr, struct spi_message *msg);

    /* Cách 2: controller tự làm cả message */
    int  (*transfer_one_message)(struct spi_controller *ctlr, struct spi_message *msg);

    /* DMA */
    bool (*can_dma)(struct spi_controller *ctlr, struct spi_device *spi,
                    struct spi_transfer *xfer);
    struct dma_chan *dma_tx, *dma_rx;
    ...
};
```

Controller driver có ba mức mà nó có thể chọn:

| Mức | Callback cài đặt | Core làm gì |
| --- | --- | --- |
| Đơn giản nhất | `transfer_one` và `set_cs` | hàng đợi, CS, delay, DMA mapping, kiểm tra lỗi |
| Trung bình | `transfer_one_message` | chỉ hàng đợi, controller tự lo CS và từng transfer |
| Tự làm hết | `transfer` | không gì cả, cách cũ, không nên dùng |

Driver mới gần như luôn chọn mức đầu.

#### 3.2.2. Các callback chính

- **`setup(spi)`**: gọi khi device được tạo hoặc khi protocol driver đổi cấu hình bằng `spi_setup()`. Controller kiểm tra mode, tốc độ, bits per word có làm được không, và chuẩn bị trạng thái riêng cho chip đó. Không được đụng vào bus vì có thể đang có message của chip khác.
- **`set_cs(spi, enable)`**: đặt mức logic cho chân CS thuộc controller. Tham số là mức điện của chân, core đã tính sẵn cực tính `SPI_CS_HIGH`. Không cần callback này nếu mọi CS là GPIO, vì core tự điều khiển GPIO.
- **`transfer_one(ctlr, spi, xfer)`**: đẩy một transfer ra dây. Trả 0 nếu đã xong đồng bộ. Trả số dương nếu transfer còn đang chạy (DMA hoặc ngắt), khi đó driver phải gọi `spi_finalize_current_transfer(ctlr)` lúc xong. Trả số âm nếu lỗi. Core chờ với timeout tính từ `len` và tốc độ, quá hạn thì in `SPI transfer timed out`.
- **`can_dma(ctlr, spi, xfer)`**: cho core biết transfer này có nên dùng DMA không. Thường chỉ trả `true` khi `len` đủ lớn, vì DMA cho vài byte còn chậm hơn PIO.

#### 3.2.3. Viết một controller driver

```c
static void my_spi_set_cs(struct spi_device *spi, bool level)
{
    struct my_spi *hw = spi_controller_get_devdata(spi->controller);
    u32 cs = spi_get_chipselect(spi, 0);

    my_spi_write(hw, REG_CS, level ? 0 : BIT(cs));   /* phần cứng: bit = 1 là kéo CS xuống */
}

static int my_spi_transfer_one(struct spi_controller *ctlr,
                               struct spi_device *spi,
                               struct spi_transfer *xfer)
{
    struct my_spi *hw = spi_controller_get_devdata(ctlr);

    /* cấu hình lại cho chip này: mode, tốc độ, độ dài word */
    my_spi_config(hw, spi->mode, xfer->speed_hz, xfer->bits_per_word);

    if (my_spi_use_dma(hw, xfer)) {       /* cùng điều kiện với can_dma() */
        my_spi_start_dma(hw, xfer);     /* core đã map buffer thành xfer->tx_sg, rx_sg */
        return 1;                       /* chưa xong, ngắt DMA sẽ gọi finalize */
    }

    return my_spi_pio(hw, xfer->tx_buf, xfer->rx_buf, xfer->len);  /* 0 khi xong */
}

static irqreturn_t my_spi_dma_done(int irq, void *data)
{
    struct spi_controller *ctlr = data;

    spi_finalize_current_transfer(ctlr);
    return IRQ_HANDLED;
}

static int my_spi_probe(struct platform_device *pdev)
{
    struct spi_controller *ctlr;
    struct my_spi *hw;

    ctlr = devm_spi_alloc_host(&pdev->dev, sizeof(*hw));
    if (!ctlr)
        return -ENOMEM;

    hw = spi_controller_get_devdata(ctlr);
    hw->base = devm_platform_ioremap_resource(pdev, 0);
    if (IS_ERR(hw->base))
        return PTR_ERR(hw->base);

    ctlr->dev.of_node          = pdev->dev.of_node;   /* để core tạo device từ node con */
    ctlr->num_chipselect       = 4;
    ctlr->mode_bits            = SPI_CPOL | SPI_CPHA | SPI_CS_HIGH;
    ctlr->bits_per_word_mask   = SPI_BPW_RANGE_MASK(4, 32);
    ctlr->max_speed_hz         = 48000000;
    ctlr->use_gpio_descriptors = true;
    ctlr->auto_runtime_pm      = true;
    ctlr->set_cs               = my_spi_set_cs;
    ctlr->transfer_one         = my_spi_transfer_one;

    return devm_spi_register_controller(&pdev->dev, ctlr);
}
```

Bốn điểm đáng chú ý:

- Giống I2C, `ctlr->dev.of_node` là cơ chế để node con trong DT thành `spi_device`.
- `mode_bits` là lời hứa với core: chip nào yêu cầu mode ngoài danh sách sẽ bị `spi_setup()` từ chối ngay. Không phải tự kiểm tra trong `transfer_one`.
- Controller không đọc DT của chip. Mode và tốc độ đã có sẵn trong `spi` và `xfer` khi `transfer_one` được gọi.
- `spi_get_chipselect(spi, 0)` thay cho truy cập thẳng `spi->chip_select` ở kernel cũ, vì kernel mới cho phép một device dùng nhiều CS.

#### 3.2.4. Node controller trong Device Tree

```dts
spi0: spi@48030000 {
    compatible = "ti,omap4-mcspi";
    reg = <0x48030000 0x400>;
    interrupts = <65>;
    #address-cells = <1>;          /* reg của node con là số CS */
    #size-cells = <0>;
    ti,spi-num-cs = <2>;
    dmas = <&edma 16 0>, <&edma 17 0>;
    dma-names = "tx0", "rx0";
    pinctrl-names = "default";
    pinctrl-0 = <&spi0_pins>;
    status = "okay";
};
```

Khi controller hết chân CS, hoặc chân CS phần cứng nằm ở chỗ bất tiện, dùng GPIO làm CS:

```dts
&spi0 {
    cs-gpios = <0>, <&gpio1 17 GPIO_ACTIVE_LOW>;   /* CS0 dùng chân của controller, CS1 là GPIO */
};
```

Phần tử `<0>` nghĩa là chip select đó vẫn dùng chân của controller. Cực tính của CS GPIO lấy theo cờ `GPIO_ACTIVE_LOW` trong `cs-gpios`, kết hợp với `spi-cs-high` của node con.

#### 3.2.5. Controller không cần phần cứng

`spi-gpio` tạo controller bằng GPIO thường, dùng thư viện `spi-bitbang`:

```dts
spi-gpio {
    compatible = "spi-gpio";
    #address-cells = <1>;
    #size-cells = <0>;
    sck-gpios  = <&gpio1 16 GPIO_ACTIVE_HIGH>;
    mosi-gpios = <&gpio1 17 GPIO_ACTIVE_HIGH>;
    miso-gpios = <&gpio1 18 GPIO_ACTIVE_HIGH>;
    cs-gpios   = <&gpio1 19 GPIO_ACTIVE_LOW>;
    num-chipselects = <1>;

    display@0 {
        compatible = "sitronix,st7735r";
        reg = <0>;
        spi-max-frequency = <1000000>;   /* bitbang chỉ đạt vài trăm kHz tới vài MHz */
    };
};
```

### 3.3. Device

Mỗi chip trên bus được đại diện bởi một `spi_device`, driver cho chip là một `spi_driver`.

#### 3.3.1. Đối tượng đại diện cho một chip

Mỗi chip được mô tả bằng `struct spi_device`:

```c
struct spi_device {
    struct device dev;
    struct spi_controller *controller;  /* bus mà chip nằm trên đó */
    u32  max_speed_hz;                  /* từ spi-max-frequency */
    u8   bits_per_word;                 /* mặc định 8 */
    u32  mode;                          /* SPI_MODE_x, SPI_CS_HIGH, SPI_LSB_FIRST... */
    int  irq;
    char modalias[SPI_NAME_SIZE];
    /* chip select: đọc bằng spi_get_chipselect(spi, 0) */
    ...
};
```

Khác với `i2c_client` chỉ có địa chỉ, `spi_device` mang toàn bộ cấu hình giao tiếp. Driver có thể sửa cấu hình rồi gọi `spi_setup()` để áp dụng, ví dụ chip yêu cầu word 16 bit:

```c
spi->bits_per_word = 16;
spi->mode = SPI_MODE_3;
ret = spi_setup(spi);
if (ret)
    return ret;      /* controller không làm được cấu hình này */
```

Thông thường mode nên lấy từ DT, driver chỉ ép khi chip chỉ làm được đúng một mode và DT khai báo sai sẽ làm chip không chạy.

#### 3.3.2. Đối tượng driver

Driver cho một họ chip được khai báo bằng `struct spi_driver`:

```c
struct spi_driver {
    const struct spi_device_id *id_table;
    int  (*probe)(struct spi_device *spi);
    void (*remove)(struct spi_device *spi);
    void (*shutdown)(struct spi_device *spi);
    struct device_driver driver;
};
```

Dữ liệu riêng theo biến thể chip lấy bằng `spi_get_device_match_data(spi)`, tương đương `i2c_get_match_data()`. Dữ liệu riêng của driver gắn bằng `spi_set_drvdata()` và lấy lại bằng `spi_get_drvdata()`.

#### 3.3.3. Trách nhiệm của protocol driver

Giống client I2C:

1. Kiểm tra cấu hình (mode, `bits_per_word`), gọi `spi_setup()` nếu phải đổi.
2. Đọc thanh ghi ID để chắc chip có mặt. Với SPI bước này còn quan trọng hơn I2C vì bus không báo lỗi khi chip vắng mặt.
3. Reset và cấu hình chip.
4. Lấy tài nguyên khác: `spi->irq`, GPIO reset, regulator.
5. Đăng ký lên class subsystem tương ứng.

### 3.4. Ghép ba tầng lại

| Struct | Tầng | Ai tạo | Tương ứng phần cứng |
| --- | --- | --- | --- |
| `spi_controller` | Controller | controller driver, trong `probe()` | Controller SPI của SoC, tức một bus |
| `spi_transfer` | Core | protocol driver | Một đoạn dữ liệu song công |
| `spi_message` | Core | protocol driver | Một lần giữ CS |
| `spi_device` | Device | core, từ node DT | Một chip trên một chân CS |
| `spi_driver` | Device | protocol driver, khai báo tĩnh | Không có, là phần mềm cho một họ chip |

## 4. Khai báo chip và viết protocol driver

### 4.1. Device Tree

```dts
&spi0 {
    status = "okay";

    flash@0 {
        compatible = "jedec,spi-nor";
        reg = <0>;                        /* CS0 */
        spi-max-frequency = <24000000>;
    };

    imu@1 {
        compatible = "vendor,foo";
        reg = <1>;                        /* CS1 */
        spi-max-frequency = <8000000>;
        spi-cpol;
        spi-cpha;                         /* mode 3 */
        interrupt-parent = <&gpio1>;
        interrupts = <28 IRQ_TYPE_EDGE_RISING>;
    };
};
```

`spi-max-frequency` gần như bắt buộc. Thiếu nó thì `max_speed_hz` bằng 0 và core dùng tốc độ tối đa của controller, thường quá nhanh cho chip.

### 4.2. Template protocol driver

```c
#include <linux/module.h>
#include <linux/spi/spi.h>

#define FOO_REG_WHOAMI     0x0f
#define FOO_WHOAMI_VALUE   0x6b
#define FOO_READ           BIT(7)       /* bit 7 = 1 khi đọc, quy ước của nhiều cảm biến */

struct foo {
    struct spi_device *spi;
    /* buffer cho spi_sync phải an toàn với DMA: không trên stack, nằm riêng cache line */
    u8 tx[2] __aligned(ARCH_DMA_MINALIGN);
    u8 rx[2];
};

static int foo_read_reg(struct foo *d, u8 reg, u8 *val)
{
    struct spi_transfer xfer = {
        .tx_buf = d->tx,
        .rx_buf = d->rx,
        .len    = 2,          /* byte 0: lệnh, byte 1: clock dữ liệu ra */
    };
    int ret;

    d->tx[0] = reg | FOO_READ;
    d->tx[1] = 0;

    ret = spi_sync_transfer(d->spi, &xfer, 1);
    if (ret)
        return ret;

    *val = d->rx[1];          /* rx[0] nhận về lúc đang gửi lệnh, vô nghĩa */
    return 0;
}

static int foo_probe(struct spi_device *spi)
{
    struct foo *d;
    u8 id;
    int ret;

    d = devm_kzalloc(&spi->dev, sizeof(*d), GFP_KERNEL);
    if (!d)
        return -ENOMEM;
    d->spi = spi;
    spi_set_drvdata(spi, d);

    ret = foo_read_reg(d, FOO_REG_WHOAMI, &id);
    if (ret)
        return dev_err_probe(&spi->dev, ret, "spi read failed\n");

    /* 0x00 hoặc 0xFF thường nghĩa là không có chip, sai mode hoặc sai dây */
    if (id != FOO_WHOAMI_VALUE)
        return dev_err_probe(&spi->dev, -ENODEV,
                             "unexpected whoami 0x%02x\n", id);

    dev_info(&spi->dev, "foo at CS%u, %u Hz, mode %u\n",
             spi_get_chipselect(spi, 0), spi->max_speed_hz,
             spi->mode & SPI_MODE_X_MASK);
    return 0;
}

static const struct of_device_id foo_of_match[] = {
    { .compatible = "vendor,foo" },
    { }
};
MODULE_DEVICE_TABLE(of, foo_of_match);

static const struct spi_device_id foo_id[] = {
    { "foo" },
    { }
};
MODULE_DEVICE_TABLE(spi, foo_id);

static struct spi_driver foo_driver = {
    .driver = {
        .name = "foo",
        .of_match_table = foo_of_match,
    },
    .probe    = foo_probe,
    .id_table = foo_id,
};
module_spi_driver(foo_driver);

MODULE_LICENSE("GPL");
```

Ví dụ này cố ý dùng `spi_sync_transfer()` để thấy rõ bản chất song công. Driver thật cho chip có thanh ghi sẽ dùng regmap ở mục 6, còn driver cho dữ liệu nhỏ thì dùng `spi_write_then_read()` ở mục 5.3 và không phải lo buffer DMA.

## 5. API truyền dữ liệu

### 5.1. Dựng message bằng tay

Cách tổng quát nhất, dùng khi cần nhiều transfer với cấu hình khác nhau:

```c
struct spi_transfer xfers[2] = {
    {
        .tx_buf = d->cmd,          /* gửi lệnh đọc 1 byte */
        .len    = 1,
    }, {
        .rx_buf = d->buf,          /* tx_buf = NULL: gửi 0 để clock dữ liệu ra */
        .len    = 6,
    },
};
struct spi_message msg;

spi_message_init(&msg);
spi_message_add_tail(&xfers[0], &msg);
spi_message_add_tail(&xfers[1], &msg);

ret = spi_sync(spi, &msg);
```

`spi_sync_transfer(spi, xfers, 2)` làm đúng ba dòng cuối trong một lời gọi. Khác với `i2c_transfer()`, `spi_sync()` trả 0 khi thành công, không phải số phần tử.

### 5.2. Tham số trong từng transfer

| Trường | Dùng khi |
| --- | --- |
| `speed_hz` | một phần giao dịch phải chậm hơn, ví dụ lệnh khởi tạo thẻ SD |
| `bits_per_word` | chip dùng word 9 bit hoặc 16 bit cho một phần dữ liệu |
| `cs_change` | chip cần nhả CS giữa lệnh và dữ liệu |
| `delay` | chip cần thời gian chờ sau lệnh, ví dụ 10 µs trước khi đọc kết quả |
| `word_delay` | chip chậm cần khe giữa các byte |
| `tx_nbits`, `rx_nbits` | flash dual/quad, thường do `spi-mem` lo |

```c
{
    .tx_buf = d->cmd,
    .len    = 1,
    .delay  = { .value = 10, .unit = SPI_DELAY_UNIT_USECS },
}
```

### 5.3. Helper cho trường hợp đơn giản

```c
int spi_write(struct spi_device *spi, const void *buf, size_t len);
int spi_read(struct spi_device *spi, void *buf, size_t len);

/* gửi n_tx byte rồi nhận n_rx byte trong cùng một lần giữ CS */
int spi_write_then_read(struct spi_device *spi,
                        const void *txbuf, unsigned n_tx,
                        void *rxbuf, unsigned n_rx);

ssize_t spi_w8r8(struct spi_device *spi, u8 cmd);       /* gửi 1 byte, nhận 1 byte */
ssize_t spi_w8r16(struct spi_device *spi, u8 cmd);      /* nhận 2 byte, little-endian */
ssize_t spi_w8r16be(struct spi_device *spi, u8 cmd);    /* nhận 2 byte, big-endian */
```

`spi_write_then_read()` đặc biệt tiện vì nó tự copy dữ liệu sang buffer nội bộ an toàn với DMA, nên truyền buffer trên stack cũng được. Đổi lại nó chỉ hợp với dữ liệu nhỏ, vài chục byte. Đọc thanh ghi trở thành:

```c
u8 cmd = FOO_REG_WHOAMI | FOO_READ, id;
ret = spi_write_then_read(spi, &cmd, 1, &id, 1);
```

Gọn hơn nhiều so với mục 4.2, và không có byte rác `rx[0]` vì helper bỏ phần nhận về trong lúc gửi.

`spi_w8r8()` và họ trả giá trị nhận được khi thành công và số âm khi lỗi, giống nhóm SMBus của I2C.

### 5.4. Truyền bất đồng bộ và ràng buộc context

| Hàm | Sleep | Gọi được từ |
| --- | --- | --- |
| `spi_sync()`, `spi_sync_transfer()`, các helper | có | process context, threaded IRQ, workqueue |
| `spi_async()` | không | mọi context, kể cả hard IRQ và khi giữ spinlock |

`spi_async()` xếp message vào hàng đợi rồi trả về ngay. Khi message xong, core gọi `msg->complete(msg->context)` từ context của kthread pump hoặc của ngắt controller. Buffer và message phải còn sống tới lúc đó, nên không bao giờ đặt chúng trên stack khi dùng `spi_async()`.

Đa số driver chỉ cần `spi_sync()` trong threaded IRQ, giống I2C. `spi_async()` dành cho driver cần độ trễ cực thấp, ví dụ driver CAN hoặc Ethernet qua SPI.

### 5.5. Buffer an toàn với DMA

Đây là lỗi riêng của SPI mà I2C ít gặp, vì controller SPI dùng DMA cho gần như mọi transfer đủ dài.

:::warning Buffer của `spi_sync()` không được nằm trên stack
Buffer truyền cho `spi_sync()` và `spi_async()` phải cấp phát bằng `kmalloc` (hoặc nằm trong struct cấp phát bằng `kmalloc`/`devm_kzalloc`), không được là biến cục bộ, biến `static const` hay vùng `vmalloc`. Stack có thể nằm ở vùng không map được cho DMA, và trên SoC không có cache coherent, buffer dùng chung cache line với dữ liệu khác sẽ bị hỏng âm thầm khi DMA xong.

Cách làm thường gặp: đặt buffer ở cuối struct riêng của driver, căn theo `ARCH_DMA_MINALIGN` (driver IIO dùng `IIO_DMA_MINALIGN`) để nó nằm trong cache line riêng. Hoặc dùng `spi_write_then_read()` cho dữ liệu nhỏ.
:::

## 6. regmap trên SPI

Chip SPI có thanh ghi gần như luôn đánh dấu đọc ghi bằng một bit trong byte địa chỉ. regmap xử lý chuyện đó qua cấu hình:

```c
#include <linux/regmap.h>

static const struct regmap_config foo_regmap_config = {
    .reg_bits       = 8,
    .val_bits       = 8,
    .read_flag_mask = 0x80,     /* đọc: bật bit 7 của byte địa chỉ */
    .write_flag_mask = 0x00,    /* ghi: để nguyên */
    .max_register   = 0x7f,
};

static int foo_probe(struct spi_device *spi)
{
    struct regmap *map;
    unsigned int id;

    map = devm_regmap_init_spi(spi, &foo_regmap_config);
    if (IS_ERR(map))
        return PTR_ERR(map);

    ret = regmap_read(map, FOO_REG_WHOAMI, &id);
    ...
}
```

Phần còn lại của driver dùng `regmap_read()`, `regmap_update_bits()`, `regmap_bulk_read()`... giống hệt trên I2C. Đây là cách một driver chạy được cho cả biến thể I2C lẫn SPI của cùng một chip: hai file nhỏ `foo_i2c.c` và `foo_spi.c` chỉ tạo regmap rồi gọi chung `foo_core_probe(dev, map)`. Xem `drivers/iio/accel/adxl345_*.c` hay `drivers/iio/pressure/bmp280-*.c` làm mẫu.

Một số chip cần thêm bit cho đọc nhiều byte liên tiếp (ví dụ bit 6 trên ADXL345). Trường hợp đó driver tự xử lý trong hàm đọc khối hoặc dùng `regmap_bus` riêng.

## 7. Sysfs của SPI

```
/sys/bus/spi/
├── devices/
│   ├── spi1.0 -> ../../../devices/.../spi_master/spi1/spi1.0
│   └── spi1.1
└── drivers/
    ├── spi-nor/
    └── spidev/

/sys/class/spi_master/
└── spi1/
    ├── device -> ../../../48030000.spi
    ├── spi1.0/
    │   ├── modalias          # spi:foo hoặc of:...
    │   ├── driver -> ...     # chỉ có khi đã bind
    │   ├── driver_override   # ép bind một driver khác
    │   ├── of_node -> ...
    │   └── statistics/
    └── statistics/           # thống kê của cả controller
```

Thư mục `statistics/` là công cụ debug rất tốt mà ít người biết:

| File | Ý nghĩa |
| --- | --- |
| `messages` | số message đã chạy |
| `transfers` | số transfer |
| `errors` | số message lỗi |
| `timedout` | số transfer quá hạn |
| `spi_sync`, `spi_sync_immediate`, `spi_async` | message đi theo đường nào |
| `bytes`, `bytes_tx`, `bytes_rx` | tổng số byte |
| `transfer_bytes_histo_*` | phân bố kích thước transfer |

Đọc `messages` trước và sau một thao tác cho biết driver có thực sự gửi gì xuống bus không. `spi_sync_immediate` cao cho thấy đường tắt ở mục 3.1.6 đang được dùng.

## 8. spidev: truy cập SPI từ user space

`spidev` là protocol driver đặc biệt: bind vào một `spi_device` và tạo `/dev/spidevB.C` (B là số bus, C là chip select). User space dùng nó để nói chuyện với chip chưa có driver, hoặc để thử nghiệm trước khi viết driver.

### 8.1. Bind spidev vào một chip

Khai báo `compatible = "spidev"` trong DT không còn được chấp nhận: driver từ chối và in `spidev listed directly in DT is not supported`. Lý do là DT mô tả phần cứng, mà "spidev" không phải phần cứng. Có hai cách đúng:

Cách 1: khai báo chip với `compatible` thật của nó, rồi ép bind spidev qua `driver_override`:

```bash
echo spidev > /sys/bus/spi/devices/spi1.0/driver_override
echo spi1.0 > /sys/bus/spi/drivers/spidev/bind
ls /dev/spidev1.0
```

Cách 2: dùng một `compatible` có sẵn trong bảng của `spidev.c`. Bảng này liệt kê vài thiết bị không có driver kernel riêng, ví dụ `rohm,dh2228fv`. Cách này hay gặp trong hướng dẫn trên mạng nhưng thực chất là mượn tên, nên ưu tiên cách 1.

:::tip Chip đã có driver thì dùng driver
Trước khi viết ứng dụng spidev, kiểm tra kernel đã có driver cho chip chưa. Một ADC MCP3008 dùng qua spidev phải tự tính toán từng byte, trong khi driver `mcp320x` có sẵn sẽ cho ngay `/sys/bus/iio/devices/.../in_voltage0_raw` với đúng scale. spidev hợp nhất cho giai đoạn bring-up và cho chip thật sự không có driver.
:::

### 8.2. Các ioctl

| ioctl | Việc |
| --- | --- |
| `SPI_IOC_WR_MODE`, `SPI_IOC_RD_MODE` | đặt và đọc mode (8 bit) |
| `SPI_IOC_WR_MODE32`, `SPI_IOC_RD_MODE32` | như trên nhưng đủ 32 bit cờ |
| `SPI_IOC_WR_BITS_PER_WORD` | đặt số bit mỗi word |
| `SPI_IOC_WR_MAX_SPEED_HZ` | đặt tốc độ mặc định |
| `SPI_IOC_MESSAGE(n)` | gửi một message gồm `n` phần tử `spi_ioc_transfer`, tương đương `spi_sync()` |

`read()` và `write()` trên `/dev/spidevB.C` cũng dùng được nhưng là bán song công: `write()` bỏ dữ liệu nhận, `read()` gửi toàn 0. Muốn song công hoặc nhiều transfer trong một lần giữ CS thì phải dùng `SPI_IOC_MESSAGE`.

### 8.3. Ví dụ C: đọc MCP3008

MCP3008 là ADC 10 bit, 8 kênh. Một lần đọc gồm 3 byte song công: byte đầu là bit start, byte hai chọn kênh, kết quả nằm ở 2 bit thấp của byte hai và cả byte ba nhận về.

```c
#include <fcntl.h>
#include <linux/spi/spidev.h>
#include <stdint.h>
#include <stdio.h>
#include <sys/ioctl.h>
#include <unistd.h>

static int mcp3008_read(int fd, int ch)
{
    uint8_t tx[3] = { 0x01, (uint8_t)(0x80 | (ch << 4)), 0x00 };
    uint8_t rx[3] = { 0 };
    struct spi_ioc_transfer tr = {
        .tx_buf        = (unsigned long)tx,
        .rx_buf        = (unsigned long)rx,
        .len           = 3,
        .speed_hz      = 1000000,
        .bits_per_word = 8,
    };

    if (ioctl(fd, SPI_IOC_MESSAGE(1), &tr) < 0)
        return -1;

    return ((rx[1] & 0x03) << 8) | rx[2];
}

int main(void)
{
    uint8_t mode = SPI_MODE_0;
    uint32_t speed = 1000000;
    int fd, ch;

    fd = open("/dev/spidev1.0", O_RDWR);
    if (fd < 0) {
        perror("open");
        return 1;
    }

    ioctl(fd, SPI_IOC_WR_MODE, &mode);
    ioctl(fd, SPI_IOC_WR_MAX_SPEED_HZ, &speed);

    for (ch = 0; ch < 8; ch++)
        printf("CH%d = %4d\n", ch, mcp3008_read(fd, ch));

    close(fd);
    return 0;
}
```

Buffer user space không cần an toàn với DMA: spidev tự copy sang buffer kernel. Đổi lại, mỗi message bị giới hạn bởi tham số module `spidev.bufsiz`, mặc định 4096 byte.

### 8.4. Công cụ spidev_test

Kernel source có sẵn `tools/spi/spidev_test.c`, build bằng `make -C tools/spi`:

```bash
# Gửi 3 byte, in cả TX và RX
spidev_test -D /dev/spidev1.0 -s 1000000 -v -p '\x01\x80\x00'
# TX | 01 80 00 ...
# RX | FF 02 A7 ...

# Test controller bằng loopback: nối dây MOSI với MISO
spidev_test -D /dev/spidev1.0 -s 10000000 -v -p 'HELLO'
# RX phải giống hệt TX
```

Loopback là bài test đầu tiên nên chạy khi bring-up một bus SPI mới: nó xác nhận pinmux, clock và controller mà không cần chip nào. RX khác TX nghĩa là vấn đề nằm ở SoC, chưa phải ở chip.

## 9. Ví dụ thực hành: MCP3008 trên BeagleBone Black

AM335x có hai controller McSPI. SPI0 đưa ra header P9 không đụng chức năng nào khác của board; SPI1 dùng chung chân với audio HDMI.

| Tín hiệu | Chân | Pinmux |
| --- | --- | --- |
| SCLK | P9_22 | `spi0_sclk`, mode 0, **bật input** |
| D0 (MISO mặc định) | P9_21 | `spi0_d0`, mode 0, input |
| D1 (MOSI mặc định) | P9_18 | `spi0_d1`, mode 0, output |
| CS0 | P9_17 | `spi0_cs0`, mode 0, output |

:::warning Chân SCLK của McSPI phải bật input
Controller McSPI của AM335x lấy mẫu dữ liệu nhận về dựa trên clock đọc ngược từ chính chân SCLK. Mux SCLK thành output thuần thì truyền đi vẫn chạy nhưng nhận về toàn rác hoặc toàn 0. Đây là lỗi kinh điển khi bring-up SPI trên AM335x.
:::

### 9.1. Device Tree

```dts
/ {
    vref_3v3: regulator-vref {
        compatible = "regulator-fixed";
        regulator-name = "mcp3008-vref";
        regulator-min-microvolt = <3300000>;
        regulator-max-microvolt = <3300000>;
        regulator-always-on;
    };
};

&am33xx_pinmux {
    spi0_pins: spi0-pins {
        pinctrl-single,pins = <
            AM33XX_PADCONF(AM335X_PIN_SPI0_SCLK, PIN_INPUT_PULLUP, MUX_MODE0)  /* P9_22 */
            AM33XX_PADCONF(AM335X_PIN_SPI0_D0,   PIN_INPUT_PULLUP, MUX_MODE0)  /* P9_21 */
            AM33XX_PADCONF(AM335X_PIN_SPI0_D1,   PIN_OUTPUT,       MUX_MODE0)  /* P9_18 */
            AM33XX_PADCONF(AM335X_PIN_SPI0_CS0,  PIN_OUTPUT,       MUX_MODE0)  /* P9_17 */
        >;
    };
};

&spi0 {
    status = "okay";
    pinctrl-names = "default";
    pinctrl-0 = <&spi0_pins>;

    adc@0 {
        compatible = "microchip,mcp3008";
        reg = <0>;
        spi-max-frequency = <1000000>;   /* MCP3008 ở 3.3V chịu tối đa khoảng 1.35 MHz */
        vref-supply = <&vref_3v3>;
    };
};
```

Nối MCP3008: VDD và VREF vào 3.3 V, AGND và DGND vào GND, CLK vào P9_22, DOUT vào P9_21, DIN vào P9_18, CS vào P9_17.

### 9.2. Kiểm tra

```bash
# Controller và device đã có?
ls /sys/class/spi_master/
ls /sys/bus/spi/devices/
# spi1.0     (số bus tuỳ alias trong DT)

# Driver đã bind?
ls -l /sys/bus/spi/devices/spi1.0/driver
# -> .../drivers/mcp320x

# Đọc qua IIO
cd /sys/bus/iio/devices/iio:device1
cat name                  # mcp3008
cat in_voltage0_raw       # 0 tới 1023
cat in_voltage_scale      # 3.222656250 = 3300 / 1024 mV

# Có thực sự có giao dịch trên bus?
cat /sys/class/spi_master/spi1/statistics/messages
```

Driver `mcp320x` là driver IIO, nên mọi thứ ở bài IIO áp dụng được: libiio, consumer trong kernel, `iio-hwmon`. Đây là minh hoạ rõ nhất cho hai trục độc lập ở bài Tổng quan: chip nằm trên bus SPI, đăng ký lên subsystem IIO.

## 10. Debug

### 10.1. Đọc hiện tượng

SPI không có ACK nên hầu hết lỗi phần cứng không sinh mã lỗi. Phải đọc từ dữ liệu:

| Hiện tượng | Nguyên nhân thường gặp |
| --- | --- |
| Đọc về toàn `0xFF` | MISO thả nổi có pull-up: chip không có nguồn, CS không tới chip, sai chân MISO |
| Đọc về toàn `0x00` | MISO bị kéo xuống, hoặc controller không lấy mẫu được (trên AM335x: SCLK chưa bật input) |
| Giá trị gần đúng, lệch một bit hoặc gấp đôi | sai mode, thường là CPHA |
| Đúng ở tốc độ thấp, sai ở tốc độ cao | dây dài, nhiễu, hoặc vượt tốc độ tối đa của chip |
| Byte đầu luôn rác | bình thường: byte nhận về khi đang gửi lệnh, bỏ qua |
| `probe` trả `-ENODEV` | thanh ghi ID không khớp: một trong các lỗi trên |
| `-EINVAL` khi `spi_setup()` | controller không hỗ trợ mode, bits per word hoặc tốc độ |
| `SPI transfer timed out` | lỗi phía controller: ngắt hoặc kênh DMA chưa cấu hình đúng |
| Không có `/dev/spidevB.C` | chưa bind spidev, xem mục 8.1 |

### 10.2. Thứ tự kiểm tra

```
1. Controller có lên?      ls /sys/class/spi_master/
2. Pinmux đúng?            cat /sys/kernel/debug/pinctrl/*/pinmux-pins | grep spi
3. Controller có chạy?     spidev_test loopback (mục 8.4)
4. Device đã được tạo?     ls /sys/bus/spi/devices/
5. Driver đã bind?         ls -l /sys/bus/spi/devices/spi1.0/driver
6. probe trả lỗi gì?       dmesg | grep -i spi
7. Có giao dịch không?     statistics/messages, hoặc tracepoint
```

### 10.3. Tracepoint

```bash
cd /sys/kernel/tracing
echo 1 > events/spi/spi_transfer_start/enable
echo 1 > events/spi/spi_transfer_stop/enable
cat trace_pipe
# spi_transfer_start: spi1.0 ... len=3 tx=[01-80-00] rx=[]
# spi_transfer_stop:  spi1.0 ... len=3 tx=[01-80-00] rx=[ff-02-a7]
```

Tracepoint cho thấy đúng byte driver gửi và byte nhận về, đủ để phân biệt lỗi driver (gửi sai lệnh) với lỗi phần cứng (gửi đúng nhưng nhận rác).

### 10.4. Đo bằng thiết bị

Logic analyzer bốn kênh trên SCLK, MOSI, MISO, CS là công cụ không thể thiếu với SPI, vì đây là cách duy nhất thấy được chip có trả lời hay không. Phần mềm như PulseView giải mã sẵn SPI, chỉ cần chọn đúng CPOL và CPHA. Nếu phải đổi mode trong phần mềm giải mã mới đọc ra dữ liệu hợp lý, thì DT đang khai báo sai mode.

## 11. Tổng kết

### 11.1. Luồng hoạt động

Với MCP3008 trên SPI0 của BBB:

1. DT khai báo `adc@0` dưới `&spi0` với `compatible`, `reg = <0>`, `spi-max-frequency`.
2. Controller driver `spi-omap2-mcspi` probe, đăng ký `spi_controller` với core.
3. Core duyệt node con, tạo `spi_device` `spi1.0` với CS0, 1 MHz, mode 0, gọi `setup()` của controller.
4. Core match `compatible` với driver `mcp320x`, gọi `probe()`.
5. Driver đăng ký lên IIO, xuất hiện `/sys/bus/iio/devices/iio:deviceN`.
6. User space đọc `in_voltage0_raw`, IIO gọi `read_raw()`, driver gọi `spi_sync()`.
7. Core kéo CS, gọi `transfer_one()` của McSPI, controller đẩy 3 byte ra dây và nhận 3 byte về, core nhả CS và trả kết quả.

Nhìn từ dưới lên: **phần cứng → controller driver → SPI core → protocol driver → class subsystem → user space**.

### 11.2. Checklist thêm một chip SPI mới

| Việc | Cách làm |
| --- | --- |
| 1. Tra mode và tốc độ tối đa | datasheet, phần timing diagram |
| 2. Kiểm tra chip đã có driver chưa | `grep -rn "<tên chip>" drivers/ Documentation/devicetree/bindings/` |
| 3. Mux chân, bật controller | pinctrl, `status = "okay"`; trên AM335x nhớ bật input cho SCLK |
| 4. Test controller | `spidev_test` loopback |
| 5. Thêm node chip | `compatible`, `reg` là số CS, `spi-max-frequency`, `spi-cpol`/`spi-cpha` |
| 6. Kiểm tra device và bind | `/sys/bus/spi/devices/`, symlink `driver` |
| 7. Nếu tự viết driver | đọc ID trong `probe()`, dùng regmap, buffer an toàn với DMA |
| 8. Khai báo cả `of_match_table` và `id_table` | tránh cảnh báo và lỗi nạp module |
| 9. Kiểm tra dữ liệu | tracepoint hoặc logic analyzer, đối chiếu datasheet |
| 10. Đăng ký lên class subsystem phù hợp | iio, mtd, net, input... thay vì để user space dùng spidev |

## Tham khảo

- `Documentation/spi/spi-summary.rst`: tổng quan kiến trúc.
- `Documentation/spi/spidev.rst`: giao diện spidev.
- `Documentation/devicetree/bindings/spi/spi-peripheral-props.yaml`: mọi property của node chip.
- `drivers/spi/spi.c`: toàn bộ core.
- `drivers/spi/spi-omap2-mcspi.c`: controller của AM335x.
- `drivers/iio/adc/mcp320x.c`: protocol driver ngắn, dễ đọc.
