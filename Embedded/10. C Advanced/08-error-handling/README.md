C không có exception. Mọi lỗi phải được báo qua giá trị trả về và nơi gọi phải tự kiểm tra. Với một hàm chỉ làm một việc thì đơn giản nhưng hàm khởi tạo một module thường phải xin nhiều tài nguyên liên tiếp: cấp phát buffer, tạo mutex, tạo task, bật ngắt. Nếu bước thứ ba thất bại, hai tài nguyên trước đó phải được trả lại, theo đúng thứ tự ngược. Viết sai chỗ này là nguồn gốc của rò rỉ bộ nhớ và tài nguyên bị khóa vĩnh viễn.

Bài này trình bày các kỹ thuật xử lý lỗi được dùng khắp Linux kernel: quy ước mã lỗi âm, mẫu `goto` để dọn dẹp, thuộc tính `cleanup` để tự động giải phóng khi ra khỏi scope, và `ERR_PTR` để một con trỏ trả về mang được cả mã lỗi.

## 1. Quy ước mã lỗi

Trước khi xử lý lỗi, cần thống nhất cách báo lỗi. Quy ước của Linux kernel đơn giản và dùng tốt cho firmware:

- Trả về `0` khi thành công.
- Trả về số âm khi lỗi, giá trị là mã lỗi chuẩn trong `<errno.h>` với dấu trừ: `-EINVAL` (tham số sai), `-ENOMEM` (hết bộ nhớ), `-ETIMEDOUT` (hết thời gian chờ), `-EIO` (lỗi phần cứng), `-EBUSY` (tài nguyên đang bận), `-ENODEV` (không có thiết bị).

newlib (thư viện C trong toolchain ARM) có sẵn `<errno.h>` nên không phải tự định nghĩa. Nơi gọi chỉ cần kiểm tra `if (err < 0)` hoặc `if (err)` và vẫn biết được nguyên nhân cụ thể khi cần.

HAL của ST trả về `HAL_StatusTypeDef` với 4 giá trị. Một hàm chuyển đổi nhỏ giúp đưa mọi thứ về cùng một quy ước:

```c
#include <errno.h>

static inline int hal_to_errno(HAL_StatusTypeDef st)
{
    switch (st) {
    case HAL_OK:      return 0;
    case HAL_BUSY:    return -EBUSY;
    case HAL_TIMEOUT: return -ETIMEDOUT;
    default:          return -EIO;
    }
}
```

## 2. Dọn dẹp khi khởi tạo thất bại giữa chừng

### Cách viết dễ sai

Module logger cần một buffer, một mutex, một task FreeRTOS và ngắt nhận UART:

```c
int logger_init(void)
{
    s_buf = pvPortMalloc(LOG_BUF_SIZE);
    if (s_buf == NULL) {
        return -ENOMEM;
    }

    s_mutex = xSemaphoreCreateMutex();
    if (s_mutex == NULL) {
        vPortFree(s_buf);
        return -ENOMEM;
    }

    if (xTaskCreate(logger_task, "log", 512, NULL, 2, &s_task) != pdPASS) {
        vSemaphoreDelete(s_mutex);
        vPortFree(s_buf);
        return -ENOMEM;
    }

    if (HAL_UART_Receive_IT(&huart2, &s_rx_byte, 1) != HAL_OK) {
        vTaskDelete(s_task);
        vSemaphoreDelete(s_mutex);
        vPortFree(s_buf);
        return -EIO;
    }

    return 0;
}
```

Mỗi bước mới làm phần dọn dẹp dài thêm một dòng, và mỗi dòng dọn dẹp bị lặp lại ở mọi bước phía sau. Thêm một bước vào giữa nghĩa là phải sửa mọi khối dọn dẹp phía sau nó. Quên một dòng là rò rỉ.

### Mẫu goto dọn dẹp

`goto` thường bị coi là xấu nhưng đây là trường hợp nó làm code rõ ràng hơn. Ý tưởng: viết phần dọn dẹp một lần duy nhất ở cuối hàm, theo thứ tự ngược với thứ tự khởi tạo, mỗi bước dọn dẹp có một nhãn. Khi một bước khởi tạo thất bại, nhảy tới nhãn dọn dẹp của bước ngay trước nó:

```c
int logger_init(void)
{
    int err;

    s_buf = pvPortMalloc(LOG_BUF_SIZE);
    if (s_buf == NULL) {
        err = -ENOMEM;
        goto err_out;
    }

    s_mutex = xSemaphoreCreateMutex();
    if (s_mutex == NULL) {
        err = -ENOMEM;
        goto err_free_buf;
    }

    if (xTaskCreate(logger_task, "log", 512, NULL, 2, &s_task) != pdPASS) {
        err = -ENOMEM;
        goto err_delete_mutex;
    }

    err = hal_to_errno(HAL_UART_Receive_IT(&huart2, &s_rx_byte, 1));
    if (err) {
        goto err_delete_task;
    }

    return 0;

err_delete_task:
    vTaskDelete(s_task);
err_delete_mutex:
    vSemaphoreDelete(s_mutex);
err_free_buf:
    vPortFree(s_buf);
err_out:
    return err;
}
```

Các nhãn không có `return` ở giữa nên chương trình chạy tuột xuống các nhãn phía dưới. Nhảy vào nhãn nào thì mọi bước dọn dẹp từ đó trở xuống đều được thực hiện:

```
Bước bị lỗi            Nhảy tới             Những gì được dọn dẹp
1. cấp phát buffer     err_out              (chưa có gì để dọn)
2. tạo mutex           err_free_buf         buffer
3. tạo task            err_delete_mutex     mutex, buffer
4. bật ngắt UART       err_delete_task      task, mutex, buffer
```

Khởi tạo đi từ trên xuống, dọn dẹp cũng đi từ trên xuống nhưng các nhãn được xếp theo thứ tự ngược lại, nên thứ được tạo sau cùng luôn bị hủy trước tiên.

Quy ước đặt tên nhãn theo việc cần làm (`err_free_buf`, `err_delete_mutex`) thay vì theo bước bị lỗi (`err_mutex_failed`) giúp đọc lệnh `goto` là hiểu ngay: "lỗi ở đây thì phải giải phóng buffer".

Thêm một bước khởi tạo mới chỉ cần thêm một khối `if` và một nhãn dọn dẹp tương ứng. Các phần khác không đổi.

Đây là cách gần như mọi hàm `probe()` của driver trong Linux kernel được viết. Gần đây kernel có thêm các API `devm_*` tự giải phóng tài nguyên khi driver bị gỡ, giúp giảm bớt số nhãn, nhưng mẫu `goto` vẫn là nền tảng.

## 3. Tự động dọn dẹp với thuộc tính cleanup

### RAII trong C

C++ có destructor tự chạy khi biến ra khỏi scope (RAII). GCC và Clang cung cấp một thứ tương tự cho C: thuộc tính `cleanup(hàm)` gắn vào biến cục bộ. Khi biến ra khỏi scope, dù bằng `return`, `break`, `goto` hay chạy hết khối, compiler tự gọi `hàm(&biến)`.

```c
static void free_ptr(void *p)
{
    vPortFree(*(void **)p);   // nhận vào địa chỉ của biến, không phải giá trị
}

int process_packet(size_t len)
{
    uint8_t *buf __attribute__((cleanup(free_ptr))) = pvPortMalloc(len);
    if (buf == NULL) {
        return -ENOMEM;
    }

    if (read_packet(buf, len) < 0) {
        return -EIO;              // buf tự được giải phóng
    }
    if (!checksum_ok(buf, len)) {
        return -EBADMSG;          // buf tự được giải phóng
    }

    handle(buf, len);
    return 0;                     // buf tự được giải phóng
}
```

Hàm cleanup nhận địa chỉ của biến nên với biến kiểu `uint8_t *`, tham số thực chất là `uint8_t **`. `vPortFree(NULL)` không làm gì nên trường hợp cấp phát thất bại cũng an toàn.

### Khóa mutex tự mở

Ứng dụng hữu ích nhất là mutex. Quên trả mutex ở một nhánh `return` sớm là lỗi rất phổ biến và gây deadlock khó tìm:

```c
int config_set(const config_t *cfg)
{
    xSemaphoreTake(s_cfg_mutex, portMAX_DELAY);
    if (!config_valid(cfg)) {
        return -EINVAL;           // quên xSemaphoreGive: lần gọi sau treo vĩnh viễn
    }
    s_config = *cfg;
    xSemaphoreGive(s_cfg_mutex);
    return 0;
}
```

Bọc vào một macro dùng `cleanup`:

```c
static inline SemaphoreHandle_t lock_take(SemaphoreHandle_t m)
{
    xSemaphoreTake(m, portMAX_DELAY);
    return m;
}

static inline void lock_release(SemaphoreHandle_t *m)
{
    xSemaphoreGive(*m);
}

#define CONCAT_(a, b)  a##b
#define CONCAT(a, b)   CONCAT_(a, b)

#define SCOPED_LOCK(m) \
    SemaphoreHandle_t CONCAT(scoped_lock_, __LINE__) \
        __attribute__((cleanup(lock_release))) = lock_take(m)
```

```c
int config_set(const config_t *cfg)
{
    SCOPED_LOCK(s_cfg_mutex);     // lấy mutex, tự trả khi ra khỏi hàm

    if (!config_valid(cfg)) {
        return -EINVAL;           // mutex tự được trả
    }
    s_config = *cfg;
    return 0;                     // mutex tự được trả
}
```

`CONCAT(scoped_lock_, __LINE__)` tạo tên biến không trùng (`scoped_lock_42`), cho phép dùng nhiều `SCOPED_LOCK` trong cùng một hàm ở các dòng khác nhau.

Linux kernel từ phiên bản 6.5 có bộ macro chính thức dựa trên đúng thuộc tính này trong `include/linux/cleanup.h`: `guard(mutex)(&lock)` để khóa tự mở và `__free(kfree)` để tự giải phóng bộ nhớ.

:::warning Giới hạn của cleanup
`cleanup` là phần mở rộng của GCC/Clang, không có trong chuẩn C và không có trên compiler của Keil (ARMCC cũ) hay IAR. Nó chỉ chạy khi biến ra khỏi scope theo cách bình thường, không chạy khi dùng `longjmp` hoặc khi task bị `vTaskDelete` từ bên ngoài.
:::

## 4. ERR_PTR: con trỏ mang theo mã lỗi

### Vấn đề

Hàm trả về con trỏ thường dùng `NULL` để báo lỗi:

```c
sensor_t *sensor_open(const char *name);

sensor_t *s = sensor_open("board");
if (s == NULL) {
    // Lỗi gì? Không tìm thấy cảm biến? Đang bị task khác dùng? Lỗi I2C khi khởi tạo?
}
```

`NULL` chỉ nói được "có lỗi", không nói được lỗi gì. Cách thường thấy là thêm một tham số đầu ra `int *err`, nhưng khiến lời gọi rườm rà.

### Ý tưởng: mã hóa lỗi vào chính con trỏ

Không có đối tượng hợp lệ nào nằm ở 4095 byte cuối cùng của không gian địa chỉ (từ `0xFFFFF001` tới `0xFFFFFFFF` trên hệ 32 bit). Mã lỗi âm từ `-1` tới `-4095`, khi ép sang con trỏ không dấu, rơi đúng vào khoảng này:

```
-1     -> 0xFFFFFFFF
-19    -> 0xFFFFFFED   (-ENODEV)
-4095  -> 0xFFFFF001
```

Vì vậy một con trỏ trả về có thể mang hai loại giá trị: địa chỉ thật của đối tượng, hoặc mã lỗi được "ngụy trang" thành con trỏ. Chỉ cần kiểm tra giá trị có nằm trong khoảng cuối cùng đó hay không:

```c
#include <stdint.h>
#include <stdbool.h>

#define MAX_ERRNO  4095

static inline void *ERR_PTR(intptr_t err)
{
    return (void *)err;
}

static inline intptr_t PTR_ERR(const void *ptr)
{
    return (intptr_t)ptr;
}

static inline bool IS_ERR(const void *ptr)
{
    return (uintptr_t)ptr >= (uintptr_t)-MAX_ERRNO;
}
```

Trên STM32 vùng `0xE0000000-0xFFFFFFFF` là vùng hệ thống của Cortex-M, và khoảng `0xFFFFF001-0xFFFFFFFF` không chứa RAM, Flash hay ngoại vi nào. Không đối tượng nào của chương trình có thể nằm ở đó.

### Dùng trong firmware

```c
sensor_t *sensor_open(const char *name)
{
    sensor_t *s = sensor_find(name);
    if (s == NULL) {
        return ERR_PTR(-ENODEV);         // không có cảm biến tên này
    }
    if (s->in_use) {
        return ERR_PTR(-EBUSY);          // task khác đang dùng
    }

    int err = sensor_init(s);
    if (err) {
        return ERR_PTR(err);             // chuyển tiếp lỗi từ driver (ví dụ -EIO)
    }

    s->in_use = true;
    return s;                            // con trỏ thật
}
```

```c
sensor_t *s = sensor_open("board");
if (IS_ERR(s)) {
    LOG_E("open failed: %d", (int)PTR_ERR(s));
    return PTR_ERR(s);
}
// từ đây s chắc chắn là con trỏ hợp lệ
sensor_read(s, &t);
```

Trong Linux kernel, mẫu này xuất hiện ở hầu hết hàm lấy tài nguyên:

```c
clk = devm_clk_get(&pdev->dev, "uart");
if (IS_ERR(clk))
    return PTR_ERR(clk);
```

Chú ý: một hàm dùng `ERR_PTR` thì không bao giờ trả về `NULL`, nơi gọi chỉ kiểm tra `IS_ERR`. Trộn lẫn hai kiểu (lúc trả `NULL`, lúc trả `ERR_PTR`) khiến nơi gọi phải kiểm tra cả hai và rất dễ bỏ sót. Ghi rõ trong comment của hàm nó dùng quy ước nào.
