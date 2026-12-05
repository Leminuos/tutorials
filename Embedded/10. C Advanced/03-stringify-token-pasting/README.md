Preprocessor của C thường chỉ được dùng cho `#include`, `#define` và `#ifdef`. Nhưng nó còn hai toán tử ít được chú ý: `#` biến tham số macro thành chuỗi và `##` dán hai token thành một. Với hai toán tử này, macro không chỉ thay thế giá trị mà còn sinh ra tên biến, tên hàm, chuỗi ký tự. Đây là nền tảng của rất nhiều kỹ thuật trong code nhúng và trong Linux kernel: sinh getter/setter, bảng lệnh, bảng mã lỗi, tên ngoại vi... Bài này trình bày hai toán tử, quy tắc mở rộng hay gây nhầm lẫn, rồi tới các trick dùng trong dự án thật.

## 1. Toán tử #

Đặt `#` trước tên tham số trong thân macro, preprocessor sẽ thay nó bằng một chuỗi chứa nguyên văn đối số được truyền vào:

```c
#define STR(x)   #x

STR(hello)            // -> "hello"
STR(a + b * 2)        // -> "a + b * 2"
STR(  x   ==   y  )   // -> "x == y"     (khoảng trắng thừa được gộp lại)
STR("quoted")         // -> "\"quoted\"" (dấu nháy được tự động escape)
```

Kết hợp với quy tắc nối chuỗi liền kề của C (`"abc" "def"` được compiler ghép thành `"abcdef"`), ta có thể đưa tên biểu thức vào giữa chuỗi định dạng:

```c
#define PRINT_INT(expr)   printf(#expr " = %d\n", (int)(expr))

int adc_raw = 2048;
PRINT_INT(adc_raw);               // in ra: adc_raw = 2048
PRINT_INT(adc_raw * 3300 / 4095); // in ra: adc_raw * 3300 / 4095 = 1650
```

## 2. Toán tử ##

`##` đặt giữa hai token trong thân macro sẽ dán chúng thành một token mới. Token ở đây là đơn vị nhỏ nhất compiler nhìn thấy: tên, số, toán tử.

```c
#define CONCAT(a, b)   a##b

int CONCAT(motor, _speed) = 0;     // -> int motor_speed = 0;
CONCAT(led_, on)();                // -> led_on();
CONCAT(0x, FF)                     // -> 0xFF
```

Kết quả dán phải là một token hợp lệ. Dán `x` với `+` thành `x+` không phải một token, GCC báo lỗi:

```
error: pasting "x" and "+" does not give a valid preprocessing token
```

## 3. Quy tắc quan trọng

Bình thường, trước khi thay vào thân macro, mọi đối số đều được mở rộng hết các macro bên trong. Nhưng có một ngoại lệ: đối số đứng ngay cạnh `#` hoặc `##` được dùng nguyên văn, không mở rộng.

```c
#define STR(x)   #x
#define VERSION  3

STR(VERSION)      // -> "VERSION"    chứ không phải "3"
STR(__LINE__)     // -> "__LINE__"   chứ không phải "42"

#define CONCAT(a, b)   a##b
CONCAT(var_, __LINE__)   // -> var___LINE__   chứ không phải var_42
```

Cách giải quyết là đi qua hai tầng macro. Tầng ngoài không dùng `#`/`##` nên đối số được mở rộng bình thường, sau đó mới chuyển xuống tầng trong để chuỗi hóa hoặc dán:

```c
#define STR_(x)        #x
#define STR(x)         STR_(x)

#define CONCAT_(a, b)  a##b
#define CONCAT(a, b)   CONCAT_(a, b)

STR(VERSION)              // STR_(3)          -> "3"
STR(__LINE__)             // STR_(42)         -> "42"
CONCAT(var_, __LINE__)    // CONCAT_(var_, 42) -> var_42
```

Quy tắc dễ nhớ: muốn chuỗi hóa hoặc dán giá trị của một macro khác, luôn đi qua một tầng trung gian. Hầu hết dự án đều có sẵn cặp macro này.

:::tip Xem macro mở rộng ra gì
Khi macro phức tạp chạy không như ý, chạy `gcc -E file.c` (hoặc `arm-none-eabi-gcc -E`) để xem file sau preprocessor. Đây là cách nhanh nhất để thấy macro thực sự sinh ra code gì.
:::

## 4. Trick 1: assert in ra biểu thức bị lỗi

STM32 HAL có `assert_param(expr)`, khi sai sẽ gọi `assert_failed(file, line)`. Ta biết file và dòng nhưng phải mở code ra mới biết điều kiện nào sai. Dùng `#` để đưa luôn biểu thức vào thông báo:

```c
#define ASSERT(expr)                                            \
    do {                                                        \
        if (!(expr)) {                                          \
            assert_fail(#expr, __FILE__, __LINE__);             \
        }                                                       \
    } while (0)

void assert_fail(const char *expr, const char *file, int line)
{
    __disable_irq();
    printf("ASSERT FAILED: %s (%s:%d)\n", expr, file, line);
    while (1) { }
}

ASSERT(len <= sizeof(tx_buf));
// in ra: ASSERT FAILED: len <= sizeof(tx_buf) (uart.c:87)
```

:::note Vì sao bọc trong do { } while (0)
Macro có nhiều câu lệnh phải bọc trong `do { ... } while (0)` để dùng an toàn sau `if` không có ngoặc nhọn. Nếu chỉ dùng `{ ... }`, dấu `;` sau lời gọi macro sẽ làm `else` phía sau bị lỗi cú pháp.
:::

## 5. Trick 2: macro log với tên module và ##__VA_ARGS__

```c
#define LOG_I(fmt, ...)   printf("[I][%s] " fmt "\r\n", LOG_TAG, ##__VA_ARGS__)
#define LOG_E(fmt, ...)   printf("[E][%s:%d] " fmt "\r\n", LOG_TAG, __LINE__, ##__VA_ARGS__)
```

```c
// motor.c
#define LOG_TAG "motor"
#include "log.h"

LOG_I("started");                    // [I][motor] started
LOG_E("overcurrent %d mA", current); // [E][motor:52] overcurrent 1250 mA
```

Ở đây `##` có một vai trò đặc biệt: khi không có đối số biến đổi nào thì `, ##__VA_ARGS__` nuốt luôn dấu phẩy phía trước. Thiếu `##` thì lời gọi `LOG_I("started")` mở rộng thành `printf("...", LOG_TAG, )` và báo lỗi cú pháp.

## 6. Trick 3: sinh hàm điều khiển GPIO

Thay vì viết đi viết lại `HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, ...)`, ta sinh ra một bộ hàm có tên rõ nghĩa cho từng chân:

```c
// gpio_gen.h
#define DEFINE_GPIO_OUTPUT(name, port, pin)                                                  \
    static inline void name##_on(void)     { HAL_GPIO_WritePin(port, pin, GPIO_PIN_SET); }   \
    static inline void name##_off(void)    { HAL_GPIO_WritePin(port, pin, GPIO_PIN_RESET); } \
    static inline void name##_toggle(void) { HAL_GPIO_TogglePin(port, pin); }                \

#define DEFINE_GPIO_INPUT(name, port, pin)                  \
    static inline bool name##_is_high(void)                 \
    {                                                       \
        return HAL_GPIO_ReadPin(port, pin) == GPIO_PIN_SET; \
    }                                                       \
```

```c
// board.h
DEFINE_GPIO_OUTPUT(led_green, GPIOA, GPIO_PIN_5)
DEFINE_GPIO_OUTPUT(relay,     GPIOB, GPIO_PIN_12)
DEFINE_GPIO_INPUT(button,     GPIOC, GPIO_PIN_13)
```

```c
// app.c
if (!button_is_high()) {
    relay_on();
    led_green_toggle();
}
```

Code ứng dụng không còn chứa tên port/pin. Khi làm board mới với LED nằm ở chân khác, chỉ sửa đúng một dòng trong `board.h`.

## 7. Trick 4: ghép tên ngoại vi STM32

Tên macro trong STM32 HAL rất có quy luật: `GPIOA`, `GPIO_PIN_5`, `__HAL_RCC_GPIOA_CLK_ENABLE()`, `USART2`, `USART2_IRQn`, `USART2_IRQHandler`... Ta có thể khai báo board chỉ bằng chữ cái port và số chân rồi để macro ghép ra các tên còn lại:

```c
// board.h
#define LED_PORT   A
#define LED_PIN    5
```

```c
// gpio_name.h
#define PORT_OF_(p)        GPIO##p
#define PORT_OF(p)         PORT_OF_(p)

#define PIN_OF_(n)         GPIO_PIN_##n
#define PIN_OF(n)          PIN_OF_(n)

#define PORT_CLK_EN_(p)    __HAL_RCC_GPIO##p##_CLK_ENABLE()
#define PORT_CLK_EN(p)     PORT_CLK_EN_(p)
```

```c
PORT_CLK_EN(LED_PORT);                                   // -> __HAL_RCC_GPIOA_CLK_ENABLE();
HAL_GPIO_TogglePin(PORT_OF(LED_PORT), PIN_OF(LED_PIN));  // -> HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
```

Đây là chỗ quy tắc hai tầng phát huy tác dụng. Nếu viết thẳng `__HAL_RCC_GPIO##p##_CLK_ENABLE()` trong một tầng, `PORT_CLK_EN(LED_PORT)` sẽ ra `__HAL_RCC_GPIOLED_PORT_CLK_ENABLE()` và báo lỗi hàm không tồn tại.

Cách tương tự áp dụng cho UART: từ một `#define DEBUG_UART 2` có thể sinh ra `USART2`, `USART2_IRQn` và cả tên hàm ngắt `USART2_IRQHandler` nên đổi UART debug chỉ cần sửa một con số.

## 8. Trick 5: sinh cặp getter/setter

Một module cấu hình thường giữ các tham số trong một struct và muốn các chỗ khác chỉ có thể truy cập qua thông qua hàm getter/setter. Viết tay mỗi tham số một cặp hàm rất nhàm chán. Ta dùng `##` để sinh:

```c
// config.c
typedef struct {
    uint16_t motor_speed;
    uint8_t  pwm_duty;
    int16_t  temp_limit;
} config_t;

static config_t g_config;
static bool     g_dirty;

#define DEFINE_ACCESSOR(type, field)                       \
    type config_get_##field(void)                          \
    {                                                      \
        return g_config.field;                             \
    }                                                      \
    void config_set_##field(type value)                    \
    {                                                      \
        g_config.field = value;                            \
        g_dirty = true;                                    \
    }

DEFINE_ACCESSOR(uint16_t, motor_speed)   // sinh config_get_motor_speed / config_set_motor_speed
DEFINE_ACCESSOR(uint8_t,  pwm_duty)
DEFINE_ACCESSOR(int16_t,  temp_limit)
```

Header cũng cần khai báo các hàm này nên thêm một macro song song:

```c
// config.h
#define DECLARE_ACCESSOR(type, field)        \
    type config_get_##field(void);           \
    void config_set_##field(type value);

DECLARE_ACCESSOR(uint16_t, motor_speed)
DECLARE_ACCESSOR(uint8_t,  pwm_duty)
DECLARE_ACCESSOR(int16_t,  temp_limit)
```

Đã gọn hơn nhiều nhưng danh sách tham số vẫn bị lặp ở ba nơi: trong struct, trong `config.c` và trong `config.h`. Thêm một tham số mới mà quên một nơi là lỗi. Trick tiếp theo giải quyết triệt để vấn đề này.

## 9. Trick 6: X-macro, một danh sách sinh ra mọi thứ

Ý tưởng của X-macro: viết danh sách dữ liệu một lần duy nhất dưới dạng một macro nhận vào một macro khác. Mỗi lần cần sinh code, ta định nghĩa một `X` khác nhau rồi chạy danh sách với nó.

Ví dụ đơn giản nhất: enum mã lỗi và bảng chuỗi mô tả tương ứng luôn phải khớp nhau.

```c
#define ERROR_LIST(X)                       \
    X(OK,       "Success")                  \
    X(TIMEOUT,  "Timeout")                  \
    X(CRC,      "CRC mismatch")             \
    X(BUSY,     "Device busy")

// Lần 1: sinh enum
#define AS_ENUM(name, msg)     ERR_##name,
typedef enum { ERROR_LIST(AS_ENUM) ERR_COUNT } err_t;
// -> typedef enum { ERR_OK, ERR_TIMEOUT, ERR_CRC, ERR_BUSY, ERR_COUNT } err_t;

// Lần 2: sinh bảng chuỗi
#define AS_STRING(name, msg)   [ERR_##name] = #name ": " msg,
static const char *const err_str[ERR_COUNT] = { ERROR_LIST(AS_STRING) };
// -> [ERR_CRC] = "CRC" ": " "CRC mismatch", ...

const char *err_to_str(err_t e)
{
    return (e < ERR_COUNT) ? err_str[e] : "Unknown";
}

printf("%s\n", err_to_str(ERR_CRC));   // in ra: CRC: CRC mismatch
```

Thêm mã lỗi mới chỉ cần thêm một dòng `X(...)`, enum và bảng chuỗi tự động khớp.

Quay lại module cấu hình, giờ mỗi tham số mang theo cả kiểu, giới hạn và giá trị mặc định:

```c
// config_fields.h
#define CONFIG_FIELDS(X)                                    \
    /*  type      name          min     max    default */   \
    X(uint16_t, motor_speed,      0,   3000,    1500)       \
    X(uint8_t,  pwm_duty,         0,    100,      50)       \
    X(int16_t,  temp_limit,     -20,    120,      85)
```

```c
// config.h
#include "config_fields.h"

#define X_DECLARE(type, name, min, max, def)   \
    type config_get_##name(void);              \
    bool config_set_##name(type value);
CONFIG_FIELDS(X_DECLARE)
#undef X_DECLARE

void config_dump(void);
```

```c
// config.c
#include "config.h"

// 1. Sinh struct
#define X_FIELD(type, name, min, max, def)     type name;
typedef struct { CONFIG_FIELDS(X_FIELD) } config_t;
#undef X_FIELD

// 2. Sinh giá trị mặc định
#define X_DEFAULT(type, name, min, max, def)   .name = (def),
static config_t g_config = { CONFIG_FIELDS(X_DEFAULT) };
#undef X_DEFAULT

static bool in_range(long v, long min, long max)
{
    return v >= min && v <= max;
}

// 3. Sinh getter/setter có kiểm tra giới hạn
#define X_ACCESSOR(type, name, min, max, def)                  \
    type config_get_##name(void)                               \
    {                                                          \
        return g_config.name;                                  \
    }                                                          \
    bool config_set_##name(type value)                         \
    {                                                          \
        if (!in_range(value, (min), (max))) {                  \
            return false;                                      \
        }                                                      \
        g_config.name = value;                                 \
        return true;                                           \
    }
CONFIG_FIELDS(X_ACCESSOR)
#undef X_ACCESSOR

// 4. Sinh hàm in toàn bộ cấu hình, dùng # để lấy tên trường
#define X_PRINT(type, name, min, max, def)                     \
    printf("%-12s = %ld  [%ld..%ld]\n", #name,                 \
           (long)g_config.name, (long)(min), (long)(max));
void config_dump(void)
{
    CONFIG_FIELDS(X_PRINT)
}
#undef X_PRINT
```

```c
config_set_pwm_duty(120);     // trả về false: ngoài khoảng 0..100
config_set_temp_limit(-10);   // trả về true
config_dump();
```

```
motor_speed  = 1500  [0..3000]
pwm_duty     = 50  [0..100]
temp_limit   = -10  [-20..120]
```

Từ một danh sách 3 dòng, ta sinh ra struct, giá trị mặc định, 6 hàm, khai báo trong header và hàm in. Thêm tham số thứ tư chỉ là thêm một dòng `X(...)` trong `config_fields.h`. Cùng danh sách này còn có thể sinh thêm bảng lệnh shell `config set <name> <value>` (dùng `#name` để so sánh chuỗi) hoặc hàm kiểm tra CRC khi đọc cấu hình từ Flash.

:::tip Vì sao dùng hàm in_range thay vì so sánh trực tiếp
Viết thẳng `value >= (min)` với `value` kiểu `uint8_t` và `min` bằng 0 khiến GCC cảnh báo `comparison is always true due to limited range of data type` (`-Wtype-limits`, bật bởi `-Wextra`). Chuyển giá trị qua tham số `long` của một hàm giúp tránh cảnh báo này mà không phải tắt nó.
:::

:::note #undef sau khi dùng
Luôn `#undef` các macro `X_...` ngay sau khi dùng. Chúng có tên rất chung chung, để lại sẽ dễ đụng với macro khác hoặc bị dùng nhầm ở chỗ không mong muốn.
:::
