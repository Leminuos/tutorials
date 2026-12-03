# IIO Subsystem

## 1. Mở đầu

IIO (Industrial I/O) là subsystem cho mọi thiết bị chuyển đổi giữa đại lượng vật lý và giá trị số: ADC, DAC, cảm biến gia tốc, con quay, từ trường, ánh sáng, áp suất, độ ẩm, nhiệt độ, khoảng cách, nồng độ khí... Cái tên industrial là lịch sử, ngày nay IIO có mặt trên mọi điện thoại và board nhúng.

Trước khi có IIO, mỗi driver cảm biến tự chọn cách expose dữ liệu: cái thì tạo `/dev` riêng với `ioctl` riêng, cái thì thêm file sysfs với tên và đơn vị tuỳ ý, cái thì giả làm thiết bị input. Kết quả là mỗi cảm biến cần một ứng dụng riêng. IIO giải quyết bằng ba thứ:

- Một quy ước đặt tên và đơn vị thống nhất trong sysfs. Đọc gia tốc trục X của mọi chip đều là `in_accel_x_raw` nhân `in_accel_scale`, ra m/s².
- Một đường dữ liệu tốc độ cao qua `/dev/iio:deviceN`, có buffer, có timestamp, có trigger để lấy mẫu đồng bộ.
- Một API cho các driver khác trong kernel dùng lại kênh đo, ví dụ driver pin đọc điện áp qua kênh ADC mà không cần biết ADC là chip gì.

## 2. Kiến trúc tổng thể

### 2.1. Mô hình

```mermaid
flowchart TD
    APP["User space"]
    SYS["sysfs<br/>/sys/bus/iio/devices/iio:deviceN"]
    CDEV["Character device<br/>/dev/iio:deviceN"]
    CONS["Consumer trong kernel<br/>iio-hwmon, adc-keys,.."]
    CORE["IIO core<br/>- tạo sysfs<br/>- API cho consumer"]
    DRV["IIO driver<br/>mpu6050, bmp280..."]
    BUS["Bus<br/>I2C, SPI, MMIO"]
    HW["Chip cảm biến / ADC"]

    APP -->|"đọc/ghi file"| SYS
    APP -->|"read() buffer, ioctl event"| CDEV
    SYS --> CORE
    CDEV --> CORE
    CONS -->|"iio_read_channel_*()"| CORE
    CORE -->|"read_raw(), write_raw()"| DRV
    DRV -->|"iio_push_to_buffers(), iio_push_event()"| CORE
    DRV --> BUS --> HW
```

Hai chiều dữ liệu cần phân biệt:

- **Chiều kéo (pull)**: user space đọc một file sysfs, core gọi `read_raw()` của driver, driver đọc chip và trả giá trị. Mỗi lần đọc là một lần hỏi chip. Đây là chế độ direct, đơn giản nhưng chậm, phù hợp vài lần mỗi giây.
- **Chiều đẩy (push)**: một trigger (ngắt data-ready của chip, timer...) kích driver đọc mẫu, driver đẩy mẫu vào buffer, user space đọc buffer qua `/dev/iio:deviceN`. Đây là chế độ buffered, dùng khi cần hàng trăm tới hàng nghìn mẫu mỗi giây với timestamp chính xác.

Driver luôn hỗ trợ pull, push là tuỳ chọn.

### 2.2. Tổ chức mã nguồn

```
linux/
├── drivers/iio/
│   ├── industrialio-core.c          # đăng ký iio_dev, sinh sysfs từ iio_chan_spec
│   ├── industrialio-buffer.c        # buffer, scan_elements, demux kênh
│   ├── industrialio-trigger.c       # trigger, current_trigger
│   ├── industrialio-event.c         # event, ioctl lấy event fd
│   ├── industrialio-triggered-buffer.c  # helper buffer + trigger cho driver
│   ├── inkern.c                     # API cho consumer trong kernel
│   ├── buffer/
│   │   ├── kfifo_buf.c              # buffer kfifo trong RAM
│   │   └── industrialio-buffer-dma*.c   # buffer DMA cho ADC tốc độ cao
│   ├── trigger/
│   │   ├── iio-trig-hrtimer.c       # trigger theo timer độ phân giải cao
│   │   ├── iio-trig-sysfs.c         # trigger bằng cách ghi file
│   │   └── iio-trig-interrupt.c     # trigger từ một chân ngắt bất kỳ
│   ├── adc/          # ti_am335x_adc.c, mcp320x.c, ads1015.c...
│   ├── dac/
│   ├── accel/        # adxl345, bma180...
│   ├── gyro/
│   ├── imu/          # inv_mpu6050/, bmi160/...
│   ├── light/
│   ├── magnetometer/
│   ├── pressure/     # bmp280...
│   ├── humidity/
│   ├── temperature/
│   ├── afe/          # iio-rescale: kênh qua cầu chia áp, shunt...
│   └── ...
└── include/
    ├── linux/iio/
    │   ├── iio.h             # iio_dev, iio_chan_spec, iio_info
    │   ├── buffer.h, triggered_buffer.h
    │   ├── trigger.h, trigger_consumer.h
    │   ├── events.h
    │   ├── consumer.h        # API cho consumer
    │   └── machine.h         # iio_map cho board không dùng DT
    └── uapi/linux/iio/
        ├── types.h           # enum iio_chan_type, iio_modifier, iio_event_*
        └── events.h          # struct iio_event_data, IIO_GET_EVENT_FD_IOCTL
```

## 3. Các khái niệm cốt lõi

IIO có năm khái niệm, mỗi khái niệm ứng với một struct trong kernel và một thứ cụ thể mà user space nhìn thấy:

| Khái niệm | Struct | Ý nghĩa | User space nhìn thấy |
| --- | --- | --- | --- |
| Thiết bị | `struct iio_dev` | đại diện cho một chip IIO, ví dụ một ADC hay một cảm biến gia tốc | thư mục `/sys/bus/iio/devices/iio:deviceN`, với N là số thứ tự thiết bị IIO tính từ 0 theo thứ tự đăng ký. Nếu thiết bị có buffer hoặc event thì có thêm file thiết bị `/dev/iio:deviceN` |
| Kênh | `struct iio_chan_spec` | một đại lượng mà chip đo hoặc xuất ra, ví dụ điện áp ở chân AIN0, gia tốc trục X | một nhóm file trong thư mục thiết bị, tên bắt đầu bằng tên kênh: `in_voltage0_raw`, `in_accel_x_raw`... |
| Callback | `struct iio_info` | các hàm của driver mà core gọi khi user space đọc ghi file | không thấy trực tiếp, mỗi lần đọc ghi file của kênh là một lần callback được gọi |
| Buffer | `struct iio_buffer` | hàng đợi mẫu dữ liệu cho chế độ buffered | thư mục con `buffer/`, `scan_elements/` và dữ liệu đọc từ `/dev/iio:deviceN` |
| Trigger | `struct iio_trigger` | thứ quyết định thời điểm lấy mẫu | thư mục `/sys/bus/iio/devices/triggerM` và file `trigger/current_trigger` trong thư mục thiết bị |

Thêm một khái niệm phụ là event: chip báo vượt ngưỡng, phát hiện rơi tự do...

### 3.1. Thiết bị IIO

Mỗi chip được mô tả bằng `struct iio_dev`:

```c
struct iio_dev {
    int modes;                               /* INDIO_DIRECT_MODE, INDIO_BUFFER_TRIGGERED... */
    struct device dev;
    struct iio_buffer *buffer;
    struct iio_trigger *trig;                /* trigger đang dùng */
    const unsigned long *available_scan_masks;
    const struct iio_chan_spec *channels;    /* mảng kênh */
    int num_channels;
    const char *name;                        /* nội dung file sysfs "name" của thiết bị */
    const struct iio_info *info;
    ...
};
```

Driver không cấp phát `iio_dev` bằng `kzalloc` mà dùng `devm_iio_device_alloc(dev, sizeof(struct foo_state))`. Hàm này cấp phát một khối gồm `iio_dev` và phía sau là vùng dữ liệu riêng của driver, được lấy ra bằng `iio_priv(indio_dev)`:

```c
struct iio_dev *indio_dev;
struct foo_state *st;

indio_dev = devm_iio_device_alloc(&client->dev, sizeof(*st));
if (!indio_dev)
    return -ENOMEM;

st = iio_priv(indio_dev);    /* vùng nhớ ngay sau iio_dev */
```

Chiều ngược lại từ `st` không lấy được `indio_dev` nên driver thường giữ con trỏ `indio_dev` hoặc dùng `iio_priv_to_dev()`.

### 3.2. Mô tả kênh

Mỗi kênh được mô tả bằng `struct iio_chan_spec`. Đây là khái niệm quan trọng nhất của IIO: driver không tạo file sysfs nào bằng tay. Nó chỉ khai báo mảng kênh, core đọc mảng đó và sinh toàn bộ file.

```c
struct iio_chan_spec {
    enum iio_chan_type type;     /* IIO_VOLTAGE, IIO_ACCEL, IIO_TEMP, IIO_LIGHT... */
    int channel;                 /* chỉ số kênh, khi indexed = 1 */
    int channel2;                /* modifier (IIO_MOD_X...) hoặc kênh thứ hai của cặp vi sai */
    unsigned long address;       /* driver tự dùng, thường là địa chỉ thanh ghi */
    int scan_index;              /* thứ tự trong buffer, -1 nếu không vào buffer */
    struct {
        char sign;               /* 's' hoặc 'u' */
        u8   realbits;           /* số bit có nghĩa */
        u8   storagebits;        /* số bit chiếm trong buffer: 8, 16, 32, 64 */
        u8   shift;              /* dịch phải bao nhiêu bit để lấy giá trị */
        enum iio_endian endianness;   /* IIO_CPU, IIO_BE, IIO_LE */
    } scan_type;
    long info_mask_separate;             /* thuộc tính riêng của kênh này */
    long info_mask_shared_by_type;       /* dùng chung cho mọi kênh cùng type */
    long info_mask_shared_by_dir;        /* dùng chung cho mọi kênh cùng chiều in/out */
    long info_mask_shared_by_all;        /* dùng chung cho cả thiết bị */
    long info_mask_separate_available;   /* sinh thêm file *_available */
    long info_mask_shared_by_type_available;
    long info_mask_shared_by_all_available;
    const struct iio_event_spec *event_spec;
    unsigned int num_event_specs;
    unsigned modified:1;         /* channel2 là modifier */
    unsigned indexed:1;          /* tên kênh có số */
    unsigned output:1;           /* kênh ra (DAC) */
    unsigned differential:1;     /* kênh vi sai */
    ...
};
```

Các trường chia làm ba nhóm:

- **Nhận dạng**: `type`, `channel`, `channel2`, `indexed`, `modified`, `output`, `differential` quyết định tên kênh.
- **Thuộc tính**: các `info_mask_*` quyết định kênh có những file nào.
- **Buffer**: `scan_index` và `scan_type` mô tả mẫu của kênh trong buffer.

#### 3.2.1. Tên kênh được sinh ra thế nào

```
in_voltage0_raw
│  │      │ └── thuộc tính (từ info_mask)
│  │      └──── chỉ số kênh (channel, khi indexed = 1)
│  └─────────── loại kênh (type)
└────────────── chiều: in, hoặc out nếu output = 1
```

| Khai báo | Tên sinh ra |
| --- | --- |
| `type = IIO_VOLTAGE, indexed = 1, channel = 0` | `in_voltage0_*` |
| `type = IIO_VOLTAGE, indexed = 1, channel = 0, channel2 = 1, differential = 1` | `in_voltage0-voltage1_*` |
| `type = IIO_ACCEL, modified = 1, channel2 = IIO_MOD_X` | `in_accel_x_*` |
| `type = IIO_TEMP` (không indexed) | `in_temp_*` |
| `type = IIO_VOLTAGE, output = 1, indexed = 1, channel = 0` | `out_voltage0_*` |
| `type = IIO_LIGHT, modified = 1, channel2 = IIO_MOD_LIGHT_IR` | `in_intensity_ir_*` (với `IIO_INTENSITY`) |

#### 3.2.2. Thuộc tính của kênh

Mỗi bit trong `info_mask_*` sinh một file. Bit nằm ở mask nào quyết định file đó riêng cho kênh hay dùng chung:

| Bit `IIO_CHAN_INFO_*` | Hậu tố file | Ý nghĩa |
| --- | --- | --- |
| `RAW` | `_raw` | giá trị thô từ chip |
| `PROCESSED` | `_input` | giá trị đã đổi sang đơn vị chuẩn |
| `SCALE` | `_scale` | hệ số nhân để từ raw ra đơn vị chuẩn |
| `OFFSET` | `_offset` | cộng vào raw trước khi nhân scale |
| `SAMP_FREQ` | `sampling_frequency` | tần số lấy mẫu, Hz |
| `CALIBBIAS` | `_calibbias` | hiệu chỉnh offset trong chip |
| `CALIBSCALE` | `_calibscale` | hiệu chỉnh hệ số trong chip |
| `HARDWAREGAIN` | `_hardwaregain` | độ lợi analog |
| `OVERSAMPLING_RATIO` | `oversampling_ratio` | số mẫu lấy trung bình |
| `INT_TIME` | `_integration_time` | thời gian tích phân, giây (cảm biến ánh sáng) |

Ví dụ một ADC 4 kênh dùng chung một điện áp tham chiếu:

```c
.info_mask_separate       = BIT(IIO_CHAN_INFO_RAW),        /* in_voltage0_raw, in_voltage1_raw... */
.info_mask_shared_by_type = BIT(IIO_CHAN_INFO_SCALE),      /* in_voltage_scale, một file cho cả 4 kênh */
.info_mask_shared_by_all  = BIT(IIO_CHAN_INFO_SAMP_FREQ),  /* sampling_frequency */
```

Để `SCALE` vào `info_mask_separate` thì sẽ sinh `in_voltage0_scale`, `in_voltage1_scale`... Chọn mask nào phản ánh đúng phần cứng: kênh nào có hệ số riêng thì để riêng.

#### 3.2.3. Đơn vị chuẩn

User space tính giá trị thật theo công thức duy nhất:

```
giá trị = (raw + offset) × scale
```

Nếu kênh có `_input` thì giá trị đã được driver tính sẵn. Đơn vị kết quả do ABI của IIO quy định, driver không được tự chọn:

| Loại kênh | Đơn vị |
| --- | --- |
| `voltage` | millivolt |
| `current` | milliampere |
| `power` | milliwatt |
| `temp` | milli độ C |
| `accel` | m/s² |
| `anglvel` | rad/s |
| `magn` | Gauss |
| `illuminance` | lux |
| `pressure` | kilopascal |
| `humidityrelative` | milli phần trăm |
| `resistance` | ohm |
| `angl` (góc) | radian |

Đây là điểm khác lớn nhất giữa một driver IIO đúng và một driver tự làm: ứng dụng không cần biết chip là gì, chỉ cần áp công thức và đọc ra đúng đơn vị.

#### 3.2.4. Định dạng mẫu trong buffer

`scan_type` chỉ có ý nghĩa ở chế độ buffered. Nó mô tả cách giải mã một mẫu thô:

```
realbits = 12, storagebits = 16, shift = 4, endianness = IIO_BE, sign = 's'

byte trên buffer:   [ b15 ... b4 | b3 b2 b1 b0 ]    big-endian
                      12 bit dữ liệu   4 bit rác
giải mã:            be16_to_cpu → >> 4 → sign_extend 12 bit
```

User space đọc mô tả này từ file `in_voltage0_type`, ví dụ `be:s12/16>>4`, và giải mã đúng như trên. Driver chỉ cần đẩy nguyên byte đọc từ chip vào buffer, không phải tự dịch bit hay đổi endian. Đây là thiết kế cố ý để đường dữ liệu tốc độ cao không tốn CPU.

### 3.3. Callback của driver

Driver cung cấp các callback cho core qua `struct iio_info`:

```c
struct iio_info {
    int (*read_raw)(struct iio_dev *indio_dev, struct iio_chan_spec const *chan,
                    int *val, int *val2, long mask);
    int (*write_raw)(struct iio_dev *indio_dev, struct iio_chan_spec const *chan,
                     int val, int val2, long mask);
    int (*read_avail)(struct iio_dev *indio_dev, struct iio_chan_spec const *chan,
                      const int **vals, int *type, int *length, long mask);
    int (*write_raw_get_fmt)(struct iio_dev *indio_dev,
                             struct iio_chan_spec const *chan, long mask);

    /* event */
    int (*read_event_config)(...);
    int (*write_event_config)(...);
    int (*read_event_value)(...);
    int (*write_event_value)(...);

    int (*debugfs_reg_access)(struct iio_dev *indio_dev, unsigned int reg,
                              unsigned int writeval, unsigned int *readval);
    const struct attribute_group *attrs;   /* file sysfs riêng ngoài chuẩn */
    ...
};
```

`read_raw` là callback trung tâm. Tham số `mask` cho biết user space đang đọc file nào (`IIO_CHAN_INFO_RAW`, `IIO_CHAN_INFO_SCALE`...), `chan` cho biết kênh nào. Driver trả giá trị qua `val` và `val2`, còn giá trị trả về của hàm cho core biết cách ghép hai số đó:

| Giá trị trả về | Ý nghĩa | Ví dụ | Hiện ra |
| --- | --- | --- | --- |
| `IIO_VAL_INT` | chỉ `val` | `val = 2048` | `2048` |
| `IIO_VAL_INT_PLUS_MICRO` | `val + val2/10⁶` | `val = 0, val2 = 610351` | `0.610351` |
| `IIO_VAL_INT_PLUS_NANO` | `val + val2/10⁹` | `val = 0, val2 = 9806650` | `0.009806650` |
| `IIO_VAL_FRACTIONAL` | `val / val2` | `val = 2500, val2 = 4096` | `0.610351562` |
| `IIO_VAL_FRACTIONAL_LOG2` | `val / 2^val2` | `val = 2500, val2 = 12` | `0.610351562` |
| số âm | lỗi | `-EIO` | lỗi khi đọc file |

Kernel không dùng số thực, nên mọi giá trị lẻ đều được biểu diễn bằng cặp số nguyên. `IIO_VAL_FRACTIONAL_LOG2` rất tiện cho ADC: scale của ADC N bit với điện áp tham chiếu V mV chính là `V / 2^N`.

### 3.4. Buffer, trigger và event

Ba khái niệm này chỉ cần khi vượt qua chế độ direct. Mục 3 chỉ nêu ý nghĩa, cách dùng chi tiết ở mục 6 và 7.

- **Buffer** là một hàng đợi trong kernel. Mỗi phần tử là một scan: một mẫu của tất cả các kênh đang bật, cộng timestamp nếu bật. User space chọn kênh nào vào scan, rồi đọc liên tục từ `/dev/iio:deviceN`.
- **Trigger** quyết định lúc nào lấy một scan. Có thể là ngắt data-ready của chính chip, một hrtimer, một chân GPIO, hoặc ghi vào file. Một trigger có thể dùng chung cho nhiều thiết bị để lấy mẫu đồng bộ, ví dụ gia tốc kế và con quay trên hai chip khác nhau.
- **Event** là thông báo bất đồng bộ từ chip: vượt ngưỡng, thay đổi tốc độ, phát hiện rơi tự do. Event không mang mẫu dữ liệu, chỉ mang mã sự kiện và timestamp.

### 3.5. Các chế độ của thiết bị

Trường `modes` nói thiết bị hỗ trợ cách lấy dữ liệu nào:

| Mode | Ý nghĩa | Ai đặt |
| --- | --- | --- |
| `INDIO_DIRECT_MODE` | đọc từng giá trị qua sysfs | driver, gần như luôn có |
| `INDIO_BUFFER_TRIGGERED` | buffer, mỗi lần trigger lấy một scan | `devm_iio_triggered_buffer_setup()` |
| `INDIO_BUFFER_SOFTWARE` | buffer, driver tự đẩy mẫu không cần trigger, thường vì chip có FIFO và ngắt riêng | `devm_iio_kfifo_buffer_setup()` |
| `INDIO_BUFFER_HARDWARE` | buffer do DMA phần cứng đổ trực tiếp | driver ADC tốc độ cao |

Chế độ direct và buffered loại trừ nhau. Khi buffer đang chạy, đọc `in_voltage0_raw` sẽ trả `-EBUSY`, vì nhiều chip không thể vừa chạy liên tục vừa đọc lẻ. Driver đảm bảo điều này bằng cách "claim" chế độ direct trước khi đọc, xem mục 4.

## 4. Viết driver ở chế độ direct

Ví dụ một ADC giả định `foo` trên I2C: 4 kênh, 12 bit, điện áp tham chiếu 2500 mV, mỗi kênh có thanh ghi dữ liệu 16 bit riêng, tần số lấy mẫu chọn được 10, 100 hoặc 1000 Hz.

### 4.1. Khai báo kênh

```c
#include <linux/i2c.h>
#include <linux/module.h>
#include <linux/regmap.h>
#include <linux/iio/iio.h>

#define FOO_REG_CONFIG          0x01
#define FOO_REG_DATA(ch)        (0x10 + (ch))
#define FOO_CONFIG_RATE_MASK    GENMASK(1, 0)
#define FOO_VREF_MV             2500

#define FOO_CHAN(idx) {                                             \
    .type = IIO_VOLTAGE,                                            \
    .indexed = 1,                                                   \
    .channel = (idx),                                               \
    .address = FOO_REG_DATA(idx),                                   \
    .info_mask_separate = BIT(IIO_CHAN_INFO_RAW),                   \
    .info_mask_shared_by_type = BIT(IIO_CHAN_INFO_SCALE),           \
    .info_mask_shared_by_all = BIT(IIO_CHAN_INFO_SAMP_FREQ),        \
    .info_mask_shared_by_all_available = BIT(IIO_CHAN_INFO_SAMP_FREQ), \
    .scan_index = (idx),                                            \
    .scan_type = {                                                  \
        .sign = 'u',                                                \
        .realbits = 12,                                             \
        .storagebits = 16,                                          \
        .endianness = IIO_CPU,                                      \
    },                                                              \
}

static const struct iio_chan_spec foo_channels[] = {
    FOO_CHAN(0),
    FOO_CHAN(1),
    FOO_CHAN(2),
    FOO_CHAN(3),
};

static const int foo_rates[] = { 10, 100, 1000 };

struct foo_state {
    struct regmap *map;
    struct mutex lock;          /* bảo vệ cấu hình của chip */
    unsigned int rate_idx;
};
```

Từ mảng này, core sẽ sinh ra:

```
in_voltage0_raw  in_voltage1_raw  in_voltage2_raw  in_voltage3_raw
in_voltage_scale
sampling_frequency  sampling_frequency_available
name
```

### 4.2. Đọc và ghi thuộc tính

```c
static int foo_read_raw(struct iio_dev *indio_dev,
                        struct iio_chan_spec const *chan,
                        int *val, int *val2, long mask)
{
    struct foo_state *st = iio_priv(indio_dev);
    unsigned int reg;
    int ret;

    switch (mask) {
    case IIO_CHAN_INFO_RAW:
        /* không cho đọc lẻ khi buffer đang chạy */
        ret = iio_device_claim_direct_mode(indio_dev);
        if (ret)
            return ret;

        ret = regmap_read(st->map, chan->address, &reg);
        iio_device_release_direct_mode(indio_dev);
        if (ret)
            return ret;

        *val = reg & GENMASK(11, 0);
        return IIO_VAL_INT;

    case IIO_CHAN_INFO_SCALE:
        /* 2500 mV / 2^12 = 0.610 mV mỗi LSB */
        *val  = FOO_VREF_MV;
        *val2 = chan->scan_type.realbits;
        return IIO_VAL_FRACTIONAL_LOG2;

    case IIO_CHAN_INFO_SAMP_FREQ:
        *val = foo_rates[st->rate_idx];
        return IIO_VAL_INT;
    }

    return -EINVAL;
}

static int foo_write_raw(struct iio_dev *indio_dev,
                         struct iio_chan_spec const *chan,
                         int val, int val2, long mask)
{
    struct foo_state *st = iio_priv(indio_dev);
    int i, ret;

    if (mask != IIO_CHAN_INFO_SAMP_FREQ)
        return -EINVAL;

    for (i = 0; i < ARRAY_SIZE(foo_rates); i++)
        if (foo_rates[i] == val)
            break;
    if (i == ARRAY_SIZE(foo_rates))
        return -EINVAL;             /* chỉ nhận các giá trị trong _available */

    mutex_lock(&st->lock);
    ret = regmap_update_bits(st->map, FOO_REG_CONFIG, FOO_CONFIG_RATE_MASK, i);
    if (!ret)
        st->rate_idx = i;
    mutex_unlock(&st->lock);

    return ret;
}

static int foo_read_avail(struct iio_dev *indio_dev,
                          struct iio_chan_spec const *chan,
                          const int **vals, int *type, int *length, long mask)
{
    if (mask != IIO_CHAN_INFO_SAMP_FREQ)
        return -EINVAL;

    *vals   = foo_rates;
    *type   = IIO_VAL_INT;
    *length = ARRAY_SIZE(foo_rates);
    return IIO_AVAIL_LIST;          /* hoặc IIO_AVAIL_RANGE với bộ ba min, step, max */
}

static const struct iio_info foo_info = {
    .read_raw   = foo_read_raw,
    .write_raw  = foo_write_raw,
    .read_avail = foo_read_avail,
};
```

:::tip `claim_direct` trên kernel mới
Các kernel gần đây thêm cặp `iio_device_claim_direct()` trả về `bool` và `iio_device_release_direct()`, dần thay cho `iio_device_claim_direct_mode()`. Ý nghĩa không đổi: giữ thiết bị ở chế độ direct trong lúc đọc lẻ.
:::

Giá trị ghi từ user space cũng đi qua cặp `val`/`val2`. Ghi `echo 0.5 > ..._scale` thì core tách thành `val = 0, val2 = 500000` theo định dạng mà `write_raw_get_fmt` trả về (mặc định là `IIO_VAL_INT_PLUS_MICRO`).

### 4.3. Hàm probe

```c
static const struct regmap_config foo_regmap_config = {
    .reg_bits = 8,
    .val_bits = 16,
    .max_register = FOO_REG_DATA(3),
};

static int foo_probe(struct i2c_client *client)
{
    struct device *dev = &client->dev;
    struct iio_dev *indio_dev;
    struct foo_state *st;
    int ret;

    indio_dev = devm_iio_device_alloc(dev, sizeof(*st));
    if (!indio_dev)
        return -ENOMEM;

    st = iio_priv(indio_dev);
    ret = devm_mutex_init(dev, &st->lock);
    if (ret)
        return ret;

    st->map = devm_regmap_init_i2c(client, &foo_regmap_config);
    if (IS_ERR(st->map))
        return dev_err_probe(dev, PTR_ERR(st->map), "regmap init failed\n");

    /* nguồn analog của chip, nếu DT có khai báo */
    ret = devm_regulator_get_enable(dev, "vref");
    if (ret)
        return dev_err_probe(dev, ret, "failed to enable vref\n");

    indio_dev->name         = "foo";
    indio_dev->info         = &foo_info;
    indio_dev->modes        = INDIO_DIRECT_MODE;
    indio_dev->channels     = foo_channels;
    indio_dev->num_channels = ARRAY_SIZE(foo_channels);

    return devm_iio_device_register(dev, indio_dev);
}

static const struct of_device_id foo_of_match[] = {
    { .compatible = "vendor,foo" },
    { }
};
MODULE_DEVICE_TABLE(of, foo_of_match);

static struct i2c_driver foo_driver = {
    .driver = {
        .name = "foo",
        .of_match_table = foo_of_match,
    },
    .probe = foo_probe,
};
module_i2c_driver(foo_driver);

MODULE_LICENSE("GPL");
```

`devm_iio_device_register()` phải là bước cuối của `probe()`. Ngay khi hàm này trả về, user space đã đọc được file sysfs, nên mọi thứ mà `read_raw` cần phải sẵn sàng từ trước.

:::warning Điện áp tham chiếu nên lấy từ regulator
Ví dụ trên hard-code `FOO_VREF_MV`. Driver thật thường lấy điện áp tham chiếu từ một regulator khai báo trong DT (`vref-supply`) bằng `devm_regulator_get_enable_read_voltage()`, nhờ đó scale đúng với từng board. Hard-code là nguồn gốc của scale sai khi board dùng tham chiếu khác.
:::

### 4.4. Device Tree

```dts
&i2c1 {
    adc@48 {
        compatible = "vendor,foo";
        reg = <0x48>;
        vref-supply = <&vdd_2v5>;
        #io-channel-cells = <1>;     /* cho phép consumer khác dùng kênh, xem mục 8 */
    };
};
```

IIO không có property chung bắt buộc nào. Những property hay gặp là `*-supply` cho nguồn, `interrupts` cho chân data-ready, `#io-channel-cells` cho consumer, và với IMU là `mount-matrix` để xoay trục theo hướng gắn chip trên board.

## 5. Giao diện sysfs

### 5.1. Cấu trúc thư mục

```
/sys/bus/iio/devices/
├── iio:device0/
│   ├── name                         # tên chip
│   ├── in_voltage0_raw
│   ├── in_voltage1_raw
│   ├── in_voltage_scale
│   ├── sampling_frequency
│   ├── sampling_frequency_available
│   ├── buffer/                      # chỉ có khi driver hỗ trợ buffer
│   │   ├── enable
│   │   ├── length
│   │   ├── watermark
│   │   └── data_available
│   ├── scan_elements/               # chọn kênh vào buffer
│   │   ├── in_voltage0_en
│   │   ├── in_voltage0_index
│   │   ├── in_voltage0_type
│   │   ├── in_timestamp_en
│   │   └── ...
│   ├── buffer0/                     # cùng nội dung buffer/ và scan_elements/, kiểu mới
│   ├── trigger/
│   │   └── current_trigger
│   ├── events/                      # chỉ có khi kênh khai báo event
│   └── of_node -> ...
├── iio:device1/
├── trigger0/                        # các trigger cũng nằm ở đây
│   └── name
└── iio_sysfs_trigger/               # khi nạp module iio-trig-sysfs
```

`iio:deviceN` đánh số theo thứ tự đăng ký, không cố định giữa các lần boot khi có nhiều thiết bị. Ứng dụng nên tìm thiết bị theo file `name` hoặc theo đường dẫn `of_node`, không dựa vào số N.

### 5.2. Đọc giá trị

```bash
cd /sys/bus/iio/devices/iio:device0
cat name
# foo

cat in_voltage0_raw
# 2048
cat in_voltage_scale
# 0.610351562

# Điện áp thật = 2048 × 0.610351562 = 1250 mV
echo "$(cat in_voltage0_raw) * $(cat in_voltage_scale)" | bc

cat sampling_frequency_available
# 10 100 1000
echo 100 > sampling_frequency
```

Không có giá trị `_offset` nghĩa là offset bằng 0. Không có `_scale` nghĩa là scale bằng 1. Kênh có `_input` thì đọc thẳng, không cần tính.

## 6. Buffer và trigger

Chế độ direct mỗi lần đọc phải qua sysfs: mở file, gọi `read_raw`, giao dịch I2C, đổi số thành chuỗi, đóng file. Không thể đạt vài trăm mẫu mỗi giây theo cách này, và thời điểm lấy mẫu giữa các kênh lệch nhau tuỳ ý. Buffer giải quyết cả hai vấn đề.

### 6.1. Luồng dữ liệu

```mermaid
sequenceDiagram
    participant T as Trigger<br/>(ngắt DRDY / hrtimer)
    participant C as IIO core
    participant D as Driver
    participant B as Buffer (kfifo)
    participant U as User space

    U->>C: chọn kênh, current_trigger, buffer/enable = 1
    loop mỗi lần trigger
        T->>C: iio_trigger_poll()
        C->>D: top half: lưu timestamp
        C->>D: bottom half (thread): trigger_handler()
        D->>D: đọc tất cả kênh một lần (bulk read)
        D->>B: iio_push_to_buffers_with_timestamp()
        D->>C: iio_trigger_notify_done()
    end
    U->>B: read(/dev/iio:deviceN)
```

Timestamp được ghi ở top half, tức ngay lúc ngắt xảy ra, chứ không phải lúc driver đọc xong qua I2C. Nhờ vậy timestamp phản ánh đúng thời điểm lấy mẫu dù đường I2C chậm.

### 6.2. Phía user space

```bash
cd /sys/bus/iio/devices/iio:device0

# 1. Chọn kênh vào scan
echo 1 > scan_elements/in_voltage0_en
echo 1 > scan_elements/in_voltage1_en
echo 1 > scan_elements/in_timestamp_en

# 2. Xem định dạng từng kênh
cat scan_elements/in_voltage0_type
# le:u12/16>>0
cat scan_elements/in_voltage0_index
# 0

# 3. Chọn trigger
cat /sys/bus/iio/devices/trigger*/name
# foo-dev0
echo foo-dev0 > trigger/current_trigger

# 4. Kích thước buffer rồi bật
echo 256 > buffer/length
echo 1 > buffer/enable

# 5. Đọc dữ liệu nhị phân
hexdump -C /dev/iio:device0 | head

# 6. Tắt khi xong
echo 0 > buffer/enable
```

Thứ tự quan trọng: chọn kênh và trigger phải làm trước khi bật buffer. Khi buffer đang bật, ghi vào `scan_elements/*_en` hoặc `current_trigger` sẽ trả `-EBUSY`.

### 6.3. Bố cục một scan

Mỗi lần `read()` trả về một hoặc nhiều scan liền nhau. Trong một scan, kênh xếp theo `_index` tăng dần, mỗi kênh căn theo kích thước `storagebits` của chính nó, và timestamp luôn căn 8 byte:

```
Bật voltage0, voltage1 (u16) và timestamp (s64):

offset  0      2      4              8                     16
        +------+------+--------------+---------------------+
        | ch0  | ch1  |  padding     |  timestamp (ns)     |
        +------+------+--------------+---------------------+
        <------------------ một scan = 16 byte ----------->
```

Đây là chỗ hay sai nhất khi tự giải mã: quên padding trước timestamp. Cách chắc chắn là tính offset từ `_index` và `_type` như thư viện libiio vẫn làm, hoặc dùng luôn libiio.

### 6.4. Phía driver: triggered buffer

Thêm vào driver ở mục 4:

```c
#include <linux/iio/buffer.h>
#include <linux/iio/trigger_consumer.h>
#include <linux/iio/triggered_buffer.h>

struct foo_state {
    struct regmap *map;
    struct mutex lock;
    unsigned int rate_idx;
    /* vùng đệm cho một scan, đủ chỗ cho mọi kênh và timestamp căn 8 byte */
    struct {
        u16 chans[4];
        s64 timestamp __aligned(8);
    } scan;
};

/* Core luôn nhận đủ 4 kênh từ driver, rồi tự lọc ra những kênh user space bật */
static const unsigned long foo_scan_masks[] = { GENMASK(3, 0), 0 };

static irqreturn_t foo_trigger_handler(int irq, void *p)
{
    struct iio_poll_func *pf = p;
    struct iio_dev *indio_dev = pf->indio_dev;
    struct foo_state *st = iio_priv(indio_dev);
    int ret;

    /* một giao dịch đọc cả 4 thanh ghi dữ liệu liên tiếp */
    ret = regmap_bulk_read(st->map, FOO_REG_DATA(0), st->scan.chans,
                           ARRAY_SIZE(st->scan.chans));
    if (!ret)
        iio_push_to_buffers_with_timestamp(indio_dev, &st->scan,
                                           pf->timestamp);

    iio_trigger_notify_done(indio_dev->trig);   /* bắt buộc, kể cả khi lỗi */
    return IRQ_HANDLED;
}

static int foo_probe(struct i2c_client *client)
{
    ...
    indio_dev->available_scan_masks = foo_scan_masks;

    ret = devm_iio_triggered_buffer_setup(dev, indio_dev,
                                          iio_pollfunc_store_time,  /* top half */
                                          foo_trigger_handler,      /* bottom half */
                                          NULL);
    if (ret)
        return ret;

    return devm_iio_device_register(dev, indio_dev);
}
```

Mảng kênh cũng cần thêm kênh timestamp ở cuối:

```c
static const struct iio_chan_spec foo_channels[] = {
    FOO_CHAN(0),
    FOO_CHAN(1),
    FOO_CHAN(2),
    FOO_CHAN(3),
    IIO_CHAN_SOFT_TIMESTAMP(4),     /* scan_index = 4 */
};
```

Ba điểm cần hiểu:

- **`available_scan_masks`**: khi user space chỉ bật kênh 1 và 3, driver vẫn đẩy cả 4 kênh, core tự lọc ra kênh 1 và 3 trước khi ghi vào buffer. Không khai báo mảng này thì driver phải tự đẩy đúng những kênh đang bật theo đúng thứ tự, phức tạp hơn nhiều.
- **`iio_trigger_notify_done()`** phải được gọi ở mọi đường thoát. Quên nó thì trigger không bao giờ bắn lần sau, buffer đứng sau đúng một mẫu.
- **Vùng đệm `scan`** nằm trong `foo_state` chứ không trên stack. Một là để tránh tốn stack trong IRQ thread, hai là để buffer an toàn cho DMA khi chip nằm trên SPI. Driver SPI thường thêm `__aligned(IIO_DMA_MINALIGN)` cho vùng này.

:::tip Thay đổi theo phiên bản
Kernel mới có kiểu `aligned_s64` thay cho `s64 ... __aligned(8)`, và hàm `iio_push_to_buffers_with_ts()` nhận thêm kích thước vùng đệm để core kiểm tra tràn. Ý tưởng không đổi.
:::

### 6.5. Các loại trigger

| Trigger | Nguồn | Khi nào dùng |
| --- | --- | --- |
| Trigger của chính chip | ngắt data-ready | chip có chân DRDY, đây là cách tốt nhất vì lấy mẫu đúng lúc chip có dữ liệu mới |
| `iio-trig-hrtimer` | hrtimer trong kernel | chip không có chân ngắt, cần tần số cố định |
| `iio-trig-sysfs` | ghi vào file | test, hoặc lấy mẫu theo lệnh |
| `iio-trig-interrupt` | một chân GPIO bất kỳ | dùng một tín hiệu ngoài để đồng bộ nhiều chip |

Tạo trigger hrtimer từ user space (cần `CONFIG_IIO_HRTIMER_TRIGGER` và configfs):

```bash
mkdir /sys/kernel/config/iio/triggers/hrtimer/t100
cat /sys/bus/iio/devices/trigger*/name          # thấy "t100"
echo 100 > /sys/bus/iio/devices/trigger1/sampling_frequency
echo t100 > /sys/bus/iio/devices/iio:device0/trigger/current_trigger
```

Tạo trigger sysfs:

```bash
echo 0 > /sys/bus/iio/devices/iio_sysfs_trigger/add_trigger   # sinh "sysfstrig0"
echo sysfstrig0 > /sys/bus/iio/devices/iio:device0/trigger/current_trigger
echo 1 > /sys/bus/iio/devices/iio:device0/buffer/enable
echo 1 > /sys/bus/iio/devices/trigger2/trigger_now            # lấy một scan
```

### 6.6. Driver tự cung cấp trigger từ chân DRDY

```c
#include <linux/iio/trigger.h>

static int foo_set_trigger_state(struct iio_trigger *trig, bool state)
{
    struct iio_dev *indio_dev = iio_trigger_get_drvdata(trig);
    struct foo_state *st = iio_priv(indio_dev);

    /* bật hoặc tắt ngắt DRDY trong chip */
    return regmap_update_bits(st->map, FOO_REG_CONFIG, FOO_CONFIG_DRDY_EN,
                              state ? FOO_CONFIG_DRDY_EN : 0);
}

static const struct iio_trigger_ops foo_trigger_ops = {
    .set_trigger_state = foo_set_trigger_state,
    .validate_device   = iio_trigger_validate_own_device,
};

static int foo_setup_trigger(struct device *dev, struct iio_dev *indio_dev, int irq)
{
    struct iio_trigger *trig;
    int ret;

    trig = devm_iio_trigger_alloc(dev, "%s-dev%d", indio_dev->name,
                                  iio_device_id(indio_dev));
    if (!trig)
        return -ENOMEM;

    trig->ops = &foo_trigger_ops;
    iio_trigger_set_drvdata(trig, indio_dev);

    /* ngắt DRDY chỉ làm một việc: báo trigger bắn */
    ret = devm_request_irq(dev, irq, iio_trigger_generic_data_rdy_poll,
                           0, "foo-drdy", trig);
    if (ret)
        return ret;

    ret = devm_iio_trigger_register(dev, trig);
    if (ret)
        return ret;

    /* đặt làm trigger mặc định, user space không cần chọn */
    indio_dev->trig = iio_trigger_get(trig);
    return 0;
}
```

`validate_device = iio_trigger_validate_own_device` ngăn thiết bị khác dùng trigger này. Cần khi trigger chỉ có nghĩa với chính chip, vì DRDY chỉ bắn khi chip đó đang chạy.

### 6.7. Chip có FIFO phần cứng

Nhiều IMU và ADC có FIFO riêng, tự lấy mẫu và báo ngắt khi FIFO đầy tới một mức. Driver loại này không dùng trigger mà dùng `devm_iio_kfifo_buffer_setup()` (mode `INDIO_BUFFER_SOFTWARE`): khi có ngắt, driver đọc cả khối mẫu từ FIFO của chip và gọi `iio_push_to_buffers()` nhiều lần. File `buffer/watermark` cho user space chọn mức FIFO kích ngắt, đánh đổi giữa độ trễ và số lần ngắt. ADC của AM335x ở mục 10 là ví dụ loại này.

## 7. Event

Event dùng khi chip tự phát hiện điều kiện, ví dụ giá trị vượt ngưỡng, và báo bằng ngắt. Không có event thì user space phải đọc liên tục để tự so sánh.

### 7.1. Phía driver

```c
#include <linux/iio/events.h>

static const struct iio_event_spec foo_events[] = {
    {
        .type = IIO_EV_TYPE_THRESH,
        .dir  = IIO_EV_DIR_RISING,
        .mask_separate = BIT(IIO_EV_INFO_VALUE) | BIT(IIO_EV_INFO_ENABLE),
    },
};

/* gắn vào kênh */
.event_spec      = foo_events,
.num_event_specs = ARRAY_SIZE(foo_events),
```

Core sinh ra `events/in_voltage0_thresh_rising_value` và `events/in_voltage0_thresh_rising_en`, rồi gọi bốn callback `read_event_config`, `write_event_config`, `read_event_value`, `write_event_value` trong `iio_info` khi user space đọc ghi các file đó.

Khi chip báo ngắt, driver đẩy event:

```c
static irqreturn_t foo_event_thread(int irq, void *private)
{
    struct iio_dev *indio_dev = private;
    struct foo_state *st = iio_priv(indio_dev);
    unsigned int status;

    regmap_read(st->map, FOO_REG_STATUS, &status);   /* đọc cũng là xoá cờ */

    if (status & FOO_STATUS_CH0_HIGH)
        iio_push_event(indio_dev,
                       IIO_UNMOD_EVENT_CODE(IIO_VOLTAGE, 0,
                                            IIO_EV_TYPE_THRESH,
                                            IIO_EV_DIR_RISING),
                       iio_get_time_ns(indio_dev));

    return IRQ_HANDLED;
}
```

### 7.2. Phía user space

```bash
cd /sys/bus/iio/devices/iio:device0
echo 2000 > events/in_voltage0_thresh_rising_value    # đơn vị raw, trừ khi driver ghi khác
echo 1 > events/in_voltage0_thresh_rising_en

# Công cụ trong tools/iio của kernel source
iio_event_monitor foo
# Event: time: 1700000000123456789, type: voltage, channel: 0, evtype: thresh, direction: rising
```

Từ C, lấy file descriptor event bằng `ioctl(fd, IIO_GET_EVENT_FD_IOCTL, &event_fd)` trên `/dev/iio:deviceN`, rồi `read()` các `struct iio_event_data { __u64 id; __s64 timestamp; }` từ `event_fd`. Trường `id` giải mã bằng các macro `IIO_EVENT_CODE_EXTRACT_*`.

## 8. Consumer trong kernel

Một kênh IIO không chỉ dành cho user space. Driver khác trong kernel có thể dùng lại nó, nhờ đó không phải viết driver ADC thứ hai chỉ để đo điện áp pin.

### 8.1. Khai báo trong Device Tree

Provider khai báo `#io-channel-cells`, consumer tham chiếu bằng `io-channels`:

```dts
adc: adc@48 {
    compatible = "vendor,foo";
    reg = <0x48>;
    #io-channel-cells = <1>;          /* một cell: chỉ số kênh */
};

battery {
    compatible = "my,battery-monitor";
    io-channels = <&adc 2>, <&adc 3>;
    io-channel-names = "vbat", "ibat";
};
```

### 8.2. API cho consumer

```c
#include <linux/iio/consumer.h>

struct iio_channel *vbat;
int mv, ret;

vbat = devm_iio_channel_get(dev, "vbat");
if (IS_ERR(vbat))
    return dev_err_probe(dev, PTR_ERR(vbat), "no vbat channel\n");

/* đã áp offset và scale, đơn vị chuẩn: millivolt */
ret = iio_read_channel_processed(vbat, &mv);
```

| Hàm | Trả về |
| --- | --- |
| `iio_read_channel_raw()` | giá trị thô |
| `iio_read_channel_processed()` | giá trị đơn vị chuẩn, core tự áp scale nếu driver không có `PROCESSED` |
| `iio_read_channel_processed_scale(ch, &val, 1000)` | như trên nhưng nhân thêm hệ số, ví dụ ra microvolt |
| `iio_read_channel_scale()` | scale của kênh |
| `iio_convert_raw_to_processed()` | đổi một giá trị raw đã có |
| `iio_get_channel_type()` | loại kênh, để kiểm tra đúng là voltage |

### 8.3. Các consumer có sẵn

| Driver | Compatible | Làm gì |
| --- | --- | --- |
| `iio-hwmon` | `iio-hwmon` | expose kênh IIO ra `/sys/class/hwmon/`, để `sensors` đọc được |
| `adc-keys` | `adc-keys` | nhiều nút bấm nối qua cầu điện trở vào một chân ADC, sinh sự kiện input |
| `ntc_thermistor` | `murata,ncp15wb473`... | đổi điện áp trên NTC thành nhiệt độ |
| `generic-adc-thermal` | `generic-adc-thermal` | dùng kênh ADC làm cảm biến cho thermal zone |
| `iio-rescale` | `voltage-divider`, `current-sense-shunt` | tạo kênh mới đã bù cầu chia áp hoặc điện trở shunt |

Ví dụ đo điện áp pin qua cầu chia 1/2 rồi expose ra hwmon:

```dts
vbat_div: voltage-divider {
    compatible = "voltage-divider";
    io-channels = <&adc 2>;
    output-ohms = <100000>;          /* điện trở phía dưới */
    full-ohms = <200000>;            /* tổng hai điện trở */
    #io-channel-cells = <0>;
};

vbat-hwmon {
    compatible = "iio-hwmon";
    io-channels = <&vbat_div>;
};
```

Không một dòng C nào, và `sensors` sẽ hiện đúng điện áp pin sau khi đã bù cầu chia.

## 9. Công cụ user space

### 9.1. libiio

`libiio` của Analog Devices là thư viện chuẩn de facto. Nó đọc sysfs, giải mã buffer theo `_type`, và còn cho phép truy cập từ xa qua mạng bằng `iiod`.

```bash
apt install libiio-utils

iio_info                                 # liệt kê thiết bị, kênh, thuộc tính
iio_attr -c foo voltage0 raw             # đọc một thuộc tính kênh
iio_attr -d foo sampling_frequency 100   # ghi thuộc tính thiết bị
iio_readdev -t trigger0 -s 1000 foo voltage0 voltage1 > data.bin
```

Đọc một kênh bằng C (API libiio 0.2x, bản 1.0 đổi tên một số hàm):

```c
#include <iio.h>
#include <stdio.h>

int main(void)
{
    struct iio_context *ctx = iio_create_local_context();
    struct iio_device *dev = iio_context_find_device(ctx, "foo");
    struct iio_channel *ch = iio_device_find_channel(dev, "voltage0", false);
    long long raw;
    double scale;

    iio_channel_attr_read_longlong(ch, "raw", &raw);
    iio_channel_attr_read_double(ch, "scale", &scale);
    printf("%.1f mV\n", raw * scale);

    iio_context_destroy(ctx);
    return 0;
}
```

Biên dịch bằng `gcc read.c -o read -liio`.

### 9.2. Công cụ trong kernel source

Thư mục `tools/iio/` có ba công cụ nhỏ, build bằng `make -C tools/iio`:

| Công cụ | Việc |
| --- | --- |
| `lsiio` | liệt kê thiết bị và trigger |
| `iio_generic_buffer` | bật kênh, chọn trigger, đọc và in buffer đã giải mã |
| `iio_event_monitor` | in event theo thời gian thực |

```bash
iio_generic_buffer -n foo -t foo-dev0 -a -c 10 -l 128
#  -a: tự bật mọi kênh, -c: số lần đọc, -l: độ dài buffer
```

## 10. Ví dụ thực hành: ADC của AM335x trên BeagleBone Black

AM335x có một khối TSC_ADC: ADC 12 bit, 8 kênh, dùng chung với bộ điều khiển màn hình cảm ứng điện trở. Trên BBB, AIN0 tới AIN6 đưa ra header P9, AIN7 nối vào mạch trên board.

:::warning Điện áp tối đa 1.8 V
Chân AIN của AM335x chỉ chịu được tối đa 1.8 V. Đưa 3.3 V vào là hỏng khối ADC, có thể hỏng cả SoC. Đo tín hiệu lớn hơn phải qua cầu chia áp. Dùng chân P9_32 (VDD_ADC, 1.8 V) và P9_34 (GNDA_ADC) làm nguồn và đất cho mạch đo.
:::

| Kênh | Chân | Kênh | Chân |
| --- | --- | --- | --- |
| AIN0 | P9_39 | AIN4 | P9_33 |
| AIN1 | P9_40 | AIN5 | P9_36 |
| AIN2 | P9_37 | AIN6 | P9_35 |
| AIN3 | P9_38 | | |

### 10.1. Device Tree

Node của khối ADC nằm sẵn trong `am33xx.dtsi`. DTS của BeagleBone bật nó và chọn các kênh dùng:

```dts
&tscadc {
    status = "okay";

    adc {
        ti,adc-channels = <0 1 2 3 4 5 6 7>;
    };
};
```

Driver gồm hai phần: `ti_am335x_tscadc` là driver MFD cho cả khối, nó sinh ra thiết bị con cho `ti_am335x_adc` (IIO) và `ti_am335x_tsc` (input, cho cảm ứng). Đây là ví dụ một khối phần cứng chia cho hai subsystem.

### 10.2. Đọc từ shell

Nối một biến trở giữa P9_32 và P9_34, chân giữa vào P9_39 (AIN0):

```bash
cd /sys/bus/iio/devices/iio:device0
cat name
# TI-am335x-adc...

cat in_voltage0_raw
# 2731

# 12 bit, tham chiếu 1.8 V: mV = raw × 1800 / 4095
echo "$(cat in_voltage0_raw) * 1800 / 4095" | bc
# 1200
```

Tuỳ phiên bản kernel, driver có thể chưa xuất `in_voltage_scale`, khi đó tự áp công thức như trên.

### 10.3. Đọc liên tục bằng buffer

Driver này dùng FIFO phần cứng của khối ADC nên không cần chọn trigger:

```bash
cd /sys/bus/iio/devices/iio:device0
echo 1 > scan_elements/in_voltage0_en
echo 1 > scan_elements/in_voltage1_en
echo 100 > buffer/length
echo 1 > buffer/enable
hexdump -e '2/2 "%6u " "\n"' /dev/iio:device0 | head   # mỗi dòng: AIN0 AIN1
echo 0 > buffer/enable
```

### 10.4. Đọc bằng Python

```python
import time

DEV = "/sys/bus/iio/devices/iio:device0"

def read_mv(ch):
    with open(f"{DEV}/in_voltage{ch}_raw") as f:
        return int(f.read()) * 1800 / 4095

while True:
    print(f"AIN0 = {read_mv(0):7.1f} mV")
    time.sleep(0.5)
```

Đọc file sysfs mỗi lần tốn vài trăm microsecond, đủ cho tốc độ vài chục lần mỗi giây. Nhanh hơn thì chuyển sang buffer.

## 11. Debug

### 11.1. Kiểm tra từng bước

```
1. Driver đã probe?           ls /sys/bus/iio/devices/  (có iio:deviceN?)
                              dmesg | grep -i <tên driver>
2. Đúng thiết bị?             cat /sys/bus/iio/devices/iio:device*/name
3. Đọc raw được?              cat in_voltage0_raw
4. Scale có hợp lý?           raw × scale có ra đúng đơn vị chuẩn không
5. Buffer chạy?               cat buffer/data_available sau khi enable
6. Trigger có bắn?            cat /proc/interrupts | grep <tên irq>
```

### 11.2. Đọc ghi thanh ghi trực tiếp

Nếu driver cài `debugfs_reg_access` (driver dùng regmap thường có sẵn), có thể đọc ghi thanh ghi chip từ shell:

```bash
cd /sys/kernel/debug/iio/iio:device0
echo 0x01 > direct_reg_access     # chọn thanh ghi
cat direct_reg_access             # đọc
echo 0x01 0x03 > direct_reg_access   # ghi 0x03 vào thanh ghi 0x01
```

### 11.3. Lỗi thường gặp

| Hiện tượng | Nguyên nhân |
| --- | --- |
| Đọc `_raw` trả `Device or resource busy` | buffer đang bật, xem mục 3.5 |
| `echo 1 > buffer/enable` trả `Invalid argument` | chưa bật kênh nào, hoặc driver cần trigger mà `current_trigger` đang trống |
| Buffer chỉ nhận đúng một mẫu rồi đứng | driver quên `iio_trigger_notify_done()` |
| Giá trị trong buffer đúng nhưng timestamp lệch | tự giải mã quên padding trước timestamp, xem mục 6.3 |
| Giá trị raw đúng nhưng đơn vị sai gấp 1000 | driver trả scale theo volt thay vì millivolt |
| Giá trị raw luôn bằng mức tối đa | đầu vào vượt tham chiếu, hoặc chân để hở |
| Giá trị dao động mạnh | thiếu tụ lọc, trở kháng nguồn tín hiệu quá cao so với thời gian lấy mẫu |

## 12. Tổng kết

### 12.1. Luồng hoạt động

1. DT khai báo chip dưới node bus, ví dụ `adc@48` dưới `&i2c1`.
2. Bus core tạo device, match với driver IIO, gọi `probe()`.
3. Driver cấp phát `iio_dev`, khai báo mảng `iio_chan_spec` và `iio_info`, rồi `devm_iio_device_register()`.
4. IIO core đọc mảng kênh, sinh toàn bộ file trong `/sys/bus/iio/devices/iio:deviceN/`. Nếu có buffer hoặc event thì tạo thêm `/dev/iio:deviceN`.
5. Chế độ direct: user space đọc file, core gọi `read_raw()` với `mask` tương ứng, driver đọc chip qua bus.
6. Chế độ buffered: trigger bắn, driver đọc một scan và đẩy vào buffer, user space `read()` từ `/dev/iio:deviceN`.
7. Consumer trong kernel đọc kênh qua `iio_read_channel_processed()`, cùng đường `read_raw()`.

### 12.2. Checklist viết driver IIO

| Việc | Ghi chú |
| --- | --- |
| 1. Chọn đúng `type` cho kênh | tra `include/uapi/linux/iio/types.h`, đừng dùng `IIO_VOLTAGE` cho mọi thứ |
| 2. Chọn đúng mask cho từng thuộc tính | riêng hay dùng chung phải phản ánh phần cứng |
| 3. Scale ra đúng đơn vị chuẩn | đối chiếu bảng ở mục 3.2.3 |
| 4. Dùng `claim_direct` khi đọc raw | nếu driver có buffer |
| 5. Thêm `_available` cho thuộc tính ghi được | user space biết giá trị nào hợp lệ |
| 6. Khai báo `scan_type` khớp dữ liệu thô của chip | để đẩy thẳng byte vào buffer không cần xử lý |
| 7. Dùng `available_scan_masks` nếu chip chỉ đọc được cả khối | để core lo việc lọc kênh |
| 8. Có chân DRDY thì cung cấp trigger riêng | lấy mẫu đúng lúc, không cần hrtimer |
| 9. Khai báo `#io-channel-cells` trong binding | để consumer khác dùng lại kênh |
| 10. Kiểm tra bằng `iio_info` và `iio_generic_buffer` | trước khi viết ứng dụng |

## Tham khảo

- `Documentation/driver-api/iio/` trong kernel source: core, buffer, trigger.
- `Documentation/ABI/testing/sysfs-bus-iio`: tên và đơn vị của mọi file sysfs.
- `drivers/iio/dummy/iio_simple_dummy.c`: driver mẫu không cần phần cứng, có đủ direct, buffer và event.
- `drivers/iio/adc/ti_am335x_adc.c`: driver ADC của AM335x.
