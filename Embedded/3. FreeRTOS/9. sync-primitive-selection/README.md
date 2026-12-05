Bài [Semaphore](#/docs/embedded/freertos/semaphore) và [Mutex](#/docs/embedded/freertos/mutex) đã trình bày cơ chế hoạt động và API của từng loại. Vì mutex, binary semaphore và counting semaphore dùng chung bộ hàm `xSemaphoreTake`/`xSemaphoreGive`, chúng rất dễ bị dùng nhầm chỗ cho nhau. Bài này tập trung vào câu hỏi thực tế: **với từng tình huống, nên chọn cơ chế nào và dùng nó như thế nào cho đúng**.

## 1. Hai bài toán khác nhau

Trước khi chọn cơ chế, cần xác định đang giải bài toán nào.

**Mutual exclusion:** Nhiều task cùng dùng một tài nguyên, tại mỗi thời điểm chỉ một task được phép truy cập. Cơ chế cần có thao tác khóa và mở khóa, và task nào khóa thì chính task đó mở. Ví dụ: hai task cùng giao tiếp qua bus I2C.

**Signaling:** Một bên thông báo rằng một sự kiện đã xảy ra, một bên khác chờ sự kiện đó để xử lý. Bên phát và bên nhận là hai đối tượng khác nhau. Ví dụ: ISR của nút bấm báo cho task rằng nút vừa được nhấn.

| Cơ chế | Bài toán | Ý nghĩa |
|--------|----------|---------|
| Mutex | Mutual exclusion | Bảo vệ một tài nguyên dùng chung giữa các task |
| Binary semaphore | Signaling | Sự kiện đã xảy ra ít nhất một lần |
| Counting semaphore | Signaling hoặc cấp phát tài nguyên | Đếm số sự kiện hoặc số tài nguyên còn trống trong một nhóm N tài nguyên giống nhau |

Phần lớn lỗi khi dùng các cơ chế này đến từ việc lẫn lộn hai bài toán trên. Lỗi điển hình nhất là dùng binary semaphore làm khóa.

## 2. Mutex

### 2.1. Khi nào dùng

Mutex phù hợp khi đồng thời thỏa các điều kiện sau:

- Tài nguyên chỉ được truy cập từ task, không truy cập từ ISR.
- Thời gian giữ tài nguyên từ vài µs đến vài ms.
- Task phải chờ cần được chuyển sang trạng thái Blocked thay vì chờ bận (busy-wait).

Các trường hợp điển hình: bus I2C/SPI dùng chung, thẻ SD, cấu hình được nhiều task đọc ghi, UART dùng để in log.

### 2.2. Khác biệt so với binary semaphore

Mutex có hai đặc tính mà binary semaphore không có:

1. **Kế thừa priority (priority inheritance).** Khi một task priority cao phải chờ mutex do task priority thấp đang giữ, kernel tạm nâng priority của task đang giữ lên bằng task đang chờ. Nhờ vậy task giữ mutex không bị các task priority trung bình chen ngang, nhanh chóng hoàn thành và nhả mutex. Đây là cơ chế hạn chế priority inversion.
2. **Quyền sở hữu (ownership).** Kernel ghi nhận task nào đang giữ mutex. Chỉ task đó được phép nhả mutex.

### 2.3. Ví dụ: bảo vệ bus I2C

```c
static SemaphoreHandle_t xI2c1Mutex;

void i2c1_init(void)
{
    xI2c1Mutex = xSemaphoreCreateMutex();
    configASSERT(xI2c1Mutex != NULL);
}

int i2c1_read_reg(uint8_t addr, uint8_t reg, uint8_t *buf, size_t len)
{
    int ret;

    if (xSemaphoreTake(xI2c1Mutex, pdMS_TO_TICKS(100)) != pdTRUE) return -1;

    ret = i2c_write(addr, &reg, 1);
    if (ret != 0) goto out; /* lỗi vẫn phải nhả khóa */

    ret = i2c_read(addr, buf, len);

out:
    xSemaphoreGive(xI2c1Mutex);
    return ret;
}
```

Mọi driver dùng I2C1 (cảm biến, EEPROM...) đều phải đi qua hàm này, không driver nào được gọi trực tiếp HAL. Khóa bao trọn cả giao dịch ghi địa chỉ thanh ghi và đọc dữ liệu: nếu khóa riêng từng bước, một task khác có thể chen vào giữa hai bước và làm sai thanh ghi đang đọc.

### 2.4. Quy tắc sử dụng

- **Không dùng mutex trong ISR.** ISR không phải task nên không có priority để kế thừa và không thể block.
- **Task nào take thì chính task đó give**, tốt nhất là trong cùng một hàm.
- **Luôn đặt timeout** và xử lý trường hợp hết thời gian chờ.
- **Mọi nhánh thoát đều phải nhả khóa.** Nên dùng một điểm thoát duy nhất như `goto out` ở ví dụ trên.
- **Giữ mutex trong thời gian ngắn nhất có thể.** Sao chép dữ liệu ra, nhả khóa, sau đó mới xử lý.
- **Không chờ đối tượng khác khi đang giữ mutex** (`vTaskDelay`, chờ queue...) trừ chính thao tác mà mutex bảo vệ.
- **Khi cần giữ nhiều mutex cùng lúc**, mọi task phải lấy chúng theo cùng một thứ tự quy định chung để tránh deadlock.

## 3. Binary semaphore

### 3.1. Khi nào dùng

Binary semaphore dùng khi một bên (thường là ISR) cần đánh thức một task và task chỉ cần biết sự kiện đã xảy ra ít nhất một lần.

Binary semaphore chỉ có hai giá trị 0 và 1. Nếu ISR give ba lần trước khi task kịp take, hai lần sau sẽ bị gộp. Đặc tính này phù hợp khi nhiều sự kiện liên tiếp chỉ cần được xử lý một lần.

### 3.2. Ví dụ: nút "Lưu ngay"

Thiết bị tự động ghi dữ liệu xuống thẻ SD mỗi 10 s và có thêm nút "Lưu ngay" để ghi tức thời. Dù người dùng nhấn một lần hay nhấn liên tiếp ba lần trong lúc task đang ghi, chỉ cần ghi thêm một lần là đủ.

```c
static SemaphoreHandle_t xSaveSem;

void EXTI0_IRQHandler(void)
{
    BaseType_t xWoken = pdFALSE;

    EXTI->PR = EXTI_PR_PR0;
    xSemaphoreGiveFromISR(xSaveSem, &xWoken);     /* báo có yêu cầu lưu */
    portYIELD_FROM_ISR(xWoken);
}

static void vStorageTask(void *pvParameters)
{
    for (;;)
    {
        /* Thức dậy khi có người nhấn nút hoặc sau 10 s nếu không. */
        xSemaphoreTake(xSaveSem, pdMS_TO_TICKS(10000));
        storage_save_to_sd();
    }
}

int main(void)
{
    xSaveSem = xSemaphoreCreateBinary();          /* giá trị ban đầu là 0 */
    configASSERT(xSaveSem != NULL);

    xTaskCreate(vStorageTask, "Storage", 1024, NULL, 2, NULL);
    NVIC_EnableIRQ(EXTI0_IRQn);                   /* chỉ bật ngắt sau khi đã tạo semaphore */
    vTaskStartScheduler();
}
```

Thứ tự khởi tạo trong `main` là bắt buộc: semaphore phải được tạo trước khi bật ngắt, nếu không ISR có thể gọi `xSemaphoreGiveFromISR` với handle `NULL`.

### 3.3. Thay thế bằng task notification

Khi chỉ có một task nhận và bên gửi biết trước task đó, task notification thực hiện đúng chức năng của binary semaphore với chi phí thấp hơn: không cần tạo đối tượng riêng, tốn ít RAM hơn và thực thi nhanh hơn.

| Binary semaphore | Task notification tương đương |
|------------------|-------------------------------|
| `xSemaphoreGiveFromISR(xSem, &xWoken)` | `vTaskNotifyGiveFromISR(xTask, &xWoken)` |
| `xSemaphoreTake(xSem, timeout)` | `ulTaskNotifyTake(pdTRUE, timeout)` |

Binary semaphore vẫn là lựa chọn phù hợp khi có nhiều task có thể nhận tín hiệu hoặc khi bên gửi không biết task nhận là task nào.

:::warning Lưu ý
Không dùng binary semaphore làm khóa bảo vệ tài nguyên giữa các task. Không có kế thừa priority nên dễ xảy ra priority inversion. Không có quyền sở hữu nên bất kỳ task nào cũng có thể give, chỉ một lần give nhầm là hai task cùng truy cập tài nguyên.
:::

## 4. Counting semaphore

Counting semaphore có hai cách dùng với ý nghĩa khác nhau.

### 4.1. Đếm sự kiện

Dùng khi mỗi sự kiện đều phải được xử lý đúng một lần và sự kiện không mang theo dữ liệu.

Ví dụ: cảm biến lưu lượng phát ra một xung cho mỗi lít nước chảy qua. ISR nhận xung, task cộng dồn tổng lưu lượng và đóng van khi vượt ngưỡng. Khi task đang bận, các xung đến trong khoảng thời gian đó không được phép bị mất.

```c
static SemaphoreHandle_t xPulseSem;
static volatile uint32_t g_pulse_lost;

void EXTI1_IRQHandler(void)
{
    BaseType_t xWoken = pdFALSE;

    EXTI->PR = EXTI_PR_PR1;
    if (xSemaphoreGiveFromISR(xPulseSem, &xWoken) != pdTRUE) {
        g_pulse_lost++;
    }
    portYIELD_FROM_ISR(xWoken);
}

static void vFlowTask(void *pvParameters)
{
    uint32_t total_liters = 0;

    for (;;)
    {
        /* Mỗi lần take thành công tương ứng đúng một xung */
        xSemaphoreTake(xPulseSem, portMAX_DELAY);
        total_liters++;
        if (total_liters >= LIMIT_LITERS) valve_close();
    }
}

void flow_init(void)
{
    /* Tối đa 100 xung chờ xử lý, giá trị ban đầu là 0 */
    xPulseSem = xSemaphoreCreateCounting(100, 0);
    configASSERT(xPulseSem != NULL);
}
```

Giá trị tối đa là số xung có thể tích lũy trong lúc task chưa xử lý kịp. Khi vượt quá giới hạn này, `xSemaphoreGiveFromISR` trả về `pdFALSE`. Biến `g_pulse_lost` giúp phát hiện tình huống đó để điều chỉnh giới hạn hoặc priority của task.

Hai lưu ý:

- Nếu sự kiện mang theo dữ liệu (giá trị ADC, byte nhận được...), dùng queue thay vì counting semaphore.
- Nếu chỉ có một task nhận, `ulTaskNotifyTake(pdFALSE, ...)` cũng đếm được như counting semaphore. Tham số `pdFALSE` nghĩa là mỗi lần nhận chỉ giảm giá trị đi 1 thay vì xóa về 0.

### 4.2. Quản lý N tài nguyên giống nhau

Dùng khi có một nhóm N tài nguyên tương đương, cho phép tối đa N task sử dụng đồng thời. Giá trị của semaphore chính là số tài nguyên còn trống.

Ví dụ: hệ thống có 4 buffer 512 byte dùng chung để đóng gói dữ liệu trước khi ghi thẻ SD hoặc gửi qua mạng. Task cần buffer thì xin cấp một buffer, dùng xong thì trả lại. Khi hết buffer, task xin cấp phải chờ.

```c
#define POOL_N    4
#define BUF_SIZE  512

static uint8_t           s_pool[POOL_N][BUF_SIZE];
static bool              s_used[POOL_N];
static SemaphoreHandle_t xPoolCount;
static SemaphoreHandle_t xPoolMutex;

void pool_init(void)
{
    xPoolCount = xSemaphoreCreateCounting(POOL_N, POOL_N);
    xPoolMutex = xSemaphoreCreateMutex();
    configASSERT(xPoolCount != NULL && xPoolMutex != NULL);
}

uint8_t *pool_alloc(TickType_t timeout)
{
    /* Bước 1: chờ đến khi còn ít nhất một buffer trống */
    if (xSemaphoreTake(xPoolCount, timeout) != pdTRUE) return NULL;

    /* Bước 2: tìm buffer trống và đánh dấu đã dùng */
    uint8_t *buf = NULL;
    xSemaphoreTake(xPoolMutex, portMAX_DELAY);
    for (int i = 0; i < POOL_N; i++) {
        if (!s_used[i]) {
            s_used[i] = true;
            buf = s_pool[i];
            break;
        }
    }
    xSemaphoreGive(xPoolMutex);

    return buf;
}

void pool_free(uint8_t *buf)
{
    int i = (buf - &s_pool[0][0]) / BUF_SIZE;

    xSemaphoreTake(xPoolMutex, portMAX_DELAY);
    s_used[i] = false;
    xSemaphoreGive(xPoolMutex);

    xSemaphoreGive(xPoolCount);
}
```

Ví dụ này kết hợp hai cơ chế, mỗi cơ chế đảm nhận đúng vai trò của nó:

- **Counting semaphore** cho biết còn bao nhiêu buffer trống và đưa task vào trạng thái chờ khi hết.
- **Mutex** bảo vệ mảng `s_used` trong lúc tìm buffer trống.

:::tip Mẹo
Một cách gọn hơn cho bài toán pool là dùng một queue chứa N con trỏ tới các buffer trống: `pool_alloc` chỉ cần gọi `xQueueReceive`, `pool_free` chỉ cần gọi `xQueueSend`. Queue vừa đếm số buffer trống, vừa cho biết buffer nào trống. Cách này được dùng trong bài [Chọn cơ chế IPC](#/docs/embedded/freertos/ipc-selection).
:::

## 5. Tài nguyên dùng chung giữa task và ISR

Mutex không dùng được trong ISR. Nếu dữ liệu được chia sẻ giữa task và ISR và thao tác chỉ gồm vài lệnh, dùng critical section như đã trình bày ở bài [Tài nguyên dùng chung](#/docs/embedded/freertos/shared-resources):

```c
/* Trong task */
taskENTER_CRITICAL();
g_err_count++;
taskEXIT_CRITICAL();

/* Trong ISR: dùng phiên bản FROM_ISR */
UBaseType_t uxSaved = taskENTER_CRITICAL_FROM_ISR();
g_err_count++;
taskEXIT_CRITICAL_FROM_ISR(uxSaved);
```

Critical section tắt ngắt trong suốt thời gian thực thi, vì vậy phải thật ngắn và không được gọi bất kỳ hàm nào có thể block hoặc chạy lâu (`printf`, giao dịch I2C...). Trên MCU đa core, critical section cần đi kèm spinlock.

Nếu phần xử lý dài hơn, chuyển nó sang task: ISR chỉ ghi nhận sự kiện và báo hiệu, task thực hiện phần còn lại và bảo vệ tài nguyên bằng mutex như bình thường.

## Tham khảo

https://github.com/FreeRTOS/FreeRTOS-Kernel-Book
