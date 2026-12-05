## 1. Khái niệm

Semaphore giúp một task chờ một sự kiện. Nhưng trong thực tế, nhiều khi task cần chờ nhiều sự kiện cùng lúc:
- Task gửi dữ liệu lên server chỉ được chạy khi Wi-Fi đã kết nối và đã đồng bộ thời gian.
- Task xử lý thức dậy khi có dữ liệu từ UART hoặc nhấn nút.
- Nhiều task cùng chờ một tín hiệu hệ thống đã khởi tạo xong rồi mới bắt đầu làm việc.

Dùng semaphore cho các trường hợp này rườm rà: mỗi sự kiện một semaphore và một task không thể cùng lúc chờ trên nhiều semaphore. Event group được tạo ra để giải quyết đúng các bài toán này.

**Event group là một tập các bit cờ, mỗi bit đại diện cho một sự kiện.** Bit bằng 1 nghĩa là sự kiện đã xảy ra, bằng 0 là chưa.

```
  EventBits_t (32-bit)

  bit:   31 ... 24 | 23 ................. 3    2    1    0
        +----------+--------------------+----+----+----+----+
        | Kernel   |   ...              | 0  | 1  | 0  | 1  |
        | dùng     |                    |    |    |    |    |
        +----------+--------------------+----+----+----+----+
                                          |    |    |    |
                                          |    |    |    +-- WIFI_CONNECTED = 1
                                          |    |    +------- TIME_SYNCED    = 0
                                          |    +------------ SD_READY       = 1
                                          +----------------- ...
```

Kiểu dữ liệu là `EventBits_t`. Khi tick là 32 bit thì 8 bit cao được kernel dùng riêng nên mỗi event group có 24 bit để dùng. Khi tick là 16-bit thì chỉ còn 8 bit.

## 2. Đặc điểm

Một task có thể chờ nhiều bit cùng lúc, theo một trong hai kiểu:
- OR: thức dậy khi bất kỳ bit nào trong các bit đang chờ được set.
- AND: chỉ thức dậy khi tất cả các bit đang chờ đều được set.

Nhiều task có thể cùng chờ một event group. Khi một bit được set, mọi task có điều kiện được thỏa mãn đều được đánh thức cùng lúc (broadcast). Đây là điểm khác lớn nhất so với semaphore và queue, vốn chỉ đánh thức một task.

Bit không đếm số lần. Set một bit 3 lần thì bit vẫn chỉ là 1. Event group không dùng để đếm sự kiện.

Bit có thể là sự kiện hoặc trạng thái:
- Sự kiện: vừa nhấn nút. Task chờ xong thì xóa bit đi để chờ lần sau.
- Trạng thái: Wi-Fi đang kết nối. Bit giữ nguyên 1 chừng nào trạng thái còn đúng, ai muốn kiểm tra thì đọc, không ai được tự ý xóa, chỉ bên quản lý Wi-Fi xóa khi mất kết nối.

## 3. Các hàm event group

Để dùng event group, cần thêm file `event_groups.c` vào project. Trên các bản FreeRTOS mới, `configUSE_EVENT_GROUPS` (mặc định là 1) cũng phải được bật.

### 3.1. Tạo và xóa

```c
EventGroupHandle_t xEventGroupCreate( void );

EventGroupHandle_t xEventGroupCreateStatic( StaticEventGroup_t *pxEventGroupBuffer );

void vEventGroupDelete( EventGroupHandle_t xEventGroup );
```

Khi mới tạo, tất cả các bit đều bằng 0.

### 3.2. Set bit

```c
EventBits_t xEventGroupSetBits( EventGroupHandle_t xEventGroup, const EventBits_t uxBitsToSet );

BaseType_t xEventGroupSetBitsFromISR( EventGroupHandle_t xEventGroup,
                                      const EventBits_t uxBitsToSet,
                                      BaseType_t *pxHigherPriorityTaskWoken );
```

`uxBitsToSet` là mask các bit cần set, ví dụ `BIT_0 | BIT_2`. Các bit khác giữ nguyên.

:::warning Lưu ý
`xEventGroupSetBitsFromISR` không set bit ngay trong ISR. Lý do: set bit có thể đánh thức một số lượng task không biết trước, kernel không cho phép làm việc tốn thời gian không xác định như vậy trong ISR. Thay vào đó, ISR gửi một lệnh tới daemon task của software timer và daemon task sẽ set bit hộ sau khi ISR kết thúc.

Hệ quả:
- Phải bật `configUSE_TIMERS`, `INCLUDE_xTimerPendFunctionCall` và `INCLUDE_xEventGroupSetBitFromISR`.
- Bit được set trễ hơn một chút, sau khi daemon task được chạy. Priority của daemon task (`configTIMER_TASK_PRIORITY`) quyết định trễ bao lâu.
- Nếu hàng đợi lệnh của daemon task đầy, hàm trả về `pdFAIL`.

Nếu ISR chỉ cần đánh thức một task, dùng task notification sẽ nhanh và đơn giản hơn.
:::

### 3.3. Clear bit và đọc giá trị

```c
EventBits_t xEventGroupClearBits( EventGroupHandle_t xEventGroup,
                                  const EventBits_t uxBitsToClear );

BaseType_t xEventGroupClearBitsFromISR( EventGroupHandle_t xEventGroup,
                                        const EventBits_t uxBitsToClear );

EventBits_t xEventGroupGetBits( EventGroupHandle_t xEventGroup );

EventBits_t xEventGroupGetBitsFromISR( EventGroupHandle_t xEventGroup );
```

`xEventGroupGetBits` chỉ đọc giá trị hiện tại, không chờ.

### 3.4. Chờ bit

Đây là hàm quan trọng nhất:

```c
EventBits_t xEventGroupWaitBits( EventGroupHandle_t xEventGroup,
                                 const EventBits_t uxBitsToWaitFor,
                                 const BaseType_t xClearOnExit,
                                 const BaseType_t xWaitForAllBits,
                                 TickType_t xTicksToWait );
```

| Tham số | Ý nghĩa |
|---------|---------|
| `uxBitsToWaitFor` | Các bit cần chờ, ví dụ `BIT_0 \| BIT_1` |
| `xClearOnExit` | `pdTRUE`: khi điều kiện thỏa mãn, tự động xóa các bit đang chờ trước khi trả về. `pdFALSE`: giữ nguyên |
| `xWaitForAllBits` | `pdTRUE`: chờ tất cả các bit (AND). `pdFALSE`: chờ bất kỳ bit nào (OR) |
| `xTicksToWait` | Thời gian chờ tối đa |

Giá trị trả về là giá trị các bit tại thời điểm điều kiện thỏa mãn (trước khi bị xóa nếu `xClearOnExit` là `pdTRUE`) hoặc tại thời điểm hết thời gian chờ. Hàm không trả về `pdTRUE`/`pdFALSE`, nên phải tự kiểm tra:

```c
EventBits_t bits = xEventGroupWaitBits(xGroup, BIT_0 | BIT_1, pdTRUE, pdTRUE, pdMS_TO_TICKS(1000));

if ((bits & (BIT_0 | BIT_1)) == (BIT_0 | BIT_1)) {
    /* đủ cả hai bit */
} else {
    /* hết thời gian chờ, bits cho biết bit nào đã có */
}
```

Điểm hay của `xClearOnExit`: kiểm tra điều kiện và xóa bit diễn ra trong cùng một bước, không thể bị task khác chen vào giữa. Nếu tự gọi `xEventGroupWaitBits` rồi mới gọi `xEventGroupClearBits`, giữa hai lời gọi có thể có sự kiện mới được set và bị xóa mất.

### 3.5. Đồng bộ nhiều task tại một điểm

```c
EventBits_t xEventGroupSync( EventGroupHandle_t xEventGroup,
                             const EventBits_t uxBitsToSet,
                             const EventBits_t uxBitsToWaitFor,
                             TickType_t xTicksToWait );
```

Hàm này set bit của mình, rồi chờ tới khi tất cả các bit trong `uxBitsToWaitFor` đều được set rồi tự xóa chúng. Dùng khi nhiều task cần hẹn gặp nhau tại một điểm: không task nào đi tiếp cho tới khi tất cả đều đến nơi (gọi là barrier hay rendezvous).

## Ví dụ 1: chờ kiểu OR

Task giao diện thức dậy khi có bất kỳ sự kiện nào: nhấn nút hoặc có cảnh báo từ task đo đạc.

```c
#define EVT_BUTTON   (1u << 0)
#define EVT_ALARM    (1u << 1)

static EventGroupHandle_t xUiEvents;

void EXTI0_IRQHandler(void)
{
    BaseType_t xWoken = pdFALSE;

    EXTI->PR = EXTI_PR_PR0;
    xEventGroupSetBitsFromISR(xUiEvents, EVT_BUTTON, &xWoken);
    portYIELD_FROM_ISR(xWoken);
}

static void vMeasureTask(void *pvParameters)
{
    for (;;)
    {
        float vib = measure_vibration();
        if (vib > VIB_LIMIT)
            xEventGroupSetBits(xUiEvents, EVT_ALARM);
        vTaskDelay(pdMS_TO_TICKS(100));
    }
}

static void vUiTask(void *pvParameters)
{
    for (;;)
    {
        EventBits_t bits = xEventGroupWaitBits(xUiEvents,
                                               EVT_BUTTON | EVT_ALARM,
                                               pdTRUE,    /* xóa bit khi trả về */
                                               pdFALSE,   /* OR: bit nào cũng được */
                                               portMAX_DELAY);

        /* Có thể cả hai bit cùng được set, nên kiểm tra từng bit */
        if (bits & EVT_BUTTON) ui_handle_button();
        if (bits & EVT_ALARM)  ui_show_alarm();
    }
}
```

## Ví dụ 2: chờ kiểu AND, bit là trạng thái

Task `Net` gửi dữ liệu lên server. Nó chỉ được gửi khi cả hai điều kiện đều đúng: Wi-Fi đã kết nối và đồng hồ đã được đồng bộ (để dữ liệu có thời gian chính xác).

```c
#define NET_WIFI_UP     (1u << 0)
#define NET_TIME_SYNC   (1u << 1)

static EventGroupHandle_t xNetState;

/* Task quản lý Wi-Fi: set khi kết nối, clear khi mất kết nối */
static void vWifiTask(void *pvParameters)
{
    for (;;)
    {
        if (wifi_connect() == 0) {
            xEventGroupSetBits(xNetState, NET_WIFI_UP);
            if (sntp_sync() == 0)
                xEventGroupSetBits(xNetState, NET_TIME_SYNC);

            wifi_wait_disconnect();            /* block cho tới khi mất kết nối */
            xEventGroupClearBits(xNetState, NET_WIFI_UP);
        }
        vTaskDelay(pdMS_TO_TICKS(5000));       /* thử kết nối lại sau 5 s */
    }
}

static void vNetTask(void *pvParameters)
{
    for (;;)
    {
        /* Chờ đủ cả hai điều kiện. KHÔNG xóa bit: đây là trạng thái */
        xEventGroupWaitBits(xNetState,
                            NET_WIFI_UP | NET_TIME_SYNC,
                            pdFALSE,   /* không xóa */
                            pdTRUE,    /* AND: chờ đủ cả hai */
                            portMAX_DELAY);

        send_pending_data();
        vTaskDelay(pdMS_TO_TICKS(60000));
    }
}
```

Ở đây `xClearOnExit` phải là `pdFALSE`. Nếu `vNetTask` tự xóa bit `NET_WIFI_UP`, các task khác cũng đang kiểm tra trạng thái Wi-Fi sẽ tưởng là đã mất kết nối. Chỉ task quản lý Wi-Fi mới được xóa bit này.

## Ví dụ 3: nhiều task cùng chờ khởi tạo xong

Ba task cần đọc cấu hình từ flash trước khi bắt đầu làm việc. Task `Init` đọc cấu hình rồi báo cho tất cả cùng lúc:

```c
#define SYS_CONFIG_LOADED   (1u << 0)

static EventGroupHandle_t xSysEvents;

static void vInitTask(void *pvParameters)
{
    config_load_from_flash();
    xEventGroupSetBits(xSysEvents, SYS_CONFIG_LOADED);   /* đánh thức tất cả */
    vTaskDelete(NULL);
}

/* Task Sensor, UI, Storage đều bắt đầu bằng dòng này */
static void vSensorTask(void *pvParameters)
{
    xEventGroupWaitBits(xSysEvents, SYS_CONFIG_LOADED,
                        pdFALSE,   /* không xóa: các task khác cũng cần thấy bit */
                        pdTRUE, portMAX_DELAY);

    for (;;) { ... }
}
```

Chỉ một lần `xEventGroupSetBits` là cả ba task cùng thức dậy. Làm việc này bằng semaphore sẽ phải give ba lần và phải biết chính xác có bao nhiêu task đang chờ.

## Ví dụ 4: đồng bộ tại một điểm với xEventGroupSync

Ba task cùng lấy mẫu ba kênh cảm biến. Dữ liệu của cả ba kênh chỉ có ý nghĩa khi được lấy ở cùng một chu kỳ nên không task nào được sang chu kỳ tiếp theo cho tới khi cả ba đều lấy mẫu xong.

```c
#define SYNC_TASK_A   (1u << 0)
#define SYNC_TASK_B   (1u << 1)
#define SYNC_TASK_C   (1u << 2)
#define SYNC_ALL      (SYNC_TASK_A | SYNC_TASK_B | SYNC_TASK_C)

static EventGroupHandle_t xSyncGroup;

static void vChannelTask(void *pvParameters)
{
    EventBits_t my_bit = (EventBits_t)(uintptr_t)pvParameters;

    for (;;)
    {
        sample_my_channel();

        /* Báo "tôi đã xong" và chờ hai task còn lại cũng xong */
        xEventGroupSync(xSyncGroup, my_bit, SYNC_ALL, portMAX_DELAY);

        /* Tới đây thì cả ba kênh đều đã có mẫu của cùng chu kỳ */
    }
}

int main(void)
{
    xSyncGroup = xEventGroupCreate();

    xTaskCreate(vChannelTask, "ChA", 512, (void *)SYNC_TASK_A, 2, NULL);
    xTaskCreate(vChannelTask, "ChB", 512, (void *)SYNC_TASK_B, 2, NULL);
    xTaskCreate(vChannelTask, "ChC", 512, (void *)SYNC_TASK_C, 2, NULL);

    vTaskStartScheduler();
}
```

Không thể làm việc này an toàn bằng cách gọi `xEventGroupSetBits` rồi `xEventGroupWaitBits` riêng lẻ vì task đến sau cùng có thể xóa bit trước khi các task khác kịp thấy. `xEventGroupSync` làm cả hai bước trong một thao tác không thể bị chen ngang.

## Tham khảo

https://github.com/FreeRTOS/FreeRTOS-Kernel-Book (chương Event Groups)
