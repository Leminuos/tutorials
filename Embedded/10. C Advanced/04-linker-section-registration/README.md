Trong một firmware có shell qua UART, mỗi lần thêm một lệnh mới ta thường phải sửa hai nơi: viết hàm xử lý trong module của mình rồi mở `shell.c` để thêm một dòng vào bảng lệnh chung. Việc khởi tạo cũng vậy: `main()` phải gọi lần lượt `uart_init()`, `i2c_init()`, `sensor_init()`, `logger_init()`... và phải biết mọi module đang có trong dự án.

Bài này trình bày một kỹ thuật được dùng trong Linux kernel, Zephyr, U-Boot: mỗi module tự đăng ký handler của mình vào một section riêng, linker gom tất cả lại thành một mảng liên tục và code chung chỉ việc duyệt mảng đó. Thêm module thì không phải sửa file chung, bỏ module khỏi build thì handler của nó tự biến mất. Sau đó ta mở rộng sang chạy hàm khởi tạo theo level, và cuối cùng là cơ chế `constructor`/`destructor` của GCC, vốn dùng đúng kỹ thuật này để chạy code trước và sau `main()`.

## 1. Vấn đề

```c
// shell.c
#include "led.h"
#include "motor.h"
#include "sensor.h"
#include "config.h"

static const shell_cmd_t commands[] = {
    { "help",   "List all commands", cmd_help   },
    { "led",    "led on|off",        cmd_led    },
    { "motor",  "motor <speed>",     cmd_motor  },
    { "temp",   "Read temperature",  cmd_temp   },
    { "config", "config show|set",   cmd_config },
};
```

`shell.c` phụ thuộc vào mọi module. Muốn build một biến thể không có motor thì phải thêm `#ifdef` vào cả `shell.c`. Nhiều người cùng thêm lệnh thì cùng sửa một file, dễ xung đột khi merge.

## 2. Ý tưởng: để linker xây bảng

Khi linker gộp các file object, những input section cùng tên từ nhiều file sẽ được đặt nối tiếp nhau trong cùng một output section. Nếu mỗi module đặt một biến `shell_cmd_t` vào section tên `.shell_cmd`, linker sẽ xếp chúng sát nhau thành một mảng. Ta chỉ cần đánh dấu địa chỉ đầu và cuối của mảng đó:

```
led.o                 motor.o               shell.o
+-------------+       +-------------+       +-------------+
| .text       |       | .text       |       | .text       |
| .shell_cmd  |--+    | .shell_cmd  |--+    | .shell_cmd  |--+
|  {"led",..} |  |    | {"motor",..}|  |    | {"help",..} |  |
+-------------+  |    +-------------+  |    +-------------+  |
                 v                     v                     v
firmware.elf   +--------------------------------------------------+
(FLASH)        | {"led",..} | {"motor",..} | {"help",..}          |
               +--------------------------------------------------+
               ^                                                  ^
        __shell_cmd_start                                 __shell_cmd_end
```

Toàn bộ quá trình cần ba bước: đặt biến vào section, khai báo section trong linker script và duyệt mảng.

## 3. Bước 1: đặt biến vào section riêng

GCC cho phép chọn section cho một biến bằng `__attribute__((section("tên")))`. Ta bọc vào một macro để mỗi module đăng ký lệnh chỉ bằng một dòng:

```c
// shell.h
typedef struct {
    const char *name;
    const char *help;
    int (*handler)(int argc, char *argv[]);
} shell_cmd_t;

#define SHELL_CMD(_name, _handler, _help)                                  \
    static const shell_cmd_t shell_cmd_##_name                             \
    __attribute__((section(".shell_cmd"), used, aligned(4))) = {           \
        .name    = #_name,                                                 \
        .help    = _help,                                                  \
        .handler = _handler,                                               \
    }
```

Macro dùng `##` để sinh tên biến không trùng (`shell_cmd_led`, `shell_cmd_motor`) và `#` để lấy tên lệnh làm chuỗi. Ba thuộc tính đều cần thiết:

- **`section(".shell_cmd")`**: đặt biến vào section `.shell_cmd` thay vì `.rodata` mặc định.
- **`used`**: biến là `static` và không có code nào tham chiếu tới nó theo tên. Thiếu `used`, compiler coi nó là biến thừa và xóa luôn khi bật tối ưu.
- **`aligned(4)`**: cố định căn lề của mỗi phần tử. Lý do được giải thích ở phần lỗi thường gặp.

## 4. Bước 2: khai báo section trong linker script

Mở file linker script của dự án và thêm một output section mới, ví dụ ngay sau `.rodata`:

```ld
  .rodata :
  {
    /* ... giữ nguyên ... */
  } >FLASH

  .shell_cmd :
  {
    . = ALIGN(4);
    __shell_cmd_start = .;
    KEEP(*(.shell_cmd))
    __shell_cmd_end = .;
  } >FLASH
```

- `__shell_cmd_start` và `__shell_cmd_end` là hai symbol được gán địa chỉ hiện tại (`.`) trước và sau khi gom các section `.shell_cmd`.
- `KEEP(...)` là bắt buộc. STM32CubeIDE mặc định build với `-ffunction-sections -fdata-sections` và link với `--gc-sections`: linker xóa mọi section không được ai tham chiếu. Các biến lệnh không được ai tham chiếu theo tên, nên thiếu `KEEP` thì linker xóa sạch và mảng rỗng mà không có lỗi nào.
- Đặt vào `>FLASH` vì bảng là hằng số, không tốn RAM.

## 5. Bước 3: duyệt mảng

Trong C, hai symbol từ linker script được khai báo như hai mảng `extern`. Địa chỉ của chúng chính là đầu và cuối bảng:

```c
// shell.c
#include <string.h>
#include "shell.h"

extern const shell_cmd_t __shell_cmd_start[];
extern const shell_cmd_t __shell_cmd_end[];

#define SHELL_MAX_ARGS 8

static int shell_split(char *line, char *argv[], int max)
{
    int argc = 0;
    for (char *tok = strtok(line, " "); tok != NULL && argc < max; tok = strtok(NULL, " ")) {
        argv[argc++] = tok;
    }
    return argc;
}

void shell_execute(char *line)
{
    char *argv[SHELL_MAX_ARGS];
    int argc = shell_split(line, argv, SHELL_MAX_ARGS);
    if (argc == 0) {
        return;
    }

    for (const shell_cmd_t *cmd = __shell_cmd_start; cmd < __shell_cmd_end; cmd++) {
        if (strcmp(cmd->name, argv[0]) == 0) {
            int ret = cmd->handler(argc, argv);
            if (ret != 0) {
                printf("error %d\r\n", ret);
            }
            return;
        }
    }
    printf("unknown command: %s\r\n", argv[0]);
}

static int cmd_help(int argc, char *argv[])
{
    (void)argc;
    (void)argv;
    for (const shell_cmd_t *cmd = __shell_cmd_start; cmd < __shell_cmd_end; cmd++) {
        printf("  %-8s %s\r\n", cmd->name, cmd->help);
    }
    return 0;
}
SHELL_CMD(help, cmd_help, "List all commands");
```

## 6. Ví dụ: shell UART trên STM32

Giờ mỗi module tự đăng ký lệnh của mình, `shell.c` không cần include gì thêm:

```c
// led.c
#include "shell.h"

static int cmd_led(int argc, char *argv[])
{
    if (argc < 2) {
        return -1;
    }
    if (strcmp(argv[1], "on") == 0) {
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
    } else if (strcmp(argv[1], "off") == 0) {
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);
    } else {
        return -2;
    }
    return 0;
}
SHELL_CMD(led, cmd_led, "led on|off");
```

```c
// motor.c
#include <stdlib.h>
#include "shell.h"

static int cmd_motor(int argc, char *argv[])
{
    if (argc < 2) {
        return -1;
    }
    int duty = atoi(argv[1]);
    if (duty < 0 || duty > 100) {
        return -2;
    }
    uint32_t arr = __HAL_TIM_GET_AUTORELOAD(&htim3);
    __HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, arr * duty / 100);
    return 0;
}
SHELL_CMD(motor, cmd_motor, "motor <duty 0-100>");
```

Vòng lặp chính nhận một dòng từ UART rồi đưa cho `shell_execute()`:

```
> help
  led      led on|off
  motor    motor <duty 0-100>
  help     List all commands
> led on
> motor 40
> fan
unknown command: fan
```

Bỏ `motor.c` khỏi danh sách build, lệnh `motor` biến mất khỏi `help` mà không phải sửa dòng nào khác.

:::note Thứ tự phần tử trong bảng
Thứ tự trong cùng một section phụ thuộc vào thứ tự các file object được đưa vào linker. Đừng viết code dựa vào thứ tự này. Nếu cần sắp xếp, dùng `SORT` như phần tiếp theo.
:::

:::tip Không muốn sửa linker script?
Nếu tên section là một tên C hợp lệ (không có dấu chấm ở đầu, ví dụ `shell_cmd`), GNU ld tự tạo hai symbol `__start_shell_cmd` và `__stop_shell_cmd` cho nó và mặc định không xóa section này khi `--gc-sections` nếu hai symbol đó được tham chiếu. Cách này rất tiện với chương trình Linux userspace. Trên vi điều khiển vẫn nên khai báo rõ trong linker script để chắc chắn section nằm trong FLASH, đúng vị trí mong muốn.
:::

## 7. Mở rộng: chạy hàm khởi tạo theo level

Áp dụng cùng kỹ thuật cho hàm khởi tạo, ta có thể để mỗi module tự đăng ký hàm init. Nhưng thứ tự khởi tạo lại quan trọng: shell cần UART đã sẵn sàng, cảm biến cần I2C đã được cấu hình. Giải pháp là chia thành các level, mỗi level là một section riêng và để linker sắp xếp chúng theo tên.

```c
// app_init.h
typedef struct {
    int        (*fn)(void);
    const char  *name;
} init_entry_t;

#define INIT_LEVEL_BOARD     1    // GPIO, DMA, clock ngoại vi
#define INIT_LEVEL_DRIVER    2    // UART, I2C, SPI, ADC
#define INIT_LEVEL_SERVICE   3    // logger, shell, cấu hình
#define INIT_LEVEL_APP       4    // logic ứng dụng

#define INIT_SECTION(level)  ".app_init." #level

#define APP_INIT(_fn, level)                                               \
    static const init_entry_t init_entry_##_fn                             \
    __attribute__((section(INIT_SECTION(level)), used, aligned(4))) = {    \
        .fn   = _fn,                                                       \
        .name = #_fn,                                                      \
    }
```

`APP_INIT(uart_drv_init, INIT_LEVEL_DRIVER)` sinh ra:

```c
static const init_entry_t init_entry_uart_drv_init
__attribute__((section(".app_init." "2"), used, aligned(4))) = {
    .fn = uart_drv_init, .name = "uart_drv_init",
};
```

Hai chuỗi liền kề `".app_init." "2"` được ghép thành `".app_init.2"`. Chú ý `INIT_LEVEL_DRIVER` được mở rộng thành `2` trước khi chuỗi hóa, vì trong thân `APP_INIT` tham số `level` không đứng cạnh `#`. `APP_INIT` chính là tầng trung gian như đã nói ở bài trước. Nếu gọi thẳng `INIT_SECTION(INIT_LEVEL_DRIVER)` thì kết quả sẽ là `".app_init.INIT_LEVEL_DRIVER"`.

Trong linker script, dùng `SORT` để linker xếp các input section theo tên:

```ld
  .app_init :
  {
    . = ALIGN(4);
    __app_init_start = .;
    KEEP(*(SORT(.app_init.*)))
    __app_init_end = .;
  } >FLASH
```

Mọi phần tử `.app_init.1` từ mọi file sẽ nằm trước mọi phần tử `.app_init.2` và cứ thế. Mỗi module đăng ký hàm init của mình:

```c
// uart_drv.c
static int uart_drv_init(void)
{
    huart2.Instance      = USART2;
    huart2.Init.BaudRate = 115200;
    // ... các trường cấu hình khác ...
    return HAL_UART_Init(&huart2) == HAL_OK ? 0 : -1;
}
APP_INIT(uart_drv_init, INIT_LEVEL_DRIVER);

// i2c_drv.c
static int i2c_drv_init(void) { /* HAL_I2C_Init(&hi2c1) ... */ return 0; }
APP_INIT(i2c_drv_init, INIT_LEVEL_DRIVER);

// shell.c
static int shell_init(void) { /* bật ngắt nhận UART ... */ return 0; }
APP_INIT(shell_init, INIT_LEVEL_SERVICE);

// sensor_app.c
static int sensors_init(void) { /* lm75_create(...), ntc_create(...) */ return 0; }
APP_INIT(sensors_init, INIT_LEVEL_APP);
```

Hàm chạy toàn bộ:

```c
// app_init.c
extern const init_entry_t __app_init_start[];
extern const init_entry_t __app_init_end[];

int app_init_run(void)
{
    int failed = 0;
    for (const init_entry_t *e = __app_init_start; e < __app_init_end; e++) {
        if (e->fn() != 0) {
            init_report_failure(e->name);     // ghi lại để in ra sau khi UART sẵn sàng
            failed++;
        }
    }
    return failed;
}
```

```c
// main.c
int main(void)
{
    HAL_Init();
    SystemClock_Config();
    app_init_run();            // chạy toàn bộ init theo đúng thứ tự level

    while (1) {
        app_loop();
    }
}
```

`main.c` không còn biết dự án có những module nào. Cũng như bảng lệnh, các hàm trong cùng một level chạy theo thứ tự link, nên chỉ đặt vào cùng level những thứ không phụ thuộc lẫn nhau.

:::note Nhiều hơn 9 level
`SORT` so sánh tên theo kiểu chuỗi, nên `.app_init.10` đứng trước `.app_init.2`. Nếu cần nhiều level, đặt số có cùng độ dài: `01`, `02`, ..., `10`. Hoặc thêm độ ưu tiên trong level như Zephyr: `.app_init.2_50`.
:::

## 8. Constructor: chạy code trước main()

GCC có sẵn một phiên bản của kỹ thuật trên: thuộc tính `constructor` đánh dấu hàm sẽ tự động chạy trước `main()`, còn `destructor` đánh dấu hàm chạy sau khi `main()` trả về hoặc khi gọi `exit()`.

```c
#include <stdio.h>

__attribute__((constructor(101))) static void init_a(void) { puts("init_a (101)"); }
__attribute__((constructor(102))) static void init_b(void) { puts("init_b (102)"); }
__attribute__((destructor(101)))  static void fini_a(void) { puts("fini_a (101)"); }
__attribute__((destructor(102)))  static void fini_b(void) { puts("fini_b (102)"); }

int main(void)
{
    puts("main");
    return 0;
}
```

```
init_a (101)
init_b (102)
main
fini_b (102)
fini_a (101)
```

Số trong ngoặc là độ ưu tiên: constructor có số nhỏ chạy trước, destructor thì ngược lại, số lớn chạy trước. Nhờ vậy thứ tự dọn dẹp luôn ngược với thứ tự khởi tạo. Các giá trị từ 0 đến 100 được dành riêng cho thư viện chuẩn và compiler. Constructor không ghi độ ưu tiên chạy sau mọi constructor có độ ưu tiên.

### Cơ chế bên trong

Compiler không làm gì thần bí. Với mỗi hàm `constructor`, nó đặt con trỏ tới hàm vào section `.init_array`. Destructor tương tự với `.fini_array`:

```ld
  .init_array :
  {
    PROVIDE_HIDDEN (__init_array_start = .);
    KEEP (*(SORT(.init_array.*)))
    KEEP (*(.init_array*))
    PROVIDE_HIDDEN (__init_array_end = .);
  } >FLASH
```

Giống hệt `.app_init` của chúng ta: start/end symbol, `KEEP`, `SORT` theo tên để có thứ tự ưu tiên. Ai duyệt mảng này? Trong file startup `startup_stm32xxxx.s`, `Reset_Handler` sau khi chép `.data` và xóa `.bss` sẽ gọi:

```asm
  bl SystemInit
  /* ... copy .data, zero .bss ... */
  bl __libc_init_array     /* chạy .preinit_array, _init, .init_array */
  bl main
```

`__libc_init_array` là hàm của newlib, duyệt từ `__init_array_start` tới `__init_array_end` và gọi từng con trỏ. Đây cũng là cơ chế gọi constructor của các đối tượng toàn cục trong C++. Trên Linux, việc này do thư viện C (glibc, musl) đảm nhận trước khi gọi `main`, còn với thư viện động thì bộ nạp gọi constructor ngay khi thư viện được nạp (kể cả qua `dlopen`).

### Dùng constructor để tự đăng ký

Constructor là cách thứ hai để module tự đăng ký mà không cần sửa linker script. Mỗi module gọi hàm đăng ký trong constructor của mình, đẩy handler vào một danh sách liên kết:

```c
// plugin_wav.c
static decoder_t wav_decoder = { .name = "wav", .decode = wav_decode };

__attribute__((constructor)) static void wav_register(void)
{
    decoder_register(&wav_decoder);     // thêm vào danh sách toàn cục
}
```

So với cách dùng section: chạy được trên mọi định dạng file thực thi nhưng tốn thêm code và thời gian chạy lúc khởi động và bảng nằm trong RAM thay vì FLASH. Trên Linux userspace, đây là cách các thư viện plugin thường dùng.

### Cẩn thận khi dùng constructor trên STM32

Constructor chạy trước `main()`, nghĩa là trước cả `HAL_Init()` và `SystemClock_Config()`. Lúc này:

- CPU đang chạy bằng clock mặc định (thường là HSI), chưa lên tần số mong muốn.
- SysTick chưa chạy, `HAL_GetTick()` luôn trả về 0, `HAL_Delay()` treo vĩnh viễn.
- Clock của GPIO, UART... chưa được bật, ghi thanh ghi ngoại vi không có tác dụng.

Vì vậy constructor trên vi điều khiển chỉ nên làm những việc thuần RAM: khởi tạo biến, đăng ký handler vào danh sách. Mọi việc chạm tới phần cứng phải để trong `main()` hoặc trong hệ thống init theo level ở trên.

Ngoài ra, nếu dự án dùng file startup tự viết mà quên `bl __libc_init_array`, mọi constructor (kể cả constructor của đối tượng toàn cục C++) sẽ im lặng không chạy.

## 9. Destructor: chạy code sau main()

Destructor chạy khi `main()` trả về hoặc khi chương trình gọi `exit()`. Trên vi điều khiển, `main()` không bao giờ trả về nên destructor gần như vô dụng. Trên Linux, chúng hữu ích để dọn dẹp tự động:

```c
#include <stdio.h>

static FILE *g_log;

__attribute__((constructor)) static void log_open(void)
{
    g_log = fopen("/tmp/app.log", "a");
}

__attribute__((destructor)) static void log_close(void)
{
    if (g_log != NULL) {
        fputs("app exit\n", g_log);
        fclose(g_log);                  // đảm bảo dữ liệu trong buffer được ghi xuống
    }
}
```

Destructor của thư viện động cũng chạy khi thư viện bị gỡ bằng `dlclose()`. Tuy vậy, destructor không chạy khi chương trình kết thúc bằng `_exit()`, `abort()`, bị crash (segfault) hoặc bị `kill -9`. Đừng đặt những việc bắt buộc phải xảy ra (như ghi dữ liệu quan trọng) chỉ trong destructor.
