Firmware không dùng RTOS thường có một vòng lặp chính gọi lần lượt nhiều việc: nháy LED, đọc cảm biến, gửi lệnh AT cho module WiFi... Mỗi việc lại cần chờ: chờ 500 ms, chờ cảm biến chuyển đổi xong, chờ module trả lời. Dùng `HAL_Delay()` thì một việc chờ làm cả hệ thống đứng theo. Không dùng `HAL_Delay()` thì phải tự viết máy trạng thái cho từng việc và một quy trình vốn tuần tự bị băm thành nhiều mảnh rời rạc.

**Protothread** là một kỹ thuật cho phép viết code chờ theo kiểu tuần tự, dễ đọc như khi có RTOS, nhưng chạy trong một vòng lặp chính bình thường, mỗi thread chỉ tốn 2 byte RAM. Kỹ thuật này do Adam Dunkels phát triển và là nền tảng của hệ điều hành Contiki cho thiết bị IoT. Toàn bộ chỉ là vài macro dựa trên một đặc điểm ít người biết của lệnh `switch` trong C.

## 1. Vấn đề

Đọc cảm biến nhiệt độ DS18B20: gửi lệnh bắt đầu chuyển đổi, chờ 750 ms, đọc kết quả, nghỉ 1 giây rồi lặp lại. Viết tuần tự thì rất tự nhiên:

```c
while (1) {
    ds18b20_start_conversion();
    HAL_Delay(750);
    temperature = ds18b20_read();
    HAL_Delay(1000);
}
```

Để không chặn các việc khác, phải chuyển thành máy trạng thái và gọi định kỳ:

```c
void temp_task(void)
{
    static enum { START, WAIT_CONV, WAIT_NEXT } state = START;
    static uint32_t t0;

    switch (state) {
    case START:
        ds18b20_start_conversion();
        t0 = HAL_GetTick();
        state = WAIT_CONV;
        break;
    case WAIT_CONV:
        if (HAL_GetTick() - t0 >= 750) {
            temperature = ds18b20_read();
            t0 = HAL_GetTick();
            state = WAIT_NEXT;
        }
        break;
    case WAIT_NEXT:
        if (HAL_GetTick() - t0 >= 1000) {
            state = START;
        }
        break;
    }
}
```

Bốn dòng logic biến thành hơn 20 dòng và thứ tự các bước không còn hiện ra trên mặt code. Với quy trình dài hơn như khởi tạo module WiFi qua 10 lệnh AT, mỗi lệnh có chờ phản hồi và timeout, cách này nhanh chóng trở nên rất khó đọc.

Protothread cho phép viết như sau và vẫn không block:

```c
PT_THREAD(temp_thread(pt_t *pt))
{
    static pt_timer_t timer;

    PT_BEGIN(pt);
    while (1) {
        ds18b20_start_conversion();
        PT_DELAY(pt, &timer, 750);
        temperature = ds18b20_read();
        PT_DELAY(pt, &timer, 1000);
    }
    PT_END(pt);
}
```

## 2. Mẹo cốt lõi: case nằm giữa vòng lặp

Trong C, `case` của một lệnh `switch` có thể đặt ở bất cứ đâu bên trong thân `switch`, kể cả ở giữa một vòng lặp `for` hay bên trong một khối `if`. Lệnh `switch` thực chất chỉ là một lệnh `goto` tới nhãn tương ứng. Mẹo nổi tiếng Duff's device đã khai thác điều này từ những năm 1980.

Xem hàm sau, mỗi lần gọi trả về một số tiếp theo, như thể hàm tạm dừng ở giữa vòng lặp rồi chạy tiếp ở lần gọi sau:

```c
int next_number(void)
{
    static int state = 0;
    static int i;

    switch (state) {
    case 0:
        for (i = 0; i < 3; i++) {
            state = 1;
            return i;          // tạm dừng và trả về i
    case 1: ;                  // lần gọi sau nhảy thẳng vào đây
        }
    }
    state = 0;
    return -1;
}
```

```c
next_number();   // 0
next_number();   // 1
next_number();   // 2
next_number();   // -1
```

- Lần gọi đầu: `state` là 0, nhảy tới `case 0` và vào vòng `for` với `i = 0`, ghi nhớ `state = 1` rồi `return 0`.
- Lần gọi thứ hai: `state` là 1, `switch` nhảy thẳng tới `case 1`, tức là vào giữa thân vòng `for`. Chạy tiếp tới cuối thân vòng lặp, `i++` thành 1, kiểm tra `i < 3`, lại gặp `return 1`.

Biến `state` lưu vị trí đang dừng trong hàm. Đó là toàn bộ ý tưởng của protothread. Phần còn lại chỉ là đóng gói thành macro và dùng `__LINE__` để tự sinh ra số `case` không trùng nhau cho mỗi điểm dừng.

## 3. Các macro protothread

```c
// pt.h
typedef struct {
    uint16_t lc;               // local continuation: dòng code đang dừng
} pt_t;

enum { PT_WAITING, PT_ENDED };

#define PT_THREAD(decl)        int decl

#define PT_INIT(pt)            ((pt)->lc = 0)

#define PT_BEGIN(pt)           switch ((pt)->lc) { case 0:

#define PT_WAIT_UNTIL(pt, cond)                     \
    do {                                            \
        (pt)->lc = __LINE__;                        \
    case __LINE__:                                  \
        if (!(cond)) {                              \
            return PT_WAITING;                      \
        }                                           \
    } while (0)

#define PT_YIELD(pt)                                \
    do {                                            \
        (pt)->lc = __LINE__;                        \
        return PT_WAITING;                          \
    case __LINE__: ;                                \
    } while (0)

#define PT_END(pt)             } (pt)->lc = 0; return PT_ENDED
```

`PT_WAIT_UNTIL` làm ba việc:

1. Ghi nhớ số dòng hiện tại vào `pt->lc`.
2. Đặt một nhãn `case` với chính số dòng đó.
3. Nếu điều kiện chưa đúng thì `return`. Lần gọi sau, `switch` ở `PT_BEGIN` nhảy thẳng tới nhãn này và kiểm tra lại điều kiện.

Sau khi preprocessor, `temp_thread` trở thành đúng state machine mà ta đã viết tay ở trên, chỉ khác là các trạng thái được đặt tên theo số dòng.

Hẹn giờ không block:

```c
typedef struct {
    uint32_t start;
    uint32_t interval;
} pt_timer_t;

static inline void pt_timer_set(pt_timer_t *t, uint32_t ms)
{
    t->start    = HAL_GetTick();
    t->interval = ms;
}

static inline bool pt_timer_expired(const pt_timer_t *t)
{
    return HAL_GetTick() - t->start >= t->interval;
}

#define PT_DELAY(pt, timer, ms)                                    \
    do {                                                           \
        pt_timer_set(timer, ms);                                   \
        PT_WAIT_UNTIL(pt, pt_timer_expired(timer));                \
    } while (0)
```

`pt_timer_set` chỉ chạy một lần khi thread đi tới `PT_DELAY`. Các lần gọi sau nhảy thẳng vào nhãn `case` bên trong `PT_WAIT_UNTIL`, bỏ qua dòng đặt timer.

## 4. Ví dụ

### Nháy LED

```c
PT_THREAD(blink_thread(pt_t *pt))
{
    static pt_timer_t timer;

    PT_BEGIN(pt);
    while (1) {
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
        PT_DELAY(pt, &timer, 100);
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);
        PT_DELAY(pt, &timer, 900);
    }
    PT_END(pt);
}
```

### Gửi lệnh AT và chờ phản hồi có timeout

Module WiFi ESP8266 được điều khiển bằng lệnh AT qua UART. Mỗi lệnh phải chờ phản hồi `OK` trong một khoảng thời gian:

```c
static int at_result;          // 0: OK, -1: timeout

PT_THREAD(at_cmd_thread(pt_t *pt, const char *cmd, uint32_t timeout_ms))
{
    static pt_timer_t timer;

    PT_BEGIN(pt);
    uart_rx_clear();
    uart_send_str(cmd);
    pt_timer_set(&timer, timeout_ms);

    PT_WAIT_UNTIL(pt, uart_rx_contains("OK\r\n") || pt_timer_expired(&timer));
    at_result = uart_rx_contains("OK\r\n") ? 0 : -1;
    PT_END(pt);
}

PT_THREAD(wifi_thread(pt_t *pt))
{
    static pt_t child;
    static pt_timer_t timer;

    PT_BEGIN(pt);

    PT_INIT(&child);
    PT_WAIT_UNTIL(pt, at_cmd_thread(&child, "AT+RST\r\n", 2000) == PT_ENDED);
    PT_DELAY(pt, &timer, 1000);

    PT_INIT(&child);
    PT_WAIT_UNTIL(pt, at_cmd_thread(&child, "AT+CWMODE=1\r\n", 1000) == PT_ENDED);

    PT_INIT(&child);
    PT_WAIT_UNTIL(pt, at_cmd_thread(&child, "AT+CWJAP=\"ssid\",\"pass\"\r\n", 15000) == PT_ENDED);
    if (at_result != 0) {
        LOG_E("join AP failed");
    }

    PT_END(pt);
}
```

`wifi_thread` chạy một thread con và chờ nó kết thúc bằng `PT_WAIT_UNTIL(..., child(...) == PT_ENDED)`. Mỗi lần thread cha được gọi, nó gọi lại thread con một lần. Thư viện gốc gói mẫu này vào macro `PT_SPAWN`.

### Vòng lặp chính

```c
static pt_t pt_blink, pt_temp, pt_wifi;

int main(void)
{
    HAL_Init();
    SystemClock_Config();
    MX_GPIO_Init();
    MX_USART2_UART_Init();

    PT_INIT(&pt_blink);
    PT_INIT(&pt_temp);
    PT_INIT(&pt_wifi);

    while (1) {
        blink_thread(&pt_blink);
        temp_thread(&pt_temp);
        wifi_thread(&pt_wifi);
    }
}
```

Ba quy trình chạy xen kẽ nhau. Trong lúc `wifi_thread` chờ module kết nối (có thể tới 15 giây), LED vẫn nháy đều và nhiệt độ vẫn được cập nhật.

## 5. Giới hạn cần nhớ

Protothread rẻ vì nó không có stack riêng. Mỗi lần chờ, hàm thực sự `return` và stack bị giải phóng. Từ đó sinh ra các giới hạn sau.

**Biến cục bộ không được giữ lại**

Sau mỗi điểm chờ, biến cục bộ thường mang giá trị rác. Mọi biến cần dùng qua điểm chờ phải là `static` hoặc nằm trong một struct ngữ cảnh truyền vào thread. Đây là lỗi hay gặp nhất:

```c
PT_THREAD(bad_thread(pt_t *pt))
{
    int count = 0;              // SAI: mất giá trị sau mỗi PT_DELAY
    static int good_count = 0;  // đúng
    // ...
}
```

Dùng `static` thì mỗi hàm thread chỉ chạy được một phiên bản. Muốn chạy nhiều thread cùng code (ví dụ hai module WiFi), đưa các biến vào một struct riêng cho từng thread và nhúng `pt_t` vào đó.

**Không được dùng `switch` trong thân thread**

Các nhãn `case __LINE__` của macro sẽ bị hiểu là thuộc về `switch` bên trong. Dùng `if`/`else if` thay thế.

**Chỉ chờ được ở cấp cao nhất của hàm thread**

Không thể gọi `PT_WAIT_UNTIL` bên trong một hàm thường được thread gọi, vì `return` sẽ chỉ thoát khỏi hàm con. Muốn tách logic ra hàm riêng thì hàm đó cũng phải là một protothread, và thread cha chờ nó như ví dụ `at_cmd_thread`.

**Mỗi dòng chỉ được có một điểm chờ**

Hai macro chờ trên cùng một dòng sinh ra hai nhãn `case` trùng số, compiler báo lỗi `duplicate case value`.

**Đa nhiệm hợp tác, không phải chiếm quyền**

Một thread chạy một vòng lặp tính toán dài mà không chờ thì mọi thread khác phải đợi. Không có độ ưu tiên, không có preemption.

:::tip Phiên bản không có giới hạn switch
GCC hỗ trợ lấy địa chỉ của nhãn (`&&label`) và `goto *ptr`. Contiki có một phiên bản protothread dựa trên tính năng này (`lc-addrlabels.h`) thay vì `switch` nên dùng được `switch` thoải mái trong thân thread. Đổi lại code chỉ biên dịch được trên GCC/Clang.
:::

## 6. So với RTOS

| | Protothread | Task RTOS |
|---|---|---|
| RAM cho mỗi thread | 2 byte | Stack riêng, thường 256 byte tới vài KB |
| Biến cục bộ | Phải là `static` | Dùng bình thường |
| Chuyển ngữ cảnh | Gọi/trả về hàm | Lưu và khôi phục thanh ghi |
| Ưu tiên, chiếm quyền | Không | Có |
| Gọi hàm blocking | Làm đứng mọi thread | Chỉ task đó bị chặn |

Protothread phù hợp với MCU rất nhỏ (vài KB RAM), firmware đơn giản không đáng để thêm RTOS,hoặc để viết các quy trình tuần tự (khởi tạo module, giao thức) bên trong một task RTOS mà không phải tạo thêm task mới.
