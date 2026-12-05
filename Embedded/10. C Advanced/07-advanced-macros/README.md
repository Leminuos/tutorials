Bài về `#` và `##` đã cho thấy macro có thể sinh ra tên hàm, tên biến và chuỗi. Bài này đi xa hơn với bốn kỹ thuật hay gặp trong các codebase lớn: thay `#ifdef` bằng `if` thường với `IS_ENABLED`, đếm số đối số để giả lập tham số mặc định, compound literal để tạo struct tạm ngay trong lời gọi hàm và designated initializer cho mảng để xây bảng tra cứu.

## 1. IS_ENABLED: thay #ifdef bằng if

### 1.1. Vấn đề với #ifdef

Firmware thường có nhiều tùy chọn bật/tắt lúc build:

```c
// app_config.h
#define CONFIG_WATCHDOG     1
#define CONFIG_DEBUG_UART   1
// #define CONFIG_BLE       1    // board này không có BLE
```

Cách quen thuộc là bọc code trong `#ifdef`:

```c
void app_loop(void)
{
#ifdef CONFIG_WATCHDOG
    HAL_IWDG_Refresh(&hiwdg);
#endif

#ifdef CONFIG_BLE
    ble_process(&ble_ctx);
#endif
}
```

Vấn đề là compiler không nhìn thấy code nằm trong nhánh `#ifdef` bị tắt. Preprocessor đã xóa nó trước khi compiler chạy. Giả sử ai đó đổi tên `ble_process` thành `ble_poll`, mọi board không có BLE vẫn build thành công. Lỗi chỉ lộ ra vài tháng sau, khi có người build cho board có BLE. Code trong nhánh tắt cứ thế mục dần mà không ai biết.

Điều ta muốn là viết:

```c
if (IS_ENABLED(CONFIG_BLE)) {
    ble_process(&ble_ctx);
}
```

Compiler vẫn kiểm tra cú pháp, kiểu dữ liệu, tên hàm trong khối `if`. Nhưng vì điều kiện là hằng số `0`, nó bỏ hẳn khối này đi, không sinh ra byte mã máy nào. Kết quả giống `#ifdef` nhưng an toàn hơn.

Khó khăn nằm ở chỗ: khi tùy chọn bật thì `CONFIG_BLE` là `1`, nhưng khi tắt thì `CONFIG_BLE` không được định nghĩa. Viết `if (CONFIG_BLE)` sẽ báo lỗi `'CONFIG_BLE' undeclared`.

### 1.2. Trick của Linux kernel

Linux giải quyết bằng một chuỗi macro trong `include/linux/kconfig.h`. Viết lại với tên dễ đọc hơn:

```c
#define PLACEHOLDER_1                 0,
#define TAKE_SECOND(ignored, val, ...) val

#define IS_ENABLED(option)            IS_ENABLED_1(option)
#define IS_ENABLED_1(val)             IS_ENABLED_2(PLACEHOLDER_##val)
#define IS_ENABLED_2(arg_or_junk)     TAKE_SECOND(arg_or_junk 1, 0)
```

Trông như ảo thuật nhưng đi từng bước thì rất rõ ràng. Mấu chốt là `TAKE_SECOND` luôn trả về đối số thứ hai và dấu phẩy trong `PLACEHOLDER_1` quyết định đối số thứ hai là gì.

**Trường hợp 1: `CONFIG_BLE` được định nghĩa là `1`**

```
IS_ENABLED(CONFIG_BLE)
-> IS_ENABLED_1(1)
-> IS_ENABLED_2(PLACEHOLDER_1)
-> TAKE_SECOND(0, 1, 0)
-> 1
```

**Trường hợp 2: `CONFIG_BLE` không được định nghĩa**

```
IS_ENABLED(CONFIG_BLE)
-> IS_ENABLED_1(CONFIG_BLE)
-> IS_ENABLED_2(PLACEHOLDER_CONFIG_BLE)
-> TAKE_SECOND(PLACEHOLDER_CONFIG_BLE 1, 0)
```

Nếu `CONFIG_BLE` được định nghĩa là `0` thì kết quả cũng là `0` vì không có macro nào tên `PLACEHOLDER_0`.

Chú ý tầng `IS_ENABLED_1` chính là tầng trung gian đã nói ở bài `#`/`##`: nếu dán `PLACEHOLDER_##option` ngay trong `IS_ENABLED`, ta sẽ được `PLACEHOLDER_CONFIG_BLE` trong mọi trường hợp vì đối số đứng cạnh `##` không được mở rộng.

### 1.3. Dùng trong firmware

```c
void app_loop(void)
{
    if (IS_ENABLED(CONFIG_WATCHDOG)) {
        HAL_IWDG_Refresh(&hiwdg);
    }

    if (IS_ENABLED(CONFIG_DEBUG_UART)) {
        shell_poll();
    }

    if (IS_ENABLED(CONFIG_BLE)) {
        ble_process(&ble_ctx);
    }
}
```

`IS_ENABLED` cũng dùng được trong biểu thức thường và trong `#if`:

```c
#define LOG_LEVEL   (IS_ENABLED(CONFIG_DEBUG_UART) ? LOG_DEBUG : LOG_ERROR)

#if IS_ENABLED(CONFIG_BLE)
#include "ble_stack.h"
#endif
```

Điều kiện để dùng `if (IS_ENABLED(...))` là mọi thứ trong khối phải được khai báo (có prototype trong header, biến có `extern`) vì compiler vẫn kiểm tra chúng. Nhưng không cần được định nghĩa: file `ble.c` có thể không nằm trong build vì compiler đã bỏ khối `if (0)` trước khi tới bước link. GCC làm việc này ở mọi mức tối ưu, kể cả `-O0`.

`#ifdef` vẫn cần thiết khi khối code dùng tới kiểu dữ liệu hoặc header chỉ tồn tại khi tùy chọn bật. Còn lại, ưu tiên `IS_ENABLED`.

## 2. Đếm số đối số của macro

### 2.1. Ý tưởng

Macro biến đổi (`...`) nhận số đối số tùy ý nhưng C không cho biết có bao nhiêu đối số. Trick sau đếm được số đối số lúc preprocessor:

```c
#define COUNT_ARGS(...)                          COUNT_ARGS_(__VA_ARGS__, 5, 4, 3, 2, 1)
#define COUNT_ARGS_(_1, _2, _3, _4, _5, N, ...)  N
```

`COUNT_ARGS_` luôn lấy đối số thứ sáu. Các đối số thật được đặt phía trước dãy `5, 4, 3, 2, 1` nên càng nhiều đối số thật thì dãy số càng bị đẩy sang phải:

```
COUNT_ARGS(a)       -> COUNT_ARGS_(a, 5, 4, 3, 2, 1)
                                   _1 _2 _3 _4 _5 N   -> 1

COUNT_ARGS(a, b)    -> COUNT_ARGS_(a, b, 5, 4, 3, 2, 1)
                                   _1 _2 _3 _4 _5 N   -> 2

COUNT_ARGS(a, b, c) -> COUNT_ARGS_(a, b, c, 5, 4, 3, 2, 1)
                                   _1 _2 _3 _4 _5 N   -> 3
```

Phiên bản này đếm được từ 1 tới 5 đối số. Muốn đếm nhiều hơn thì kéo dài cả hai danh sách. `COUNT_ARGS()` không có đối số vẫn trả về 1, đây là giới hạn của cách làm này.

### 2.2. Giả lập tham số mặc định

C không có tham số mặc định như C++. Kết hợp `COUNT_ARGS` với dán token, ta chọn được macro khác nhau theo số đối số:

```c
#define CONCAT_(a, b)  a##b
#define CONCAT(a, b)   CONCAT_(a, b)

void led_blink_impl(led_t *led, uint8_t times, uint16_t period_ms);

#define led_blink_1(led)                 led_blink_impl(led, 1, 200)
#define led_blink_2(led, times)          led_blink_impl(led, times, 200)
#define led_blink_3(led, times, period)  led_blink_impl(led, times, period)

#define led_blink(...)  CONCAT(led_blink_, COUNT_ARGS(__VA_ARGS__))(__VA_ARGS__)
```

```c
led_blink(&led_status);             // -> led_blink_impl(&led_status, 1, 200)
led_blink(&led_status, 3);          // -> led_blink_impl(&led_status, 3, 200)
led_blink(&led_status, 3, 100);     // -> led_blink_impl(&led_status, 3, 100)
```

`COUNT_ARGS(__VA_ARGS__)` cho ra `1`, `2` hoặc `3`, `CONCAT` ghép thành tên `led_blink_1`, `led_blink_2` hoặc `led_blink_3`, rồi macro đó được gọi với các đối số ban đầu.

### 2.3. Áp dụng macro cho từng đối số

Cùng ý tưởng, ta viết được `FOR_EACH` để gọi một macro lần lượt với từng đối số:

```c
#define FOR_EACH_1(m, x)       m(x)
#define FOR_EACH_2(m, x, ...)  m(x) FOR_EACH_1(m, __VA_ARGS__)
#define FOR_EACH_3(m, x, ...)  m(x) FOR_EACH_2(m, __VA_ARGS__)
#define FOR_EACH_4(m, x, ...)  m(x) FOR_EACH_3(m, __VA_ARGS__)

#define FOR_EACH(m, ...)  CONCAT(FOR_EACH_, COUNT_ARGS(__VA_ARGS__))(m, __VA_ARGS__)
```

Ví dụ bật clock cho nhiều port GPIO trong một dòng:

```c
#define GPIO_CLK_ENABLE(port)  __HAL_RCC_GPIO##port##_CLK_ENABLE();

FOR_EACH(GPIO_CLK_ENABLE, A, B, C)
// -> __HAL_RCC_GPIOA_CLK_ENABLE(); __HAL_RCC_GPIOB_CLK_ENABLE(); __HAL_RCC_GPIOC_CLK_ENABLE();
```

## 3. Compound literal

### 3.1. Cú pháp

C99 cho phép tạo một đối tượng không tên bằng cú pháp `(kiểu){ giá trị }`, gọi là compound literal:

```c
(uint8_t[]){ 0x01, 0x80 }                       // một mảng 2 byte
(button_config_t){ .port = GPIOC, .pin = 13 }   // một struct
```

Đối tượng này có địa chỉ nên có thể lấy `&` và truyền vào hàm nhận con trỏ. Nó sống tới hết khối `{ }` chứa nó, giống một biến cục bộ.

Ghi một thanh ghi qua I2C thường phải khai báo một mảng tạm chỉ để dùng một lần:

```c
uint8_t buf[2] = { REG_CTRL1, 0x80 };
HAL_I2C_Master_Transmit(&hi2c1, ADDR << 1, buf, 2, 10);
```

Với compound literal:

```c
HAL_I2C_Master_Transmit(&hi2c1, ADDR << 1, (uint8_t[]){ REG_CTRL1, 0x80 }, 2, 10);
```

### 3.2. Truyền struct cấu hình

Ở bài OOP ta đã tách struct cấu hình `button_config_t`. Khi cấu hình chỉ dùng đúng một lần, compound literal giúp viết ngay trong lời gọi:

```c
button_init(&btn_user, &(button_config_t){
    .port          = GPIOC,
    .pin           = GPIO_PIN_13,
    .long_press_ms = 1000,
    .on_press      = toggle_led,
});
```

Điều này an toàn vì `button_init` sao chép cấu hình vào `self->cfg`. Nếu hàm chỉ lưu lại con trỏ `cfg` để dùng sau, con trỏ đó sẽ trỏ vào vùng nhớ đã bị giải phóng ngay khi khối chứa lời gọi kết thúc.

### 3.3. Tham số có tên và giá trị mặc định

Kết hợp compound literal với `__VA_ARGS__`, ta được một kiểu gọi hàm gần giống tham số có tên của Python:

```c
typedef struct {
    uint32_t baud;
    uint8_t  parity;
    uint8_t  stop_bits;
} uart_cfg_t;

int uart_open_impl(const uart_cfg_t *cfg);

#define uart_open(...)                     \
    uart_open_impl(&(uart_cfg_t){          \
        .baud      = 115200,               \
        .parity    = UART_PARITY_NONE,     \
        .stop_bits = 1,                    \
        __VA_ARGS__                        \
    })
```

```c
uart_open();                                     // 115200, không parity, 1 stop bit
uart_open(.baud = 9600);                         // chỉ đổi baud
uart_open(.parity = UART_PARITY_EVEN, .stop_bits = 2);
```

Các giá trị mặc định đứng trước, giá trị người dùng truyền vào đứng sau trong cùng một danh sách khởi tạo. Chuẩn C quy định khi một trường được khởi tạo hai lần thì giá trị viết sau thắng. GCC sẽ cảnh báo `initialized field overwritten` khi bật `-Wextra` (cảnh báo `-Woverride-init`). Với macro dạng này đó là hành vi ta cố ý muốn nên có thể tắt cảnh báo cho riêng file dùng nó bằng `-Wno-override-init`.

## 4. Designated initializer cho mảng

### 4.1. Khởi tạo theo chỉ số

Designated initializer không chỉ dùng cho struct mà còn cho mảng, với cú pháp `[chỉ_số] = giá_trị`:

```c
static const char *const state_name[] = {
    [ST_IDLE]     = "IDLE",
    [ST_RUNNING]  = "RUNNING",
    [ST_FAULT]    = "FAULT",
};
```

Thứ tự viết không cần khớp với thứ tự trong enum và thêm phần tử vào giữa enum thì mảng tự khớp theo. Phần tử nào không được ghi thì bằng 0 (ở đây là `NULL`).

### 4.2. Bảng xử lý lệnh theo mã lệnh

Một giao thức UART với mã lệnh 1 byte. Thay vì `switch` dài hàng trăm dòng, ta tra thẳng hàm xử lý theo mã lệnh:

```c
typedef void (*cmd_handler_t)(const uint8_t *payload, uint8_t len);

static const cmd_handler_t cmd_table[256] = {
    [0x01] = cmd_ping,
    [0x02] = cmd_get_version,
    [0x10] = cmd_read_sensor,
    [0x11] = cmd_read_all_sensors,
    [0x20] = cmd_set_pwm,
    [0xF0] = cmd_reboot,
};

void dispatch(uint8_t cmd, const uint8_t *payload, uint8_t len)
{
    cmd_handler_t h = cmd_table[cmd];
    if (h != NULL) {
        h(payload, len);
    } else {
        send_error(ERR_UNKNOWN_CMD);
    }
}
```

Tra bảng mất thời gian cố định bất kể có bao nhiêu lệnh. Bảng khai báo `const` nên 1 KB (256 con trỏ) nằm trong Flash.

### 4.3. Khởi tạo theo khoảng

GCC và Clang hỗ trợ thêm cú pháp `[đầu ... cuối] = giá_trị` để gán cùng một giá trị cho cả khoảng. Kết hợp với quy tắc "giá trị viết sau thắng", ta có giá trị mặc định cho mọi phần tử:

```c
static const cmd_handler_t cmd_table[256] = {
    [0x00 ... 0xFF] = cmd_unknown,     // mặc định cho mọi mã lệnh
    [0x01]          = cmd_ping,        // ghi đè từng phần tử
    [0x02]          = cmd_get_version,
    [0x10]          = cmd_read_sensor,
};
```

Giờ `dispatch` không cần kiểm tra `NULL` nữa. Bảng vector ngắt cũng hay được viết theo cách này: `[0 ... 97] = Default_Handler`, sau đó gán đè các ngắt có dùng.

Chú ý dấu cách hai bên `...` là bắt buộc khi dùng số: `[0...9]` bị preprocessor đọc thành một token số duy nhất `0...9` và báo lỗi `too many decimal points in number`.

### 4.4. Kiểm tra bảng đủ phần tử

Mảng khởi tạo theo enum có một rủi ro: thêm giá trị mới vào enum mà quên thêm vào bảng. Ghi rõ kích thước mảng bằng phần tử cuối của enum và dùng `_Static_assert` để kiểm tra lúc biên dịch:

```c
typedef enum { ST_IDLE, ST_RUNNING, ST_FAULT, ST_COUNT } state_t;

static const char *const state_name[] = {
    [ST_IDLE]    = "IDLE",
    [ST_RUNNING] = "RUNNING",
    [ST_FAULT]   = "FAULT",
};

_Static_assert(sizeof(state_name) / sizeof(state_name[0]) == ST_COUNT, "state_name thiếu phần tử");
```

Cách kiểm tra này chỉ bắt được trường hợp quên phần tử cuối cùng vì kích thước mảng được tính theo chỉ số lớn nhất. Muốn chắc chắn tuyệt đối, sinh cả enum lẫn bảng chuỗi từ cùng một danh sách bằng X-macro.
