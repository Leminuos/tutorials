## Khái niệm cơ bản

Giống như công việc thường ngày của chúng ta, vi điều khiển thực thi những nhiệm vụ riêng của nó, trong RTOS, các công việc đó gọi là task. Như vậy, đối với vi điều khiển, task là một tập hợp các câu lệnh, được lưu trong bộ nhớ vi điều khiển, để thực hiện một nhiệm vụ nào đó.

Giả sử có 3 task:
- Task 1: Nháy LED với chu kỳ 1s.
- Task 2: Đọc giá trị cảm biến và cảnh báo khi cần.
- Task 3: Đọc nút bấm để thay đổi chu kỳ nháy led.

Với chương trình bình thường, ta chạy lần lượt các task trong một vòng `while(1)` được gọi là Super Loop, và có thể dùng ngắt khi cần.

![Super loop](img/multi-task.png)

Còn đối với RTOS, các task này sẽ cần được thực hiện gần như "song song". Vì vậy, mỗi task cần có một "chương trình riêng", ở đây là một function để thực hiện chức năng của chúng. Việc thực hiện đa task trên cùng một chương trình vi điều khiển gọi là multi-task.

![alt text](img/super-loop.png)

:::warning Kết luận
Task là một hàm thực thi một công việc và nó có phần khởi tạo và loop riêng bên trong nó.
:::

Mỗi task được cấp phát bộ nhớ ở phân vùng heap trong memory và chia làm hai phần:
- Task Control blocked hay TCB: đây là nơi lưu thông tin và context của một task như: tên task, mức ưu tiên, context của stack,...
- Stack: Một stack riêng của từng stack và sử dụng một con trỏ ngăn xếp là PSP.

![Task allocate](img/task-allocate.png)

## Trạng thái của task

Trước đây, ta chỉ đơn giản chia trạng thái của một task thành hai loại: running và not running.

Trạng thái not running có thể được chia nhỏ hơn nữa:
- Trạng thái ready
- Trạng thái blocked
- Trạng thái suspended

Sơ đồ state machine các trạng thái của task như sau:

![Task state machine](img/task-state-machine.png)

Tuy nhiên, tại một thời điểm, chỉ có một task ở trạng thái running chạy trên CPU.

### Trạng thái ready

Task này đã sẵn sàng và có thể được chạy bất cứ lúc nào.

Nhiểu task có thể ở trạng thái ready cùng một lúc. Lúc này, bộ lập lịch sẽ là đứa chọn task ở trạng thái ready nào được phép chạy.

### Trạng thái blocked

Trong các sản phẩm thực tế, ta không nên để một task chạy liên tục mà thay vào đó, ta sử dụng phương pháp event driven để thực thi nó:
- Một task phải chờ một sự kiện nhất định trước khi nó có thể được thực thi.
- Nó không tiêu tốn tài nguyên CPU trong khi chờ đợi các sự kiện.
- Trong khi chờ đợi một sự kiện, task sẽ ở trạng thái blocked.

Một task ở trạng thái blocked có thể chờ hai loại sự kiện:
- Các sự kiện liên quan đến thời gian
  - Khi gọi hàm `vTaskDelay`,...
- Sự kiện đồng bộ: Sự kiện này được tạo ra bởi một task khác hoặc một ISR.
  - Ví dụ 1: Task A chờ task B gửi dữ liệu cho nó.
  - Ví dụ 2: Task A chờ người dùng nhấn phím.

### Trạng thái suspended

Trong FreeRTOS, các task có thể chuyển sang trạng thái suspended, cách duy nhất là thông qua hàm `vTaskSuspend`. Prototype của hàm như sau:

```c
void vTaskSuspend( TaskHandle_t xTaskToSuspend );
```

Tham số `xTaskToSuspend` biểu thị task cần suspended; nếu nó là NULL, điều đó có nghĩa là task đang tự suspended.

Để thoát khỏi trạng thái suspended, chỉ task khác hoặc ISR mới có thể thực hiện được:
- Task khác: `vTaskResume`
- ISR: `xTaskResumeFromISR`

## Tick

Con người có nhịp tim, và khoảng thời gian giữa các nhịp tim về cơ bản là không đổi.

RTOS cũng có cơ chế nhịp tim, sử dụng systick timer để tạo ra các ngắt theo các khoảng thời gian cố định. Điều này được gọi là một "tick", ví dụ, ngắt tick xảy ra cứ sau 10ms.

Như hình ảnh bên dưới cho thấy:
- Giả sử các ngắt tick xảy ra tại các thời điểm t1, t2 và t3.
- Khoảng thời gian giữa hai lần gián đoạn được gọi là một time slice.
- Độ dài của time slice được xác định bởi `configTICK_RATE_HZ`. Giả sử `configTICK_RATE_HZ` là 100, thì độ dài time slice là 10ms.

![Time tick](img/time-tick.png)

Làm thế nào để chuyển đổi giữa các task có cùng mức độ ưu tiên? Vui lòng xem hình ảnh bên dưới:
- Task 2 được thực hiện từ t1 đến t2.
- Một ngắt tick xảy ra tại thời điểm t2, và hàm xử lý ngắt tick được gọi:
  - Chọn task tiếp theo để thực hiện.
  - Sau khi ISR được thực thi, hãy chuyển sang task mới: Task 1
- Task 1 được thực hiện từ t2 đến t3.

![Tick interrupts](img/tick-interrupts.png)

Ta có thể sử dụng các tick này để đo thời gian, ví dụ:

```c
vTaskDelay(2);  // Chờ 2 tick，Giả sử configTICK_RATE_HZ=100 -> tick=10ms -> chờ 20ms

// Sử dụng macro pdMS_TO_TICKS để chuyển ms sang tick
vTaskDelay(pdMS_TO_TICKS(100));	 // Chờ 100ms
```

:::warning Lưu ý
Delay dựa trên tick không chính xác. Ví dụ, nếu `vTaskDelay(2)` dự định delay 2 tick, nó có thể trả về sau hơn 1 tick.
:::

Như hình ảnh bên dưới cho thấy:

![Task delay](img/task-delay.png)

Khi sử dụng hàm `vTaskDelay`, nên sử dụng ms làm đơn vị và dùng macro `pdMS_TO_TICKS` để chuyển đổi ms sang tick.

## Hàm delay

Có hai hàm delay:
- `vTaskDelay`: Chờ ít nhất một số lượng ngắt tick trước khi sẵn sàng.
- `vTaskDelayUntil`: Chờ đến thời gian tuyệt đối được chỉ định trước khi sẵn sàng.

Nguyên mẫu của hai hàm này như sau:

```c
void vTaskDelay( const TickType_t xTicksToDelay );

/* pxPreviousWakeTime: Thời điểm wake cuối cùng
 * Thời điểm kế tiếp: pxPreviousWakeTime + xTimeIncrement
 * Đơn vị: Tick
 */
BaseType_t xTaskDelayUntil( TickType_t * const pxPreviousWakeTime,
                            const TickType_t xTimeIncrement );
```

Sơ đồ sau đây minh họa điều này:

![Delay functions](img/delay-functions.png)

Sử dụng `vTaskDelay` hoặc `xTaskDelayUntil` để cho bộ lập lịch biết rằng task này đang rảnh trong khoảng thời gian này và từ đó nó có thể trao quyền điều khiển cho các task có mức ưu tiên thấp hơn trong khoảng thời gian đó.

## Task idle

Task idle được tạo ra bởi bộ lập lịch trong hàm `vTaskStartScheduler` để đảm bảo trong một thời điểm luôn có một task đang chạy, nghĩa là khi các task khác vào trạng thái blocked hoặc suspended. Đặc điểm của nó:
- Task idle sẽ có mức ưu tiên thấp nhất - 0.
- Task idle có nhiệm vụ giải phóng bộ nhớ khi có một task bị xóa.

Task idle có độ ưu tiên là 0, điều này có nghĩa là khi task của người dùng sẵn sàng, task idle sẽ ngay lập tức nhường tài nguyên để cho phép task của người dùng đó chạy. Trong trường hợp này, chúng ta nói rằng task của người dùng đã "chiếm quyền" task nhàn rỗi, điều này được thực hiện bởi bộ lập lịch.

Ngoài ra, ta có thể thêm một hàm hook cho task idle, hàm này sẽ được gọi một lần mỗi khi vòng lặp task idle thực thi. Hàm hook này có các chức năng sau:
- Thực thi các chức năng background có mức độ ưu tiên thấp cần được chạy liên tục.
- Đo thời gian idle của hệ thống: Các task idle có thể được thực thi nếu tất cả các task ưu tiên cao đã nhường quyền, vì vậy việc đo thời gian task idle chiếm dụng có thể được sử dụng để tính toán mức độ sử dụng bộ xử lý.
- Đưa CPU vào trạng thái low power. Nếu các task idle vẫn có thể thực hiện được, điều đó có nghĩa là không có việc gì quan trọng cần làm, vì vậy ta có thể đưa nó vào chế độ low power.

![Task idle hook](img/task-idle-hook.png)

Những điểm hạn chế của hàm hook đối với các task idle:
- Nó không thể khiến một task đang ở trạng thái ready chuyển sang trạng thái blocked hoặc suspended.
- Nếu sử dụng nó với `vTaskDelete` để xóa các task, thì hàm hook cần phải được xử lý rất hiệu quả. Nếu task idle bị kẹt trong hàm hook, nó sẽ không thể giải phóng bộ nhớ.

## Tạo và xoá task

### Task trong FreeRTOS

Trong FreeRTOS, một task là một hàm có prototype như sau:

```c
void ATaskFunction( void *pvParameters )
```

Điều quan trọng cần lưu ý là:
- Hàm này không có giá trị trả về.
- Cùng một hàm có thể được sử dụng để tạo ra nhiều task, nói cách khác, nhiều task có thể chạy cùng một hàm. Tuy nhiên, sẽ có sự khác biệt như sau:
  - Mỗi task có stack riêng
    - Các biến cục bộ của task A được lưu trên stack của task A và các biến cục bộ của task B được lưu trên stack của task B.
    - Các biến cục bộ cho các task khác nhau có bản sao riêng của nó.
  - Tham số `pvParameters` truyền vào mỗi task.
- Nếu hàm có sử dụng biến toàn cục hoặc biến static thì cần phải tránh race condition xảy ra.

Đây là một ví dụ:

```c
void ATaskFunction( void *pvParameters )
{
    int32_t lVariableExample = 0;

    for( ;; )
    {
        /* Do something */
    }

    /* Nếu thoát khỏi vòng lặp, sử dụng vTaskDelete để xoá chính nó.
     * NULL: cho biết xoá chính nó.
     */
    vTaskDelete( NULL );
    
    /* Đến đây, chương trình sẽ không thực thi. Nếu thực thi thì sẽ có lỗi. */
}
```

### Tạo task

Các hàm được sử dụng để tạo task như sau:

```c
BaseType_t xTaskCreate( TaskFunction_t pxTaskCode,
                        const char * const pcName,
                        const configSTACK_DEPTH_TYPE usStackDepth,
                        void * const pvParameters,
                        UBaseType_t uxPriority,
                        TaskHandle_t * const pxCreatedTask );
```

Mô tả tham số:

| Tham số | Mô tả |
| ------- | ----- |
| `pxTaskCode` | Con trỏ hàm |
| `pcName` | Tên của task, được dùng để debug. <br> Độ dài tối đa là: `configMAX_TASK_NAME_LEN`. |
| `usStackDepth` | Mỗi task có stack riêng và kích thước của stack được chỉ định theo tham số này. <br> Đơn vị là word (4 byte), ví dụ truyền vào 100 có nghĩa là kích thước stack là 100 word, tương ứng với 100 byte. <br> Giá trị tối đa là giá trị tối đa của kiểu dữ liệu `uint16_t`. |
| `pvParameters` | Con trỏ tới tham số cần truyền vào task khi được gọi. |
| `uxPriority` | Độ ưu tiên, giá trị càng nhỏ thì độ ưu tiên càng thấp. <br> Phạm vị: 0 đến `configMAX_PRIORITIES – 1`. <br> Nếu giá trị truyền vào quá lớn, `xTaskCreate` sẽ tự điều chỉnh thành `(configMAX_PRIORITIES – 1)`. |
| `pxCreatedTask` | Tham số này lưu kết quả của hàm `xTaskCreate` hay còn gọi là task handle. <br> Ta có thể thông qua task handle này để thao tác với task, chẳng hạn như thay độ ưu tiên. <br> Truyền NULl nếu không muốn sử dụng tham số này. |
| Giá trị trả về | Thành công: `pdPass`. <br> Thất bại: `errCOULD_NOT_ALLOCATE_REQUIRED_MEMORY` (Không đủ bộ nhớ). |

Quá trình hoạt động của hàm `xTaskCreate`:
- Cấp phát TCB và stack, cấp phát cái nào trước tuỳ thuộc vào kiến trúc **stack grow up** hay **stack grow down**.
- Nếu không cấp phát thành công thì trả về -1.
- Tìm địa chỉ Top of Stack.
- Lưu task name, độ ưu tiên vào TCB.
- Lưu con trỏ tới PCB vào `xStateListItem` và `xEventListItem`.
- Lưu độ ưu tiên vào `xEventListItem`.
- Mô phỏng các thanh ghi trong stack frame: R0 -> R12, PC, LR, XPSR.
- Lưu địa chỉ Top of Stack vào TCB.
- Trả về con trỏ tới TCB thông qua `pxCreatedTask`.
- Disable interrupt.
- Nếu không có task nào khác thì đặt new task làm current task. Ngược lại, nếu có task khác và scheduler chưa chạy thì nó sẽ lấy task có độ ưu tiên cao giữa new task và current task. (current task là task sẽ được running).
- Add new task vào cuối danh sách liên kết ready list.
- Enable interrupt.
- Nếu khởi tạo thành công trả về -1.

### Ví dụ 1: tạo hai task dùng chung một hàm

Ta tạo hai task sử dụng cùng một hàm như được hiển thị trong đoạn mã bên dưới:

```c
void vTaskFunction( void *pvParameters )
{
    const char *pcTaskText = pvParameters;
    volatile uint32_t ul;

    for( ;; )
    {
        printf(pcTaskText);
        
        for( ul = 0; ul < mainDELAY_LOOP_COUNT; ul++ )
        {
        }
    }
}
```

Tham số `pcTaskText` trong đoạn mã trên đến từ đâu? Chúng được truyền vào khi task được tạo như sau:

```c
static const char *pcTextForTask1 = "T1 run\r\n";
static const char *pcTextForTask2 = "T2 run\r\n";

int main( void )
{
    prvSetupHardware();

    xTaskCreate(vTaskFunction, "Task 1", 1000, (void *)pcTextForTask1, 1, NULL);
    xTaskCreate(vTaskFunction, "Task 2", 1000, (void *)pcTextForTask2, 1, NULL);

    /* Khởi động bộ lập lịch */
    vTaskStartScheduler();

    /* Nếu chương trình đến đây thì có nghĩa là lỗi, thường là thiếu bộ nhớ */
    return 0;
}
```

Kết quả như sau:

![Log example create task](img/log-example-create-task.png)

### Xoá task

Hàm dùng để xóa một task như sau:

```c
void vTaskDelete( TaskHandle_t xTaskToDelete );
```

Mô tả tham số:

| Tham số | Mô tả |
| ------- | ----- |
| `xTaskToDelete` | Đây là task handle, có thể lấy được khi tạo task bằng hàm `xTaskCreate`. <br> Giá trị `NULL` cũng có thể truyền vào để cho biết xoá chính task đó. |

`vTaskDelete` sẽ không xóa đi vùng nhớ trong heap của task ngay lập tức mà chỉ đánh dấu là task đó đã được xóa.

Vậy có thể xóa vùng nhớ này trong heap khi task đã được xóa không? Câu trả lời ở IdleTask.

### Ví dụ 2: Xoá task

Ta cần làm những việc sau:
- Tạo task 1: Trong vòng lặp chính của task 1, tạo task 2, sau đó delay trong một khoảng thời gian.
- Task 2: In một câu, sau đó tự xoá chính mình đi.

Mã cho task 1 như sau:

```c
void vTask1( void *pvParameters )
{
    const TickType_t xDelay100ms = pdMS_TO_TICKS( 100UL );		
    BaseType_t ret;

    for( ;; )
    {
        printf("Task1 is running\r\n");
        
        ret = xTaskCreate( vTask2, "Task 2", 1000, NULL, 2, &xTask2Handle );
        if (ret != pdPASS)
            printf("Create Task2 Failed\r\n");
        
        vTaskDelay( xDelay100ms );
    }
}
```

Mã cho task 2 như sau:

```c
void vTask2( void *pvParameters )
{
    printf("Task2 is running and about to delete itself\r\n");

    vTaskDelete(xTask2Handle);
}
```

Đoạn mã cho hàm main như sau:

```c
int main( void )
{
    prvSetupHardware();

    xTaskCreate(vTask1, "Task 1", 1000, NULL, 1, NULL);

    /* Khởi động bộ lập lịch */
    vTaskStartScheduler();

    /* Nếu chương trình đến đây thì có nghĩa là lỗi, thường là thiếu bộ nhớ */
    return 0;
}
```

Kết quả như sau:

![Log example delete task](img/log-example-delete-task.png)

Sơ đồ thực thi nhiệm vụ:
- Hàm main tạo ra task 1 có độ ưu tiên là 1. Khi task 1 chạy, nó sẽ tạo ra task 2 có độ ưu tiên là 2.
- Task 2 có độ ưu tiên cao nhất và sẽ được thực hiện ngay lập tức.
- Sau khi in xong một câu, Task 2 tự xóa chính nó.
- Sau khi task 2 bị xóa thì task 1 sẽ có độ ưu tiên cao nhất, được phép tiếp tục chạy. Sau đó, nó `vTaskDelay()` chuyển sang trạng thái blocked.
- Trong khoảng thời gian task 1 delay, thì task Idle sẽ được thực thi: nó giải phóng bộ nhớ (TCB, ngăn xếp) của task 2.
- Khi hết thời gian delay, Task 1 trở thành task ưu tiên cao nhất và tiếp tục được thực thi.
- Và cứ thế tiếp diễn.

![Image example delete task](img/img-example-delete-task.png)

Ở task 1, nếu `vTaskDelay` không được gọi thì task Idle sẽ không có được thực thi và sẽ không thể giải phóng bộ nhớ đã được cấp phát khi Task 2 được tạo.

Lúc này, task 1 sẽ liên tục tạo các task khác và tiêu tốn bộ nhớ, cuối cùng dẫn đến hết bộ nhớ và không thể tạo ra các task mới nữa.

Hiện tượng này có thể diễn ra như sau:

![Error example delete task](img/err-example-delete-tasl.png)

## Thiết kế task

Các phần trên đã giải thích task là gì và hoạt động ra sao. Khi bắt tay vào một dự án thật, câu hỏi tiếp theo là: **công việc nào cần task riêng, chia task theo nguyên tắc nào, priority và stack size bao nhiêu?**

Người mới dùng RTOS thường tạo task cho mọi thứ: mỗi cảm biến một task, mỗi ngoại vi một task. Cách này nhìn thì gọn nhưng nhanh chóng dẫn tới thiếu RAM, nhiều chỗ phải đồng bộ và khó debug. Phần này đi qua từng câu hỏi trên một ví dụ cụ thể.

### Ví dụ: data logger

Một data logger gắn trên động cơ trong nhà máy, chạy trên STM32F4 với FreeRTOS. Thiết bị cần làm các việc sau:

| # | Công việc | Khi nào chạy | Yêu cầu thời gian |
|---|-----------|--------------|-------------------|
| 1 | Lấy mẫu ADC đo độ rung bằng DMA, tính giá trị RMS mỗi block 500 mẫu | Ngắt DMA báo đầy nửa buffer | Phải xử lý xong trong 50 ms, trước khi DMA ghi đè |
| 2 | Đọc cảm biến nhiệt độ, độ ẩm qua I2C | Mỗi 1 s | Trễ vài trăm ms không sao |
| 3 | Quy đổi đơn vị, tính trung bình trượt | Sau mỗi lần đọc cảm biến | Chỉ là tính toán |
| 4 | Hiển thị lên LCD, đọc 3 nút bấm | Mỗi 200 ms và khi nhấn nút | Người dùng thấy chậm nếu trên 200-300 ms |
| 5 | Ghi log vào thẻ SD | Mỗi 10 s | Mỗi lần ghi mất 10-200 ms, không đoán trước được |
| 6 | Gửi dữ liệu lên server qua module Wi-Fi | Mỗi 60 s | Một lần gửi có thể mất 1-5 s |
| 7 | Nháy LED trạng thái | Mỗi 500 ms | Không quan trọng |
| 8 | Nuôi watchdog | Liên tục | Không được để hệ thống treo |

Nếu mỗi dòng là một task, ta có 8 task, 8 stack và rất nhiều chỗ phải đồng bộ. Các phần dưới đây sẽ xem dòng nào thật sự cần task.

### Chi phí của một task

Trước khi tạo task, cần biết mỗi task tốn gì:

- **RAM**: TCB cộng với stack riêng. Một task gọi `printf` hoặc thư viện mạng thường cần 1-4 KB stack. Trên MCU có 64-128 KB RAM, 10 task có thể chiếm phần lớn bộ nhớ.
- **Thời gian CPU**: mỗi lần context switch tốn vài trăm chu kỳ trên Cortex-M. Không lớn nhưng nhiều task đánh thức nhau liên tục thì cộng lại đáng kể.
- **Độ phức tạp**: đây là chi phí lớn nhất. Mỗi task mới là một luồng chạy có thể chen vào giữa các luồng khác. Hai task cùng dùng một biến là phải nghĩ đến race condition, mutex, deadlock, priority inversion.

:::tip Mẹo
Số task ít nhất mà vẫn đáp ứng được yêu cầu thời gian là số task tốt nhất.
:::

### Khi nào cần tạo task?

Một công việc nên có task riêng khi thỏa mãn ít nhất một trong bốn điều kiện sau.

**1. Công việc phải chờ (blocking)**

Blocking nghĩa là đoạn code phải dừng lại chờ một thứ mà nó không kiểm soát được thời điểm xong: chờ ngắt, chờ thẻ SD ghi xong, chờ module Wi-Fi trả lời. Gọi `vTaskDelay` để chờ tới chu kỳ tiếp theo cũng là blocking, chỉ là blocking có chủ đích.

Khi công việc nằm trong task riêng, lúc nó chờ thì RTOS chuyển CPU cho task khác. Nếu nó nằm chung task với công việc khác, mọi thứ phía sau đều phải chờ theo.

Ví dụ: đọc cảm biến I2C mất vài ms, sau đó phải chờ gần 1 s tới lần đọc tiếp. Nếu gộp chung task với xử lý ADC, trong lúc task ngủ chờ cảm biến thì không ai xử lý block ADC, và DMA ghi đè mất dữ liệu.

Ngược lại, quy đổi đơn vị và tính trung bình trượt chỉ là vài phép nhân, xong trong vài µs, không chờ gì cả. Nó chỉ cần là một hàm được gọi trong task đọc cảm biến.

**2. Yêu cầu thời gian khác hẳn các công việc khác**

Xử lý block ADC phải xong trong 50 ms, còn gửi Wi-Fi chậm vài giây cũng không sao. Nếu gộp hai việc vào một task, trong lúc chờ module Wi-Fi trả lời có thể tới 5 s, DMA đã ghi đè dữ liệu ADC 100 lần. Hai yêu cầu thời gian khác nhau thì cần hai priority khác nhau, tức là hai task.

**3. Thời gian chạy dài hoặc không đoán trước được**

Ghi thẻ SD (10-200 ms), gửi dữ liệu qua mạng, vẽ lại toàn màn hình. Đặt chúng ở task riêng có priority thấp để scheduler có thể tạm dừng chúng giữa chừng khi có việc gấp hơn.

**4. Cần một nơi duy nhất quản lý một thiết bị**

Thẻ SD và module Wi-Fi là các thiết bị mà nhiều nơi muốn dùng. Thay vì để nhiều task cùng gọi driver SD rồi bảo vệ bằng mutex, ta để một task duy nhất được dùng thẻ SD (gọi là **gatekeeper task**). Task khác muốn ghi gì thì gửi dữ liệu cho nó qua queue. Chỉ một task chạm vào thiết bị thì không cần đồng bộ.

**Khi nào không cần task**

| Tình huống | Dùng gì thay task |
|------------|-------------------|
| Chỉ tính toán rồi trả kết quả (quy đổi đơn vị, CRC, lọc số) | Một hàm, gọi trong task cần kết quả |
| Việc định kỳ rất ngắn, không chờ gì (nháy LED) | Software timer callback |
| Việc chỉ mất vài chục chu kỳ CPU khi có ngắt (xóa cờ, đọc thanh ghi) | Làm luôn trong ISR |
| Các bước luôn chạy nối tiếp: A xong mới tới B, B xong mới tới C | Một task gọi A, B, C lần lượt |

Trường hợp cuối hay bị làm sai nhất. Ví dụ: task đọc ADC gửi mẫu cho task lọc, task lọc gửi tiếp cho task tính RMS. Ba bước này luôn chạy nối tiếp nhau, không bước nào chạy song song với bước nào. Tách ra ba task chỉ tốn thêm hai queue và ba stack mà không nhanh hơn chút nào.

:::warning Lưu ý
Software timer callback chạy trong daemon task của FreeRTOS. Callback không được gọi hàm có thể block và phải thật ngắn, nếu không mọi software timer khác đều bị trễ theo.
:::

### Phân loại task theo cách hoạt động

Task trong hệ thống nhúng thường thuộc một trong ba nhóm. Biết task thuộc nhóm nào sẽ biết nên viết vòng lặp của nó thế nào.

**Event-driven task**: ngủ phần lớn thời gian, chỉ thức dậy khi có sự kiện. Được đánh thức bằng queue hoặc task notification.

Ví dụ: task xử lý ADC ngủ cho tới khi ngắt DMA báo đã đầy nửa buffer.

```c
static void vAcqTask(void *pvParameters)
{
    for (;;)
    {
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);   /* ngủ tới khi ISR DMA báo */
        process_block(s_ready_half);               /* tính RMS 500 mẫu */
    }
}
```

**Periodic task**: chạy theo chu kỳ cố định, giữa các lần chạy thì ngủ.

Ví dụ: task đọc cảm biến mỗi 1 s. Nên dùng `vTaskDelayUntil` thay vì `vTaskDelay`:
- `vTaskDelay(1000)` ngủ 1000 tick tính từ lúc gọi. Thời gian đọc cảm biến bị cộng thêm vào mỗi vòng nên chu kỳ thực tế là 1000 ms cộng thời gian xử lý, và bị trôi dần.
- `vTaskDelayUntil` ngủ tới mốc thời gian cố định tiếp theo, nên chu kỳ luôn đúng 1000 ms.

```c
static void vSensorTask(void *pvParameters)
{
    TickType_t xLastWake = xTaskGetTickCount();

    for (;;)
    {
        vTaskDelayUntil(&xLastWake, pdMS_TO_TICKS(1000));   /* đúng mỗi 1 s */

        sensor_raw_t raw;
        if (sensor_read(&raw) == 0) sensor_update(&raw);
    }
}
```

**Continuous task**: luôn có việc để làm và không tự ngủ. Ví dụ: task giải mã audio liên tục. Data logger không có task loại này.

Loại này cần cẩn thận nhất vì task không bao giờ block sẽ chiếm hết CPU, mọi task có priority thấp hơn không bao giờ được chạy. Quy tắc:
- Đặt nó ở priority thấp nhất trong các task ứng dụng.
- `taskYIELD()` chỉ nhường CPU cho task cùng priority, không giúp được task có priority thấp hơn.

### Nguyên tắc chia task

**Mỗi task chỉ chờ ở một chỗ**

Một task tốt có dạng: chờ ở đầu vòng lặp, xử lý rồi quay lại chờ như hai ví dụ ở trên.

Nếu một task cần phản ứng với nhiều loại sự kiện, gom tất cả vào một queue thay vì chờ lần lượt ở nhiều chỗ. Ví dụ task giao diện nhận cả nút bấm, yêu cầu vẽ lại và báo động:

```c
typedef enum {
    UI_EVT_REDRAW,        /* timer 200 ms: vẽ lại màn hình */
    UI_EVT_BUTTON,        /* ISR nút bấm */
    UI_EVT_ALARM,         /* task Acq báo rung quá ngưỡng */
} ui_evt_type_t;

typedef struct {
    ui_evt_type_t type;
    uint32_t      arg;
} ui_evt_t;

static void vUiTask(void *pvParameters)
{
    ui_evt_t evt;

    for (;;)
    {
        xQueueReceive(xUiQueue, &evt, portMAX_DELAY);   /* chờ ở một chỗ duy nhất */

        switch (evt.type)
        {
        case UI_EVT_REDRAW: ui_redraw();             break;
        case UI_EVT_BUTTON: ui_on_button(evt.arg);   break;
        case UI_EVT_ALARM:  ui_show_alarm(evt.arg);  break;
        }
    }
}
```

Cách viết này gọi là event loop. Lợi ích: mọi trạng thái của giao diện chỉ do một task đọc/ghi nên không cần mutex.

Ngược lại, cách viết sau là dấu hiệu thiết kế chưa tốt:

```c
/* KHÔNG NÊN: kiểm tra cờ toàn cục liên tục */
for (;;)
{
    if (g_button_pressed) { ... }
    if (g_alarm_flag)     { ... }
    if (g_need_redraw)    { ... }
    vTaskDelay(pdMS_TO_TICKS(1));
}
```

Task này thức dậy 1000 lần mỗi giây dù không có gì để làm, và mỗi cờ toàn cục là một chỗ có thể xảy ra race condition với ISR.

**Gộp những việc cùng nhịp, cùng dữ liệu**

Hai công việc nên nằm chung một task khi chúng chạy cùng chu kỳ hoặc cùng sự kiện, có yêu cầu thời gian tương đương và làm việc trên cùng dữ liệu.

Trong data logger:
- Đọc cảm biến và tính trung bình: cùng nhịp 1 s, cùng dữ liệu nên gộp vào task `Sensor`.
- Vẽ LCD và đọc nút bấm: đều là giao diện, cùng thao tác trên trạng thái màn hình nên gộp vào task `UI`.

**Tách những việc có thể làm trễ nhau**

Hai công việc nên tách khi việc này có thể làm việc kia trễ quá yêu cầu. Ghi SD và gửi Wi-Fi đều chậm và không gấp nhưng nếu gộp thì khi Wi-Fi treo 5 s, việc ghi log cũng dừng 5 s. Nếu chấp nhận được thì có thể gộp để tiết kiệm RAM. Ở đây ta tách ra.

### Kết quả

| Công việc | Thành | Loại | Lý do |
|-----------|-------|------|-------|
| 1. ADC + RMS | Task `Acq` | Event-driven | Chờ ngắt DMA, yêu cầu thời gian chặt nhất (50 ms) |
| 2 + 3. Cảm biến + tính trung bình | Task `Sensor` | Periodic | Cùng nhịp, cùng dữ liệu. Phần tính toán chỉ là hàm |
| 4. LCD + nút bấm | Task `UI` | Event-driven | Một event loop quản lý toàn bộ giao diện |
| 5. Ghi SD | Task `Storage` | Event-driven | Chạy lâu, task duy nhất dùng thẻ SD |
| 6. Wi-Fi | Task `Net` | Event-driven | Chờ nhiều giây, task duy nhất dùng module Wi-Fi |
| 7. LED | Software timer | | Ngắn, định kỳ, không chờ gì |
| 8. Watchdog | Task `Monitor` | Periodic | Giám sát các task khác |

Từ 8 công việc còn 6 task. Luồng dữ liệu giữa chúng:

```
  Ngắt DMA ADC --notify--> [Acq     P5] --+
                                          |  bản ghi log (queue)
  Mỗi 1 s ---------------> [Sensor  P3] --+-----------------+
                                                            |
  Ngắt nút bấm --queue---> [UI      P4] --> LCD             v
                                                      [Storage P2] --> Thẻ SD
                                                            |
                                                            |  dữ liệu gửi đi (queue)
                                                            v
                                                      [Net     P1] --> Module Wi-Fi

  Mỗi task --heartbeat---> [Monitor P6] --> Watchdog
```

`UI` hiển thị giá trị đo mới nhất do `Acq` và `Sensor` cập nhật. `Acq` và `Sensor` gửi bản ghi cho `Storage`, `Storage` ghi thẻ SD rồi chuyển dữ liệu cho `Net` gửi lên server.

### Priority

**Nguyên tắc: yêu cầu thời gian càng gắt thì priority càng cao**

Với mỗi task, xác định deadline: khoảng thời gian tối đa từ lúc có sự kiện tới lúc phải xử lý xong. Task có deadline ngắn hơn được priority cao hơn. Để tìm deadline, hỏi: task này trễ bao lâu thì bắt đầu có hậu quả và hậu quả là gì?

| Task | Deadline | Hậu quả | Priority |
|------|----------|-----------------|----------|
| `Acq` | 50 ms | DMA ghi đè, mất dữ liệu rung | 5 |
| `UI` | 200 ms | Màn hình đơ, nhấn nút không phản hồi | 4 |
| `Sensor` | 1 s | Giá trị nhiệt độ cập nhật trễ | 3 |
| `Storage` | 10 s | Log ghi trễ (queue đủ dài thì không mất) | 2 |
| `Net` | 60 s | Server nhận dữ liệu trễ | 1 |

`Monitor` được nói riêng ở phần watchdog.

Để ý `UI` có priority cao hơn `Sensor` dù cảm biến nghe có vẻ quan trọng hơn màn hình. Lý do: `Sensor` có tới 1 s để xong việc, `UI` chen vào 30 ms thì `Sensor` vẫn kịp. Ngược lại, nếu `Sensor` cao hơn và lần đọc I2C bị kẹt 300 ms, màn hình sẽ đơ suốt 300 ms đó.

Mức độ nghiêm trọng của hậu quả chỉ dùng để xếp hai task có deadline gần bằng nhau: task nào trễ thì hậu quả nặng hơn được xếp cao hơn.

:::warning Lưu ý
Priority cao không có nghĩa là chạy nhiều hơn. `Acq` có priority cao nhưng phần lớn thời gian nó ngủ chờ DMA: mỗi 50 ms thức dậy, tính RMS trong khoảng 2 ms, rồi ngủ tiếp. Priority cao chỉ đảm bảo khi nó cần chạy thì được chạy ngay.

Vì vậy task có priority cao phải chạy ngắn và phải biết ngủ. Một task priority cao chạy lâu sẽ làm trễ mọi task bên dưới.
:::

**Task xử lý tiếp cho ngắt**

Cách làm phổ biến: ISR chỉ làm phần tối thiểu rồi đánh thức một task để xử lý tiếp. `Acq` là task như vậy:

```c
void DMA2_Stream0_IRQHandler(void)
{
    BaseType_t xWoken = pdFALSE;

    if (dma_half_transfer_flag()) {
        dma_clear_half_flag();
        s_ready_half = 0;          /* nửa đầu buffer đã đầy */
    } else {
        dma_clear_full_flag();
        s_ready_half = 1;          /* nửa sau buffer đã đầy */
    }

    vTaskNotifyGiveFromISR(xAcqTask, &xWoken);

    /* Nếu Acq có priority cao hơn task đang chạy, chuyển sang Acq ngay khi thoát ISR */
    portYIELD_FROM_ISR(xWoken);
}
```

Nhờ `portYIELD_FROM_ISR`, khi ISR kết thúc CPU chuyển thẳng sang `Acq` thay vì quay lại task đang bị ngắt.

**Một số quy tắc khác**

- Dùng ít mức priority. Đặt `configMAX_PRIORITIES` vừa đủ (ví dụ 8) và chừa vài mức trống để thêm task sau này.
- Các task cùng priority chạy xoay vòng (nếu `configUSE_TIME_SLICING` bằng 1). Phù hợp cho các task nền có tính chất giống nhau.
- Daemon task của software timer cũng có priority, đặt bằng `configTIMER_TASK_PRIORITY`. Quá thấp thì callback timer bị trễ, quá cao thì callback chen vào các task quan trọng. Thường đặt ở mức giữa.
- Không dùng priority thay cho đồng bộ. Lập luận "task A priority cao hơn B nên B không thể chen vào giữa A" sẽ sai ngay khi A gọi một hàm có thể block, và sai hoàn toàn trên MCU đa core.

:::warning Lưu ý
Nếu hệ thống chạy sai mà "tăng priority của task X thì hết lỗi", gần như chắc chắn lỗi đồng bộ chỉ đang bị che đi chứ chưa được sửa. Lỗi sẽ quay lại khi thêm task mới hoặc khi tải thay đổi.
:::

**Kiểm tra tải CPU**

Sau khi gán priority, ước lượng xem CPU có đủ sức không: với mỗi task, lấy thời gian chạy lâu nhất chia cho chu kỳ.

| Task | Thời gian chạy lâu nhất | Chu kỳ | Tải |
|------|------------------------|--------|-----|
| `Acq` | 2 ms | 50 ms | 4 % |
| `UI` | 30 ms | 200 ms | 15 % |
| `Sensor` | 5 ms | 1000 ms | 0.5 % |
| **Tổng** | | | **19.5 %** |

Quy tắc kinh nghiệm: giữ tổng tải của các task có yêu cầu thời gian dưới khoảng 60-70 % thì task nào cũng kịp deadline với cách gán priority như trên. Data logger mới dùng 19.5 % nên còn dư nhiều.

Thời gian chạy có thể đo bằng cách bật một chân GPIO ở đầu phần xử lý, tắt ở cuối, rồi đo độ rộng xung bằng logic analyzer.

### Task giám sát và watchdog

Một lỗi hay gặp là nuôi watchdog trong một task bất kỳ hoặc trong idle hook. Khi đó, nếu `Storage` bị treo (ví dụ kẹt khi ghi thẻ SD) nhưng task nuôi watchdog vẫn chạy bình thường, watchdog không bao giờ reset hệ thống.

Cách làm đúng: mỗi task định kỳ báo heartbeat, task `Monitor` chỉ nuôi watchdog khi tất cả task đều đã báo.

```c
#define HB_ACQ      (1u << 0)
#define HB_UI       (1u << 1)
#define HB_SENSOR   (1u << 2)
#define HB_STORAGE  (1u << 3)
#define HB_NET      (1u << 4)
#define HB_ALL      (HB_ACQ | HB_UI | HB_SENSOR | HB_STORAGE | HB_NET)

static EventGroupHandle_t xHeartbeat;

/* Mỗi task gọi hàm này sau mỗi vòng lặp */
void heartbeat(EventBits_t bit)
{
    xEventGroupSetBits(xHeartbeat, bit);
}

static void vMonitorTask(void *pvParameters)
{
    for (;;)
    {
        /* Chờ tối đa 10 s cho tới khi đủ tất cả bit, xóa bit khi trả về */
        EventBits_t bits = xEventGroupWaitBits(xHeartbeat, HB_ALL,
                                               pdTRUE,   /* xóa bit khi trả về */
                                               pdTRUE,   /* chờ đủ tất cả bit */
                                               pdMS_TO_TICKS(10000));
        if ((bits & HB_ALL) == HB_ALL) {
            iwdg_refresh();       /* mọi task đều còn sống */
        }
        /* Thiếu bit: không nuôi watchdog, hệ thống sẽ bị reset */
    }
}
```

Task chờ dữ liệu thưa (như `Net`, 60 s mới có dữ liệu một lần) phải chờ với timeout ngắn hơn để vẫn quay vòng và báo heartbeat đều đặn:

```c
for (;;)
{
    if (xQueueReceive(xNetQueue, &item, pdMS_TO_TICKS(1000)) == pdTRUE) {
        net_send(&item);
    }
    heartbeat(HB_NET);   /* có dữ liệu hay không vẫn báo */
}
```

Thời gian chờ của `Monitor` (10 s) phải dài hơn khoảng cách giữa hai lần báo của mọi task, và thời gian timeout của watchdog phần cứng phải dài hơn thời gian chờ của `Monitor`.

### Stack size

Mỗi task có stack riêng với kích thước cố định khi tạo. Stack quá nhỏ thì tràn, ghi đè vùng nhớ khác và gây lỗi ngẫu nhiên rất khó tìm. Stack quá lớn thì lãng phí RAM.

Kích thước cần dùng phụ thuộc vào độ sâu lời gọi hàm và biến cục bộ, nên khó tính trước. Cách làm thực tế:

1. Bắt đầu rộng rãi, ví dụ 4096-8192 byte cho task gọi thư viện lớn, 1024-2048 byte cho task đơn giản.
2. Đo khi chạy bằng `uxTaskGetStackHighWaterMark()`. Hàm này trả về phần stack chưa từng được dùng tới kể từ khi task chạy. Giá trị càng nhỏ thì càng gần tràn.
3. Thu nhỏ lại, chừa khoảng 20-30 % dự phòng.

```c
/* Cần INCLUDE_uxTaskGetStackHighWaterMark = 1 trong FreeRTOSConfig.h */
void stack_report(void)
{
    TaskHandle_t tasks[] = { xAcqTask, xUiTask, xSensorTask,
                             xStorageTask, xNetTask, xMonitorTask };

    for (size_t i = 0; i < sizeof(tasks) / sizeof(tasks[0]); i++) {
        printf("%-8s còn trống: %u word\r\n",
               pcTaskGetName(tasks[i]),
               (unsigned)uxTaskGetStackHighWaterMark(tasks[i]));
    }
}
```

Một số lưu ý:
- Đo sau khi đã chạy qua mọi nhánh code, nhất là nhánh xử lý lỗi (thẻ SD lỗi, mất Wi-Fi). Đây thường là nhánh dùng nhiều stack nhất nhưng ít được chạy nhất khi test.
- Tránh khai báo mảng lớn làm biến cục bộ (`uint8_t buf[2048]` trong hàm). Dùng biến `static` hoặc buffer cấp phát một lần.
- `printf`, `sprintf` (đặc biệt với `%f`) có thể dùng tới 1-2 KB stack.
- Trên FreeRTOS gốc, kích thước stack trong `xTaskCreate` và giá trị trả về của `uxTaskGetStackHighWaterMark` tính theo word (4 byte trên Cortex-M). Trên ESP-IDF, cả hai tính theo byte. Đây là nhầm lẫn rất hay gặp khi chuyển code giữa hai nền tảng.
- Bật `configCHECK_FOR_STACK_OVERFLOW` bằng 2 trong giai đoạn phát triển.

### Checklist khi tạo một task mới

1. Công việc này có phải chờ gì không? Nếu không, có thể chỉ là một hàm hoặc một software timer không?
2. Nó là event-driven, periodic hay continuous?
3. Deadline là bao nhiêu? Có khác hẳn các task hiện có không?
4. Có task nào cùng nhịp, cùng dữ liệu để gộp vào không?
5. Nó chờ ở đâu? Có đúng một chỗ chờ ở đầu vòng lặp không?
6. Nó dùng chung biến hoặc thiết bị nào với task khác không?
7. Priority theo deadline là bao nhiêu? Tổng tải CPU sau khi thêm còn an toàn không?
8. Đã đo stack qua mọi nhánh code chưa?
9. Nó có báo heartbeat cho task giám sát không?

## Tham khảo

https://rtos.100ask.net/zh/FreeRTOS/simulator/chapter3.html

https://www.laptrinhdientu.com/2021/09/Core11.html

https://github.com/FreeRTOS/FreeRTOS-Kernel-Book
