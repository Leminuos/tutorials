Dữ liệu trong hệ thống nhúng rất hay có dạng header cố định + phần dữ liệu dài thay đổi: frame UART gồm mã lệnh, độ dài rồi tới payload; gói tin mạng có header rồi tới nội dung; một mẫu ADC gồm thông tin kênh rồi tới N mẫu. Câu hỏi là khai báo struct cho loại dữ liệu này thế nào để vừa không lãng phí bộ nhớ, vừa giữ header và dữ liệu nằm liền nhau.

C99 có sẵn câu trả lời: **flexible array member** (FAM), một mảng không khai báo kích thước đặt ở cuối struct.

## 1. Hai cách làm quen thuộc và nhược điểm

**Cách 1: mảng kích thước tối đa**

```c
#define MAX_PAYLOAD 256

typedef struct {
    uint8_t  cmd;
    uint16_t len;
    uint8_t  data[MAX_PAYLOAD];
} message_t;
```

Đơn giản nhưng một tin nhắn 4 byte vẫn chiếm hơn 256 byte. Hàng đợi 16 tin nhắn tốn hơn 4 KB RAM, trong khi phần lớn tin nhắn chỉ vài byte. Và khi có một tin nhắn cần 300 byte thì phải sửa `MAX_PAYLOAD` cho tất cả.

**Cách 2: con trỏ tới vùng dữ liệu riêng**

```c
typedef struct {
    uint8_t  cmd;
    uint16_t len;
    uint8_t *data;
} message_t;

message_t *msg = malloc(sizeof(*msg));
msg->data = malloc(len);
```

Tiết kiệm bộ nhớ nhưng mỗi tin nhắn cần hai lần cấp phát và hai lần giải phóng. Header và dữ liệu nằm ở hai nơi khác nhau nên không thể gửi cả tin nhắn bằng một lần `memcpy`, một lần DMA hay một lời gọi `HAL_UART_Transmit`. Ngoài ra con trỏ `data` tốn thêm 4 byte mỗi tin nhắn.

## 2. Flexible array member

```c
typedef struct {
    uint8_t  cmd;
    uint16_t len;
    uint8_t  data[];      // flexible array member
} message_t;
```

`data[]` là mảng không có kích thước. Nó không chiếm byte nào trong `sizeof(message_t)` mà chỉ đánh dấu vị trí bắt đầu của phần dữ liệu ngay sau header. Kích thước thật được quyết định lúc cấp phát:

```c
message_t *msg = malloc(sizeof(message_t) + len);
msg->cmd = 0x10;
msg->len = len;
memcpy(msg->data, src, len);

free(msg);
```

```
malloc(sizeof(message_t) + len)
+-----+-----+-----------+----------------------------------+
| cmd | pad |    len    | data[0] data[1] ... data[len-1]  |
+-----+-----+-----------+----------------------------------+
<-- sizeof(message_t)=4 --><----------- len byte ----------->
```

Các quy tắc của FAM:

- Chỉ được là thành viên cuối cùng của struct.
- Struct phải có ít nhất một thành viên khác trước nó.
- `sizeof` của struct không tính FAM.
- Struct chứa FAM không được làm phần tử của mảng, cũng không được làm thành viên của struct khác (GCC cho phép như phần mở rộng nhưng không nên dùng).

Khi phần tử của FAM lớn hơn 1 byte, nhớ nhân với kích thước phần tử:

```c
typedef struct {
    uint8_t  channel;
    uint16_t count;
    int16_t  samples[];
} sample_batch_t;

sample_batch_t *b = malloc(sizeof(*b) + n * sizeof(b->samples[0]));
```

Viết `sizeof(b->samples[0])` thay vì `sizeof(int16_t)` để công thức vẫn đúng nếu sau này đổi kiểu mẫu sang `int32_t`.

## 3. Ví dụ STM32 + FreeRTOS: truyền mẻ dữ liệu dài thay đổi qua queue

Task lấy mẫu thu được số mẫu khác nhau mỗi lần, cần gửi sang task xử lý. Queue của FreeRTOS sao chép từng phần tử theo kích thước cố định nên thay vì đưa cả dữ liệu vào queue, ta cấp phát một `sample_batch_t` có FAM rồi chỉ gửi con trỏ qua queue:

```c
// sampler.c
#define MAX_SAMPLES 512

static QueueHandle_t batch_queue;

void sampler_task(void *arg)
{
    static int16_t buf[MAX_SAMPLES];

    for (;;) {
        uint16_t n = acquire_samples(buf, MAX_SAMPLES);
        if (n == 0) {
            continue;
        }

        sample_batch_t *b = pvPortMalloc(sizeof(*b) + n * sizeof(b->samples[0]));
        if (b == NULL) continue;
        b->channel = 1;
        b->count   = n;
        memcpy(b->samples, buf, n * sizeof(b->samples[0]));

        if (xQueueSend(batch_queue, &b, pdMS_TO_TICKS(10)) != pdPASS) {
            vPortFree(b);                                 // queue đầy: tự giải phóng
        }
    }
}
```

```c
// processor.c
void processor_task(void *arg)
{
    sample_batch_t *b;

    for (;;) {
        xQueueReceive(batch_queue, &b, portMAX_DELAY);

        int32_t sum = 0;
        for (uint16_t i = 0; i < b->count; i++) {
            sum += b->samples[i];
        }
        LOG_I("ch%u: %u samples, avg %ld", b->channel, b->count, (long)(sum / b->count));

        vPortFree(b);     // bên nhận chịu trách nhiệm giải phóng
    }
}
```

Mỗi mẻ chỉ một lần `pvPortMalloc` và một lần `vPortFree`, chiếm đúng số byte cần thiết. Queue chỉ chứa 8 con trỏ (32 byte) thay vì 8 mẻ kích thước tối đa (hơn 8 KB).

## 4. Ví dụ STM32: dựng frame UART không cần malloc

Giao thức UART đơn giản: byte đầu `0xAA`, mã lệnh, độ dài, payload, cuối cùng là 1 byte checksum.

```c
// protocol.h
#define FRAME_SOF        0xAA
#define FRAME_MAX_SIZE   64

typedef struct __attribute__((packed)) {
    uint8_t sof;
    uint8_t cmd;
    uint8_t len;
    uint8_t payload[];     // len byte payload, theo sau là 1 byte checksum
} frame_t;
```

Với firmware không dùng heap, ta dành một vùng đệm tĩnh và đặt struct lên đó. Dùng `union` để vùng đệm luôn có căn lề phù hợp với `frame_t`:

```c
// protocol.c
static union {
    frame_t frame;
    uint8_t raw[FRAME_MAX_SIZE];
} tx;

static uint8_t checksum(const uint8_t *p, size_t n)
{
    uint8_t sum = 0;
    while (n--) {
        sum += *p++;
    }
    return (uint8_t)(~sum + 1);
}

int protocol_send(uint8_t cmd, const uint8_t *data, uint8_t len)
{
    size_t total = sizeof(frame_t) + len + 1;          // header + payload + checksum
    if (total > sizeof(tx.raw)) {
        return -1;
    }

    tx.frame.sof = FRAME_SOF;
    tx.frame.cmd = cmd;
    tx.frame.len = len;
    memcpy(tx.frame.payload, data, len);
    tx.frame.payload[len] = checksum(tx.raw, sizeof(frame_t) + len);

    return HAL_UART_Transmit(&huart2, tx.raw, total, 100) == HAL_OK ? 0 : -1;
}
```

Phía nhận làm ngược lại: dữ liệu được DMA đổ vào một mảng byte, ta nhìn mảng đó qua `frame_t` để đọc các trường, nhưng phải kiểm tra độ dài trước khi tin vào trường `len`:

```c
void protocol_on_rx(const uint8_t *buf, size_t n)
{
    if (n < sizeof(frame_t) + 1) return;

    const frame_t *f = (const frame_t *)buf;
    if (f->sof != FRAME_SOF || n < sizeof(frame_t) + f->len + 1) return;
    if (checksum(buf, sizeof(frame_t) + f->len) != f->payload[f->len]) return;

    handle_command(f->cmd, f->payload, f->len);
}
```

Struct dùng `packed` nên không có byte đệm và vì mọi trường đều là `uint8_t` nên việc ép `buf` sang `const frame_t *` không gặp vấn đề căn lề. Nếu header có trường nhiều byte (`uint16_t`, `uint32_t`), hãy cẩn thận với endianness giữa hai đầu.

## 5. sizeof hay offsetof?

Trong struct có FAM, `sizeof` có thể lớn hơn vị trí bắt đầu của FAM do compiler thêm byte đệm ở cuối để struct có căn lề đúng:

```c
typedef struct {
    uint32_t id;
    uint8_t  len;
    uint8_t  data[];
} pkt_t;

printf("%zu %zu\n", sizeof(pkt_t), offsetof(pkt_t, data));   // in ra: 8 5
```

`data` bắt đầu ở byte thứ 5, nhưng `sizeof(pkt_t)` là 8 vì có 3 byte đệm để struct căn theo 4 byte của `id`. Phần `data[0..2]` nằm đè lên 3 byte đệm này.

- Khi cấp phát: `sizeof(pkt_t) + n` an toàn, chỉ dư tối đa vài byte.
- Khi tính số byte thật sự để gửi đi hoặc ghi xuống Flash: dùng `offsetof(pkt_t, data) + n`. Dùng `sizeof` sẽ gửi thừa 3 byte cuối không thuộc dữ liệu, bên nhận tính sai độ dài.

Struct `packed` không có byte đệm nên hai giá trị luôn bằng nhau như ví dụ `frame_t` ở trên.

## 6. FAM khác gì data[0] và data[1]

Trước C99, người ta dùng một mẹo gọi là struct hack: khai báo mảng 1 phần tử ở cuối rồi cố tình truy cập vượt ra ngoài.

```c
struct old_style {
    uint16_t len;
    uint8_t  data[1];      // "struct hack" thời C89
};

struct gnu_style {
    uint16_t len;
    uint8_t  data[0];      // mảng độ dài 0: phần mở rộng của GCC
};
```

Cả hai đều có vấn đề. `data[1]` khiến `sizeof` tính thừa một phần tử và về mặt chuẩn, truy cập `data[1]` trở đi là hành vi không xác định: compiler hiện đại và các công cụ kiểm tra như `-fsanitize=bounds` hay `_FORTIFY_SOURCE` coi mảng có đúng 1 phần tử và có thể báo lỗi hoặc tối ưu sai. `data[0]` không thuộc chuẩn C. Ta vẫn sẽ gặp cả hai trong code và thư viện cũ, nhưng code mới nên dùng `data[]`.
