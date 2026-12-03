# Interrupt

## 1. Mô hình thiết kế

Mô hình thiết kế để nhận và xử lý dữ liệu nối tiếp có thể được nhìn thấy trong hình bên dưới. Một interrupt được sử dụng để nhận một ký tự đơn lẻ từ UART. Ký tự được đọc vào một buffer và sau đó một tín hiệu được sử dụng để thông báo một task rằng có một ký tự sẵn sàng được xử lý. Mẫu thiết kế rất đơn giản,nhưng nó thực hiện được một số điều đối với developer, chẳng hạn như:
- Giảm thiểu software overhead liên quan đến kiến trúc polling
- Giảm thiểu quá trình xử lý trong ISR bằng cách chỉ đọc ký tự
- Cung cấp hành vi xác định cho hệ thống

![design-model](img/design-model.png)

## 2. Luồng xử lý ngắt trong kiến trúc ARM

```
 +----------------------------------------------+
 | Thiết bị phần cứng                           |
 | (GPIO/UART/Timer) tạo tín hiệu IRQ           |
 +----------------------------------------------+
                     |
                     v
 +----------------------------------------------+
 | Generic Interrupt Controller                 |
 |  - Hardware gửi tín hiệu -> GIC ghi nhận IRQ |
 |  - Đánh số IRQ ID                            |
 |  - Xác định core nào cần xử lý               |
 |  - Gửi tín hiệu IRQ đến core đó              |
 |                                              |
 |  -> Quản lý, định tuyến IRQ tới core         |
 +----------------------------------------------+
                     |
                     v
 +----------------------------------------------+
 | Core nhận IRQ, lưu context vào stack         |
 |  - Nhảy đến Vector Table                     |
 |  - Gọi irq_handler trong kernel              |
 +----------------------------------------------+
                     |
                     v
 +----------------------------------------------+
 | Kernel Generic IRQ Subsystem                 |
 |  - do_IRQ() > handle_domain_irq() > handler  |
 |  - Gọi hàm ISR driver đăng ký                |
 +----------------------------------------------+
                     |
                     v
 +----------------------------------------------+
 | Driver ISR (Top-half / Bottom-half)          |
 |  - Xử lý nhanh trong ISR                     |
 |  - Hoặc defer qua Tasklet/Workqueue          |
 +----------------------------------------------+
```

## 3. Process context và Interrupt context

### 3.1. Process context

Mô tả:
- Kernel đang thực thi thay mặt cho một process cụ thể.
- Xảy ra khi user gọi system call (`read()`, `write()`, `ioctl()`,...)
- Kernel mượn stack và PID của process user đó để thực hiện công việc.

Đặc điểm:
- Có thể block, sleep hoặc schedule: msleep, wait_event, semaphore, mutex,...
- Có thể truy cập user memory
- Bị scheduler điều phối hay preemp.
- Thời gian xử lý dài

### 3.2. Interrupt context

Mô tả:
- kernel đang xử lý một ngắt phần cứng hoặc ngắt mềm
- Không thuộc về bất kỳ process nào.

Đặc điểm:
- Không thể block, sleep và scheduler
- Không bị scheduler điều phối hay non-preemp.
- Phải xử lý cực nhanh

## 4. Độ ưu tiên

| Loại interrupt                      | Ưu tiên   | Vai trò |
|-------------------------------------|-----------|---------|
| NMI                                 | Cực cao   | Không thể bị chặn, dùng cho watchdog, panic,... |
| Hardware IRQ	                      | Cao	      | Xử lý phần cứng, thường là ISR driver |
| SoftIRQ / Tasklet                   | Trung bình|	Xử lý phần việc còn lại của ngắt (bottom half) |
| Scheduler / Kernel thread / Process |	Thấp hơn  | Thực thi công việc bình thường, có thể bị preempt bởi IRQ |

## 5. Top half và Bottom half

Khi một IRQ xảy ra, kernel gọi ISR mà ta đăng ký qua `request_irq`. ISR này là top half - phải thực hiện thật nhanh.

```css
ISR (Top Half)
   +- Xử lý tối thiểu như đọc thanh ghi, lưu trạng thái
   +- Không được sleep
   +- Lên lịch phần công việc nặng cho Bottom Half
```

Phần bottom half là nơi ta làm việc nặng hơn: xử lý dữ liệu, gọi hàm sleep, hoặc cập nhật hệ thống.
Linux cung cấp nhiều cơ chế để thực hiện phần này, trong đó:
- Tasklet: chạy trong Interrupt context
- Workqueue: chạy trong Process context
- Threaded IRQ: chạy trong một kernel thread riêng của ngắt

```
+------------------------------+
|           IRQ xảy ra         |
+------------------------------+
               |
               v
+--------------------------------------------+
|   ISR (Top Half)                           |
| - Đọc thanh ghi                            |
| - Ghi log nhanh                            |
| - Gọi tasklet_schedule() / schedule_work() |
+--------------------------------------------+
               |
               +--> Tasklet (SoftIRQ Context)
               |      - Nhanh, không sleep
               |      - Chạy ngay sau khi IRQ kết thúc
               |
               +--> Workqueue (Process Context)
                      - Có thể sleep, chậm hơn
                      - Chạy trong thread kworker
```

**Tasklet**

- Tasklet là một software interrupt được kernel gọi ở mức ưu tiên thấp hơn so với hardware interrupt.
- Có thể bị preempt bởi hard interrupt nhưng không ngược lại.

```c
#include <linux/interrupt.h>

void my_tasklet_func(unsigned long data)
{
    pr_info("Tasklet running, data=%lu\n", data);
    // Không được gọi msleep(), mutex_lock(), v.v.
}

DECLARE_TASKLET(my_tasklet, my_tasklet_func, 123);

static irqreturn_t my_irq_handler(int irq, void *dev_id)
{
    // Xử lý nhẹ
    tasklet_schedule(&my_tasklet);
    return IRQ_HANDLED;
}
```

**Workqueue**

- Workqueue hoạt động bằng cáh đẩy công việc vào hàng đợi và được gọi là work item.
- Kernel tạo worker thread để xử lý các work item đó

```c
#include <linux/workqueue.h>

void my_work_func(struct work_struct *work)
{
    pr_info("Workqueue running\n");
    msleep(50); // OK: được phép sleep!
}

DECLARE_WORK(my_work, my_work_func);

static irqreturn_t my_irq_handler(int irq, void *dev_id)
{
    schedule_work(&my_work);
    return IRQ_HANDLED;
}
```

## 6. Threaded IRQ

Tasklet và workqueue đều có điểm bất tiện. Tasklet không được sleep. Workqueue thì được sleep nhưng work item nằm chung hàng đợi với mọi thứ khác trong hệ thống nên thời điểm chạy khó đoán và ta không điều chỉnh được ưu tiên của nó.

Với driver phải đọc thanh ghi qua I2C hay SPI ngay khi có ngắt thì cả hai đều không vừa: đọc I2C là thao tác có thể sleep nên tasklet không làm được mà việc này lại cần chạy sớm và ổn định nên workqueue cũng không phù hợp.

Threaded IRQ là cách kernel giải bài này. Mỗi ngắt được cấp một kernel thread riêng và phần xử lý nặng chạy trong thread đó.

```c
int request_threaded_irq(unsigned int irq,
                         irq_handler_t handler,     /* chạy trong hard IRQ context */
                         irq_handler_t thread_fn,   /* chạy trong kernel thread riêng */
                         unsigned long flags,
                         const char *name,
                         void *dev);
```

Luồng chạy:

```
IRQ xảy ra
    |
    v
handler()  hard IRQ context, ngắt đang bị mask
    |  - chỉ kiểm tra có đúng ngắt của mình hay không
    |  - return IRQ_WAKE_THREAD
    v
kernel thread "irq/<N>-<name>" được đánh thức
    |
    v
thread_fn()  process context, được sleep
    |  - đọc I2C/SPI, xử lý dữ liệu, báo lên subsystem
    |  - return IRQ_HANDLED
    v
ngắt được unmask
```

Hai hàm trả về giá trị khác nhau:
- `handler()` trả `IRQ_WAKE_THREAD` nếu muốn đánh thức thread, trả `IRQ_HANDLED` nếu đã xử lý xong và không cần thread, trả `IRQ_NONE` nếu ngắt không phải của thiết bị này.
- `thread_fn()` trả `IRQ_HANDLED`.

Nếu không cần kiểm tra gì ở hard IRQ context thì truyền `handler = NULL`. Kernel sẽ dùng handler mặc định luôn trả `IRQ_WAKE_THREAD` và khi đó bắt buộc phải có cờ `IRQF_ONESHOT`.

**Ví dụ với sensor trên bus I2C:**

```c
static irqreturn_t sensor_hard_irq(int irq, void *dev_id)
{
    struct sensor_data *data = dev_id;

    /* Không đọc I2C ở đây vì đọc I2C có thể sleep */
    data->ts = ktime_get();         /* chỉ lưu lại mốc thời gian */
    return IRQ_WAKE_THREAD;
}

static irqreturn_t sensor_thread_irq(int irq, void *dev_id)
{
    struct sensor_data *data = dev_id;
    int val;

    /* Ở đây là process context nên đọc I2C thoải mái */
    val = i2c_smbus_read_word_data(data->client, REG_DATA);
    if (val < 0)
        return IRQ_HANDLED;

    mutex_lock(&data->lock);        /* mutex cũng dùng được */
    data->last = val;
    mutex_unlock(&data->lock);

    return IRQ_HANDLED;
}

static int sensor_probe(struct i2c_client *client)
{
    ...
    return devm_request_threaded_irq(&client->dev, client->irq,
                                     sensor_hard_irq, sensor_thread_irq,
                                     IRQF_TRIGGER_FALLING | IRQF_ONESHOT,
                                     dev_name(&client->dev), data);
}
```

Dùng bản `devm_` thì không phải gọi `free_irq()` trong `remove()`.

**Các cờ thường dùng:**

| Cờ | Ý nghĩa |
|---|---|
| `IRQF_ONESHOT` | giữ ngắt ở trạng thái mask cho tới khi `thread_fn()` chạy xong |
| `IRQF_SHARED` | nhiều thiết bị dùng chung một IRQ line, handler phải trả `IRQ_NONE` nếu không phải ngắt của mình |
| `IRQF_TRIGGER_RISING`, `FALLING`, `HIGH`, `LOW` | kiểu kích hoạt, thường đã lấy từ Device Tree nên không cần truyền |
| `IRQF_NO_AUTOEN` | đăng ký nhưng chưa bật, tự gọi `enable_irq()` sau |

`IRQF_ONESHOT` quan trọng hơn vẻ ngoài của nó. Với ngắt level-triggered, chân ngắt còn giữ mức tích cực cho tới khi driver đọc thanh ghi để xoá. Nếu không mask thì hard handler bị gọi lại liên tục trong khi thread chưa kịp chạy, và hệ thống treo.

**Xem thread của ngắt**

```bash
# Thread của mỗi threaded IRQ hiện ra như một process
ps -eo pid,class,rtprio,comm | grep irq/
#  123 FF      50 irq/58-mpu6050
```

`FF` là `SCHED_FIFO` và `rtprio 50` là ưu tiên mặc định của irq thread. Có thể đổi bằng `chrt` để một ngắt quan trọng được ưu tiên hơn các ngắt khác. Đây là thứ không làm được với tasklet hay softirq, vì chúng không phải thread nên scheduler không can thiệp được.

Trên kernel bật `PREEMPT_RT` thì gần như mọi ngắt đều được chuyển thành threaded IRQ. Kernel thường cũng có tham số boot `threadirqs` để bật chế độ này.

## 7. Kernel timer

Trong userspace, ta dùng `sleep()` hoặc `setitimer()` để delay. Trong kernel, cách đúng là dùng kernel timer, đây là một cơ chế cho phép đăng ký một callback sẽ được gọi sau một khoảng thời gian nhất định.

### 7.1. jiffies và HZ

- `jiffies` là bộ đếm tick của kernel, tăng lên 1 với mỗi timer interrupt.
- `HZ` là số tick trong 1 giây (thường 100, 250 hoặc 1000 tùy config).
- `jiffies + HZ` có nghĩa là 1 giây kể từ bây giờ.

```c
jiffies + HZ                      /* 1 giây kể từ bây giờ */
jiffies + HZ / 2                  /* 500ms */
jiffies + msecs_to_jiffies(250)   /* 250ms, cách nên dùng vì không phụ thuộc HZ */
```

```bash
# Xem HZ của kernel đang chạy
grep CONFIG_HZ= /boot/config-$(uname -r)
# CONFIG_HZ=250
```

Hai điều phải nhớ về jiffies:
- Thứ nhất, độ phân giải của timer bằng một tick. Với `HZ=250` thì một tick là 4ms nên không thể hẹn chính xác 1ms bằng `timer_list`. Timer cũng chỉ bảo đảm chạy không sớm hơn thời điểm hẹn còn muộn hơn bao nhiêu thì tuỳ tải hệ thống.
- Thứ hai, `jiffies` là `unsigned long` nên sẽ tràn. Với `HZ=1000` trên hệ 32 bit, nó tràn sau khoảng 49 ngày. Vì vậy không so sánh trực tiếp hai mốc jiffies mà phải dùng macro:

```c
/* SAI: hỏng khi jiffies tràn */
if (jiffies > deadline) { ... }

/* ĐÚNG: xử lý đúng cả khi tràn */
if (time_after(jiffies, deadline)) { ... }
```

Bộ macro gồm `time_after`, `time_before`, `time_after_eq`, `time_before_eq`.

### 7.2. timer_list

| Hàm | Việc |
|---|---|
| `timer_setup(&t, callback, flags)` | khởi tạo timer và gán callback |
| `mod_timer(&t, expires)` | hẹn thời điểm chạy, dùng cho cả lần đầu và các lần sau |
| `del_timer_sync(&t)` | huỷ timer và chờ callback đang chạy xong |
| `timer_pending(&t)` | kiểm tra timer có đang chờ chạy hay không |

```c
#include <linux/timer.h>

struct timer_list my_timer;

/* Callback - chạy trong softirq context, ràng buộc tương tự interrupt handler */
static void timer_callback(struct timer_list *t)
{
    printk(KERN_INFO "Timer fired!\n");

    /* Tự schedule lại sau 1 giây */
    mod_timer(&my_timer, jiffies + HZ);
}

static int __init timer_init(void)
{
    /* Khởi tạo timer và gán callback */
    timer_setup(&my_timer, timer_callback, 0);

    /* Kích hoạt lần đầu - HZ = số jiffies trong 1 giây */
    mod_timer(&my_timer, jiffies + HZ);

    printk(KERN_INFO "Timer started\n");
    return 0;
}

static void __exit timer_exit(void)
{
    /* Hủy timer trước khi unload - bắt buộc */
    del_timer_sync(&my_timer);
    printk(KERN_INFO "Timer stopped\n");
}
```

Timer callback chạy trong softirq context nên chịu đúng ràng buộc ở mục 3.2: không được sleep, không `mutex_lock`, không `copy_to_user` và cấp phát bộ nhớ phải dùng `GFP_ATOMIC`.

Khi timer nằm trong struct context của driver thì callback dùng `container_of` để lấy lại context, vì kernel chỉ truyền cho nó con trỏ `struct timer_list`:

```c
struct led_dev {
    void __iomem      *base;
    int                state;
    struct timer_list  timer;    /* nhúng timer vào struct của driver */
};

static void led_timer_fn(struct timer_list *t)
{
    struct led_dev *led = container_of(t, struct led_dev, timer);

    led->state = !led->state;
    writel(led->state, led->base + GPIO_DATAOUT);
    mod_timer(&led->timer, jiffies + HZ);
}
```

Ba chỗ hay sai với timer:
- Dùng `del_timer` thay vì `del_timer_sync`. `del_timer` chỉ gỡ timer khỏi hàng đợi, nó không chờ callback có thể đang chạy trên CPU khác. Nếu giải phóng bộ nhớ hoặc gỡ module ngay sau đó thì callback đang chạy sẽ truy cập vùng nhớ không còn hợp lệ. Trước khi `kfree` context hoặc trước khi module unload thì luôn dùng `del_timer_sync`.
- Quên huỷ timer trong `remove()` hoặc `module_exit()`. Timer đã hẹn mà module bị gỡ là crash chắc chắn, vì callback trỏ vào code không còn trong bộ nhớ nữa.
- Dùng timer để chờ hardware. Timer là để hoãn, không phải để chờ. Cần chờ thì xem mục 7.4.

Từ kernel 6.2, hai hàm này được đổi tên thành `timer_delete()` và `timer_delete_sync()`. Tên cũ vẫn dùng được nên code hiện tại không phải sửa.

### 7.3. hrtimer khi cần chính xác hơn một tick

`timer_list` làm việc theo tick nên sai số tính bằng millisecond. Khi cần chính xác hơn, ví dụ lấy mẫu cảm biến đúng chu kỳ hoặc tạo PWM bằng software, kernel có `hrtimer` làm việc theo nanosecond.

```c
#include <linux/hrtimer.h>

struct my_data {
    struct hrtimer timer;
};

static enum hrtimer_restart my_hrtimer_fn(struct hrtimer *t)
{
    struct my_data *d = container_of(t, struct my_data, timer);

    /* ... việc cần làm ... */

    /* Hẹn lại sau 500us, tính từ mốc hẹn trước nên không bị trôi dần */
    hrtimer_forward_now(t, ns_to_ktime(500 * 1000));
    return HRTIMER_RESTART;      /* trả HRTIMER_NORESTART nếu chỉ chạy một lần */
}

/* Khởi tạo và chạy */
hrtimer_init(&d->timer, CLOCK_MONOTONIC, HRTIMER_MODE_REL);
d->timer.function = my_hrtimer_fn;
hrtimer_start(&d->timer, ns_to_ktime(500 * 1000), HRTIMER_MODE_REL);

/* Dừng và chờ callback xong */
hrtimer_cancel(&d->timer);
```

| | `timer_list` | `hrtimer` |
|---|---|---|
| Đơn vị | jiffies (tick) | nanosecond (`ktime_t`) |
| Độ phân giải | 1 tick, tức 4ms khi HZ=250 | tới mức hardware clock event cho phép |
| Chi phí | rất thấp | cao hơn, mỗi lần hẹn phải lập trình lại clock event |
| Dùng cho | timeout, housekeeping, polling chậm | lấy mẫu đều, PWM mềm, timeout chính xác |

Timer chính xác thì không miễn phí. Không dùng `hrtimer` cho những việc chịu được sai số vài millisecond.

### 7.4. Hoãn và chờ là hai việc khác nhau

Timer là hoãn: đăng ký callback rồi trả quyền điều khiển lại ngay. Còn khi driver cần dừng vài microsecond để hardware kịp phản hồi trước khi đọc thanh ghi tiếp thì đó là chờ, và dùng nhóm hàm khác.

| Hàm | Cơ chế | Context dùng được | Ghi chú |
|---|---|---|---|
| `ndelay()`, `udelay()` | busy-wait, chiếm CPU | mọi context | chỉ cho khoảng rất ngắn, dưới khoảng 10us |
| `mdelay()` | busy-wait | mọi context | chiếm CPU hàng millisecond, gần như luôn là dấu hiệu code sai |
| `usleep_range(min, max)` | sleep, nhường CPU | process context | cách nên dùng cho 10us tới 20ms |
| `msleep()` | sleep, nhường CPU | process context | cho khoảng từ vài ms trở lên |
| `wait_event_timeout()` | sleep đến khi điều kiện đúng | process context | chờ hardware báo xong, kèm hạn chót |

Quy tắc: trong hard IRQ, softirq, tasklet, timer callback, hoặc khi đang giữ spinlock thì chỉ được dùng `udelay`/`ndelay`. Ở process context thì luôn ưu tiên `usleep_range` hoặc `msleep` để nhường CPU cho việc khác.

### 7.5. delayed_work khi cần hoãn mà vẫn được sleep

Timer callback chạy trong softirq nên không sleep được. Khi cần "sau 2 giây làm việc này, và việc đó có đọc I2C" thì kernel có sẵn `delayed_work`, thực chất là một timer gắn với workqueue:

```c
#include <linux/workqueue.h>

static void poll_work_fn(struct work_struct *work)
{
    struct my_data *d = container_of(work, struct my_data, poll.work);

    /* Process context nên được sleep, được đọc I2C, được mutex */
    d->val = i2c_smbus_read_word_data(d->client, REG_DATA);

    /* Tự hẹn lại để thành polling định kỳ */
    schedule_delayed_work(&d->poll, msecs_to_jiffies(2000));
}

/* Khởi tạo và hẹn lần đầu */
INIT_DELAYED_WORK(&d->poll, poll_work_fn);
schedule_delayed_work(&d->poll, msecs_to_jiffies(2000));

/* Trong remove: huỷ và chờ xong */
cancel_delayed_work_sync(&d->poll);
```

Đây là cơ chế nên chọn cho mọi việc định kỳ không yêu cầu chính xác về thời gian, ví dụ đọc cảm biến mỗi vài giây, kiểm tra trạng thái pin, hoặc thử lại khi hardware không phản hồi.

### 7.6. Chọn cơ chế hoãn theo thời gian

| Cần | Dùng |
|---|---|
| Chạy sau X ms, callback không cần sleep | `timer_list` |
| Chạy sau X ms, callback cần sleep | `delayed_work` |
| Chính xác dưới mức một tick | `hrtimer` |
| Chờ vài microsecond rồi làm tiếp | `udelay`, `usleep_range` |
| Chờ hardware báo xong, có hạn chót | `wait_event_timeout` |

## 8. Debug

Trong file `/proc/interrupts` sẽ chứa các các ngắt được đăng ký, ta có thể vào đây để kiểm tra.

![interrupt](img/interrupt.png)

Trong đó:
- cột 1 chứa interrupt line.
- các cột CPU cho biết số lượng ngắt đã xảy ra trên từng CPU.
- 2 cột tiếp theo lần lượt chỉ nguồn ngắt và loại ngắt.
- cột cuối chứa tên thiết bị hoặc driver đăng ký xử lý ngắt đó.

Hai chỗ xem thêm khi debug phần hoãn việc:

```bash
# Thread của các threaded IRQ, kèm ưu tiên realtime
ps -eo pid,class,rtprio,comm | grep irq/

# Toàn bộ timer đang chờ, kèm tên hàm callback sẽ được gọi
cat /proc/timer_list | head -40
```
