Trên PC, `malloc` và `free` được dùng thoải mái. Trên vi điều khiển, nhiều tiêu chuẩn lập trình nhúng như MISRA C, các quy định cho thiết bị y tế, ô tô... cấm hẳn cấp phát động sau khi hệ thống đã khởi động xong. Nhưng thực tế vẫn có những lúc cần bộ nhớ dộng: gói tin nhận qua mạng, message giữa các task, buffer cho một phiên truyền file.

Cách làm phổ biến trong firmware là khai báo tĩnh một mảng lớn làm vùng nhớ rồi tự cấp phát bên trong mảng đó bằng một thuật toán được chọn phù hợp với bài toán. Toàn bộ bộ nhớ dùng cho cấp phát động có kích thước biết trước lúc biên dịch, hiện rõ trong file map và hành vi của bộ cấp phát nằm hoàn toàn trong tay ta.

Bài này trình bày vì sao `malloc` mặc định không phù hợp rồi đi qua bốn loại custom allocator từ đơn giản tới phức tạp.

## 1. malloc trên STM32 hoạt động thế nào

Trong project STM32CubeIDE, `malloc` là của thư viện newlib. Khi cần thêm bộ nhớ, newlib gọi hàm `_sbrk()` nằm trong file `sysmem.c` do CubeIDE sinh ra. Hàm này nới rộng heap từ cuối vùng `.bss` (symbol `_end`) lên phía trên về phía stack:

```
RAM
0x20000000  +-------------------+
            | .data             |
            | .bss              |
   _end --> +-------------------+
            |       heap        |  malloc lấy bộ nhớ ở đây
            |        |          |
            |        v          |
            |                   |
            |        ^          |
            |        |          |
            |      stack        |
_estack --> +-------------------+
```

`_sbrk` chỉ từ chối khi heap chạm vào vùng dự trữ cho stack (`_Min_Stack_Size` trong linker script). Cách này có nhiều vấn đề với firmware:

- **Phân mảnh.** Sau hàng nghìn lần cấp phát và giải phóng các khối kích thước khác nhau, bộ nhớ trống bị chia thành nhiều mảnh nhỏ nằm rải rác. Tổng bộ nhớ trống còn nhiều nhưng không cấp phát nổi một khối lớn. Thiết bị chạy tốt vài ngày rồi `malloc` bắt đầu trả về `NULL`.
- **Thời gian không xác định.** Thời gian `malloc` chạy phụ thuộc vào trạng thái danh sách khối trống, có thể thay đổi rất nhiều giữa các lần gọi. Không phù hợp cho code thời gian thực.
- **Không an toàn khi đa luồng.** `malloc` của newlib chỉ an toàn khi có các hàm khóa `__malloc_lock`/`__malloc_unlock` phù hợp với RTOS. Gọi `malloc` từ ISR thì luôn không an toàn.
- **Khó kiểm soát.** Heap và stack dùng chung một vùng, tràn stack có thể ghi đè lên heap mà không có dấu hiệu gì.

Bốn allocator sau giải quyết các vấn đề này theo những cách khác nhau. Điểm chung của chúng là một mảng tĩnh làm vùng nhớ:

```c
static uint8_t heap_mem[4096] __attribute__((aligned(8)));
```

Thuộc tính `aligned(8)` đảm bảo vùng nhớ bắt đầu ở địa chỉ chia hết cho 8, đủ cho mọi kiểu dữ liệu trên Cortex-M kể cả `double` và `uint64_t`.

## 2. Linear Allocator

### Ý tưởng

Linear Allocator là bộ cấp phát đơn giản nhất. Giữ một con trỏ đã dùng tới đâu. Mỗi lần cấp phát, trả về vị trí hiện tại rồi đẩy con trỏ lên. Không có hàm giải phóng từng khối, chỉ có thể xóa trắng cả vùng một lần.

![Các bước của Linear Allocator](img/linear-allocator.png)

### Cài đặt

```c
// linear.h
#define ALIGN_UP(x, a)   (((x) + ((a) - 1)) & ~((size_t)(a) - 1))
#define LINEAR_ALIGN     8u

typedef struct {
    uint8_t *base;
    size_t   size;
    size_t   used;
} linear_t;

static inline void linear_init(linear_t *a, void *mem, size_t size)
{
    a->base = mem;
    a->size = size;
    a->used = 0;
}

static inline void *linear_alloc(linear_t *a, size_t n)
{
    size_t off = ALIGN_UP(a->used, LINEAR_ALIGN);  // căn lề vị trí bắt đầu
    if (off > a->size || n > a->size - off) return NULL; // không đủ chỗ
    a->used = off + n;
    return a->base + off;
}

static inline void linear_reset(linear_t *a)
{
    a->used = 0;                                   // giải phóng tất cả cùng lúc
}
```

`ALIGN_UP(x, 8)` làm tròn `x` lên bội số gần nhất của 8, ví dụ 3 thành 8, 18 thành 24. Phép kiểm tra viết dưới dạng `n > a->size - off` thay vì `off + n > a->size` để không bị tràn số khi `n` rất lớn.

Cấp phát chỉ tốn vài lệnh, thời gian luôn cố định và không bao giờ có phân mảnh.

### Khi nào dùng

**Cấp phát một lần lúc khởi động.** Nhiều hệ thống chỉ cấp phát trong giai đoạn khởi tạo (tạo task, queue, buffer driver theo cấu hình đọc từ Flash) và không bao giờ giải phóng. Linear Allocator là lựa chọn hoàn hảo. Đây chính là cách `heap_1.c` của FreeRTOS hoạt động: `pvPortMalloc` chỉ đẩy con trỏ lên, `vPortFree` không làm gì.

**Bộ nhớ tạm cho từng lần xử lý.** Xử lý một lệnh nhận qua UART cần vài buffer tạm có kích thước khác nhau: tách chuỗi, giải mã JSON, chuẩn bị phản hồi. Thay vì giải phóng từng buffer, cấp phát hết từ một Linear Allocator rồi reset nó khi xử lý xong lệnh:

```c
static uint8_t  scratch_mem[2048] __attribute__((aligned(8)));
static linear_t scratch;

void command_handle(const char *line)
{
    linear_reset(&scratch);

    char  **argv  = linear_alloc(&scratch, MAX_ARGS * sizeof(char *));
    char   *copy  = linear_alloc(&scratch, strlen(line) + 1);
    uint8_t *resp = linear_alloc(&scratch, RESP_MAX);
    if (argv == NULL || copy == NULL || resp == NULL) {
        send_error(ERR_NO_MEMORY);
        return;
    }
    // ... xử lý lệnh, không cần free gì cả
}
```

Không có `free` nào để quên, không có memory leak.

## 3. Stack Allocator

### Ý tưởng

Linear Allocator chỉ cho xóa cả vùng. Stack Allocator mở rộng thêm một bước: cho phép giải phóng từng khối, với điều kiện khối cấp phát sau cùng phải được giải phóng trước (LIFO, giống hệt stack của chương trình). Khi giải phóng khối trên cùng, con trỏ `top` chỉ việc lùi về vị trí trước khi khối đó được cấp phát.

Thứ tự LIFO này khớp tự nhiên với cách các hàm gọi lồng nhau: hàm ngoài cấp phát buffer, gọi hàm trong, hàm trong cấp phát rồi giải phóng buffer của nó trước khi trả về, cuối cùng hàm ngoài giải phóng buffer của mình.

![Các bước của Stack Allocator](img/stack-allocator.png)

Để biết phải lùi `top` về đâu, mỗi khối có một header nhỏ đặt ngay trước vùng dữ liệu (ô `H` ở hình trên), ghi lại `top` và `last` trước khi khối đó được cấp phát. Giải phóng một khối chỉ là đọc header của nó rồi khôi phục hai giá trị này.

### Cài đặt

```c
// stack_alloc.h
#define STACK_ALIGN   8u
#define NO_BLOCK      ((size_t)-1)

typedef struct {
    uint8_t *base;
    size_t   size;
    size_t   top;          // vị trí trống đầu tiên
    size_t   last;         // vị trí bắt đầu của khối cấp phát sau cùng
} stack_alloc_t;

typedef struct {
    size_t prev_top;       // top trước khi cấp phát khối này
    size_t prev_last;      // last trước khi cấp phát khối này
} stack_hdr_t;             // 8 byte trên Cortex-M

void stack_init(stack_alloc_t *s, void *mem, size_t size)
{
    s->base = mem;
    s->size = size;
    s->top  = 0;
    s->last = NO_BLOCK;
}

void *stack_alloc(stack_alloc_t *s, size_t n)
{
    // Chừa chỗ cho header, rồi căn lề vị trí bắt đầu của dữ liệu
    size_t start = ALIGN_UP(s->top + sizeof(stack_hdr_t), STACK_ALIGN);
    if (start > s->size || n > s->size - start) {
        return NULL;
    }

    stack_hdr_t *h = (stack_hdr_t *)(s->base + start - sizeof(stack_hdr_t));
    h->prev_top  = s->top;
    h->prev_last = s->last;

    s->top  = start + n;
    s->last = start;
    return s->base + start;
}

void stack_free(stack_alloc_t *s, void *p)
{
    // Chỉ được giải phóng khối cấp phát sau cùng
    assert(s->last != NO_BLOCK && (uint8_t *)p == s->base + s->last);

    stack_hdr_t *h = (stack_hdr_t *)((uint8_t *)p - sizeof(stack_hdr_t));
    s->top  = h->prev_top;
    s->last = h->prev_last;
}
```

Header được đặt **ngay trước** vùng dữ liệu, nên từ con trỏ `p` người dùng trả lại, lùi `sizeof(stack_hdr_t)` byte là tới header. Với Cortex-M, `stack_alloc(10)` trên vùng nhớ trống trả về địa chỉ `base + 8` (8 byte đầu là header) và đẩy `top` lên 18.

Trường `last` giúp `assert` trong `stack_free` bắt được lỗi giải phóng sai thứ tự. Giải phóng một khối không nằm trên cùng sẽ làm `top` lùi về giữa một khối khác vẫn đang được dùng, và lần cấp phát sau sẽ ghi đè lên nó.

### Marker: giải phóng nhiều khối cùng lúc

Thay vì giải phóng từng khối, có thể ghi lại trạng thái hiện tại thành một marker, cấp phát tùy ý rồi quay về mốc đó để giải phóng mọi thứ cấp phát sau nó:

```c
typedef struct {
    size_t top;
    size_t last;
} stack_marker_t;

static inline stack_marker_t stack_mark(const stack_alloc_t *s)
{
    return (stack_marker_t){ s->top, s->last };
}

static inline void stack_rewind(stack_alloc_t *s, stack_marker_t m)
{
    s->top  = m.top;
    s->last = m.last;
}
```

### Ví dụ: buffer tạm cho các hàm lồng nhau

Hàm tạo báo cáo gửi qua UART cần một buffer lớn và bên trong nó gọi hàm định dạng từng cảm biến, mỗi hàm lại cần buffer tạm riêng. Nếu khai báo các buffer này là mảng cục bộ, chúng nằm trên stack của task và dễ làm tràn stack. Dùng Stack Allocator, các buffer nằm trong một vùng nhớ dùng chung có kích thước kiểm soát được:

```c
static uint8_t       work_mem[4096] __attribute__((aligned(8)));
static stack_alloc_t work;         // stack_init(&work, work_mem, sizeof(work_mem)) lúc khởi động

static int sensor_format(const sensor_t *s, char *out, size_t out_len)
{
    int16_t *samples = stack_alloc(&work, 64 * sizeof(int16_t));    // khối cấp phát sau
    if (samples == NULL) {
        return -ENOMEM;
    }
    sensor_read_history(s, samples, 64);
    int n = format_stats(out, out_len, s->name, samples, 64);
    stack_free(&work, samples);                                     // giải phóng trước
    return n;
}

int report_send(void)
{
    char *report = stack_alloc(&work, 1024);                        // khối cấp phát trước
    if (report == NULL) {
        return -ENOMEM;
    }
    size_t len = 0;
    for (size_t i = 0; i < sensor_count; i++) {
        int n = sensor_format(sensors[i], report + len, 1024 - len);
        if (n < 0) {
            stack_free(&work, report);
            return n;
        }
        len += (size_t)n;
    }
    uart_send(report, len);
    stack_free(&work, report);                                      // giải phóng sau
    return 0;
}
```

Thứ tự cấp phát và giải phóng tự động đúng LIFO vì nó đi theo thứ tự gọi hàm. Cấp phát và giải phóng đều chỉ vài lệnh, thời gian cố định, không phân mảnh.

Stack Allocator chỉ dùng được trong một luồng thực thi. Nếu hai task cùng dùng chung, thứ tự cấp phát của chúng xen kẽ nhau và không còn là LIFO. Mỗi task cần Stack Allocator riêng của mình.

## 4. Pool Allocator

### Ý tưởng

Trong firmware, phần lớn đối tượng cấp phát động có cùng kích thước: các gói tin UART cùng một struct, các message trong queue, các node của danh sách. Khi mọi khối có cùng kích thước, bài toán cấp phát trở nên rất đơn giản: chia vùng nhớ thành N khối bằng nhau và theo dõi khối nào còn trống.

Mẹo quan trọng là dùng chính các khối trống để lưu danh sách khối trống. Một khối đang trống thì nội dung của nó không ai dùng, nên ta ghi vào vài byte đầu của nó con trỏ tới khối trống tiếp theo. Danh sách khối trống không tốn thêm byte RAM nào.

```
Vùng nhớ 4 khối, mỗi khối 64 byte, khối 1 đang được dùng:

            khối 0        khối 1        khối 2        khối 3
           +-----------+ +-----------+ +-----------+ +-----------+
free_list->| next      | | đang dùng | | next      | | next=NULL |
           +-----|-----+ +-----------+ +-----|-----+ +-----------+
                 |                       ^   |         ^
                 +-----------------------+   +---------+
```

- **Cấp phát**: lấy khối đầu danh sách, chuyển `free_list` sang khối tiếp theo.
- **Giải phóng**: ghi `free_list` hiện tại vào khối được trả, rồi đặt khối đó làm đầu danh sách.

Cả hai thao tác chỉ vài lệnh, thời gian cố định O(1) và không bao giờ có phân mảnh: khối nào được trả lại cũng dùng được ngay cho lần cấp phát tiếp theo.

### Cài đặt

```c
// pool.h
typedef struct {
    void    *free_list;      // khối trống đầu tiên
    uint8_t *start;          // đầu vùng nhớ, dùng để kiểm tra con trỏ khi free
    uint8_t *end;
    size_t   block_size;
    size_t   free_count;
} pool_t;

void pool_init(pool_t *p, void *mem, size_t block_size, size_t count)
{
    p->block_size = block_size;
    p->start      = mem;
    p->end        = (uint8_t *)mem + block_size * count;
    p->free_list  = NULL;
    p->free_count = count;

    // Nối các khối từ cuối lên đầu, để lần cấp phát đầu tiên trả về khối 0
    uint8_t *b = p->end;
    for (size_t i = 0; i < count; i++) {
        b -= block_size;
        *(void **)b = p->free_list;   // ghi con trỏ "next" vào đầu khối
        p->free_list = b;
    }
}

void *pool_alloc(pool_t *p)
{
    void *b = p->free_list;
    if (b != NULL) {
        p->free_list = *(void **)b;   // đầu danh sách chuyển sang khối kế tiếp
        p->free_count--;
    }
    return b;
}

void pool_free(pool_t *p, void *b)
{
    uint8_t *u = b;
    assert(u >= p->start && u < p->end);                       // con trỏ thuộc pool này
    assert((size_t)(u - p->start) % p->block_size == 0);       // đúng đầu một khối

    *(void **)b  = p->free_list;
    p->free_list = b;
    p->free_count++;
}
```

Hai dòng `assert` trong `pool_free` bắt được lỗi trả nhầm con trỏ vào sai pool, hoặc trả một con trỏ trỏ vào giữa khối, ngay tại chỗ thay vì làm hỏng danh sách khối trống một cách âm thầm.

Mỗi khối phải đủ lớn để chứa một con trỏ (4 byte trên Cortex-M) và được căn lề phù hợp với kiểu dữ liệu sẽ lưu. Một macro dùng `union` và `##` lo cả hai việc:

```c
#define POOL_DEFINE(name, type, count)                              \
    static union { type item; void *next; } name##_storage[count];  \
    static pool_t name
```

`union` có kích thước bằng thành viên lớn nhất và căn lề theo thành viên khắt khe nhất, nên mỗi phần tử của mảng là một khối vừa chứa được `type`, vừa chứa được con trỏ `next`.

### Ví dụ: gói tin từ ISR sang task

Ở bài flexible array member ta dùng `pvPortMalloc` để gửi dữ liệu qua queue FreeRTOS, nhưng `pvPortMalloc` không được gọi trong ISR. Pool Allocator thì có thể, chỉ cần bảo vệ bằng một đoạn tắt ngắt rất ngắn:

```c
typedef struct {
    uint8_t len;
    uint8_t data[63];
} packet_t;

POOL_DEFINE(packet_pool, packet_t, 16);      // 16 gói tin, mỗi gói 64 byte

static QueueHandle_t rx_queue;               // queue chứa con trỏ packet_t *

void packet_pool_init(void)
{
    pool_init(&packet_pool, packet_pool_storage, sizeof(packet_pool_storage[0]), 16);
    rx_queue = xQueueCreate(16, sizeof(packet_t *));
}

static packet_t *packet_alloc(void)
{
    uint32_t primask = __get_PRIMASK();      // lưu trạng thái ngắt hiện tại
    __disable_irq();
    packet_t *pkt = pool_alloc(&packet_pool);
    __set_PRIMASK(primask);                  // khôi phục đúng trạng thái cũ
    return pkt;
}

static void packet_free(packet_t *pkt)
{
    uint32_t primask = __get_PRIMASK();
    __disable_irq();
    pool_free(&packet_pool, pkt);
    __set_PRIMASK(primask);
}
```

Lưu rồi khôi phục `PRIMASK` thay vì gọi thẳng `__enable_irq()` giúp hàm dùng được cả trong ISR lẫn trong đoạn code đang tắt ngắt sẵn, mà không vô tình bật ngắt lên.

```c
// ISR: nhận xong một frame qua UART (ví dụ khi phát hiện IDLE line)
void uart_frame_received(const uint8_t *buf, uint8_t len)
{
    packet_t *pkt = packet_alloc();
    if (pkt == NULL) {
        rx_dropped++;                        // hết khối: bỏ gói, đếm để theo dõi
        return;
    }
    pkt->len = len;
    memcpy(pkt->data, buf, len);

    BaseType_t woken = pdFALSE;
    xQueueSendFromISR(rx_queue, &pkt, &woken);
    portYIELD_FROM_ISR(woken);
}

// Task xử lý
void protocol_task(void *arg)
{
    packet_t *pkt;
    for (;;) {
        xQueueReceive(rx_queue, &pkt, portMAX_DELAY);
        protocol_handle(pkt->data, pkt->len);
        packet_free(pkt);                    // trả khối về pool
    }
}
```

Số gói tin tối đa đang được xử lý cùng lúc là 16, được quyết định lúc biên dịch. Hết khối thì gói tin mới bị bỏ và được đếm lại, hệ thống không bao giờ rơi vào tình trạng hết bộ nhớ một cách khó đoán.

### Nhiều pool cho nhiều kích thước

Khi cần nhiều kích thước khác nhau, tạo vài pool với các cỡ khối khác nhau (ví dụ 32, 128, 512 byte) và chọn pool nhỏ nhất vừa đủ:

```c
void *mem_alloc(size_t n)
{
    if (n <= 32)  return pool_alloc(&pool_32);
    if (n <= 128) return pool_alloc(&pool_128);
    if (n <= 512) return pool_alloc(&pool_512);
    return NULL;
}
```

Lãng phí một phần bộ nhớ (cấp phát 40 byte nhận khối 128 byte), đổi lại vẫn giữ được thời gian cố định và không phân mảnh. Đây là cách nhiều RTOS cung cấp cấp phát động: memory slab trong Zephyr (`k_mem_slab`), block pool trong ThreadX, memory partition trong uC/OS.

## 5. Free List Allocator

### Ý tưởng

Khi kích thước cần cấp phát thật sự tùy ý và không đoán trước được, cần một bộ cấp phát tổng quát. Free List Allocator là cách làm phổ biến nhất và là cách `heap_4.c` của FreeRTOS hoạt động:

- Mỗi khối, dù đang dùng hay đang trống, có một header nhỏ ở đầu ghi kích thước của khối.
- Các khối trống được nối thành một danh sách, sắp xếp theo địa chỉ.
- Cấp phát (first-fit): duyệt danh sách, lấy khối trống đầu tiên đủ lớn. Nếu khối đó lớn hơn nhiều so với cần thì tách làm hai: phần đầu trả cho người dùng, phần còn lại vẫn nằm trong danh sách trống.
- Giải phóng: chèn khối về đúng vị trí theo địa chỉ rồi gộp với khối trống liền kề phía trước và phía sau nếu có.

```
Một khối trong vùng nhớ của Free List Allocator:

+-----------------+---------------------------------+
| header          | vùng dữ liệu trả cho người dùng |
| next | size     |                                 |
+-----------------+---------------------------------+
^                 ^
khối              con trỏ mà freelist_alloc trả về
```

### Cài đặt

```c
// freelist.c
#define HEAP_SIZE   4096u
#define HEAP_ALIGN  8u

typedef struct block_hdr {
    struct block_hdr *next;      // khối trống kế tiếp (chỉ có nghĩa khi khối đang trống)
    size_t            size;      // kích thước cả khối, tính cả header
} block_hdr_t;

#define HDR_SIZE    ALIGN_UP(sizeof(block_hdr_t), HEAP_ALIGN)   // 8 byte trên Cortex-M
#define MIN_BLOCK   (HDR_SIZE + HEAP_ALIGN)                     // khối nhỏ nhất còn đáng tách

static uint8_t      heap_mem[HEAP_SIZE] __attribute__((aligned(HEAP_ALIGN)));
static block_hdr_t *free_list;

void freelist_init(void)
{
    free_list       = (block_hdr_t *)heap_mem;    // ban đầu: một khối trống duy nhất
    free_list->size = HEAP_SIZE;
    free_list->next = NULL;
}
```

Cấp phát:

```c
void *freelist_alloc(size_t n)
{
    if (n == 0 || n > HEAP_SIZE) {
        return NULL;
    }
    size_t need = HDR_SIZE + ALIGN_UP(n, HEAP_ALIGN);

    block_hdr_t **link = &free_list;              // con trỏ tới trường "next" đang trỏ vào b
    for (block_hdr_t *b = free_list; b != NULL; link = &b->next, b = b->next) {
        if (b->size < need) {
            continue;                             // khối này nhỏ quá
        }
        if (b->size - need >= MIN_BLOCK) {
            // Tách: phần sau của khối thành một khối trống mới
            block_hdr_t *rest = (block_hdr_t *)((uint8_t *)b + need);
            rest->size = b->size - need;
            rest->next = b->next;
            *link      = rest;                    // khối mới thay chỗ b trong danh sách
            b->size    = need;
        } else {
            *link = b->next;                      // dùng nguyên khối, gỡ khỏi danh sách
        }
        return (uint8_t *)b + HDR_SIZE;
    }
    return NULL;                                  // không có khối nào đủ lớn
}
```

Biến `link` là con trỏ tới chỗ đang lưu địa chỉ của `b` (có thể là `free_list`, có thể là trường `next` của khối trước). Nhờ đó gỡ hoặc thay `b` khỏi danh sách chỉ cần một phép gán `*link = ...`, không phải xử lý riêng trường hợp `b` là khối đầu tiên.

Giải phóng và gộp khối:

```c
void freelist_free(void *p)
{
    if (p == NULL) {
        return;
    }
    block_hdr_t *b = (block_hdr_t *)((uint8_t *)p - HDR_SIZE);   // lùi về header

    // Tìm vị trí chèn để danh sách vẫn sắp xếp theo địa chỉ
    block_hdr_t *prev = NULL;
    block_hdr_t *cur  = free_list;
    while (cur != NULL && cur < b) {
        prev = cur;
        cur  = cur->next;
    }
    b->next = cur;
    if (prev != NULL) {
        prev->next = b;
    } else {
        free_list = b;
    }

    // Gộp với khối trống ngay phía sau
    if (cur != NULL && (uint8_t *)b + b->size == (uint8_t *)cur) {
        b->size += cur->size;
        b->next  = cur->next;
    }
    // Gộp với khối trống ngay phía trước
    if (prev != NULL && (uint8_t *)prev + prev->size == (uint8_t *)b) {
        prev->size += b->size;
        prev->next  = b->next;
    }
}
```

Hai khối liền kề nhau khi địa chỉ cuối của khối này (`địa chỉ + size`) bằng địa chỉ đầu của khối kia. Vì danh sách được sắp theo địa chỉ, chỉ cần so sánh khối vừa trả với khối ngay trước và ngay sau nó trong danh sách.

```
Trước khi free(B):    [ A trống ][ B đang dùng ][ C trống ][ D đang dùng ]
Sau khi free(B):      [ A + B + C trống, một khối lớn ][ D đang dùng ]
```

Nếu không gộp (như `heap_2.c` cũ của FreeRTOS), các khối trống liền nhau vẫn bị coi là những mảnh nhỏ riêng biệt và heap bị phân mảnh rất nhanh.

### Phân mảnh vẫn có thể xảy ra

Gộp khối chỉ giúp với các khối trống liền kề. Thử cấp phát 16 khối 248 byte (cộng header 8 byte là 256 byte mỗi khối, vừa khít heap 4096 byte), rồi giải phóng xen kẽ các khối chẵn:

```
[ trống ][ dùng ][ trống ][ dùng ][ trống ][ dùng ] ... (16 khối)
  256      256     256      256     256      256
```

Tổng bộ nhớ trống là 2048 byte, nhưng khối trống lớn nhất chỉ có 256 byte. `freelist_alloc(500)` trả về `NULL` dù còn trống một nửa heap. Không thuật toán nào gộp được các khối không liền nhau, vì không thể di chuyển dữ liệu mà con trỏ của chương trình đang trỏ tới.

Đây là lý do firmware chạy lâu dài nên ưu tiên Pool Allocator, và chỉ dùng Free List Allocator cho những đối tượng có kích thước thật sự không đoán trước.

## 6. An toàn khi dùng từ nhiều nơi

Cả bốn allocator ở trên đều không an toàn nếu hai ngữ cảnh gọi cùng lúc. Tùy nơi gọi mà chọn cách bảo vệ:

| Gọi từ | Cách bảo vệ |
|---|---|
| Chỉ vòng lặp chính, không có RTOS | Không cần |
| Nhiều task FreeRTOS, không có ISR | `vTaskSuspendAll()`/`xTaskResumeAll()` hoặc mutex |
| Có cả ISR | Tắt ngắt trong đoạn ngắn (lưu và khôi phục `PRIMASK`) |

Pool Allocator rất phù hợp để dùng chung với ISR vì đoạn tắt ngắt chỉ dài vài lệnh. Free List Allocator phải duyệt danh sách nên thời gian tắt ngắt không cố định, không nên gọi từ ISR.

FreeRTOS dùng `vTaskSuspendAll()` trong `pvPortMalloc`, vì vậy `pvPortMalloc` an toàn giữa các task nhưng không được gọi từ ISR.

## 7. Theo dõi mức sử dụng

Bộ cấp phát tự viết có lợi thế là dễ thêm thống kê. Thông tin quan trọng nhất là mức thấp nhất từng đạt (low water mark) của bộ nhớ trống: nó cho biết lúc căng thẳng nhất hệ thống còn dư bao nhiêu, từ đó chọn kích thước vùng nhớ hợp lý thay vì đoán.

```c
typedef struct {
    // ... các trường như trên
    size_t min_free_count;          // số khối trống thấp nhất từng thấy, pool_init gán bằng count
    size_t alloc_failures;          // số lần cấp phát thất bại
} pool_t;

void *pool_alloc(pool_t *p)
{
    void *b = p->free_list;
    if (b == NULL) {
        p->alloc_failures++;
        return NULL;
    }
    p->free_list = *(void **)b;
    p->free_count--;
    if (p->free_count < p->min_free_count) {
        p->min_free_count = p->free_count;
    }
    return b;
}
```

FreeRTOS cung cấp sẵn `xPortGetFreeHeapSize()` và `xPortGetMinimumEverFreeHeapSize()` cho `heap_4`/`heap_5`, cùng hook `vApplicationMallocFailedHook()` được gọi mỗi khi `pvPortMalloc` thất bại (bật bằng `configUSE_MALLOC_FAILED_HOOK`).

Một lệnh shell `mem` in các con số này (xem bài về section và linker script) giúp theo dõi bộ nhớ của thiết bị đang chạy thật.

## 8. Chọn allocator nào

| | Linear | Stack | Pool | Free List |
|---|---|---|---|---|
| Giải phóng từng khối | Không, chỉ reset cả vùng | Có, theo thứ tự LIFO | Có, thứ tự bất kỳ | Có, thứ tự bất kỳ |
| Kích thước khối | Tùy ý | Tùy ý | Cố định | Tùy ý |
| Thời gian cấp phát | Cố định | Cố định | Cố định | Phụ thuộc số khối trống |
| Phân mảnh | Không | Không | Không | Có thể |
| Bộ nhớ phụ mỗi khối | 0 | Header 8 byte | 0 | Header 8 byte |
| Dùng từ ISR | Được (có bảo vệ) | Không nên | Được (có bảo vệ) | Không nên |
| Ví dụ thực tế | FreeRTOS `heap_1` | | Zephyr `k_mem_slab` | FreeRTOS `heap_4`, `heap_5` |

Một firmware thực tế thường kết hợp nhiều loại: Linear Allocator cho mọi thứ tạo lúc khởi động, Stack Allocator cho buffer tạm trong một luồng xử lý, Pool Allocator cho các đối tượng cùng loại được tạo và hủy liên tục (gói tin, message, sự kiện), và một Free List Allocator nhỏ cho số ít trường hợp còn lại.

`heap_5.c` của FreeRTOS là `heap_4` mở rộng để quản lý nhiều vùng nhớ không liền nhau, ví dụ cả RAM chính lẫn CCM của STM32F4 hoặc SDRAM ngoài. Các vùng được khai báo bằng `vPortDefineHeapRegions()` trước khi tạo task đầu tiên.
