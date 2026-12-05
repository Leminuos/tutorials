Các bài trước đã giới thiệu từng cơ chế truyền dữ liệu của FreeRTOS: queue, task notification, stream buffer và message buffer. Bài này tổng hợp lại để trả lời câu hỏi thực tế: **khi cần truyền dữ liệu giữa các task hoặc từ ISR tới task thì nên chọn cơ chế nào?**

## 1. Tiêu chí lựa chọn

Mỗi đường truyền dữ liệu được mô tả bằng bốn đặc điểm sau. Xác định xong bốn đặc điểm này thì gần như đã chọn được cơ chế.

| Tiêu chí | Các khả năng |
|----------|--------------|
| **Dạng dữ liệu** | - Giá trị nhỏ<br>- Bản ghi kích thước cố định<br>- Khối dữ liệu lớn<br>- Gói độ dài thay đổi<br>- Dòng byte liên tục |
| **Số bên gửi và nhận** | - Một gửi một nhận<br>- Nhiều gửi một nhận<br>- Một gửi nhiều nhận |
| **Yêu cầu về mất dữ liệu** | Mọi giá trị đều phải được xử lý hoặc chỉ cần giá trị mới nhất |
| **ISR tham gia không** | ISR chỉ được dùng hàm `...FromISR` và không bao giờ được block |

Ví dụ: lệnh ghi file thuộc loại mọi giá trị đều phải được xử lý, mất một lệnh là sai chức năng. Nhiệt độ hiện tại thuộc loại chỉ cần giá trị mới nhất, giá trị cũ chưa kịp đọc bị thay thế cũng không ảnh hưởng gì.

## 2. Truyền theo giá trị và truyền theo tham chiếu

Trước khi đi vào từng cơ chế, cần phân biệt hai cách truyền dữ liệu.

**Truyền theo giá trị (copy).** Dữ liệu được sao chép vào vùng nhớ của đối tượng IPC, rồi sao chép thêm một lần nữa ra phía nhận. Ngay sau khi gửi, bên gửi có thể dùng lại biến của mình. Cách này an toàn và đơn giản nhưng chi phí tăng theo kích thước dữ liệu. Queue, stream buffer và message buffer đều truyền theo giá trị.

**Truyền theo tham chiếu (con trỏ).** Chỉ gửi con trỏ tới vùng nhớ chứa dữ liệu. Chi phí không phụ thuộc kích thước dữ liệu nhưng hai bên phải tuân theo một quy ước về quyền sở hữu: sau khi gửi, bên gửi không được truy cập vùng nhớ đó nữa, bên nhận dùng xong phải trả lại. Vùng nhớ phải là `static` hoặc lấy từ pool, không được là biến cục bộ trên stack.

Nguyên tắc chung: dữ liệu nhỏ thì truyền theo giá trị, dữ liệu lớn thì truyền theo tham chiếu.

## 3. Các cơ chế truyền dữ liệu

### 3.1. Queue

Queue lưu một số lượng cố định các phần tử có cùng kích thước, theo thứ tự FIFO.

- Đặc điểm: truyền theo giá trị. Hỗ trợ nhiều bên gửi và nhiều bên nhận, dùng được từ ISR; bên gửi có thể chờ khi queue đầy, bên nhận có thể chờ khi queue rỗng.
- Phù hợp khi gửi lệnh, sự kiện kèm dữ liệu, bản ghi log. Mỗi phần tử đều phải được xử lý.
- Hạn chế: mỗi lần gửi và nhận đều sao chép toàn bộ phần tử. Mọi phần tử có cùng kích thước nên gói độ dài thay đổi sẽ lãng phí RAM.

Queue là lựa chọn mặc định khi chưa có lý do rõ ràng để chọn cơ chế khác.

Độ dài queue được tính theo công thức:

```
Độ dài tối thiểu = tốc độ gửi lớn nhất x thời gian lâu nhất bên nhận không đọc được
```

Sau đó cộng thêm một khoảng dự phòng.

### 3.2. Mailbox

Mailbox là queue có độ dài 1, ghi bằng `xQueueOverwrite` và đọc bằng `xQueuePeek`.

- Đặc điểm: `xQueueOverwrite` luôn ghi đè giá trị cũ nên không bao giờ thất bại vì đầy. `xQueuePeek` đọc mà không lấy giá trị ra nên nhiều task cùng đọc được và đọc lại bao nhiêu lần cũng được.
- Phù hợp khi chia sẻ giá trị đo mới nhất hoặc trạng thái hiện tại, một bên ghi và nhiều bên đọc.
- Hạn chế: chỉ giữ giá trị mới nhất. Nếu có nhiều bên ghi các phần khác nhau của cùng một struct, chúng sẽ ghi đè lên nhau.

So với biến toàn cục, mailbox bảo đảm bên đọc luôn nhận được một bản nhất quán của struct, không bao giờ đọc phải dữ liệu nửa cũ nửa mới.

### 3.3. Queue chứa con trỏ và pool buffer

Đây là cách truyền theo tham chiếu bằng queue: các buffer được cấp phát sẵn trong một pool, queue chỉ chứa con trỏ tới buffer.

- Đặc điểm: chi phí mỗi lần gửi chỉ là sao chép một con trỏ, không phụ thuộc kích thước buffer; số buffer cố định nên không cần cấp phát động.
- Phù hợp khi truyền khối dữ liệu lớn như frame, khối dữ liệu ghi thẻ SD, gói tin mạng.
- Hạn chế: phải quản lý quyền sở hữu buffer chặt chẽ. Khi pool cạn, bên gửi phải có cách xử lý.

Cách triển khai gọn nhất là dùng hai queue: một queue chứa các buffer còn trống, một queue chứa các buffer chờ xử lý.

### 3.4. Task notification

Mỗi task có sẵn một giá trị notification 32-bit trong TCB, không cần tạo đối tượng riêng.

- Đặc điểm: nhanh và tốn ít RAM nhất trong các cơ chế; dùng được từ ISR; có nhiều chế độ ghi: `eSetBits` (OR thêm cờ), `eIncrement` (cộng dồn), `eSetValueWithOverwrite` (ghi đè), `eSetValueWithoutOverwrite` (chỉ ghi khi giá trị cũ đã được đọc).
- Phù hợp khi ISR gửi một giá trị nhỏ hoặc vài cờ tới một task đã biết trước.
- Hạn chế: chỉ một task nhận; chỉ chứa một giá trị 32-bit; bên gửi không thể chờ khi bên nhận chưa đọc.

Với `eSetValueWithOverwrite`, task notification hoạt động như một mailbox 32-bit dành riêng cho một task.

### 3.5. Stream buffer

Stream buffer truyền một dòng byte liên tục, không có khái niệm ranh giới gói.

- Đặc điểm: truyền theo giá trị. Bên nhận đọc bao nhiêu byte tùy ý, có thể đặt trigger level để bên nhận chỉ thức dậy khi đã có đủ số byte và dùng được từ ISR.
- Phù hợp khi dữ liệu nhận từ UART, dữ liệu audio, mẫu ADC thô.
- Hạn chế: chỉ có một bên gửi và một bên nhận.

Chi tiết xem bài [Stream buffer](#/docs/embedded/freertos/streambuffer).

### 3.6. Message buffer

Message buffer được xây dựng trên stream buffer nhưng giữ ranh giới gói: mỗi lần nhận trả về đúng một gói nguyên vẹn.

- Đặc điểm: mỗi gói được lưu kèm độ dài. Bộ nhớ chỉ dùng đúng kích thước thực tế của từng gói.
- Phù hợp khi: chuỗi lệnh dạng text, frame giao thức có độ dài thay đổi, trong khi dùng queue với phần tử bằng kích thước gói lớn nhất sẽ quá lãng phí RAM.
- Hạn chế: giống stream buffer, chỉ có một bên gửi và một bên nhận.

:::warning Lưu ý
Stream buffer và message buffer giả định chỉ có một bên gửi và một bên nhận. Nếu có nhiều bên gửi hoặc nhiều bên nhận, phải tự bảo vệ thao tác gửi hoặc nhận bằng critical section hoặc mutex hoặc chuyển sang queue.
:::

### 3.7. Biến dùng chung có mutex

Không phải lúc nào cũng cần một cơ chế IPC. Với dữ liệu lớn, được nhiều task đọc thường xuyên nhưng hiếm khi thay đổi và không mang gói tin, một struct dùng chung được bảo vệ bằng mutex là đủ. Nên đóng gói truy cập trong các hàm như `config_get()` và `config_set()` để không task nào truy cập trực tiếp mà quên lấy khóa.

## 4. Ví dụ ứng dụng: data logger

Phần Thiết kế task trong bài [Task](#/docs/embedded/freertos/task-management) đã chia data logger thành 6 task:

| Task | Chức năng | Priority |
|------|-----------|----------|
| `Monitor` | Nuôi watchdog khi mọi task còn hoạt động | 6 |
| `Acq` | Xử lý dữ liệu ADC rung động mỗi khi DMA đầy nửa buffer, tính RMS | 5 |
| `UI` | Vẽ LCD, xử lý nút bấm | 4 |
| `Sensor` | Đọc nhiệt độ, độ ẩm mỗi 1 s | 3 |
| `Storage` | Ghi log vào thẻ SD | 2 |
| `Net` | Gửi dữ liệu lên server qua module Wi-Fi giao tiếp UART | 1 |

Hệ thống có sáu đường truyền dữ liệu:

```
Nguồn              Đường truyền                        Đích
-----------------  ----------------------------------  -------
Ngắt DMA ADC       -- (1) task notification -------->  Acq
Acq, Sensor        -- (2) mailbox ------------------>  UI
Ngắt nút bấm, Acq  -- (3) queue ui_evt_t ----------->  UI
Acq, Sensor        -- (4) queue log_record_t ------->  Storage
Storage            -- (5) queue con trỏ + pool ----->  Net
Ngắt UART Wi-Fi    -- (6) stream buffer ------------>  Net
```

Các đường báo hiệu không mang dữ liệu như trạng thái kết nối mạng hay heartbeat gửi tới `Monitor`, dùng event group và đã được trình bày ở bài [Event group](#/docs/embedded/freertos/event-group) và bài [Task](#/docs/embedded/freertos/task-management).

### 4.1. Ngắt DMA tới Acq: task notification

**Phân tích:** ISR cần báo cho đúng một task (`Acq`) biết nửa nào của buffer ADC vừa đầy. Thông tin cần truyền chỉ là vài cờ.

**Lựa chọn:** task notification với chế độ `eSetBits`.

```c
#define ACQ_HALF_READY   (1u << 0)
#define ACQ_FULL_READY   (1u << 1)

void DMA2_Stream0_IRQHandler(void)
{
    BaseType_t xWoken = pdFALSE;
    uint32_t   evt;

    if (dma_half_transfer_flag()) { dma_clear_half_flag(); evt = ACQ_HALF_READY; }
    else                          { dma_clear_full_flag(); evt = ACQ_FULL_READY; }

    xTaskNotifyFromISR(xAcqTask, evt, eSetBits, &xWoken);
    portYIELD_FROM_ISR(xWoken);
}

static void vAcqTask(void *pvParameters)
{
    uint32_t events;

    for (;;)
    {
        xTaskNotifyWait(0, UINT32_MAX, &events, portMAX_DELAY);

        if (events & ACQ_HALF_READY) process_block(&s_adc_buf[0]);
        if (events & ACQ_FULL_READY) process_block(&s_adc_buf[BLOCK_SIZE]);
    }
}
```

Trong bài Task, `Acq` dùng `ulTaskNotifyTake` kết hợp biến `s_ready_half` do ISR ghi. Cách dùng `eSetBits` ở đây gọn hơn: thông tin nửa nào đầy được gửi kèm thông báo, không cần thêm biến dùng chung giữa ISR và task.

### 4.2. Giá trị đo tới UI: mailbox

**Phân tích:** `UI` hiển thị giá trị rung, nhiệt độ và độ ẩm mới nhất. Nếu `UI` chậm một nhịp, giá trị cũ không còn ý nghĩa.

**Lựa chọn:** mailbox. Tuy nhiên có hai nguồn dữ liệu: `Acq` cập nhật giá trị rung, `Sensor` cập nhật nhiệt độ và độ ẩm. Nếu dùng chung một mailbox chứa cả struct, `xQueueOverwrite` của task này sẽ ghi đè phần dữ liệu của task kia bằng giá trị cũ. Vì vậy mỗi nguồn dùng một mailbox riêng:

```c
typedef struct {
    float    temperature;
    float    humidity;
    uint32_t timestamp;
} env_data_t;

xVibMailbox = xQueueCreate(1, sizeof(float));          /* Acq ghi */
xEnvMailbox = xQueueCreate(1, sizeof(env_data_t));     /* Sensor ghi */

/* Trong Acq, sau khi tính xong RMS */
xQueueOverwrite(xVibMailbox, &rms);

/* Trong UI, mỗi lần vẽ lại màn hình */
float      vib;
env_data_t env;
if (xQueuePeek(xVibMailbox, &vib, 0) == pdTRUE) lcd_show_vib(vib);
if (xQueuePeek(xEnvMailbox, &env, 0) == pdTRUE) lcd_show_env(&env);
```

Mỗi mailbox chỉ có một bên ghi và có thể có nhiều bên đọc. Khi có thêm task cần giá trị mới nhất, task đó chỉ cần gọi `xQueuePeek` mà không phải sửa `Acq` hay `Sensor`.

### 4.3. Nút bấm và cảnh báo tới UI: queue

**Phân tích:** `UI` nhận nhiều loại sự kiện từ nhiều nguồn (ISR nút bấm, task `Acq`), mỗi sự kiện mang theo thông tin (nút nào, mức rung bao nhiêu), và không được bỏ sót sự kiện nào.

**Lựa chọn:** một queue duy nhất, phần tử là struct có trường loại sự kiện. `UI` chỉ cần chờ ở một chỗ.

```c
typedef enum { UI_EVT_BUTTON, UI_EVT_ALARM } ui_evt_type_t;

typedef struct {
    ui_evt_type_t type;
    uint32_t      arg;      /* mã nút bấm hoặc mức rung */
} ui_evt_t;

xUiQueue = xQueueCreate(8, sizeof(ui_evt_t));

/* Trong ISR nút bấm */
BaseType_t xWoken = pdFALSE;
ui_evt_t   evt    = { UI_EVT_BUTTON, BUTTON_OK };
xQueueSendFromISR(xUiQueue, &evt, &xWoken);
portYIELD_FROM_ISR(xWoken);

/* Trong Acq, khi rung vượt ngưỡng: không chờ nếu queue đầy */
ui_evt_t alarm = { UI_EVT_ALARM, (uint32_t)rms_mg };
xQueueSend(xUiQueue, &alarm, 0);

/* Trong UI: chờ sự kiện, tối đa 200 ms rồi vẽ lại màn hình */
ui_evt_t e;
if (xQueueReceive(xUiQueue, &e, pdMS_TO_TICKS(200)) == pdTRUE)
    ui_handle_event(&e);
ui_redraw();
```

### 4.4. Bản ghi log tới Storage: queue

**Phân tích:** mọi bản ghi đều phải được lưu. Có hai bên gửi (`Acq`, `Sensor`). Bản ghi có kích thước cố định và nhỏ.

**Lựa chọn:** queue. Stream buffer và message buffer bị loại vì chỉ hỗ trợ một bên gửi.

```c
typedef struct {
    uint32_t timestamp;
    uint8_t  source;          /* SRC_VIB hoặc SRC_ENV */
    float    value[3];
} log_record_t;               /* 20 byte */

xLogQueue = xQueueCreate(32, sizeof(log_record_t));
```

**Chọn độ dài:** `Storage` có thể bị kẹt tới 200 ms khi ghi thẻ SD. Trong 200 ms đó, `Acq` gửi 4 bản ghi (mỗi 50 ms một bản ghi) và `Sensor` gửi tối đa 1 bản ghi, tức cần ít nhất 5 phần tử. Chọn 32 để dự phòng cho trường hợp thẻ SD chậm bất thường.

**Xử lý khi đầy:** `Acq` có deadline chặt nên không được chờ. Gửi với timeout 0 và đếm số lần thất bại để phát hiện queue quá ngắn:

```c
if (xQueueSend(xLogQueue, &rec, 0) != pdTRUE)
    s_log_dropped++;
```

### 4.5. Storage tới Net: queue chứa con trỏ

**Phân tích:** `Storage` gom các bản ghi thành từng khối 512 byte để ghi thẻ SD, và cũng gửi chính khối đó lên server. Sao chép 512 byte qua queue mỗi lần là lãng phí.

**Lựa chọn:** pool 4 buffer và hai queue chứa con trỏ: `xFreeQueue` chứa các buffer còn trống, `xNetQueue` chứa các buffer chờ gửi.

```c
#define POOL_N    4
#define BUF_SIZE  512

static uint8_t       s_pool[POOL_N][BUF_SIZE];
static QueueHandle_t xFreeQueue;   /* con trỏ tới các buffer còn trống */
static QueueHandle_t xNetQueue;    /* con trỏ tới các buffer chờ gửi */

void pool_init(void)
{
    xFreeQueue = xQueueCreate(POOL_N, sizeof(uint8_t *));
    xNetQueue  = xQueueCreate(POOL_N, sizeof(uint8_t *));

    /* Ban đầu mọi buffer đều trống */
    for (int i = 0; i < POOL_N; i++) {
        uint8_t *p = s_pool[i];
        xQueueSend(xFreeQueue, &p, 0);
    }
}

/* Trong Storage */
uint8_t *buf;
if (xQueueReceive(xFreeQueue, &buf, 0) == pdTRUE) {
    size_t len = pack_records(buf, BUF_SIZE);
    sd_write(buf, len);
    xQueueSend(xNetQueue, &buf, 0);       /* từ đây Storage không truy cập buf nữa */
}

/* Trong Net */
uint8_t *buf;
xQueueReceive(xNetQueue, &buf, portMAX_DELAY);
net_send(buf, BUF_SIZE);
xQueueSend(xFreeQueue, &buf, 0);          /* trả buffer về pool */
```

`xFreeQueue` vừa cho biết còn bao nhiêu buffer trống, vừa cho biết đó là những buffer nào, nên không cần thêm counting semaphore hay mutex để quản lý pool.

**Hành vi khi mất Wi-Fi lâu:** `xNetQueue` đầy dần và `xFreeQueue` cạn. Khi đó `Storage` không lấy được buffer mới. Trong ví dụ trên, `Storage` bỏ qua cả việc ghi khối đó; trong sản phẩm thực tế, nên tách hai việc: luôn ghi thẻ SD bằng một buffer riêng của `Storage`, chỉ phần gửi lên server mới phụ thuộc vào pool.

### 4.6. UART Wi-Fi tới Net: stream buffer

**Phân tích:** module Wi-Fi trả phản hồi qua UART dưới dạng dòng byte liên tục. ISR nhận từng byte, `Net` đọc và phân tích phản hồi. Chỉ có một bên gửi (ISR UART) và một bên nhận (`Net`).

**Lựa chọn:** stream buffer.

```c
static StreamBufferHandle_t xWifiRxStream;
static volatile uint32_t    s_wifi_rx_overflow;

void wifi_uart_init(void)
{
    /* Dung lượng 512 byte, trigger level 1: Net thức dậy ngay khi có byte đầu tiên */
    xWifiRxStream = xStreamBufferCreate(512, 1);
    configASSERT(xWifiRxStream != NULL);
}

void USART2_IRQHandler(void)
{
    BaseType_t xWoken = pdFALSE;

    if (USART2->SR & USART_SR_RXNE) {
        uint8_t b = (uint8_t)USART2->DR;      /* đọc DR đồng thời xóa cờ RXNE */
        if (xStreamBufferSendFromISR(xWifiRxStream, &b, 1, &xWoken) != 1)
            s_wifi_rx_overflow++;             /* buffer đầy, byte bị mất */
    }
    portYIELD_FROM_ISR(xWoken);
}

/* Trong Net: đọc phản hồi của module, tối đa 1 s */
uint8_t chunk[64];
size_t  n = xStreamBufferReceive(xWifiRxStream, chunk, sizeof(chunk),
                                 pdMS_TO_TICKS(1000));
if (n > 0)
    at_parser_feed(chunk, n);
else
    wifi_handle_timeout();
```

**Phương án bị loại:** queue với phần tử 1 byte cũng hoạt động được, nhưng mỗi byte tốn một lần gọi API ở cả hai phía. Với stream buffer, `Net` lấy được nhiều byte trong một lần gọi.

### Tổng kết lựa chọn

| Đường truyền | Cơ chế | Lý do chính |
|--------------|--------|-------------|
| (1) Ngắt DMA tới `Acq` | Task notification (`eSetBits`) | ISR gửi vài cờ tới một task |
| (2) Giá trị đo tới `UI` | Mailbox, mỗi nguồn một mailbox | Chỉ cần giá trị mới nhất |
| (3) Nút bấm, cảnh báo tới `UI` | Queue | Nhiều nguồn, có dữ liệu kèm, không được mất |
| (4) Bản ghi tới `Storage` | Queue | Nhiều bên gửi, không được mất |
| (5) `Storage` tới `Net` | Queue chứa con trỏ + pool | Dữ liệu lớn, tránh sao chép |
| (6) UART Wi-Fi tới `Net` | Stream buffer | Dòng byte, một gửi một nhận |

Kết quả quan trọng nhất của thiết kế này: không có biến toàn cục nào được hai task cùng ghi. Mỗi dữ liệu dùng chung có đúng một bên sở hữu, các bên khác chỉ nhận bản sao hoặc nhận quyền sở hữu buffer qua queue. Nhờ vậy dữ liệu đo đạc không cần bất kỳ mutex nào.

## Tham khảo

https://github.com/FreeRTOS/FreeRTOS-Kernel-Book
