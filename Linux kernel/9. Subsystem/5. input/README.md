# Input Subsystem

## 1. Mở đầu

Input subsystem dùng cho mọi thiết bị mà con người tác động vào: nút bấm, bàn phím, ma trận phím, cảm ứng, chuột, touchpad, joystick, encoder xoay. Ngoài ra nó còn phục vụ vài thiết bị không do người dùng điều khiển nhưng có cùng bản chất "sự kiện": công tắc nắp gập, cảm biến cắm tai nghe, nút nguồn của PMIC.

Điểm chung của chúng là sinh ra sự kiện rời rạc theo thời gian, chứ không phải một giá trị để đọc bất cứ lúc nào. Đây cũng là tiêu chí phân biệt với IIO: một nút bấm thuộc input, còn một cảm biến ánh sáng thuộc IIO. Nếu dữ liệu chỉ có nghĩa tại thời điểm nó xảy ra thì đó là input.

Trước khi có input subsystem, mỗi loại thiết bị có giao diện riêng: bàn phím đi qua tty, chuột PS/2 có `/dev/psaux`, joystick có `/dev/js`. Input subsystem gom tất cả về một định dạng sự kiện duy nhất, nhờ đó:

- Ứng dụng đọc nút bấm GPIO, bàn phím USB hay cảm ứng I2C bằng cùng một cách.
- Một thiết bị có thể phục vụ nhiều nơi cùng lúc: bàn phím vừa gõ vào console, vừa gửi sự kiện cho Wayland.
- Driver phần cứng rất ngắn, vì toàn bộ phần giao tiếp với user space đã có sẵn.

## 2. Kiến trúc tổng thể

### 2.1. Mô hình

Input subsystem có ba thành phần, sắp theo kiểu "nhiều nguồn, nhiều đích":

```mermaid
flowchart TD
    subgraph DRV["Input driver (nguồn sự kiện)"]
        GK["gpio-keys"]
        TS["edt-ft5x06<br/>(cảm ứng I2C)"]
        USB["usbhid<br/>(bàn phím, chuột USB)"]
    end
    CORE["Input core<br/>drivers/input/input.c<br/>- đăng ký input_dev, input_handler<br/>- ghép mỗi device với các handler phù hợp<br/>- lọc sự kiện trùng, autorepeat"]
    subgraph HND["Input handler (đích sự kiện)"]
        EVDEV["evdev<br/>/dev/input/eventN"]
        KBD["kbd<br/>console VT"]
        MOUSE["mousedev<br/>/dev/input/mice"]
        JOY["joydev<br/>/dev/input/jsN"]
    end
    US["User space<br/>libinput, Wayland/X, ứng dụng"]

    GK -->|"input_report_key()"| CORE
    TS -->|"input_report_abs()"| CORE
    USB --> CORE
    CORE --> EVDEV
    CORE --> KBD
    CORE --> MOUSE
    CORE --> JOY
    EVDEV --> US
```

| Thành phần | Struct | Vai trò | Ví dụ |
| --- | --- | --- | --- |
| **Input device** | `struct input_dev` | nguồn sự kiện, do driver phần cứng tạo | `gpio-keys`, `usbhid`, `edt-ft5x06` |
| **Input handler** | `struct input_handler` | đích sự kiện, quyết định sự kiện đi đâu | `evdev`, `kbd`, `mousedev`, `joydev` |
| **Input handle** | `struct input_handle` | một sợi dây nối một device với một handler | core tạo khi ghép |
| **Input core** | | ghép device với handler, phân phối sự kiện | `drivers/input/input.c` |

Khi một `input_dev` được đăng ký, core duyệt mọi handler và hỏi "anh có muốn thiết bị này không". Handler quyết định dựa trên năng lực của thiết bị:

- `evdev` nhận tất cả, nên mọi thiết bị input đều có `/dev/input/eventN`.
- `kbd` chỉ nhận thiết bị có phím chữ, để gõ vào console text.
- `mousedev` chỉ nhận thiết bị có trục tương đối hoặc cảm ứng, sinh `/dev/input/mouseN` theo giao thức chuột cũ.
- `joydev` chỉ nhận thiết bị có trục tuyệt đối kiểu cần điều khiển.

Ngày nay user space gần như chỉ dùng `evdev`. Các handler khác tồn tại vì tương thích và vì console text.

### 2.2. Tổ chức mã nguồn

```
linux/
├── drivers/input/
│   ├── input.c                # core: đăng ký, ghép device-handler, phân phối sự kiện
│   ├── input-mt.c             # helper cho multi-touch
│   ├── input-poller.c         # helper cho thiết bị không có ngắt
│   ├── touchscreen.c          # helper đọc property touchscreen-* từ DT
│   ├── evdev.c                # handler: /dev/input/eventN
│   ├── mousedev.c             # handler: /dev/input/mouseN, mice
│   ├── joydev.c               # handler: /dev/input/jsN
│   ├── misc/uinput.c          # tạo thiết bị input từ user space
│   ├── keyboard/
│   │   ├── gpio_keys.c        # nút bấm nối GPIO
│   │   ├── gpio_keys_polled.c
│   │   ├── matrix_keypad.c    # ma trận phím
│   │   └── adc-keys.c         # nhiều nút qua cầu điện trở vào ADC
│   ├── touchscreen/           # edt-ft5x06.c, goodix.c, ti_am335x_tsc.c...
│   ├── mouse/
│   ├── joystick/
│   └── misc/                  # rotary_encoder.c, pwm-beeper.c, gpio-vibra.c...
├── drivers/tty/vt/keyboard.c  # handler kbd
└── include/
    ├── linux/input.h          # input_dev, input_handler, API cho driver
    ├── linux/input/mt.h       # API multi-touch
    └── uapi/linux/
        ├── input.h            # struct input_event, ioctl EVIOC*
        ├── input-event-codes.h  # EV_*, KEY_*, BTN_*, ABS_*, REL_*, SW_*
        └── uinput.h
```

## 3. Mô hình sự kiện

### 3.1. Đơn vị sự kiện

Mọi thứ đi qua input subsystem đều là một dãy `struct input_event`:

```c
struct input_event {
    struct timeval time;    /* thời điểm, trên kernel mới tách thành
                               input_event_sec và input_event_usec */
    __u16 type;             /* loại: EV_KEY, EV_ABS... */
    __u16 code;             /* mã trong loại: KEY_ENTER, ABS_X... */
    __s32 value;            /* giá trị */
};
```

Ba số `type`, `code`, `value` là toàn bộ ngôn ngữ của input subsystem. Ví dụ nhấn rồi nhả nút nguồn:

```
type    code         value
EV_KEY  KEY_POWER    1        <- nhấn
EV_SYN  SYN_REPORT   0        <- hết một gói
EV_KEY  KEY_POWER    0        <- nhả
EV_SYN  SYN_REPORT   0
```

### 3.2. Các loại sự kiện

| Type | Ý nghĩa | Code tiêu biểu | Value |
| --- | --- | --- | --- |
| `EV_SYN` | phân cách gói sự kiện | `SYN_REPORT`, `SYN_DROPPED` | 0 |
| `EV_KEY` | phím, nút | `KEY_A`, `KEY_POWER`, `BTN_LEFT`, `BTN_TOUCH` | 1 nhấn, 0 nhả, 2 autorepeat |
| `EV_REL` | thay đổi tương đối | `REL_X`, `REL_Y`, `REL_WHEEL` | độ dịch, có dấu |
| `EV_ABS` | giá trị tuyệt đối | `ABS_X`, `ABS_Y`, `ABS_PRESSURE`, `ABS_MT_*` | vị trí trong khoảng min..max |
| `EV_SW` | công tắc giữ trạng thái | `SW_LID`, `SW_HEADPHONE_INSERT`, `SW_TABLET_MODE` | 1 bật, 0 tắt |
| `EV_MSC` | thông tin phụ | `MSC_SCAN` (scancode gốc) | tuỳ |
| `EV_LED` | đèn trên thiết bị (chiều ngược) | `LED_CAPSL`, `LED_NUML` | 1 sáng, 0 tắt |
| `EV_SND` | âm thanh (chiều ngược) | `SND_TONE`, `SND_BELL` | tần số Hz |
| `EV_REP` | cấu hình autorepeat | `REP_DELAY`, `REP_PERIOD` | ms |
| `EV_FF` | rung, force feedback | | |

`EV_LED`, `EV_SND` và `EV_FF` đi theo chiều ngược: user space ghi sự kiện vào `/dev/input/eventN`, core chuyển xuống driver qua callback `event` của `input_dev`. Đó là cách bật đèn Caps Lock hay phát tiếng bíp qua `pwm-beeper`.

Phân biệt `EV_KEY` với `EV_SW`: phím là thứ người dùng nhấn rồi nhả, còn công tắc giữ trạng thái lâu dài. Cảm biến cắm tai nghe phải là `EV_SW` vì ứng dụng mở sau cần biết trạng thái hiện tại, không chỉ sự kiện thay đổi.

Toàn bộ mã nằm trong `include/uapi/linux/input-event-codes.h`. Chọn đúng mã có ý nghĩa thật: `KEY_VOLUMEUP` cho nút tăng âm lượng thì desktop tự hiểu, còn dùng `KEY_F13` thì phải cấu hình tay. Với nút riêng của sản phẩm không có mã phù hợp, dùng `KEY_PROG1` tới `KEY_PROG4` hoặc dải `BTN_TRIGGER_HAPPY*`.

### 3.3. Gói sự kiện

Một thay đổi trạng thái thật thường gồm nhiều sự kiện. Chạm màn hình sinh ra `ABS_X`, `ABS_Y`, `BTN_TOUCH` cùng lúc. `SYN_REPORT` đánh dấu "gói này đã đủ, hãy xử lý":

```
EV_ABS  ABS_X       512
EV_ABS  ABS_Y       300
EV_KEY  BTN_TOUCH   1
EV_SYN  SYN_REPORT  0      <- ứng dụng xử lý cả ba giá trị một lúc
```

Không có `SYN_REPORT`, ứng dụng có thể dùng `ABS_X` mới với `ABS_Y` cũ, và con trỏ sẽ đi theo đường chéo lạ. Đây là lý do driver phải gọi `input_sync()` sau mỗi nhóm báo cáo.

`SYN_DROPPED` là sự kiện đặc biệt: hàng đợi của evdev bị tràn vì ứng dụng đọc không kịp, một số sự kiện đã mất. Ứng dụng nhận được nó phải bỏ mọi thứ tới `SYN_REPORT` kế tiếp và đọc lại trạng thái hiện tại bằng ioctl. Đây là một trong các lý do nên dùng `libevdev` thay vì tự đọc, vì thư viện xử lý sẵn việc này.

### 3.4. Năng lực của thiết bị

Mỗi `input_dev` khai báo trước nó có thể sinh những sự kiện nào, bằng một tập bitmap: `evbit` cho loại, `keybit` cho mã phím, `absbit` cho trục tuyệt đối...

:::warning Input core bỏ sự kiện không khai báo
Core lọc mọi sự kiện mà thiết bị không khai báo trong bitmap. Driver gọi `input_report_key(input, KEY_ENTER, 1)` mà quên `input_set_capability(input, EV_KEY, KEY_ENTER)` thì sự kiện biến mất không một dòng log. Đây là lỗi số một khi viết driver input.
:::

Core còn lọc thêm hai trường hợp:

- Sự kiện lặp lại cùng giá trị: báo `KEY_A = 1` hai lần liên tiếp thì lần sau bị bỏ. Driver không cần tự nhớ trạng thái cũ.
- Trục tuyệt đối dao động nhỏ hơn `fuzz`: dùng để lọc nhiễu của cảm ứng điện trở hay joystick analog.

Nhờ bitmap năng lực, user space và các handler biết trước thiết bị là gì: có `BTN_LEFT` và `REL_X` là chuột, có `ABS_MT_POSITION_X` và `INPUT_PROP_DIRECT` là màn hình cảm ứng. libinput phân loại thiết bị hoàn toàn dựa vào thông tin này.

## 4. Viết input driver

### 4.1. Thiết bị input

Mỗi thiết bị input được mô tả bằng `struct input_dev`:

```c
struct input_dev {
    const char *name;            /* tên thiết bị, user space đọc qua EVIOCGNAME hoặc file sysfs "name" */
    const char *phys;            /* đường dẫn vật lý, ví dụ "i2c-1/0x38/input0" */
    struct input_id id;          /* bustype, vendor, product, version */

    unsigned long propbit[];     /* INPUT_PROP_DIRECT, INPUT_PROP_POINTER... */
    unsigned long evbit[];       /* loại sự kiện hỗ trợ */
    unsigned long keybit[];      /* mã phím hỗ trợ */
    unsigned long relbit[];
    unsigned long absbit[];
    unsigned long swbit[];
    ...
    struct input_absinfo *absinfo;   /* min, max, fuzz, flat, resolution của mỗi trục */

    int  (*open)(struct input_dev *dev);    /* người đầu tiên mở thiết bị */
    void (*close)(struct input_dev *dev);   /* người cuối cùng đóng */
    int  (*event)(struct input_dev *dev, unsigned int type,
                  unsigned int code, int value);   /* sự kiện chiều ngược */

    struct device dev;
    ...
};
```

### 4.2. Khung một driver

Ví dụ một chip cảm ứng đơn điểm trên I2C, có chân ngắt báo có dữ liệu:

```c
#include <linux/i2c.h>
#include <linux/input.h>
#include <linux/interrupt.h>
#include <linux/module.h>

struct foo_ts {
    struct i2c_client *client;
    struct input_dev *input;
};

static irqreturn_t foo_ts_irq(int irq, void *dev_id)
{
    struct foo_ts *ts = dev_id;
    u8 buf[5];
    int ret, x, y;
    bool touch;

    /* đọc I2C có thể sleep, nên đây phải là threaded IRQ */
    ret = i2c_smbus_read_i2c_block_data(ts->client, 0x00, sizeof(buf), buf);
    if (ret != sizeof(buf))
        return IRQ_HANDLED;

    touch = buf[0] & 0x01;
    x = (buf[1] << 8) | buf[2];
    y = (buf[3] << 8) | buf[4];

    if (touch) {
        input_report_abs(ts->input, ABS_X, x);
        input_report_abs(ts->input, ABS_Y, y);
    }
    input_report_key(ts->input, BTN_TOUCH, touch);
    input_sync(ts->input);       /* chốt gói */

    return IRQ_HANDLED;
}

static int foo_ts_open(struct input_dev *input)
{
    struct foo_ts *ts = input_get_drvdata(input);

    enable_irq(ts->client->irq);
    return i2c_smbus_write_byte_data(ts->client, 0x10, 0x01);   /* bật quét */
}

static void foo_ts_close(struct input_dev *input)
{
    struct foo_ts *ts = input_get_drvdata(input);

    i2c_smbus_write_byte_data(ts->client, 0x10, 0x00);          /* về chế độ ngủ */
    disable_irq(ts->client->irq);
}

static int foo_ts_probe(struct i2c_client *client)
{
    struct device *dev = &client->dev;
    struct input_dev *input;
    struct foo_ts *ts;
    int ret;

    ts = devm_kzalloc(dev, sizeof(*ts), GFP_KERNEL);
    if (!ts)
        return -ENOMEM;
    ts->client = client;

    input = devm_input_allocate_device(dev);
    if (!input)
        return -ENOMEM;
    ts->input = input;

    input->name       = "foo touchscreen";
    input->phys       = "foo/input0";
    input->id.bustype = BUS_I2C;
    input->open       = foo_ts_open;
    input->close      = foo_ts_close;
    input_set_drvdata(input, ts);

    /* năng lực: một nút chạm và hai trục tuyệt đối */
    input_set_capability(input, EV_KEY, BTN_TOUCH);
    input_set_abs_params(input, ABS_X, 0, 1023, 4, 0);
    input_set_abs_params(input, ABS_Y, 0, 599, 4, 0);
    __set_bit(INPUT_PROP_DIRECT, input->propbit);   /* màn hình cảm ứng, không phải touchpad */

    ret = devm_request_threaded_irq(dev, client->irq, NULL, foo_ts_irq,
                                    IRQF_ONESHOT | IRQF_NO_AUTOEN,
                                    "foo-ts", ts);
    if (ret)
        return ret;

    return input_register_device(input);
}
```

Những điểm cần chú ý:

- `devm_input_allocate_device()` kèm theo việc tự huỷ đăng ký khi driver gỡ, nên dù gọi `input_register_device()` không có tiền tố `devm` vẫn không cần `remove()`.
- `input_register_device()` là bước cuối. Từ lúc này user space đã mở được thiết bị.
- `open` và `close` giúp tiết kiệm điện: chip chỉ quét khi có ít nhất một chương trình đang đọc. `IRQF_NO_AUTOEN` giữ ngắt tắt cho tới khi `open` bật nó.
- Các hàm `input_report_*()` không sleep và gọi được từ mọi context, kể cả hard IRQ. Ràng buộc threaded IRQ ở đây đến từ việc đọc I2C, không phải từ input.

### 4.3. API báo cáo

| Hàm | Tương đương |
| --- | --- |
| `input_report_key(dev, code, value)` | `input_event(dev, EV_KEY, code, !!value)` |
| `input_report_rel(dev, code, value)` | `input_event(dev, EV_REL, code, value)` |
| `input_report_abs(dev, code, value)` | `input_event(dev, EV_ABS, code, value)` |
| `input_report_switch(dev, code, value)` | `input_event(dev, EV_SW, code, !!value)` |
| `input_sync(dev)` | `input_event(dev, EV_SYN, SYN_REPORT, 0)` |
| `input_event(dev, type, code, value)` | dạng tổng quát |

### 4.4. Khai báo trục tuyệt đối

```c
input_set_abs_params(input, ABS_X, min, max, fuzz, flat);
input_abs_set_res(input, ABS_X, 40);    /* đơn vị mỗi milimet */
```

| Tham số | Ý nghĩa |
| --- | --- |
| `min`, `max` | khoảng giá trị mà chip báo về |
| `fuzz` | dao động nhỏ hơn mức này bị coi là nhiễu, core bỏ qua |
| `flat` | vùng chết quanh tâm, dùng cho joystick |
| `resolution` | số đơn vị trên mỗi mm (trục vị trí) hoặc mỗi radian (trục góc), giúp libinput tính kích thước thật |

### 4.5. Thiết bị không có chân ngắt

Một số chip, ví dụ joystick analog qua ADC hay bàn phím nối qua I2C expander đơn giản, không báo ngắt. Input core có sẵn cơ chế polling:

```c
static void foo_poll(struct input_dev *input)
{
    struct foo *d = input_get_drvdata(input);
    int val = foo_read_button(d);

    input_report_key(input, KEY_ENTER, val);
    input_sync(input);
}

/* trong probe, trước input_register_device() */
ret = input_setup_polling(input, foo_poll);
if (ret)
    return ret;
input_set_poll_interval(input, 50);       /* 50 ms */
```

Core chỉ chạy poll khi thiết bị đang được mở, và chạy trong workqueue nên `foo_poll` được phép sleep. Chu kỳ còn chỉnh được từ user space qua `/sys/class/input/inputN/poll`.

### 4.6. Bàn phím có keymap và autorepeat

```c
__set_bit(EV_REP, input->evbit);    /* bật autorepeat phần mềm của core */
```

Với `EV_REP`, core tự sinh sự kiện `value = 2` khi phím được giữ, sau `REP_DELAY` (mặc định 250 ms) và lặp mỗi `REP_PERIOD` (mặc định 33 ms). Driver chỉ báo nhấn và nhả.

Bàn phím báo scancode thay vì mã phím nên khai báo bảng chuyển đổi qua `input->keycode`, `keycodemax`, `keycodesize`. Khi đó user space đổi được keymap lúc chạy bằng ioctl `EVIOCSKEYCODE`, công cụ `setkeycodes` hay hwdb của udev.

## 5. Multi-touch

Màn hình cảm ứng hiện đại theo dõi nhiều ngón cùng lúc. Kernel có hai giao thức, driver mới chỉ dùng giao thức B.

### 5.1. Giao thức B: slot

Mỗi ngón chạm được gán vào một *slot*. Driver báo trạng thái của từng slot, core tự quản lý `ABS_MT_TRACKING_ID` để user space biết ngón nào là ngón nào giữa các khung hình:

```c
#include <linux/input/mt.h>

#define FOO_MAX_FINGERS 5

/* probe */
input_set_abs_params(input, ABS_MT_POSITION_X, 0, 1023, 0, 0);
input_set_abs_params(input, ABS_MT_POSITION_Y, 0, 599, 0, 0);
ret = input_mt_init_slots(input, FOO_MAX_FINGERS,
                          INPUT_MT_DIRECT | INPUT_MT_DROP_UNUSED);

/* threaded IRQ, mỗi khung hình */
for (i = 0; i < n_points; i++) {
    input_mt_slot(input, pt[i].id);                       /* id do chip cấp, 0..4 */
    input_mt_report_slot_state(input, MT_TOOL_FINGER, true);
    input_report_abs(input, ABS_MT_POSITION_X, pt[i].x);
    input_report_abs(input, ABS_MT_POSITION_Y, pt[i].y);
}
input_mt_sync_frame(input);    /* nhả các slot không được báo trong khung này */
input_sync(input);
```

| Cờ của `input_mt_init_slots` | Ý nghĩa |
| --- | --- |
| `INPUT_MT_DIRECT` | màn hình cảm ứng, đặt `INPUT_PROP_DIRECT` |
| `INPUT_MT_POINTER` | touchpad |
| `INPUT_MT_DROP_UNUSED` | slot không được báo trong khung thì coi như nhấc ngón |
| `INPUT_MT_TRACK` | chip không cấp id, để core tự ghép điểm giữa các khung |

`input_mt_sync_frame()` còn tự sinh các sự kiện đơn điểm `BTN_TOUCH`, `ABS_X`, `ABS_Y` từ ngón đầu tiên, để ứng dụng cũ không hiểu multi-touch vẫn chạy được.

Một khung hình hai ngón trông như sau trên `evtest`:

```
ABS_MT_SLOT          0
ABS_MT_TRACKING_ID   45
ABS_MT_POSITION_X    200
ABS_MT_POSITION_Y    300
ABS_MT_SLOT          1
ABS_MT_TRACKING_ID   46
ABS_MT_POSITION_X    700
ABS_MT_POSITION_Y    310
BTN_TOUCH            1
ABS_X                200
ABS_Y                300
SYN_REPORT
```

Khi nhấc ngón ở slot 1, khung sau sẽ có `ABS_MT_SLOT 1` và `ABS_MT_TRACKING_ID -1`.

### 5.2. Hướng và kích thước màn hình từ Device Tree

Cùng một chip cảm ứng có thể được lắp xoay hoặc lật trên các board khác nhau. Thay vì sửa driver, mô tả trong DT:

```dts
touchscreen@38 {
    compatible = "edt,edt-ft5406";
    reg = <0x38>;
    interrupt-parent = <&gpio1>;
    interrupts = <28 IRQ_TYPE_EDGE_FALLING>;
    reset-gpios = <&gpio1 29 GPIO_ACTIVE_LOW>;
    touchscreen-size-x = <800>;
    touchscreen-size-y = <480>;
    touchscreen-inverted-x;
    touchscreen-swapped-x-y;
};
```

Driver đọc các property này và áp khi báo toạ độ bằng helper chung:

```c
#include <linux/input/touchscreen.h>

struct touchscreen_properties prop;

touchscreen_parse_properties(input, true, &prop);   /* trong probe */
touchscreen_report_pos(input, &prop, x, y, true);   /* thay cho report ABS_MT_POSITION_X/Y */
```

## 6. Driver có sẵn: không cần viết code

Với phần lớn phần cứng đơn giản, kernel đã có driver chung, chỉ cần mô tả trong DT.

### 6.1. Nút bấm nối GPIO

Driver `gpio-keys` xử lý nút bấm và công tắc nối thẳng vào GPIO:

```dts
#include <dt-bindings/input/input.h>

gpio-keys {
    compatible = "gpio-keys";
    autorepeat;

    button-user {
        label = "User Button";
        linux,code = <KEY_PROG1>;
        gpios = <&gpio1 12 GPIO_ACTIVE_LOW>;
        debounce-interval = <20>;          /* ms, mặc định 5 */
        wakeup-source;                     /* nhấn để đánh thức khỏi suspend */
    };

    switch-lid {
        label = "Lid";
        linux,input-type = <EV_SW>;
        linux,code = <SW_LID>;
        gpios = <&gpio1 13 GPIO_ACTIVE_LOW>;
    };
};
```

| Property | Ý nghĩa |
| --- | --- |
| `linux,code` | mã sự kiện, từ `input-event-codes.h` |
| `linux,input-type` | mặc định `EV_KEY`, đặt `EV_SW` cho công tắc |
| `gpios` | chân và cực tính. Nút nối xuống đất với pull-up thì là `GPIO_ACTIVE_LOW` |
| `debounce-interval` | thời gian chống dội tính bằng ms. Nếu controller GPIO có debounce phần cứng thì driver dùng nó, không thì dùng timer |
| `wakeup-source` | nút có thể đánh thức hệ thống |
| `autorepeat` | ở node cha, bật `EV_REP` |

Cực tính được gpiolib xử lý: với `GPIO_ACTIVE_LOW`, chân xuống mức thấp là "nhấn" và driver báo `value = 1`. Khai báo sai cực tính thì mọi nhấn thành nhả và ngược lại.

Controller GPIO không có ngắt (ví dụ một số I2C expander) thì dùng `gpio-keys-polled` với cùng cú pháp, thêm `poll-interval` ở node cha.

### 6.2. Ma trận phím

Driver `gpio-matrix-keypad` quét ma trận phím nối vào GPIO:

```dts
keypad {
    compatible = "gpio-matrix-keypad";
    row-gpios = <&gpio1 0 GPIO_ACTIVE_HIGH>, <&gpio1 1 GPIO_ACTIVE_HIGH>,
                <&gpio1 2 GPIO_ACTIVE_HIGH>, <&gpio1 3 GPIO_ACTIVE_HIGH>;
    col-gpios = <&gpio1 4 GPIO_ACTIVE_HIGH>, <&gpio1 5 GPIO_ACTIVE_HIGH>,
                <&gpio1 6 GPIO_ACTIVE_HIGH>;
    linux,keymap = <
        MATRIX_KEY(0, 0, KEY_1) MATRIX_KEY(0, 1, KEY_2) MATRIX_KEY(0, 2, KEY_3)
        MATRIX_KEY(1, 0, KEY_4) MATRIX_KEY(1, 1, KEY_5) MATRIX_KEY(1, 2, KEY_6)
        MATRIX_KEY(2, 0, KEY_7) MATRIX_KEY(2, 1, KEY_8) MATRIX_KEY(2, 2, KEY_9)
        MATRIX_KEY(3, 0, KEY_KPASTERISK) MATRIX_KEY(3, 1, KEY_0) MATRIX_KEY(3, 2, KEY_ENTER)
    >;
    debounce-delay-ms = <10>;
    col-scan-delay-us = <10>;
};
```

Keypad 12 phím chỉ tốn 7 chân thay vì 12.

### 6.3. Encoder xoay

```dts
rotary {
    compatible = "rotary-encoder";
    gpios = <&gpio1 14 GPIO_ACTIVE_LOW>, <&gpio1 15 GPIO_ACTIVE_LOW>;  /* kênh A, B */
    linux,axis = <REL_WHEEL>;
    rotary-encoder,relative-axis;          /* báo EV_REL, kiểu núm cuộn */
    rotary-encoder,steps-per-period = <4>;
};
```

Bỏ `relative-axis` và thêm `rotary-encoder,steps = <24>` thì encoder báo `EV_ABS`, tức vị trí tuyệt đối trong một vòng.

### 6.4. Nhiều nút trên một chân ADC

Mạch cầu điện trở cho mỗi nút một mức điện áp khác nhau, đọc qua một kênh IIO:

```dts
adc-keys {
    compatible = "adc-keys";
    io-channels = <&adc 3>;
    io-channel-names = "buttons";
    keyup-threshold-microvolt = <1800000>;   /* không nhấn: điện áp bằng tham chiếu */

    button-up {
        label = "Up";
        linux,code = <KEY_UP>;
        press-threshold-microvolt = <300000>;
    };
    button-down {
        label = "Down";
        linux,code = <KEY_DOWN>;
        press-threshold-microvolt = <900000>;
    };
};
```

Đây là ví dụ hai subsystem phối hợp: `adc-keys` là consumer IIO (xem bài IIO mục 8) đồng thời là input driver.

### 6.5. Chiều ngược: buzzer

```dts
beeper {
    compatible = "pwm-beeper";
    pwms = <&ehrpwm1 0 1000000 0>;
};
```

`pwm-beeper` khai báo `EV_SND`. User space ghi một sự kiện `EV_SND SND_TONE 2000` vào `/dev/input/eventN` để phát âm 2 kHz, ghi `value = 0` để tắt. Driver chuyển yêu cầu đó thành period và duty của PWM.

## 7. Giao diện user space

### 7.1. Những gì user space thấy

```bash
ls -l /dev/input/
# event0  event1  mice
# by-path/  by-id/

ls -l /dev/input/by-path/
# platform-gpio-keys-event -> ../event0

cat /proc/bus/input/devices
# I: Bus=0019 Vendor=0001 Product=0001 Version=0100
# N: Name="gpio-keys"
# P: Phys=gpio-keys/input0
# S: Sysfs=/devices/platform/gpio-keys/input/input0
# H: Handlers=kbd event0
# B: EV=3
# B: KEY=10000 0 0 0 0
```

Số N của `eventN` phụ thuộc thứ tự probe và có thể đổi giữa các lần boot. Ứng dụng nên mở đường dẫn trong `/dev/input/by-path/` hoặc `by-id/`, do udev tạo dựa trên vị trí vật lý và luôn ổn định.

Dòng `H: Handlers` cho biết thiết bị được nối tới những handler nào. `kbd` có mặt nghĩa là nút này cũng đi vào console.

Sysfs:

```
/sys/class/input/input0/
├── name
├── phys
├── id/           # bustype, vendor, product, version
├── capabilities/ # ev, key, abs, rel, sw...: bitmap dạng hex
├── properties
├── inhibited     # ghi 1 để tạm khoá thiết bị, ví dụ cảm ứng khi gập máy
├── event0/       # node của handler evdev
└── device -> ../../../gpio-keys
```

### 7.2. Đọc sự kiện bằng C

```c
#include <fcntl.h>
#include <linux/input.h>
#include <stdio.h>
#include <sys/ioctl.h>
#include <unistd.h>

int main(int argc, char **argv)
{
    struct input_event ev;
    char name[64] = "?";
    int fd;

    fd = open(argv[1], O_RDONLY);
    if (fd < 0) {
        perror("open");
        return 1;
    }

    ioctl(fd, EVIOCGNAME(sizeof(name)), name);
    printf("Device: %s\n", name);

    while (read(fd, &ev, sizeof(ev)) == sizeof(ev)) {
        if (ev.type == EV_KEY && ev.code == KEY_PROG1)
            printf("PROG1 %s\n", ev.value == 1 ? "pressed" :
                                 ev.value == 0 ? "released" : "repeat");
        else if (ev.type == EV_SYN && ev.code == SYN_DROPPED)
            printf("events dropped, need resync\n");
    }

    close(fd);
    return 0;
}
```

```bash
gcc keyread.c -o keyread
./keyread /dev/input/by-path/platform-gpio-keys-event
```

### 7.3. ioctl hay dùng

| ioctl | Việc |
| --- | --- |
| `EVIOCGNAME(len)` | tên thiết bị |
| `EVIOCGID` | bustype, vendor, product |
| `EVIOCGBIT(type, len)` | bitmap năng lực của một loại sự kiện |
| `EVIOCGABS(axis)` | min, max, fuzz, flat, resolution và giá trị hiện tại của một trục |
| `EVIOCGKEY(len)` | trạng thái hiện tại của mọi phím (đang giữ hay không) |
| `EVIOCGSW(len)` | trạng thái hiện tại của mọi công tắc |
| `EVIOCGRAB` | giành độc quyền: các chương trình khác và console không nhận sự kiện nữa |

`EVIOCGKEY` và `EVIOCGSW` là cách đọc trạng thái "ngay bây giờ", cần khi ứng dụng vừa khởi động hoặc vừa nhận `SYN_DROPPED`.

### 7.4. libevdev và libinput

| Thư viện | Tầng | Dùng khi |
| --- | --- | --- |
| `libevdev` | bọc mỏng quanh `/dev/input/eventN` | ứng dụng nhúng đọc vài nút bấm, cần xử lý `SYN_DROPPED` đúng |
| `libinput` | xử lý cao: gia tốc chuột, cử chỉ touchpad, palm rejection, hiệu chỉnh cảm ứng | compositor Wayland, X server, ứng dụng đồ hoạ |

Trên hệ thống có giao diện đồ hoạ, ứng dụng không nên mở `/dev/input` trực tiếp mà nhận sự kiện từ toolkit (Qt, GTK) qua compositor. Tự đọc evdev thì phải tự làm lại mọi thứ libinput đã làm, và còn xung đột quyền truy cập với compositor.

### 7.5. uinput: tạo thiết bị input từ user space

`/dev/uinput` cho phép một chương trình tạo ra thiết bị input ảo. Mọi ứng dụng khác thấy nó như phần cứng thật. Dùng để chuyển sự kiện từ nguồn không phải kernel (nút trên giao diện web, lệnh qua mạng, thiết bị Bluetooth tự xử lý) thành phím bấm, hoặc để test:

```c
#include <fcntl.h>
#include <linux/uinput.h>
#include <string.h>
#include <sys/ioctl.h>
#include <unistd.h>

static void emit(int fd, int type, int code, int val)
{
    struct input_event ie = { .type = type, .code = code, .value = val };

    write(fd, &ie, sizeof(ie));
}

int main(void)
{
    struct uinput_setup us = { 0 };
    int fd = open("/dev/uinput", O_WRONLY | O_NONBLOCK);

    ioctl(fd, UI_SET_EVBIT, EV_KEY);
    ioctl(fd, UI_SET_KEYBIT, KEY_PROG1);

    us.id.bustype = BUS_VIRTUAL;
    strcpy(us.name, "virtual-button");
    ioctl(fd, UI_DEV_SETUP, &us);
    ioctl(fd, UI_DEV_CREATE);

    sleep(1);                         /* chờ udev tạo node */
    emit(fd, EV_KEY, KEY_PROG1, 1);
    emit(fd, EV_SYN, SYN_REPORT, 0);
    emit(fd, EV_KEY, KEY_PROG1, 0);
    emit(fd, EV_SYN, SYN_REPORT, 0);

    ioctl(fd, UI_DEV_DESTROY);
    close(fd);
    return 0;
}
```

## 8. Ví dụ thực hành: nút bấm trên BeagleBone Black

Nối một nút nhấn giữa chân P8_12 (GPIO1_12) và GND. Chân dùng pull-up nội nên nút là active-low.

### 8.1. Device Tree

```dts
#include <dt-bindings/input/input.h>

&am33xx_pinmux {
    user_button_pins: user-button-pins {
        pinctrl-single,pins = <
            AM33XX_PADCONF(AM335X_PIN_GPMC_AD12, PIN_INPUT_PULLUP, MUX_MODE7)  /* P8_12, gpio1_12 */
        >;
    };
};

/ {
    user-keys {
        compatible = "gpio-keys";
        pinctrl-names = "default";
        pinctrl-0 = <&user_button_pins>;

        button-prog1 {
            label = "P8_12 button";
            linux,code = <KEY_PROG1>;
            gpios = <&gpio1 12 GPIO_ACTIVE_LOW>;
            debounce-interval = <20>;
            wakeup-source;
        };
    };
};
```

### 8.2. Kiểm tra

```bash
grep -A5 "user-keys" /proc/bus/input/devices
ls -l /dev/input/by-path/ | grep user-keys

evtest /dev/input/by-path/platform-user-keys-event
# Input driver version is 1.0.1
# Input device name: "user-keys"
# Supported events:
#   Event type 0 (EV_SYN)
#   Event type 1 (EV_KEY)
#     Event code 148 (KEY_PROG1)
# ...
# Event: time 1700000000.123456, type 1 (EV_KEY), code 148 (KEY_PROG1), value 1
# Event: time 1700000000.123456, -------------- SYN_REPORT ------------
# Event: time 1700000000.312345, type 1 (EV_KEY), code 148 (KEY_PROG1), value 0
```

### 8.3. Chạy lệnh khi nhấn nút

Dùng `triggerhappy`, một daemon nhỏ chuyên ánh xạ sự kiện input sang lệnh shell:

```bash
apt install triggerhappy

# /etc/triggerhappy/triggers.d/button.conf
# <mã phím>  <value>  <lệnh>
KEY_PROG1    1        /usr/local/bin/on-button.sh
```

### 8.4. Đánh thức khỏi suspend

```bash
cat /sys/devices/platform/user-keys/power/wakeup    # enabled nhờ wakeup-source
echo mem > /sys/power/state
# nhấn nút -> hệ thống thức dậy
```

:::tip Nút nguồn và systemd-logind
Nếu dùng `KEY_POWER` thay cho `KEY_PROG1`, systemd-logind sẽ tắt máy khi nhấn, vì cấu hình mặc định `HandlePowerKey=poweroff` trong `/etc/systemd/logind.conf`. Đổi thành `ignore` nếu ứng dụng muốn tự xử lý nút nguồn, hoặc `suspend` nếu muốn nút đó cho máy ngủ.
:::

## 9. Debug

### 9.1. Công cụ

| Công cụ | Việc |
| --- | --- |
| `evtest` | liệt kê năng lực và in sự kiện của một thiết bị |
| `evemu-record`, `evemu-play` | ghi lại chuỗi sự kiện thật rồi phát lại qua uinput, cực hữu ích để tái hiện lỗi cảm ứng |
| `libinput list-devices` | xem libinput nhận diện thiết bị là gì |
| `libinput debug-events` | xem sự kiện sau khi libinput xử lý |
| `cat /proc/bus/input/devices` | thông tin mọi thiết bị và handler |
| `cat /proc/bus/input/handlers` | các handler đã đăng ký |

### 9.2. Lỗi thường gặp

| Hiện tượng | Nguyên nhân |
| --- | --- |
| Không có sự kiện nào dù driver gọi `input_report_*` | quên khai báo năng lực, core lọc bỏ (mục 3.4) |
| Có sự kiện trong `evtest` nhưng ứng dụng không thấy | ứng dụng mở sai `eventN`, hoặc chương trình khác đang `EVIOCGRAB` |
| Toạ độ nhảy lệch, ngón vẽ đường chéo | thiếu `input_sync()` |
| Phím bị kẹt, nhấn một lần mà lặp mãi | sự kiện nhả bị mất, thường vì driver không báo nhả khi chip lỗi |
| Một lần nhấn sinh nhiều lần nhấn | `debounce-interval` quá nhỏ cho nút cơ |
| Nhấn thành nhả, nhả thành nhấn | sai cờ cực tính trong `gpios` |
| Toạ độ cảm ứng ngược hoặc xoay | thiếu `touchscreen-inverted-*`, `touchscreen-swapped-x-y` |
| Cảm ứng hoạt động như touchpad (con trỏ tương đối) | thiếu `INPUT_PROP_DIRECT` |
| `/dev/input/eventN` không có | thiếu `CONFIG_INPUT_EVDEV`, hoặc probe thất bại, xem dmesg |

## 10. Tổng kết

### 10.1. Luồng hoạt động

Với nút bấm `gpio-keys` trên BBB:

1. DT khai báo node `gpio-keys`, driver `gpio_keys` probe.
2. Driver xin chân GPIO, đổi sang IRQ, tạo `input_dev` khai báo `EV_KEY` và `KEY_PROG1`, đăng ký với input core.
3. Core ghép thiết bị với handler `evdev` (sinh `/dev/input/eventN`) và `kbd`.
4. Nhấn nút: ngắt GPIO, driver chờ hết thời gian debounce rồi đọc mức chân, gọi `input_report_key()` và `input_sync()`.
5. Core lọc qua bitmap năng lực, phân phối sự kiện tới mọi handler đang nối.
6. `evdev` đưa sự kiện vào hàng đợi của từng file đang mở và đánh thức chương trình đang `read()`.

### 10.2. Checklist

| Việc | Ghi chú |
| --- | --- |
| 1. Có driver chung chưa? | `gpio-keys`, `matrix-keypad`, `rotary-encoder`, `adc-keys` đủ cho phần lớn phần cứng đơn giản |
| 2. Chọn đúng loại và mã sự kiện | phím hay công tắc, mã có nghĩa thật trong `input-event-codes.h` |
| 3. Khai báo đủ năng lực | mỗi mã định báo phải có trong bitmap |
| 4. Gọi `input_sync()` sau mỗi gói | |
| 5. Cảm ứng: dùng multi-touch giao thức B | `input_mt_init_slots`, `input_mt_sync_frame` |
| 6. Cảm ứng: đặt `INPUT_PROP_DIRECT` | để phân biệt với touchpad |
| 7. Đọc chip qua I2C/SPI trong threaded IRQ | `input_report_*` thì gọi được ở mọi context |
| 8. Dùng `open`/`close` để tắt chip khi không ai đọc | tiết kiệm điện |
| 9. Thêm `wakeup-source` nếu nút cần đánh thức | |
| 10. Kiểm tra bằng `evtest` rồi `libinput debug-events` | |

## Tham khảo

- `Documentation/input/input.rst`: tổng quan.
- `Documentation/input/event-codes.rst`: ý nghĩa và cách dùng từng loại sự kiện.
- `Documentation/input/multi-touch-protocol.rst`: giao thức A và B.
- `Documentation/input/uinput.rst`.
- `Documentation/devicetree/bindings/input/gpio-keys.yaml`.
- `drivers/input/keyboard/gpio_keys.c`: driver chung, đáng đọc để thấy debounce và wakeup.
