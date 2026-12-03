# I2C Subsystem

## 1. Mở đầu

I2C là bus hai dây dùng để nối SoC với các chip ngoại vi tốc độ thấp: cảm biến, RTC, EEPROM, PMIC, GPIO expander, codec audio... Trên một board nhúng điển hình có vài bus I2C, mỗi bus treo từ một tới hàng chục chip.

Nếu không có subsystem, mỗi driver chip phải tự đọc ghi thanh ghi của controller I2C trong SoC. Hệ quả là:

- Driver cảm biến viết cho AM335x không chạy được trên STM32 vì controller khác nhau.
- Hai driver cùng dùng một bus không có cách nào tránh chen ngang giao dịch của nhau.
- Không có chỗ chung để mô tả "chip nào nằm ở địa chỉ nào trên bus nào", mỗi driver tự hard-code.

I2C subsystem (`drivers/i2c/`) tách bài toán làm ba phần: phần chung cho mọi bus và mọi chip (core), phần riêng của từng controller (adapter) và phần riêng của từng chip (client). Ba phần này là trục chính của cả bài.

## 2. Kiến trúc tổng thể

### 2.1. Mô hình ba tầng

```mermaid
flowchart TD
    US["User space<br/>(app, i2c-tools)"]
    DEV["i2c-dev<br/>/dev/i2c-N"]
    SUB["Class subsystem<br/>rtc, iio, input..."]
    Client["Client driver<br/>rtc-ds1307, at24..."]
    Core["I2C core"]
    Adapter["Adapter driver<br/>i2c-omap, i2c-imx, i2c-gpio..."]
    HW["I2C controller<br/>(phần cứng SoC)"]

    US -->|"/dev/rtc0, /sys/bus/iio..."| SUB
    US -->|"ioctl"| DEV
    SUB --> Client
    Client -->|"i2c_transfer()"| Core
    DEV -->|"i2c_transfer()"| Core
    Core -->|"algo->xfer()"| Adapter
    Adapter -->|"đọc/ghi thanh ghi"| HW
```

| Tầng | Vai trò | Ai viết | User space nhìn thấy |
| --- | --- | --- | --- |
| **I2C core** | Khung xương chung: đăng ký bus, tạo client từ Device Tree, match driver, định tuyến transaction, giả lập SMBus | Kernel | thư mục `/sys/bus/i2c/` chứa mọi adapter, client và driver I2C |
| **Adapter** | Điều khiển một controller I2C cụ thể | Nhà sản xuất SoC | mỗi adapter có thư mục `/sys/bus/i2c/devices/i2c-N`, với N là số bus. Khi nạp module `i2c-dev` thì có thêm file thiết bị `/dev/i2c-N` |
| **Client** | Điều khiển một chip cụ thể trên bus | Người viết driver thiết bị | mỗi chip có thư mục `/sys/bus/i2c/devices/N-00XX`, với N là số bus và 00XX là địa chỉ chip dạng hex 4 chữ số, ví dụ `1-0068` |

:::tip Ý nghĩa của phân tầng
Client driver (ví dụ RTC DS1307) không bao giờ truy cập trực tiếp vào thanh ghi của controller. Nó chỉ gọi `i2c_transfer()` hoặc `i2c_smbus_*()`. Core định tuyến lời gọi xuống đúng adapter driver. Nhờ vậy driver DS1307 chạy được trên AM335x, STM32, Allwinner... mà không cần sửa gì. Ngược lại, người viết adapter driver cho SoC mới cũng không cần biết trên bus sẽ có những chip nào.
:::

Một điểm cần chú ý: client driver thường không expose chip ra user space theo kiểu "I2C". Driver DS1307 đăng ký lên RTC subsystem nên user space thấy `/dev/rtc0`, driver TMP102 đăng ký lên hwmon nên user space thấy `/sys/class/hwmon/hwmon0`. I2C là một bus subsystem: nó chỉ là con đường để driver nói chuyện với chip, còn chip dùng để làm gì là việc của một class subsystem. Hai khái niệm này được định nghĩa ở bài [Tổng quan](../0.%20overview/README.md#1-subsystem-là-gì). Riêng `/dev/i2c-N` là cửa sau cho user space nói chuyện trực tiếp với bus, dùng khi thử nghiệm hoặc khi chip chưa có driver.

### 2.2. Tổ chức mã nguồn

```
linux/
├── drivers/i2c/
│   ├── i2c-core-base.c        # core: bus_type, adapter, client, match/probe, i2c_transfer
│   ├── i2c-core-smbus.c       # core: API i2c_smbus_*() và giả lập SMBus bằng i2c_msg
│   ├── i2c-core-of.c          # core: tạo client từ node con trong Device Tree
│   ├── i2c-core-acpi.c        # core: tạo client từ bảng ACPI
│   ├── i2c-core-slave.c       # core: chế độ slave (SoC đóng vai chip)
│   ├── i2c-boardinfo.c        # khai báo client tĩnh bằng code board (kiểu cũ)
│   ├── i2c-dev.c              # interface /dev/i2c-N cho user space
│   ├── i2c-mux.c              # khung chung cho I2C mux
│   ├── i2c-smbus.c            # SMBus alert, host notify
│   ├── i2c-stub.c             # adapter giả trong RAM để test
│   ├── algos/
│   │   └── i2c-algo-bit.c     # thuật toán bitbang dùng chung (i2c-gpio dùng cái này)
│   ├── busses/
│   │   ├── i2c-omap.c         # ─┐
│   │   ├── i2c-imx.c          #  ├─ adapter driver cho từng controller
│   │   ├── i2c-gpio.c         #  │
│   │   └── ...                # ─┘
│   └── muxes/
│       ├── i2c-mux-pca954x.c  # mux bằng chip PCA9548...
│       └── i2c-mux-gpio.c     # mux bằng GPIO
└── include/
    ├── linux/i2c.h            # i2c_adapter, i2c_client, i2c_driver, API cho driver
    └── uapi/linux/
        ├── i2c.h              # i2c_msg, cờ I2C_M_*, I2C_FUNC_*
        └── i2c-dev.h          # ioctl của /dev/i2c-N
```

| File | Thuộc tầng | Ý nghĩa |
| --- | --- | --- |
| `i2c-core-base.c` | Core | Trái tim của subsystem: `i2c_bus_type`, `i2c_add_adapter()`, `i2c_new_client_device()`, match và probe, `i2c_transfer()` |
| `i2c-core-smbus.c` | Core | Toàn bộ `i2c_smbus_*()`. Nếu adapter không làm SMBus bằng phần cứng thì file này dựng mảng `i2c_msg` tương đương |
| `i2c-core-of.c` | Core | Duyệt node con của controller trong DT, mỗi node thành một `i2c_client` |
| `i2c-dev.c` | Interface user space | Tạo `/dev/i2c-N` cho mỗi adapter, chuyển `ioctl` thành `i2c_transfer()` |
| `busses/i2c-*.c` | Adapter | Mỗi file là driver cho một loại controller. `i2c-omap.c` là controller của AM335x trên BeagleBone Black |
| `algos/i2c-algo-bit.c` | Adapter | Thư viện dùng chung cho adapter bitbang, adapter chỉ cần cung cấp hàm đặt và đọc mức SDA/SCL |
| `muxes/*.c` | Adapter | Mỗi nhánh của mux được đăng ký thành một adapter mới |
| Client driver | Client | Không nằm trong `drivers/i2c/` mà nằm trong thư mục của class subsystem mà chip đăng ký lên: `drivers/rtc/rtc-ds1307.c`, `drivers/hwmon/tmp102.c`, `drivers/iio/...`, `drivers/misc/eeprom/at24.c` |

Dòng cuối của bảng nói lên cách tổ chức: thư mục `drivers/i2c/` chỉ chứa core và adapter. Client driver nằm theo class subsystem của chip chứ không nằm theo bus.

## 3. Ba tầng của I2C subsystem

### 3.1. I2C core

Core là phần duy nhất mà cả adapter driver lẫn client driver đều nói chuyện cùng. Nó không biết gì về thanh ghi của controller hay thanh ghi của chip, việc của nó là quản lý đối tượng và điều phối giao dịch.

| Thành phần | Ý nghĩa |
| --- | --- |
| `i2c_bus_type` | Kiểu bus I2C đăng ký với device model. Nhờ nó kernel tạo ra thư mục `/sys/bus/i2c/`. Cả adapter lẫn client đều là device trên bus này, phân biệt bằng `i2c_adapter_type` và `i2c_client_type` |
| Bảng adapter | IDR ánh xạ số bus N sang `i2c_adapter`, dùng cho `i2c_get_adapter(N)` |
| `struct i2c_msg` | Đơn vị giao dịch chung giữa client, core và adapter |
| Bus lock | Mỗi adapter có một khoá, core giữ khoá đó trong suốt một lần `i2c_transfer()` |
| Bộ giả lập SMBus | Biến lời gọi `i2c_smbus_*()` thành `i2c_msg` khi adapter không hỗ trợ SMBus phần cứng |
| Bus recovery | Logic phát 9 xung clock để giải phóng bus bị treo, xem mục 11.4 |

#### 3.1.1. Đơn vị giao dịch chung

Mọi trao đổi trên bus dù xuất phát từ client driver, từ SMBus hay từ user space qua `/dev/i2c-N` đều được core quy về một mảng `struct i2c_msg` trước khi đưa xuống adapter:

```c
struct i2c_msg {
    __u16 addr;    /* địa chỉ slave 7 bit */
    __u16 flags;   /* 0 là ghi, I2C_M_RD là đọc, cùng các cờ khác */
    __u16 len;     /* số byte */
    __u8  *buf;    /* buffer dữ liệu */
};
```

**Quy tắc quan trọng:** Một mảng `i2c_msg` là một giao dịch liền mạch. Message đầu bắt đầu bằng `START`, giữa các message là `repeated START`, chỉ có một `STOP` ở cuối mảng. Không có luồng nào khác chen được vào giữa vì core giữ bus lock suốt cả mảng.

Đây là cách duy nhất đúng để đọc thanh ghi của chip: message đầu ghi số thanh ghi, message sau đọc dữ liệu. Nếu chia thành hai lần gọi riêng thì sẽ tạo ra một khoảng STOP ở giữa, trong khoảng đó một luồng khác có thể đổi giá trị thanh ghi của chip.

```c
u8 reg = 0x00, val;
struct i2c_msg msgs[2] = {
    { .addr = client->addr, .flags = 0,        .len = 1, .buf = &reg },
    { .addr = client->addr, .flags = I2C_M_RD, .len = 1, .buf = &val },
};
i2c_transfer(client->adapter, msgs, 2);
```

Các cờ trong `flags`:

| Cờ | Ý nghĩa |
| --- | --- |
| `I2C_M_RD` | message này là đọc |
| `I2C_M_TEN` | địa chỉ 10 bit |
| `I2C_M_RECV_LEN` | byte đầu tiên đọc về là độ dài phần còn lại (kiểu SMBus block read) |
| `I2C_M_NOSTART` | không phát repeated START trước message này, dữ liệu nối thẳng vào message trước |
| `I2C_M_STOP` | force phát STOP sau message này dù chưa hết mảng |
| `I2C_M_IGNORE_NAK` | coi NACK như ACK |
| `I2C_M_DMA_SAFE` | safe buffer cho DMA |

Ba cờ đầu là đủ cho gần như mọi chip. Các cờ còn lại tồn tại cho những chip không tuân theo chuẩn và chỉ dùng được khi adapter khai báo hỗ trợ.

#### 3.1.2. Khi adapter đăng ký

Adapter driver gọi `i2c_add_adapter()` hoặc `devm_i2c_add_adapter()` trong `probe()`. Core làm lần lượt:

1. Chọn số bus. Nếu node DT của controller có alias `i2cN` trong `/aliases` thì dùng N, nếu không thì cấp số trống nhỏ nhất. Đây là lý do số bus trên một board là cố định dù thứ tự probe thay đổi.
2. Khởi tạo bus lock, đặt `timeout` mặc định là 1 giây (`HZ`) nếu driver không đặt.
3. Đặt tên device `i2c-N` và đăng ký vào device model, xuất hiện `/sys/bus/i2c/devices/i2c-N` trên userspace.
4. Duyệt các node con của controller trong DT, mỗi node có `reg` hợp lệ trở thành một `i2c_client`.
5. Làm tương tự với bảng ACPI và với các client khai báo static bằng `i2c_register_board_info()`.
6. Phát thông báo trên bus. Module `i2c-dev` nhận được thông báo này và tạo `/dev/i2c-N`.
7. Chuẩn bị bus recovery nếu DT khai báo `scl-gpios` và `sda-gpios`.

#### 3.1.3. Khi một client được tạo

Dù client đến từ DT, từ `new_device` trong sysfs hay từ `i2c_new_client_device()` trong code thì cuối cùng đều đi qua cùng một hàm và cùng các bước:

1. Kiểm tra địa chỉ: địa chỉ 7 bit phải nằm trong `0x01` tới `0x7f`, 10 bit phải nhỏ hơn `0x400`.
2. Kiểm tra địa chỉ đã có client nào chiếm trên adapter này (và trên các adapter cha nếu là nhánh mux) chưa. Nếu có thì trả `-EBUSY` và in `Failed to register i2c client ... at 0x.. (-16)`. Thông báo này rất hay gặp khi DT khai báo trùng địa chỉ hoặc khi `new_device` một chip đã có trong DT.
3. Đặt tên device theo dạng `<bus>-<địa chỉ 4 chữ số hex>`, ví dụ `1-0068`. Client 10 bit có thêm `0xa000` vào địa chỉ, ví dụ `1-a050`.
4. Đăng ký vào device model. Từ đây device model đi tìm driver phù hợp.

#### 3.1.4. Match và probe

Khi có một client mới hoặc một `i2c_driver` mới, device model gọi hàm match của bus. Core thử lần lượt:

1. `of_match_table` của driver so với `compatible` của node DT.
2. `acpi_match_table` so với ACPI ID.
3. `id_table` so với `client->name`. Client tạo bằng `new_device` hay `I2C_BOARD_INFO` đi theo đường này.

Match được thì core gọi hàm probe của bus, hàm này chuẩn bị vài thứ trước khi gọi `probe()` của driver:

- Phân giải chân ngắt từ DT (`interrupts`) và gán vào `client->irq`.
- Nếu node có `wakeup-source` thì đánh dấu client có thể đánh thức hệ thống.
- Áp `assigned-clocks` nếu có, gắn power domain.
- Gọi `driver->probe(client)`. Nếu probe trả `-EPROBE_DEFER` thì client được đưa vào hàng chờ và thử lại sau khi có driver khác probe thành công.

### 3.2. Adapter

Mỗi controller I2C của SoC được đại diện bởi một `i2c_adapter` và mỗi adapter là một bus với số hiệu riêng. Adapter driver là driver của controller đó, thường là một `platform_driver` vì controller là khối IP nằm trong SoC.

#### 3.2.1. Đối tượng đại diện cho một bus

Mỗi bus được mô tả bằng `struct i2c_adapter`:

```c
struct i2c_adapter {
    struct module *owner;
    unsigned int class;
    const struct i2c_algorithm *algo;    /* cách thực hiện giao dịch */
    void *algo_data;

    const struct i2c_lock_operations *lock_ops;
    struct rt_mutex bus_lock;            /* bus lock mà core dùng */

    int timeout;                         /* jiffies, mặc định HZ */
    int retries;                         /* số lần thử lại khi -EAGAIN */
    struct device dev;                   /* device i2c-N trong device model */

    int nr;                              /* số bus N */
    char name[48];
    struct i2c_bus_recovery_info *bus_recovery_info;
    const struct i2c_adapter_quirks *quirks;
    ...
};
```

Adapter driver chỉ cần điền vài trường: `owner`, `algo`, `dev.parent`, `dev.of_node`, `name`. Phần còn lại do core quản lý.

#### 3.2.2. Bảng callback của adapter

Adapter cung cấp cho core một bảng callback, `struct i2c_algorithm`. Đây là phần thực sự nói chuyện với phần cứng:

```c
struct i2c_algorithm {
    /* Thực hiện biến mảng i2c_msg thành một giao dịch */
    int (*xfer)(struct i2c_adapter *adap, struct i2c_msg *msgs, int num);
    /* Như trên nhưng không được sleep */
    int (*xfer_atomic)(struct i2c_adapter *adap, struct i2c_msg *msgs, int num);

    /* Tùy chọn: thực hiện SMBus bằng phần cứng */
    int (*smbus_xfer)(struct i2c_adapter *adap, u16 addr,
                      unsigned short flags, char read_write,
                      u8 command, int size, union i2c_smbus_data *data);

    /* Adapter làm được những giao dịch nào */
    u32 (*functionality)(struct i2c_adapter *adap);

    /* Tùy chọn: chế độ slave */
    int (*reg_target)(struct i2c_client *client);
    int (*unreg_target)(struct i2c_client *client);
};
```

:::tip Tên cũ của các callback
Các kernel gần đây đổi tên `master_xfer` thành `xfer` và `reg_slave` thành `reg_target`. Tên cũ vẫn dùng được nhờ union trong struct nên đọc driver cũ thấy `.master_xfer` là cùng một thứ.
:::

`xfer` là callback duy nhất bắt buộc. Chỉ cần nó là core chạy được mọi thứ bên trên, kể cả toàn bộ API SMBus nhờ bộ giả lập.

`xfer_atomic` cần khi có thiết bị phải điều khiển qua I2C vào lúc hệ thống đã tắt ngắt, ví dụ PMIC nhận lệnh poweroff ở bước cuối cùng của quá trình tắt máy. Thiếu callback này thì core vẫn gọi `xfer` và in cảnh báo.

#### 3.2.3. Functionality

`functionality()` trả về một bitmask mô tả adapter làm được những gì. Client driver kiểm tra bitmask này qua `i2c_check_functionality()` và `i2cdetect -F` in ra chính nó.

| Cờ | Ý nghĩa |
| --- | --- |
| `I2C_FUNC_I2C` | làm được `i2c_transfer()` với mảng message tùy ý. Adapter chỉ làm SMBus thì không có cờ này |
| `I2C_FUNC_SMBUS_EMUL` | tổ hợp các cờ SMBus mà core giả lập được từ `I2C_FUNC_I2C` |
| `I2C_FUNC_10BIT_ADDR` | hỗ trợ địa chỉ 10 bit |
| `I2C_FUNC_PROTOCOL_MANGLING` | hỗ trợ các cờ lách chuẩn như `I2C_M_IGNORE_NAK` |
| `I2C_FUNC_NOSTART` | hỗ trợ `I2C_M_NOSTART` |
| `I2C_FUNC_SMBUS_*` | từng khuôn SMBus riêng lẻ: `QUICK`, `BYTE_DATA`, `WORD_DATA`, `I2C_BLOCK`... |
| `I2C_FUNC_SLAVE` | adapter làm được chế độ slave |

Gần như mọi controller trong SoC trả `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`. Adapter chỉ làm SMBus thường gặp trên PC, ví dụ controller SMBus trong chipset Intel.

#### 3.2.4. Quirks

Một số controller có giới hạn phần cứng: chỉ làm được giao dịch tối đa hai message hoặc message ghi không quá 255 byte. Thay vì để `xfer` tự kiểm tra, adapter khai báo giới hạn để core chặn từ trước:

```c
static const struct i2c_adapter_quirks my_quirks = {
    .flags        = I2C_AQ_COMB_WRITE_THEN_READ,
    .max_num_msgs = 2,
    .max_write_len = 255,
    .max_read_len  = 255,
};

i2c->adap.quirks = &my_quirks;
```

Khi client gửi giao dịch vượt giới hạn, core trả `-EOPNOTSUPP` và in rõ quirk nào bị vi phạm.

#### 3.2.5. Viết một adapter driver

Phần lớn người học driver chỉ viết client driver vì adapter driver cho SoC đã có trong kernel. Nhưng nhìn qua một adapter driver giúp hiểu rõ những gì xảy ra phía dưới `i2c_transfer()`.

```c
static int my_i2c_xfer(struct i2c_adapter *adap,
                       struct i2c_msg *msgs, int num)
{
    struct my_i2c *i2c = i2c_get_adapdata(adap);
    int i, ret;

    for (i = 0; i < num; i++) {
        /* message đầu phát START, các message sau phát repeated START,
           message cuối kết thúc bằng STOP */
        ret = my_i2c_do_msg(i2c, &msgs[i], i == 0, i == num - 1);
        if (ret) return ret;
    }

    return num;                  /* trả về số message đã truyền */
}

static u32 my_i2c_func(struct i2c_adapter *adap)
{
    return I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL;
}

static const struct i2c_algorithm my_i2c_algo = {
    .xfer          = my_i2c_xfer,
    .functionality = my_i2c_func,
};

static int my_i2c_probe(struct platform_device *pdev)
{
    struct my_i2c *i2c;

    i2c = devm_kzalloc(&pdev->dev, sizeof(*i2c), GFP_KERNEL);
    if (!i2c) return -ENOMEM;

    i2c->base = devm_platform_ioremap_resource(pdev, 0);
    if (IS_ERR(i2c->base)) return PTR_ERR(i2c->base);

    i2c->clk = devm_clk_get_enabled(&pdev->dev, NULL);
    if (IS_ERR(i2c->clk)) return PTR_ERR(i2c->clk);

    /* đọc clock-frequency, i2c-scl-rising-time-ns... từ DT */
    i2c_parse_fw_timings(&pdev->dev, &i2c->timings, true);
    my_i2c_setup_clock(i2c, i2c->timings.bus_freq_hz);

    i2c->adap.owner       = THIS_MODULE;
    i2c->adap.algo        = &my_i2c_algo;
    i2c->adap.dev.parent  = &pdev->dev;
    i2c->adap.dev.of_node = pdev->dev.of_node;   /* để core tạo client từ node con */
    strscpy(i2c->adap.name, "my-i2c", sizeof(i2c->adap.name));
    i2c_set_adapdata(&i2c->adap, i2c);

    return devm_i2c_add_adapter(&pdev->dev, &i2c->adap);
}
```

Bốn điểm đáng chú ý:

- `adap.dev.of_node` phải trỏ về node controller. Đây chính là cơ chế làm cho các node con trong DT tự động trở thành `i2c_client` ở bước 4 của mục 3.1.3. Quên dòng này thì bus vẫn lên nhưng không có chip nào được tạo.
- `xfer()` trả về số message đã truyền. Giá trị này đi thẳng ra `i2c_transfer()` mà client driver nhận được.
- Mã lỗi phải phản ánh đúng nguyên nhân: `-ENXIO` khi địa chỉ bị NACK, `-EREMOTEIO` khi dữ liệu bị NACK, `-ETIMEDOUT` khi bus không nhả, `-EAGAIN` khi mất arbitration.
- `functionality()` quyết định `i2c_check_functionality()` ở phía client trả về gì.

Hàm `my_i2c_do_msg()` là phần phụ thuộc phần cứng: ghi địa chỉ và độ dài vào thanh ghi controller, chờ ngắt báo xong, kiểm tra cờ NACK. Đó là phần duy nhất trong cả subsystem đụng tới thanh ghi.

#### 3.2.6. Node controller trong Device Tree

Node của adapter có vài property quyết định hành vi của cả bus:

```dts
i2c1: i2c@4802a000 {
    compatible = "ti,omap4-i2c";
    reg = <0x4802a000 0x1000>;
    interrupts = <71>;
    #address-cells = <1>;        /* địa chỉ client dài 1 cell */
    #size-cells = <0>;           /* client không có vùng địa chỉ */
    clock-frequency = <400000>;  /* tốc độ bus, mặc định 100000 */
    pinctrl-names = "default";
    pinctrl-0 = <&i2c1_pins>;
    status = "okay";
};
```

| Property | Ý nghĩa |
| --- | --- |
| `#address-cells = <1>` và `#size-cells = <0>` | bắt buộc với mọi node I2C controller vì client chỉ có địa chỉ chứ không có vùng nhớ |
| `clock-frequency` | tốc độ bus tính bằng Hz, áp cho toàn bus chứ không cho từng chip |
| `pinctrl-0` | nhóm chân SDA/SCL |
| `scl-gpios`, `sda-gpios` | cho phép core thực hiện bus recovery |
| `i2c-scl-rising-time-ns` | giúp controller tính lại timing khi pull-up yếu |

Tốc độ là thuộc tính của bus nên chip chậm nhất quyết định tất cả. Có một chip chỉ chạy 100 kHz thì cả bus phải để 100 kHz hoặc tách chip đó sang bus khác.

Số bus đặt bằng alias:

```dts
/ {
    aliases {
        i2c0 = &i2c0;
        i2c1 = &i2c1;
        i2c2 = &i2c2;
    };
};
```

Không có alias thì số bus phụ thuộc thứ tự probe và `/dev/i2c-1` có thể là controller khác nhau giữa hai lần boot.

#### 3.2.7. Adapter không cần phần cứng

Kernel có hai adapter đặc biệt rất hữu ích:

- `i2c-gpio` tạo một bus I2C bằng hai chân GPIO thường. Nó không tự làm giao dịch mà dùng `i2c-algo-bit`, chỉ cung cấp hàm đặt và đọc mức của hai chân. Chậm nhưng cứu được trường hợp controller của SoC bị lỗi hoặc chân đã dùng hết.

```dts
i2c-bitbang {
    compatible = "i2c-gpio";
    sda-gpios = <&gpio1 12 (GPIO_ACTIVE_HIGH | GPIO_OPEN_DRAIN)>;
    scl-gpios = <&gpio1 13 (GPIO_ACTIVE_HIGH | GPIO_OPEN_DRAIN)>;
    i2c-gpio,delay-us = <5>;        /* khoảng 100 kHz */
    #address-cells = <1>;
    #size-cells = <0>;

    sensor@48 { compatible = "ti,tmp102"; reg = <0x48>; };
};
```

- `i2c-stub` tạo một bus giả hoàn toàn trong bộ nhớ, mỗi địa chỉ có 256 thanh ghi giả. Dùng để test client driver khi chưa có phần cứng:

```bash
modprobe i2c-stub chip_addr=0x48
i2cdetect -l                          # thấy thêm "SMBus stub driver"
i2cset -y 11 0x48 0x00 0x19           # bơm giá trị vào thanh ghi giả (giả sử bus 11)
echo tmp102 0x48 > /sys/bus/i2c/devices/i2c-11/new_device
```

### 3.3. Client

Mỗi chip trên bus được đại diện bởi một `i2c_client` và driver cho chip đó là một `i2c_driver`. Đây là tầng mà phần lớn người viết driver làm việc.

#### 3.3.1. Đối tượng đại diện cho một chip

Mỗi chip được mô tả bằng `struct i2c_client`:

```c
struct i2c_client {
    unsigned short flags;         /* I2C_CLIENT_TEN, I2C_CLIENT_PEC, I2C_CLIENT_WAKE... */
    unsigned short addr;          /* địa chỉ 7 bit của chip */
    char name[I2C_NAME_SIZE];     /* tên chip, dùng để match với id_table */
    struct i2c_adapter *adapter;  /* bus mà chip nằm trên đó */
    struct device dev;            /* device N-00XX trong device model */
    int irq;                      /* chân ngắt đã phân giải từ DT */
    ...
};
```

Client không phải thứ driver tạo ra. Core tạo nó từ DT (hoặc từ sysfs, từ code board) trước khi có driver rồi trao cho driver qua tham số của `probe()`. Driver chỉ dùng hai trường: `client->adapter` để biết gửi giao dịch qua bus nào, `client->addr` để biết gửi tới địa chỉ nào. Hai trường này chính là thứ mà mọi API ở mục 5 cần.

:::warning Địa chỉ 7 bit và 8 bit
`addr` luôn là địa chỉ 7 bit và giá trị `reg` trong DT cũng vậy. Một số datasheet lại ghi địa chỉ 8 bit đã gộp bit R/W, ví dụ chip `0x68` được ghi là `0xD0` (ghi) và `0xD1` (đọc). Lấy nhầm số 8 bit đưa vào `reg` là nguyên nhân phổ biến nhất khiến probe trả `-ENXIO`. Nếu số trong datasheet lớn hơn `0x77` thì gần như chắc chắn đó là địa chỉ 8 bit, dịch phải một bit để ra địa chỉ đúng.
:::

#### 3.3.2. Đối tượng driver

Driver cho một họ chip được khai báo bằng `struct i2c_driver`:

```c
struct i2c_driver {
    int  (*probe)(struct i2c_client *client);
    void (*remove)(struct i2c_client *client);
    void (*shutdown)(struct i2c_client *client);

    void (*alert)(struct i2c_client *client, enum i2c_alert_protocol protocol,
                  unsigned int data);

    struct device_driver driver;           /* name, of_match_table, pm... */
    const struct i2c_device_id *id_table;  /* match theo tên */

    int (*detect)(struct i2c_client *client, struct i2c_board_info *info);
    const unsigned short *address_list;
    ...
};
```

:::tip Chữ ký của `probe` qua các phiên bản
Kernel cũ có `probe(client, id)` hai tham số và một trường `probe_new` một tham số. Từ 6.3 chỉ còn `probe(client)` một tham số. Driver cần dữ liệu riêng theo biến thể chip thì lấy qua `i2c_get_match_data()` ở mục 3.3.3, không cần tham số `id` nữa.
:::

#### 3.3.3. Trách nhiệm của client driver

Một client driver điển hình làm năm việc trong `probe()`:

1. Kiểm tra adapter làm được khuôn giao dịch mình cần (`i2c_check_functionality()`).
2. Xác nhận đúng chip bằng cách đọc thanh ghi ID. Đây cũng là lần đầu tiên driver chạm tới phần cứng, nên lỗi dây và địa chỉ lộ ra ở đây.
3. Đưa chip về trạng thái biết trước: reset mềm, cấu hình thanh ghi.
4. Lấy các tài nguyên khác: chân ngắt (`client->irq`), GPIO reset, regulator nguồn.
5. Đăng ký lên class subsystem tương ứng: `devm_rtc_register_device()`, `devm_iio_device_register()`, `devm_hwmon_device_register_with_info()`...

Một driver thường phục vụ nhiều biến thể của cùng họ chip. Dữ liệu riêng cho từng biến thể đặt vào trường `.data` của bảng match:

```c
struct foo_chip_info {
    unsigned int resolution;
    unsigned int num_channels;
};

static const struct foo_chip_info foo100_info = { .resolution = 12, .num_channels = 1 };
static const struct foo_chip_info foo200_info = { .resolution = 16, .num_channels = 4 };

static const struct of_device_id foo_of_match[] = {
    { .compatible = "vendor,foo100", .data = &foo100_info },
    { .compatible = "vendor,foo200", .data = &foo200_info },
    { }
};

static const struct i2c_device_id foo_id[] = {
    { "foo100", (kernel_ulong_t)&foo100_info },
    { "foo200", (kernel_ulong_t)&foo200_info },
    { }
};

static int foo_probe(struct i2c_client *client)
{
    /* Lấy từ of_match_table, ACPI hoặc id_table, tuỳ client match theo đường nào */
    const struct foo_chip_info *info = i2c_get_match_data(client);
    ...
}
```

Khai báo cả `id_table` lẫn `of_match_table` giúp driver dùng được với cả DT lẫn `new_device` từ sysfs.

Dữ liệu riêng của driver gắn vào client bằng `i2c_set_clientdata(client, data)` và lấy lại bằng `i2c_get_clientdata(client)`. Thực chất đây là `dev_set_drvdata()` trên `client->dev`.

## 4. Cơ chế probe & matching

Mục 3.1.5 đã nói core match theo thứ tự `of_match_table`, `acpi_match_table` rồi `id_table`. Chương này đi từ phía người viết driver: khai báo chip thế nào để core tạo được client và viết driver thế nào để core match được với client đó.

### 4.1. Khai báo thiết bị qua Device Tree

Đây là cách chuẩn để báo cho kernel biết có con chip nào trên bus nào:

```dts
&i2c1 {                          // node controller I2C của SoC
    status = "okay";
    clock-frequency = <400000>;

    rtc@68 {                     // một client
        compatible = "dallas,ds1307";
        reg = <0x68>;            // địa chỉ I2C = 0x68
    };

    eeprom@50 {
        compatible = "atmel,24c256";
        reg = <0x50>;
    };
};
```

- `reg` chính là địa chỉ 7-bit của chip -> đi vào `client->addr`.
- `compatible` được so với `of_match_table` của driver để chọn driver.

### 4.2. Template một client driver đơn giản

```c
#include <linux/i2c.h>
#include <linux/module.h>

#define FOO_REG_ID      0x0f
#define FOO_CHIP_ID     0x5a

static int foo_probe(struct i2c_client *client)
{
    int ret;

    /* kiểm tra khả năng của bus nếu cần */
    if (!i2c_check_functionality(client->adapter, I2C_FUNC_I2C))
        return -EOPNOTSUPP;

    /* xác nhận đúng chip trước khi làm gì khác */
    ret = i2c_smbus_read_byte_data(client, FOO_REG_ID);
    if (ret < 0)
        return dev_err_probe(&client->dev, ret, "chip not responding\n");
    if (ret != FOO_CHIP_ID)
        return dev_err_probe(&client->dev, -ENODEV, "unexpected chip id 0x%02x\n", ret);

    dev_info(&client->dev, "probed at addr 0x%02x\n", client->addr);
    return 0;
}

static const struct i2c_device_id foo_id[] = {
    { "foo" },
    { }
};
MODULE_DEVICE_TABLE(i2c, foo_id);

static const struct of_device_id foo_of_match[] = {
    { .compatible = "vendor,foo" },
    { }
};
MODULE_DEVICE_TABLE(of, foo_of_match);

static struct i2c_driver foo_driver = {
    .driver = {
        .name           = "foo",
        .of_match_table = foo_of_match,
    },
    .probe    = foo_probe,
    .id_table = foo_id,
};
module_i2c_driver(foo_driver);

MODULE_DESCRIPTION("foo I2C driver");
MODULE_LICENSE("GPL");
```

Driver này không cần `remove()` vì không cấp phát gì ngoài API `devm_*`. Khi driver dùng `devm_*` cho mọi tài nguyên, `remove()` thường bị bỏ hẳn.

`MODULE_DEVICE_TABLE` sinh bảng alias để udev tự `modprobe` đúng module khi client xuất hiện. Thiếu dòng này thì driver build thành module sẽ không tự nạp, phải `modprobe` tay.

### 4.3. Tạo client không qua Device Tree

Device Tree là cách chuẩn nhưng có hai trường hợp cần tạo client bằng code, ví dụ khi một chip chỉ xuất hiện sau khi một driver khác đã chạy:

```c
/* Khai báo chip ở địa chỉ 0x68 trên adapter đã có */
static struct i2c_board_info info = {
    I2C_BOARD_INFO("ds1307", 0x68),
};

struct i2c_client *client = i2c_new_client_device(adapter, &info);
if (IS_ERR(client))
    return PTR_ERR(client);

/* Khi không dùng nữa */
i2c_unregister_device(client);
```

Lấy adapter theo số bus bằng `i2c_get_adapter(1)`, và nhớ `i2c_put_adapter()` sau khi xong.

Ngoài ra I2C core còn hỗ trợ dò thiết bị bằng cách thử đọc, qua trường `detect` và `address_list` của `i2c_driver`. Cách này chỉ dùng cho những chip có thể nhận dạng chắc chắn qua thanh ghi ID, và trên hệ thống nhúng gần như không cần vì Device Tree đã mô tả đủ.

### 4.4. Nhận interrupt từ chip

Chip I2C báo sự kiện bằng một chân riêng, không phải qua bus. Chân đó khai báo trong node client và kernel đã phân giải sẵn vào `client->irq`:

```dts
mpu6050@68 {
    compatible = "invensense,mpu6050";
    reg = <0x68>;
    interrupt-parent = <&gpio1>;
    interrupts = <28 IRQ_TYPE_EDGE_RISING>;
};
```

```c
static int foo_probe(struct i2c_client *client)
{
    ...
    return devm_request_threaded_irq(&client->dev, client->irq,
                                     NULL, foo_thread_fn,
                                     IRQF_ONESHOT,
                                     dev_name(&client->dev), data);
}
```

Phải dùng threaded IRQ chứ không dùng ISR thường, vì việc đầu tiên cần làm khi có ngắt thường là đọc thanh ghi trạng thái của chip, và đọc I2C có thể sleep. Truyền `handler = NULL` để kernel dùng handler mặc định, khi đó `IRQF_ONESHOT` là bắt buộc.

## 5. API giao tiếp dữ liệu

I2C Core cung cấp 2 nhóm API cho client driver: nhóm thô làm việc trực tiếp với `i2c_msg` và nhóm SMBus đóng gói sẵn các khuôn giao dịch thường gặp.

### 5.1. Giao dịch tuỳ ý bằng mảng message

Cho phép gửi một chuỗi `i2c_msg` tùy ý, dùng khi cần điều khiển chính xác START/STOP/repeated-START.

```c
int i2c_transfer(struct i2c_adapter *adap, struct i2c_msg *msgs, int num);
```

Toàn bộ mảng được thực hiện trong một giao dịch liền mạch, giữa các message là repeated START. Đây là cách duy nhất đúng để đọc một thanh ghi của chip có con trỏ thanh ghi:

```c
static int foo_read_reg(struct i2c_client *client, u8 reg, u8 *val)
{
    struct i2c_msg msgs[2] = {
        { .addr = client->addr, .flags = 0,        .len = 1, .buf = &reg },
        { .addr = client->addr, .flags = I2C_M_RD, .len = 1, .buf = val  },
    };
    int ret;

    ret = i2c_transfer(client->adapter, msgs, ARRAY_SIZE(msgs));
    if (ret < 0)
        return ret;                 /* lỗi bus, xem bảng errno ở mục 11.1 */
    if (ret != ARRAY_SIZE(msgs))
        return -EIO;                /* chỉ gửi được một phần */

    return 0;
}
```

Giá trị trả về là số message đã truyền được, không phải 0 khi thành công. Kiểm tra thiếu điều kiện này là lỗi hay gặp.

Những chip có thanh ghi dài hơn một byte, ví dụ EEPROM với địa chỉ 16 bit, cũng xử lý bằng cách này: message đầu dài 2 byte.

### 5.2. Helper cho trường hợp đơn giản

Khi chip không có con trỏ thanh ghi, chỉ nhận một luồng byte, dùng hai helper gọn hơn:

```c
int i2c_master_send(const struct i2c_client *client, const char *buf, int count);
int i2c_master_recv(const struct i2c_client *client, char *buf, int count);
```

Mỗi hàm là một giao dịch riêng, tức có STOP ở cuối. Ghép hai hàm này để đọc thanh ghi là tạo ra khe hở đã nói ở mục 3.1.2, nên đừng dùng cho mục đích đó.

### 5.3. API SMBus

SMBus là một tập con của I2C. Đa số chip đều theo mô hình thanh ghi, nên các hàm này rất tiện:

```c
s32 i2c_smbus_read_byte_data(client, u8 command);        // đọc 1 byte tại reg
s32 i2c_smbus_write_byte_data(client, u8 command, u8 value);
s32 i2c_smbus_read_word_data(client, u8 command);        // đọc 2 byte
s32 i2c_smbus_write_word_data(client, u8 command, u16 value);
s32 i2c_smbus_read_i2c_block_data(client, u8 command, u8 length, u8 *values);
```

Giá trị trả về là dữ liệu khi thành công và số âm khi lỗi, nên luôn kiểm tra `< 0` trước khi dùng:

```c
s32 val = i2c_smbus_read_byte_data(client, REG_STATUS);
if (val < 0)
    return val;
```

:::warning Bẫy thứ tự byte của word data
SMBus quy định word là little-endian, tức byte đọc về đầu tiên là byte thấp. Nhưng phần lớn chip cảm biến lại gửi byte cao trước theo kiểu big-endian. Dùng `i2c_smbus_read_word_data()` cho những chip đó sẽ ra giá trị bị đảo byte, ví dụ đọc 0x1234 thành 0x3412.

Khi chip gửi byte cao trước, dùng bản swapped:

```c
s32 i2c_smbus_read_word_swapped(client, u8 command);
s32 i2c_smbus_write_word_swapped(client, u8 command, u16 value);
```

Giá trị đọc về nhìn hợp lý nhưng sai một cách có hệ thống thì đây là chỗ cần kiểm tra đầu tiên. Lệnh `i2cget -y 1 0x68 0x00 w` ở mục 8 cũng theo quy ước little-endian của SMBus nên biểu hiện y như vậy.
:::

Hai khuôn ít gặp hơn nhưng hữu ích:

- `i2c_smbus_read_block_data()` theo đúng chuẩn SMBus, byte đầu tiên slave trả về là số byte còn lại. Khác với `read_i2c_block_data()` là khuôn I2C thuần, đọc đúng số byte ta yêu cầu. Phần lớn chip dùng khuôn I2C thuần.
- `i2c_smbus_write_byte()` và `i2c_smbus_read_byte()` không có tham số thanh ghi, dùng cho chip chỉ có một thanh ghi duy nhất.

### 5.4. Chọn API nào

:::tip Nên dùng cái nào?
- Chip theo mô hình thanh ghi đơn giản -> dùng SMBus cho gọn.
- Chip cần đọc/ghi khối lớn hoặc timing đặc biệt -> dùng `i2c_transfer` với mảng `i2c_msg`.
- Nếu adapter không hỗ trợ SMBus bằng phần cứng, Core sẽ tự giả lập SMBus bằng `i2c_transfer`, nên hầu như luôn dùng được.
:::

Có thể kiểm tra khả năng của bus:

```c
u32 func = i2c_get_functionality(adapter);
// I2C_FUNC_I2C, I2C_FUNC_SMBUS_BYTE_DATA, I2C_FUNC_SMBUS_WORD_DATA...
```

Trong `probe()`, cách viết thường gặp là chặn sớm nếu adapter không làm được khuôn mình cần:

```c
if (!i2c_check_functionality(client->adapter, I2C_FUNC_SMBUS_BYTE_DATA))
    return -EOPNOTSUPP;
```

Điều này cần với adapter hạn chế, ví dụ một số controller chỉ làm được SMBus mà không làm được I2C thuần, nên `i2c_transfer` với message dài sẽ thất bại.

Thực tế, driver cho chip có nhiều thanh ghi hiếm khi gọi trực tiếp nhóm API nào trong hai nhóm trên, mà dùng regmap ở mục 9.

### 5.5. Ràng buộc về context

Một giao dịch I2C mất hàng chục tới hàng trăm microsecond và slave còn có thể kéo dài thêm bằng clock stretching. Vì vậy mọi API I2C ở trên đều có thể sleep:

- Gọi được: `probe()`, `remove()`, các callback của file_operations, sysfs `show`/`store`, workqueue, threaded IRQ, runtime PM callback.
- Không gọi được: hard IRQ handler, tasklet, timer callback, hoặc khi đang giữ spinlock.

Khi cần đọc chip ngay lúc có ngắt thì dùng threaded IRQ như ở mục 4.4. Khi cần đọc định kỳ thì dùng `delayed_work` chứ không dùng `timer_list`.

Core tự khoá bus cho mỗi lần gọi `i2c_transfer()`, nên hai driver trên cùng bus không chen vào nhau. Chỉ khi cần giữ bus qua nhiều giao dịch liên tiếp mới phải khoá tay bằng `i2c_lock_bus()` và `i2c_unlock_bus()`, và trường hợp này rất hiếm.

## 6. Sysfs của I2C

I2C subsystem expose cấu trúc của nó qua sysfs tại `/sys/bus/i2c/`. Đây là nơi để quan sát và điều khiển bus từ user space.

### 6.1. Cấu trúc thư mục

```
/sys/bus/i2c/
├── devices/            # tất cả adapter và client hiện có
│   ├── i2c-0           # adapter (bus) số 0
│   ├── i2c-1
│   ├── 1-0068          # client: bus 1, địa chỉ 0x68
│   └── 1-0050          # client: bus 1, địa chỉ 0x50
├── drivers/            # các i2c_driver đã đăng ký
│   ├── ds1307/
│   └── at24/
├── drivers_probe
├── drivers_autoprobe
└── uevent
```

:::tip Quy ước tên
- Adapter hiển thị dạng `i2c-N` (N = số bus).
- Client hiển thị dạng `B-XXXX` với `B` là số bus và `XXXX` là địa chỉ 7-bit ở dạng hex 4 chữ số. Ví dụ `1-0068` = chip ở bus 1, địa chỉ `0x68`.
:::

### 6.2. Thuộc tính của adapter

Thư mục một adapter, ví dụ `/sys/bus/i2c/devices/i2c-1/`:

| File | Kiểu | Ý nghĩa |
| --- | --- | --- |
| `name` | R | Tên adapter (thường là tên controller SoC, ví dụ `mv64xxx_i2c`). `i2cdetect -l` lấy từ đây. |
| `new_device` | W | Tạo client thủ công. Ghi `<tên_chip> <địa_chỉ>`, ví dụ `echo ds1307 0x68`. |
| `delete_device` | W | Gỡ một client đã tạo qua `new_device`. Ghi địa chỉ, ví dụ `echo 0x68`. |
| `of_node` | symlink | Trỏ tới node Device Tree của controller (chỉ có khi khai báo bằng DT). |
| `device` | symlink | Trỏ ngược lên thiết bị cha (controller trong `/sys/devices/...`). |
| `subsystem` | symlink | Trỏ tới `/sys/bus/i2c`. |
| `i2c-dev/i2c-1/` | thư mục | Xuất hiện khi module `i2c-dev` được nạp, chứa `dev` (số major:minor của `/dev/i2c-1`). |

### 6.3. Thuộc tính của client

Thư mục một client, ví dụ `/sys/bus/i2c/devices/1-0068/`:

| File | Kiểu | Ý nghĩa |
| --- | --- | --- |
| `name` | đọc | Tên chip mà client mang (do DT/`new_device`/`id_table` đặt). |
| `driver` | symlink | Trỏ tới driver đang bind. Không tồn tại nếu chưa bind, đây là cách nhanh nhất để kiểm tra probe có thành công hay không. |
| `modalias` | đọc | Chuỗi để udev/kernel chọn module, ví dụ `i2c:ds1307` hoặc `of:N...Tdallas,ds1307`. |
| `uevent` | đọc/ghi | Đọc ra các biến môi trường (MODALIAS, OF_...); ghi `add`/`change` để phát lại uevent. |
| `of_node` | symlink | Trỏ tới node DT của chip (nếu khai báo bằng DT). |
| `power/` | thư mục | Điều khiển runtime PM của chip. |
| (tùy driver) | - | Các attribute riêng do client driver tạo. Ví dụ hwmon xuất `temp1_input`; nhiều driver còn đăng ký lên subsystem khác, khi đó phần lớn thông tin và điều khiển của chip nằm trong thư mục của subsystem đó (`/sys/class/rtc/rtc0`, `/sys/class/leds/<tên>`...) chứ không nằm trong thư mục client này. |

### 6.4. Thuộc tính của driver

Mỗi `i2c_driver` đã đăng ký nằm ở `/sys/bus/i2c/drivers/<tên_driver>/`, ví dụ `/sys/bus/i2c/drivers/rtc-ds1307/`:

| File | Kiểu | Ý nghĩa |
| --- | --- | --- |
| `<B-XXXX>` | symlink | Với mỗi client mà driver này đang điều khiển, thư mục driver có một symlink mang tên client đó (ví dụ `1-0068`), trỏ về thư mục của client. Đây là chiều ngược của `driver` bên client. |
| `bind` | ghi | Ghi tên một client (ví dụ `1-0068`) để ép bind driver này vào nó. |
| `unbind` | ghi | Ghi tên client để gỡ bind (gọi `remove()`) mà không xoá client. |
| `new_id` | ghi | Thêm động một cặp `<vendor> <device>` / tên để driver nhận thêm chip mới lúc chạy. |
| `uevent` | ghi | Phát lại uevent cho driver. |
| `module` | symlink | Trỏ tới `/sys/module/<tên>` của module chứa driver (nếu là module). |

Ngoài ra, ở cấp bus có 2 file điều khiển việc tự dò:

| File | Ý nghĩa |
| --- | --- |
| `/sys/bus/i2c/drivers_autoprobe` | `1` (mặc định) = tự động match & probe khi có device/driver mới; `0` = tắt. |
| `/sys/bus/i2c/drivers_probe` | Ghi tên một client để yêu cầu bus thử probe lại nó ngay. |

### 6.5. Thêm / gỡ thiết bị bằng thủ công

Rất hữu ích khi thử nghiệm một chip mà chưa khai báo trong DTS:

```bash
# Thêm chip ds1307 tại địa chỉ 0x68 trên bus 1
echo ds1307 0x68 > /sys/bus/i2c/devices/i2c-1/new_device

# Gỡ nó ra
echo 0x68 > /sys/bus/i2c/devices/i2c-1/delete_device
```

Sau khi `new_device` thì core sẽ tạo `i2c_client`, tìm driver phù hợp và gọi `probe()`.

## 7. Giao diện i2c-dev

Sysfs cho ta quan sát và quản lý cấu trúc bus, nhưng để đọc/ghi dữ liệu thực sự với một chip từ user space, ta dùng module `i2c-dev`. Khi nạp (`modprobe i2c-dev`), nó tạo một character device cho mỗi adapter: `/dev/i2c-0`, `/dev/i2c-1`... Đây là cách một chương trình user space "rở thành master trên bus.

:::tip Quan hệ giữa các thành phần
`i2c-dev` không phải client driver của một chip nào. Với mỗi adapter nó tạo một character device, và mỗi lần `open()` nó tạo một `i2c_client` ẩn danh (không đăng ký vào bus, không hiện trong sysfs) chỉ để giữ địa chỉ mà `ioctl(I2C_SLAVE)` chọn. Mọi `read`, `write`, `ioctl` sau đó đều thành `i2c_transfer()` hoặc `i2c_smbus_xfer()` trên adapter, tức đi qua đúng con đường ở mục 3.1.6 như client driver trong kernel. Còn `i2c-tools` (mục 8) chỉ là bộ chương trình dòng lệnh gọi vào chính giao diện `/dev/i2c-N` này.
:::

### 7.1. Ba cách giao tiếp qua character device

Sau khi `open("/dev/i2c-1", O_RDWR)`, có 3 cách gửi giao dịch:

| Cách | Cơ chế | Khi nào dùng |
| --- | --- | --- |
| `read()` / `write()` thường | Đọc/ghi thô một chiều tới địa chỉ đã chọn bằng `ioctl(I2C_SLAVE)` | Giao dịch đơn giản, một chiều |
| `ioctl(I2C_RDWR)` | Gửi mảng `i2c_msg` - tương đương `i2c_transfer()` trong kernel | Cần repeated-START, đọc/ghi liền mạch |
| `ioctl(I2C_SMBUS)` | Gọi một khuôn SMBus - tương đương `i2c_smbus_*()` | Chip theo mô hình thanh ghi |

### 7.2. Chọn địa chỉ slave rồi read/write thô

```c
int fd = open("/dev/i2c-1", O_RDWR);

/* Chọn địa chỉ chip (0x68). Dùng I2C_SLAVE_FORCE nếu địa chỉ đã bị kernel driver chiếm */
ioctl(fd, I2C_SLAVE, 0x68);

/* Ghi địa chỉ thanh ghi 0x00 rồi đọc 1 byte - LƯU Ý: đây là 2 giao dịch riêng,
   có STOP ở giữa, KHÔNG phải repeated-START */
u8 reg = 0x00, val;
write(fd, &reg, 1);
read(fd, &val, 1);

close(fd);
```

:::warning `write()` rồi `read()` không phải repeated-START
Hai lời gọi tách rời sẽ tạo START–...–STOP rồi START–...–STOP. Nhiều chip yêu cầu **repeated-START** (không có STOP ở giữa) để giữ "con trỏ thanh ghi". Với các chip đó phải dùng `I2C_RDWR` bên dưới.
:::

### 7.3. Ghép nhiều message trong một giao dịch

Đây là cách đúng để "ghi reg rồi đọc" trong một giao dịch liền mạch:

```c
u8 reg = 0x00, val;
struct i2c_msg msgs[2] = {
    { .addr = 0x68, .flags = 0,        .len = 1, .buf = &reg },
    { .addr = 0x68, .flags = I2C_M_RD, .len = 1, .buf = &val },
};
struct i2c_rdwr_ioctl_data xfer = { .msgs = msgs, .nmsgs = 2 };

ioctl(fd, I2C_RDWR, &xfer);   // core tự sinh repeated-START giữa 2 message
```

### 7.4. Dùng các khuôn SMBus

Thay vì tự đóng gói `i2c_smbus_ioctl_data`, nên dùng các helper trong `<i2c/smbus.h>` (thư viện `libi2c`), mang đúng ngữ nghĩa và bẫy đã nói ở [mục 5.3](#53-api-smbus):

```c
#include <i2c/smbus.h>

s32 v = i2c_smbus_read_byte_data(fd, 0x00);   // tham số đầu là fd, không phải client
i2c_smbus_write_byte_data(fd, 0x00, 0x15);
```

:::tip Kiểm tra functionality trước
Y như trong kernel, adapter có thể không hỗ trợ đủ khuôn SMBus. Từ user space:
`ioctl(fd, I2C_FUNCS, &funcs)` rồi kiểm tra bit `I2C_FUNC_SMBUS_*` / `I2C_FUNC_I2C`.
:::

## 8. Userspace tool

`i2c-tools` là bộ chương trình dòng lệnh gói sẵn giao diện `/dev/i2c-N`, rất tiện để dò và thử chip mà không cần viết code. Cài bằng `apt install i2c-tools`. Các lệnh chính:

| Lệnh | Công dụng |
| --- | --- |
| `i2cdetect` | Liệt kê bus / quét địa chỉ trên một bus |
| `i2cget` | Đọc từ một thanh ghi |
| `i2cset` | Ghi vào một thanh ghi |
| `i2cdump` | Dump toàn bộ vùng thanh ghi |
| `i2ctransfer` | Gửi giao dịch `i2c_msg` thô tùy ý (mạnh nhất) |

:::tip Ý nghĩa cờ `-y`
Mặc định các lệnh ghi/đọc sẽ hỏi xác nhận vì có thể gây hại. Cờ `-y` bỏ qua câu hỏi (dùng trong script). Cờ `-f` (force) truy cập cả địa chỉ đang bị kernel driver chiếm (nguy hiểm, chỉ dùng khi biết chắc).
:::

### 8.1. i2cdetect: liệt kê bus và quét địa chỉ

```bash
# Liệt kê tất cả bus I2C (số bus + tên adapter, lấy từ sysfs 'name')
i2cdetect -l

# Quét toàn bộ địa chỉ trên bus 1
i2cdetect -y 1

# Xem adapter hỗ trợ những khuôn SMBus/I2C nào (đọc I2C_FUNCS)
i2cdetect -F 1
```

Bảng kết quả `i2cdetect -y 1` đọc như sau:

- `--` : không có gì trả lời ở địa chỉ đó.
- một số hex (ví dụ `68`) : có chip trả lời ở địa chỉ đó.
- `UU` : địa chỉ đang bị một kernel driver chiếm (probe thành công) nên `i2cdetect` bỏ qua, không dò. Đây là dấu hiệu tốt: chip đã có driver.

:::warning `i2cdetect` quét bằng cách gửi lệnh thật
Việc quét sẽ ghi/đọc thử lên từng địa chỉ. Một vài chip "nhạy" (ví dụ chip có thanh ghi tự tăng, hoặc write-only) có thể bị đổi trạng thái chỉ vì bị quét. Có thể chọn chế độ dò an toàn hơn bằng đối số phạm vi, ví dụ `i2cdetect -y -r 1` (dùng SMBus read byte) hoặc `-q` (quick write).
:::

### 8.2. i2cget: đọc thanh ghi

```bash
# Đọc 1 byte tại thanh ghi 0x00 của chip 0x68 trên bus 1
i2cget -y 1 0x68 0x00

# Chỉ định kiểu đọc bằng tham số cuối (mode):
i2cget -y 1 0x68 0x00 b   # byte data (mặc định)
i2cget -y 1 0x68 0x00 w   # word data (2 byte, little-endian - xem bẫy ở mục 5.3)
i2cget -y 1 0x68 0x00 c   # 'byte' không command: đọc 1 byte trần
```

### 8.3. i2cset: ghi thanh ghi

```bash
# Ghi 0x15 vào thanh ghi 0x00 (byte data)
i2cset -y 1 0x68 0x00 0x15

# Ghi word (2 byte)
i2cset -y 1 0x68 0x00 0x1234 w

# Ghi khối nhiều byte liên tiếp từ reg 0x00 (i2c block)
i2cset -y 1 0x68 0x00 0x11 0x22 0x33 i
```

### 8.4. i2cdump: xem toàn bộ vùng thanh ghi

```bash
# Dump 256 thanh ghi của chip 0x68 - dạng bảng hex + ASCII
i2cdump -y 1 0x68

# Giới hạn phạm vi và chọn mode
i2cdump -y -r 0x00-0x0f 1 0x68 b
```

### 8.5. i2ctransfer: giao dịch tuỳ ý

Khi chip có địa chỉ thanh ghi 16-bit hoặc cần repeated-START mà `i2cget/i2cset` không làm được, dùng `i2ctransfer`. Nó ánh xạ trực tiếp sang mảng `i2c_msg` (`w` = write, `r` = read, kèm số byte):

```bash
# Ghi reg 0x0000 (2 byte địa chỉ) rồi đọc 4 byte, TRONG MỘT giao dịch (repeated-START)
i2ctransfer -y 1 w2@0x50 0x00 0x00 r4

# Đọc thẳng 8 byte từ chip 0x68 (không gửi command)
i2ctransfer -y 1 r8@0x68
```

`w2@0x50` = ghi 2 byte tới địa chỉ 0x50; `r4` = đọc 4 byte (dùng lại địa chỉ trước đó với repeated-START).

:::warning Cẩn thận khi ghi
`i2cset`, `i2ctransfer` (phần `w`) ghi trực tiếp lên chip. Ghi sai thanh ghi có thể làm chip hoạt động sai hoặc hỏng cấu hình vĩnh viễn. Chỉ thao tác khi đã đối chiếu datasheet.
:::

:::tip Xung đột với kernel driver
Nếu một chip đã được kernel driver quản lý (có symlink `driver` trong sysfs, và hiện `UU` trong `i2cdetect`), truy cập nó qua `/dev/i2c-N` sẽ bị từ chối, trừ khi ép bằng cờ `-f`. Ép truy cập song song với driver có thể gây tranh chấp và dữ liệu sai. Nên thao tác thủ công chỉ với các địa chỉ chưa có driver.
:::

## 9. regmap

Hầu hết chip I2C đều cùng một mô hình: một dãy thanh ghi, đọc ghi theo địa chỉ. Viết tay lớp truy cập thanh ghi cho từng chip dẫn tới mỗi driver một kiểu, và lặp lại cùng một đoạn code. regmap là lớp trừu tượng của kernel cho việc đó.

### 9.1. Vì sao dùng regmap

```c
/* Không dùng regmap */
val = i2c_smbus_read_byte_data(client, REG_CTRL);
if (val < 0)
    return val;
val &= ~CTRL_MODE_MASK;
val |= CTRL_MODE_FAST;
ret = i2c_smbus_write_byte_data(client, REG_CTRL, val);

/* Dùng regmap */
ret = regmap_update_bits(map, REG_CTRL, CTRL_MODE_MASK, CTRL_MODE_FAST);
```

Ngoài việc gọn hơn, regmap còn cho ba thứ mà tự viết sẽ rất tốn công:

- Cùng một driver chạy được trên I2C và SPI chỉ bằng cách đổi hàm khởi tạo regmap, phần còn lại không sửa gì. Nhiều chip có cả hai biến thể.
- Cache thanh ghi, nhờ đó đọc lặp không sinh giao dịch trên bus, và khôi phục toàn bộ thanh ghi sau resume chỉ bằng một lệnh.
- Giao diện debug trong debugfs để xem và sửa thanh ghi từ shell.

### 9.2. Khởi tạo

```c
#include <linux/regmap.h>

static const struct regmap_config foo_regmap_config = {
    .reg_bits     = 8,            /* địa chỉ thanh ghi dài 8 bit */
    .val_bits     = 8,            /* mỗi thanh ghi 8 bit */
    .max_register = 0x7f,
    .cache_type   = REGCACHE_RBTREE,
    .volatile_reg = foo_volatile_reg,   /* thanh ghi nào không được cache */
};

static int foo_probe(struct i2c_client *client)
{
    struct foo_data *d;

    d = devm_kzalloc(&client->dev, sizeof(*d), GFP_KERNEL);
    if (!d)
        return -ENOMEM;

    d->map = devm_regmap_init_i2c(client, &foo_regmap_config);
    if (IS_ERR(d->map))
        return dev_err_probe(&client->dev, PTR_ERR(d->map),
                             "failed to init regmap\n");
    ...
}
```

`volatile_reg` rất quan trọng khi bật cache: thanh ghi dữ liệu của cảm biến thay đổi theo thời gian nên phải khai báo là volatile, nếu không driver sẽ đọc mãi một giá trị cũ trong cache.

### 9.3. API thường dùng

| Hàm | Việc |
| --- | --- |
| `regmap_read(map, reg, &val)` | đọc một thanh ghi |
| `regmap_write(map, reg, val)` | ghi một thanh ghi |
| `regmap_update_bits(map, reg, mask, val)` | đọc, sửa bit theo mask, ghi lại |
| `regmap_bulk_read(map, reg, buf, n)` | đọc n thanh ghi liên tiếp trong một giao dịch |
| `regmap_bulk_write(map, reg, buf, n)` | ghi n thanh ghi liên tiếp |
| `regmap_multi_reg_write(map, seq, n)` | ghi một dãy cặp reg và giá trị, dùng cho bảng khởi tạo chip |
| `regmap_read_poll_timeout(map, reg, val, cond, delay_us, timeout_us)` | đọc lặp tới khi điều kiện đúng hoặc hết hạn |

`regmap_read_poll_timeout()` thay cho vòng `while` tự viết kèm `usleep_range`, và luôn có hạn chót nên không treo vô hạn:

```c
/* Chờ bit DRDY lên 1, tối đa 100ms */
ret = regmap_read_poll_timeout(map, REG_STATUS, val,
                               val & STATUS_DRDY, 1000, 100000);
if (ret)
    return ret;
```

Mọi hàm regmap trả 0 khi thành công và số âm khi lỗi, khác với nhóm SMBus trả thẳng dữ liệu. Đây là điểm dễ nhầm khi chuyển một driver sang regmap.

### 9.4. Cache và suspend

```c
/* Trong suspend: đánh dấu cache là chỉ đọc rồi cho chip mất điện */
regcache_cache_only(map, true);
regcache_mark_dirty(map);

/* Trong resume: nạp lại toàn bộ thanh ghi đã từng ghi */
regcache_cache_only(map, false);
ret = regcache_sync(map);
```

Đây là lợi ích rõ nhất của cache: không phải tự lưu từng thanh ghi vào struct rồi ghi lại tay trong `resume()` như cách làm ở bài Power Management.

### 9.5. Debug qua debugfs

```bash
# Mỗi regmap xuất hiện theo tên device
ls /sys/kernel/debug/regmap/
# 1-0048

cd /sys/kernel/debug/regmap/1-0048

cat registers        # dump toàn bộ thanh ghi dạng reg: value
cat access           # thanh ghi nào đọc được, ghi được, volatile
cat range            # dải địa chỉ
```

File `registers` ghi được, nên sửa một thanh ghi từ shell mà không cần viết app. Khi chip không chạy, so `registers` với bảng trong datasheet là cách nhanh nhất để biết driver đã ghi đúng chưa.

## 10. I2C mux và chip trùng địa chỉ

Hai chip cùng địa chỉ không thể nằm trên một bus. Đây là tình huống rất hay gặp vì nhiều cảm biến có địa chỉ cố định không đổi được. Giải pháp là I2C mux: một chip chuyển mạch chia một bus thành nhiều nhánh, mỗi nhánh thành một adapter riêng trong kernel.

```dts
i2cmux@70 {
    compatible = "nxp,pca9548";
    reg = <0x70>;
    #address-cells = <1>;
    #size-cells = <0>;

    i2c@0 {                      /* nhánh 0 -> /dev/i2c-N */
        reg = <0>;
        #address-cells = <1>;
        #size-cells = <0>;

        sensor@48 { compatible = "ti,tmp102"; reg = <0x48>; };
    };

    i2c@1 {                      /* nhánh 1 -> /dev/i2c-M, cùng địa chỉ 0x48 */
        reg = <1>;
        #address-cells = <1>;
        #size-cells = <0>;

        sensor@48 { compatible = "ti,tmp102"; reg = <0x48>; };
    };
};
```

Nhìn từ client driver thì không có gì khác biệt: mỗi chip thấy mình nằm trên một adapter riêng, và core tự chuyển kênh mux trước mỗi giao dịch. Nhìn từ user space thì xuất hiện thêm các `/dev/i2c-N` mới, và `i2cdetect -l` sẽ liệt kê chúng kèm tên có chữ `mux`.

Ngoài mux dùng chip chuyển mạch, kernel còn có `i2c-mux-gpio` dùng GPIO để chọn nhánh, và `i2c-demux-pinctrl` để chuyển một bus giữa các bộ chân khác nhau.

## 11. Lỗi thường gặp và cách debug

### 11.1. Đọc mã lỗi

| Mã | Nguyên nhân thường gặp |
| --- | --- |
| `-ENXIO` | không ai ACK byte địa chỉ: sai địa chỉ trong `reg`, chip chưa có nguồn, hoặc dùng địa chỉ 8 bit từ datasheet thay vì 7 bit |
| `-EREMOTEIO` | địa chỉ có ACK nhưng byte dữ liệu bị NACK: thanh ghi không tồn tại, hoặc chip đang busy |
| `-ETIMEDOUT` | bus không nhả: thiếu pull-up, slave treo giữ SDA, hoặc clock stretching quá dài |
| `-EAGAIN` | mất quyền arbitration khi có nhiều master, hoặc nhiễu bị hiểu thành START |
| `-EBUSY` | địa chỉ đã bị một driver khác chiếm, hoặc truy cập `/dev/i2c-N` vào chip đã có driver |
| `-EOPNOTSUPP` | adapter không hỗ trợ khuôn giao dịch mà driver yêu cầu |

### 11.2. Thứ tự kiểm tra khi chip không trả lời

```
1. Bus có tồn tại?          i2cdetect -l
2. Chân đã mux đúng?        cat /sys/kernel/debug/pinctrl/*/pinmux-pins | grep i2c
3. Chip có ACK?             i2cdetect -y -r 1
   không  -> vấn đề phần cứng: nguồn, pull-up, địa chỉ, hàn
   có     v
4. Đọc được thanh ghi?      i2cget -y 1 0x48 0x00
5. Device đã được tạo?      ls /sys/bus/i2c/devices/
6. Driver đã bind?          ls -l /sys/bus/i2c/devices/1-0048/driver
7. probe trả lỗi gì?        dmesg | grep -i <ten driver>
```

Bước 3 là mốc quan trọng nhất: nó chia bài toán thành phần cứng và phần mềm. Chip có ACK nghĩa là dây, nguồn và địa chỉ đều đúng, mọi lỗi sau đó là lỗi software.

### 11.3. Bật log chi tiết của core

```bash
# Bật dynamic debug cho toàn bộ I2C core
echo 'file i2c-core-base.c +p' > /sys/kernel/debug/dynamic_debug/control
echo 'file i2c-core-smbus.c +p' > /sys/kernel/debug/dynamic_debug/control

# Và cho tầng bind driver
echo 'file drivers/base/dd.c +p' > /sys/kernel/debug/dynamic_debug/control

dmesg -w
```

Dynamic debug chỉ cho thấy core đang làm gì. Muốn thấy từng giao dịch trên bus (địa chỉ, cờ, dữ liệu, kết quả) thì dùng tracepoint ở mục 3.1.6, không cần logic analyzer:

```bash
cd /sys/kernel/tracing
echo 1 > events/i2c/enable           # i2c_write, i2c_read, i2c_reply, i2c_result
echo 1 > events/smbus/enable         # nếu driver dùng i2c_smbus_*()
echo 'adapter_nr == 1' > events/i2c/filter   # chỉ xem bus 1
cat trace_pipe
#  i2c_write: i2c-1 #0 a=068 f=0000 l=1 [00]
#  i2c_read:  i2c-1 #1 a=068 f=0001 l=7
#  i2c_reply: i2c-1 #1 a=068 f=0001 l=7 [30-15-09-03-04-12-24]
#  i2c_result: i2c-1 n=2 ret=2
```

Mỗi `#0`, `#1` là một phần tử của mảng `i2c_msg`, `ret` là giá trị mà `i2c_transfer()` trả về. Đây là cách nhanh nhất để biết driver gửi đúng thanh ghi chưa và chip trả về gì.

### 11.4. Bus bị treo và bus recovery

Nếu một slave bị reset giữa lúc đang gửi dữ liệu, nó có thể giữ `SDA` ở mức thấp và chờ tiếp xung clock. Khi đó cả bus đứng, mọi giao dịch trả `-ETIMEDOUT`, và `i2cdetect` không thấy gì cả.

Cách thoát là phát khoảng 9 xung clock để slave đẩy hết bit còn lại rồi phát STOP. Kernel làm được việc này nếu DT khai báo hai chân cho core điều khiển trực tiếp:

```dts
&i2c1 {
    scl-gpios = <&gpio1 13 (GPIO_ACTIVE_HIGH | GPIO_OPEN_DRAIN)>;
    sda-gpios = <&gpio1 12 (GPIO_ACTIVE_HIGH | GPIO_OPEN_DRAIN)>;
};
```

Với hệ thống chạy ngoài hiện trường, khai báo hai chân này là đáng làm, vì nó biến một lỗi phải cắt điện thành một lỗi kernel tự phục hồi.
