## 1. Kernel space vs user space

Khi lập trình userspace, ta có một môi trường rất thoải mái:
- Gọi `malloc()` để xin bộ nhớ: kernel sẽ cấp phát và map page vào process
- Gọi `printf()` để in log: bên dưới là `write()` syscall gọi vào kernel
- Truy cập sai địa chỉ nhớ: kernel bắt lỗi, gửi `SIGSEGV`, process bị kill, hệ thống vẫn sống
- Stack thiếu chỗ: kernel detect stack overflow, kill process, hệ thống vẫn sống

Tất cả những cơ chế bảo vệ đó chính là kernel đang bảo vệ cho ta.

Khi viết driver thì ta đang viết code bên trong kernel $\rightarrow$ Không còn ai bảo vệ nữa.

### 1.1. Những thứ không tồn tại trong kernel space

**Không có libc.**

Các API như `printf()`, `malloc()`, `free()` từ libc không dùng được. Kernel có API riêng:

| Userspace | Kernel space |
|---|---|
| `printf()` | `printk()` |
| `malloc()` / `free()` | `kmalloc()` / `kfree()` |
| `sleep()` | `msleep()` / `usleep_range()` |

**`kmalloc()` không giống `malloc()`.** Ta phải chỉ định GFP flags cho kernel biết ta đang xin bộ nhớ trong ngữ cảnh nào:

```c
/* Có thể sleep để chờ bộ nhớ: dùng trong process context */
ptr = kmalloc(size, GFP_KERNEL);

/* Không được sleep: dùng trong interrupt handler */
ptr = kmalloc(size, GFP_ATOMIC);
```

Nếu dùng sai flag, ví dụ dùng `GFP_KERNEL` trong interrupt handler thì kernel sẽ phát hiện và panic ngay lập tức.

### 1.2. Stack cố định và rất nhỏ

Ở userspace, khi stack của process sắp đầy, kernel tự động mở rộng stack bằng cách map thêm page mới, ta hầu như không bao giờ phải nghĩ đến giới hạn stack.

Trong kernel space, mỗi process/thread có một kernel stack cố định, không thể tự động mở rộng (thường chỉ 4KB hoặc 8KB tùy kiến trúc).

Hệ quả:
- Không khai báo array lớn trên stack trong kernel code
- Không gọi hàm đệ quy sâu
- Stack overflow trong kernel = kernel panic, không có cơ hội recover

```c
/* NGUY HIỂM trong kernel: 4KB array trên stack có thể overflow */
void my_kernel_func(void)
{
    char buffer[4096];  /* Đừng làm thế này */
    ...
}

/* ĐÚNG: xin bộ nhớ từ heap */
void my_kernel_func(void)
{
    char *buffer = kmalloc(4096, GFP_KERNEL);
    if (!buffer)
        return;
    ...
    kfree(buffer);
}
```

### 1.3. Không có exception handler

Ở userspace, khi ta dereference NULL pointer, kernel bắt page fault, gửi `SIGSEGV` cho process, process bị kill. Hệ thống vẫn chạy bình thường.

Trong kernel space, khi code của ta dereference NULL pointer:

```c
struct device *dev = NULL;
dev->driver->probe(dev);  /* Kernel oops - hoặc panic */
```

Kernel sẽ in oops message với call stack ra `dmesg`, sau đó tùy cấu hình có thể tiếp tục chạy hoặc panic hoặc reboot. Không có cơ chế nào bắt lỗi và recover một cách sạch sẽ như userspace.

:::tip Mindset cần có
Trong kernel space, mọi pointer đều phải được kiểm tra trước khi dereference. Không có ngoại lệ.
:::


## 2. Lập trình phần cứng

Trên MCU, ta truy cập thanh ghi ngoại vi trực tiếp qua địa chỉ vật lý:

```c
/* Trên STM32 - hoàn toàn bình thường */
#define GPIOA_ODR  (*(volatile uint32_t*)0x40020014)
GPIOA_ODR |= (1 << 5);  /* Bật LED */
```

Trên Linux, điều này không thể làm được từ userspace vì MMU đã bật, lúc này mọi địa chỉ trong code đều là địa chỉ ảo. Truy cập thẳng địa chỉ vật lý sẽ bị kernel chặn ngay.

Nhưng ta đang viết kernel module, ta có quyền làm điều này nhưng phải xin kernel map địa chỉ vật lý thành địa chỉ ảo trước khi dùng.

### 2.1. ioremap: cầu nối giữa địa chỉ vật lý và ảo

```c
#include <linux/io.h>

void __iomem *base;

/* Xin map 4 byte tại địa chỉ vật lý 0x44E07000 */
base = ioremap(0x44E07000, 4);
if (!base) {
    printk(KERN_ERR "ioremap failed!\n");
    return -ENOMEM;
}

/* Đọc/ghi thông qua địa chỉ ảo vừa được cấp */
writel(0x1 << 20, base + 0x134);  /* Set output */

/* Giải phóng mapping khi không dùng nữa */
iounmap(base);
```

`__iomem` là chỉ dẫn cho compiler biết đây là con trỏ trỏ vào vùng I/O, không được dereference trực tiếp bằng `*ptr`, phải dùng `readl()`/`writel()`.

### 2.2. Tại sao không dùng `*ptr` trực tiếp?

```c
/* SAI: undefined behavior trên nhiều kiến trúc */
*base = 0x100000;

/* ĐÚNG: đảm bảo memory barrier và byte order đúng */
writel(0x100000, base);
```

`writel()`/`readl()` không chỉ là wrapper đơn giản. Chúng đảm bảo:
- **Memory barrier:** đảm bảo thứ tự ghi đến hardware đúng như code
- **Byte order:** tự động xử lý endianness giữa CPU và peripheral

## 3. Cấp phát bộ nhớ

Trong kernel không có `malloc()`/`free()`. Thay vào đó là hai họ hàm với hai đặc tính bộ nhớ khác nhau và  nếu chọn sai họ là có khả năng xuất hiện lỗi khó thấy.

**`kmalloc` - liền kề cả ảo lẫn vật lý**

```c
#include <linux/slab.h>

/* Cấp phát, không xoá nội dung cũ */
char *buf = kmalloc(512, GFP_KERNEL);
if (!buf)
    return -ENOMEM;

/* Cấp phát và zero toàn bộ */
struct led_dev *dev = kzalloc(sizeof(*dev), GFP_KERNEL);
if (!dev)
    return -ENOMEM;

kfree(buf);
kfree(dev);
```

- Vùng nhớ liền kề cả ở địa chỉ ảo và địa chỉ vật lý $\rightarrow$ dùng được cho DMA.
- Nhanh vì lấy từ slab allocator.
- Nhưng khó xin khối lớn: kernel phải tìm được dải page vật lý liên tục. Thực tế nên giữ dưới một page (4KB), xin vài trăm KB đã có thể fail khi bộ nhớ bị phân mảnh dù `free` vẫn còn nhiều.

**`vmalloc` - chỉ liền kề ảo**

```c
#include <linux/vmalloc.h>

void *big = vmalloc(2 * 1024 * 1024);   /* 2MB */
if (!big)
    return -ENOMEM;

vfree(big);
```

- Ghép nhiều page rời rạc thành một dải địa chỉ ảo liên tục $\rightarrow$ xin được khối lớn.
- Chậm hơn (phải sửa page table), **không dùng được cho DMA** và ăn vào vùng địa chỉ ảo của kernel.
- Chỉ dùng khi thật sự cần buffer lớn mà hardware không trực tiếp đọc.

Khi không chắc kích thước sẽ lớn tới đâu, `kvmalloc()` thử `kmalloc` trước rồi tự fallback sang `vmalloc`, giải phóng bằng `kvfree()`.

**GFP flags - được phép ngủ hay không**

Tham số thứ hai trả lời đúng một câu hỏi: nếu lúc này không còn bộ nhớ idle thì kernel có được phép cho lời gọi này ngủ để đi thu hồi bộ nhớ không?

| Flag | Có thể sleep | Dùng ở đâu |
|---|---|---|
| `GFP_KERNEL` | Có | process context: `module_init()`, `probe()`, `open()`, `read()`, `write()` |
| `GFP_ATOMIC` | Không | interrupt handler, tasklet, timer callback hoặc đang giữ spinlock |
| `GFP_DMA` | - | kèm thêm khi cần vùng nhớ DMA-able của kiến trúc |

Dùng `GFP_KERNEL` trong interrupt context là lỗi kinh điển: code chạy đúng 99 lần, lần thứ 100 bộ nhớ cạn, allocator gọi `schedule()` trong interrupt context và kernel panic. Phân biệt hai context ở bài [Interrupt](../5.%20interrupt/README.md) mục 3.

Với driver bind vào một thiết bị thì gần như không cần gọi `kzalloc` trực tiếp nữa.

## 4. Quy ước trả lỗi trong kernel

User space có `errno` toàn cục: hàm trả về `-1` rồi người gọi đọc `errno`. Kernel không làm vậy vì một biến toàn cục sẽ bị tranh chấp giữa các CPU và các process. Quy ước của kernel là trả thẳng mã lỗi âm và `0` nghĩa là thành công.

```c
static int my_open(struct inode *inode, struct file *filp)
{
    if (!valid_mode(filp->f_flags))
        return -EINVAL;     /* tham số sai */

    filp->private_data = kzalloc(sizeof(struct session), GFP_KERNEL);
    if (!filp->private_data)
        return -ENOMEM;     /* hết bộ nhớ */

    return 0;               /* thành công */
}
```

Các mã hay gặp khi viết driver:

| Mã | Ý nghĩa | Tình huống điển hình |
|---|---|---|
| `-EINVAL` | tham số không hợp lệ | ioctl command lạ, property trong DT sai định dạng |
| `-ENOMEM` | hết bộ nhớ | `kzalloc` trả NULL |
| `-ENODEV` | không có thiết bị | không tìm thấy hardware ở địa chỉ mong đợi |
| `-EBUSY` | đang bị chiếm | vùng nhớ hoặc chân GPIO đã có chủ |
| `-EFAULT` | con trỏ user space sai | `copy_to_user`/`copy_from_user` fail |
| `-EIO` | lỗi I/O | giao tiếp với chip thất bại |
| `-ETIMEDOUT` | quá hạn | hardware không phản hồi trong thời gian cho phép |
| `-EAGAIN` | thử lại sau | file mở non-blocking mà chưa có dữ liệu |
| `-ERESTARTSYS` | bị signal đánh thức | `wait_event_interruptible` bị ngắt |
| `-EPROBE_DEFER` | chưa tới lúc | provider chưa sẵn sàng, probe lại sau |

**Hàm trả về con trỏ**

Con trỏ không có chỗ nhét số âm nên kernel gói mã lỗi vào chính giá trị con trỏ:

```c
struct clk *clk = devm_clk_get(dev, "fck");
if (IS_ERR(clk))
    return PTR_ERR(clk);    /* lấy lại mã lỗi âm để trả ra ngoài */
```

- `ERR_PTR(-ENOMEM)` - biến mã lỗi thành con trỏ "lỗi"
- `IS_ERR(ptr)` - đúng nếu `ptr` là con trỏ lỗi
- `PTR_ERR(ptr)` - lấy lại mã lỗi từ con trỏ lỗi
- `IS_ERR_OR_NULL(ptr)` - khi hàm có thể trả về cả NULL lẫn con trỏ lỗi

Viết `if (!clk)` cho một hàm trả `ERR_PTR` là sai: con trỏ lỗi không phải NULL nên điều kiện không bao giờ đúng, lỗi lọt qua, và lần dereference ngay sau đó làm kernel oops. Luôn đọc prototype để biết hàm báo lỗi bằng NULL hay bằng `ERR_PTR`.

## 5. Macro `container_of`

Đây là một trong những macro quan trọng nhất trong toàn bộ Linux kernel source. Hiểu `container_of` là hiểu một phần lớn tư duy thiết kế của kernel.

### 5.1. Vấn đề: callback chỉ nhận được một pointer

Kernel gọi vào driver qua callback, và chữ ký của callback do kernel quy định - ta không thêm được tham số nào. Điều đó dẫn tới một tình huống lặp lại ở mọi subsystem: callback chỉ nhận con trỏ tới một struct của kernel, trong khi driver cần cả context của mình (base address đã `ioremap`, irq number, trạng thái thiết bị, lock, buffer...).

```c
/* Ba ví dụ, ba subsystem khác nhau, cùng một vấn đề */
static void timer_callback(struct timer_list *t);
static void work_handler(struct work_struct *work);
static ssize_t brightness_show(struct device *dev, struct device_attribute *attr, char *buf);
```

Cách làm của người mới là khai báo biến global cho mọi thứ cần dùng. Nó chạy được khi hệ thống có đúng một thiết bị và sai ngay khi có hai instance dùng chung một biến.

Cách của kernel là nhúng struct mà callback nhận vào trong struct context của driver, rồi từ con trỏ member tính ngược ra con trỏ struct cha. Ví dụ dưới đây dùng timer nhưng pattern áp dụng y nguyên cho cả ba chữ ký trên.

### 5.2. Giải pháp của kernel

```c
/* Định nghĩa struct chứa toàn bộ context của driver */
struct led_dev {
    void __iomem     *gpio_base;
    int               irq;
    int               led_state;
    struct timer_list timer;   /* Nhúng timer vào trong struct */
};

static struct led_dev my_dev;
```

Khi timer callback được gọi với `struct timer_list *t`, ta biết `t` chính là trường `timer` bên trong `struct led_dev`. `container_of` cho phép tính ngược địa chỉ của struct cha từ địa chỉ của member:

```c
static void timer_callback(struct timer_list *t)
{
    /* Từ pointer đến member timer, tìm ngược ra pointer đến struct led_dev */
    struct led_dev *dev = container_of(t, struct led_dev, timer);

    /* Giờ có thể truy cập toàn bộ context */
    uint32_t val = readl(dev->gpio_base + GPIO_DATAOUT);
    val ^= LED_PIN;
    writel(val, dev->gpio_base + GPIO_DATAOUT);

    mod_timer(&dev->timer, jiffies + HZ);
}
```

### 5.3. Cơ chế hoạt động của `container_of`

```c
#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))
```

`offsetof(type, member)` trả về khoảng cách byte từ đầu struct đến member. Trừ offset đó khỏi địa chỉ của member $\rightarrow$ thu được địa chỉ đầu struct.

Minh họa trong bộ nhớ:

```
Địa chỉ thấp
+-------------------------+  <- &my_dev  (container_of trả về đây)
| gpio_base   (8 bytes)   |
+-------------------------+
| irq         (4 bytes)   |
+-------------------------+
| led_state   (4 bytes)   |
+-------------------------+
| timer       (N bytes)   |  <- t  (kernel truyền vào đây)
+-------------------------+
Địa chỉ cao

container_of(t, struct led_dev, timer)
= t - offsetof(struct led_dev, timer)
= &my_dev
```

### 5.4. `container_of` xuất hiện ở khắp nơi trong kernel

Pattern này không chỉ dùng cho timer. Bất cứ khi nào kernel callback chỉ truyền vào một pointer đến một member cụ thể, `container_of` là cách lấy lại context:

- `struct list_head`- linked list của kernel
- `struct work_struct`- workqueue
- `struct kobject`- device model
- `struct file_operations`- character device

## 6. Managed resources

### 6.1. Vấn đề

`probe()` bình thường xin bốn thứ: bộ nhớ cho context, map thanh ghi, irq và đăng ký interface cho user space. Viết tay thì nó trông như sau:

```c
static int led_probe(struct platform_device *pdev)
{
    struct led_dev *led;
    int ret;

    led = kzalloc(sizeof(*led), GFP_KERNEL);
    if (!led)
        return -ENOMEM;

    led->base = ioremap(res->start, resource_size(res));
    if (!led->base) {
        ret = -ENOMEM;
        goto err_free;
    }

    ret = request_irq(led->irq, led_isr, 0, "led", led);
    if (ret)
        goto err_unmap;

    ret = misc_register(&led->misc);
    if (ret)
        goto err_irq;

    return 0;

err_irq:
    free_irq(led->irq, led);
err_unmap:
    iounmap(led->base);
err_free:
    kfree(led);
    return ret;
}
```

Và `remove()` phải giải phóng theo thứ tự ngược. Hai danh sách đó phải luôn khớp nhau: thêm một tài nguyên mà quên sửa một trong hai chỗ là memory leak - loại bug không crash ngay, chỉ lộ ra sau vài chục lần `insmod`/`rmmod` hoặc bind/unbind.

### 6.2. devres hoạt động thế nào

Mỗi `struct device` giữ một danh sách riêng gọi là devres. Tài nguyên xin bằng các hàm có tiền tố `devm_` được ghi vào danh sách đó kèm hàm giải phóng tương ứng. Khi device detach - `remove()` chạy xong, hoặc `probe()` trả về lỗi - kernel đi hết danh sách và giải phóng theo thứ tự ngược với lúc xin (LIFO), đúng như error path viết tay.

```
probe()                          device detach
  devm_kzalloc         --+         +-- kfree
  devm_ioremap_resource -+ devres  |-- iounmap
  devm_request_irq     --+  list   +-- free_irq
                                   (tháo ngược: irq -> iomem -> mem)
```

Đoạn probe ở trên viết lại:

```c
static int led_probe(struct platform_device *pdev)
{
    struct device *dev = &pdev->dev;
    struct led_dev *led;
    int ret;

    led = devm_kzalloc(dev, sizeof(*led), GFP_KERNEL);
    if (!led)
        return -ENOMEM;

    led->base = devm_platform_ioremap_resource(pdev, 0);
    if (IS_ERR(led->base))
        return PTR_ERR(led->base);

    led->irq = platform_get_irq(pdev, 0);
    if (led->irq < 0)
        return led->irq;

    ret = devm_request_irq(dev, led->irq, led_isr, 0, "led", led);
    if (ret)
        return ret;

    platform_set_drvdata(pdev, led);
    return 0;
}
```

Không còn nhãn `goto`, không còn `kfree`/`iounmap`/`free_irq`. Mỗi điểm `return` giữa đường đều an toàn: những gì đã xin trước đó sẽ được kernel tháo hộ. Đây là lý do driver mới trong kernel source gần như không còn thấy chuỗi `goto err_*`.

### 6.3. Các API thường dùng

| Thủ công | Bản managed |
|---|---|
| `kzalloc` / `kfree` | `devm_kzalloc`, `devm_kcalloc`, `devm_kstrdup` |
| `ioremap` / `iounmap` | `devm_ioremap`, `devm_ioremap_resource`, `devm_platform_ioremap_resource` |
| `request_mem_region` / `release_mem_region` | `devm_request_mem_region` |
| `request_irq` / `free_irq` | `devm_request_irq`, `devm_request_threaded_irq` |
| `clk_get` / `clk_put` | `devm_clk_get`, `devm_clk_get_enabled` |
| `gpio_request` / `gpio_free` | `devm_gpiod_get`, `devm_gpiod_get_optional` |
| `regulator_get` / `regulator_put` | `devm_regulator_get` |
| `input_allocate_device` / `input_free_device` | `devm_input_allocate_device` |
| (tự viết hàm cleanup) | `devm_add_action_or_reset` |

`devm_add_action_or_reset(dev, fn, data)` là cửa thoát cho những API chưa có bản `devm_`: đăng ký thẳng một hàm cleanup của mình vào danh sách devres. Nếu bản thân việc đăng ký thất bại thì nó gọi luôn `fn(data)` để không leak.

```c
static void led_misc_unregister(void *data)
{
    misc_deregister(data);
}

ret = misc_register(&led->misc);
if (ret)
    return ret;

/* Từ đây misc_deregister() sẽ tự chạy khi device detach */
return devm_add_action_or_reset(dev, led_misc_unregister, &led->misc);
```

### 6.4. Khi nào không dùng devm

devres gắn vòng đời tài nguyên vào vòng đời của một `struct device`. Nếu hai thứ đó không trùng nhau thì dùng devm là sai:

- **Chưa có `struct device`.** Module không bind vào device nào như ví dụ ở bài [Kernel Module](../2.%20kernel_module/README.md) thì `module_init()` không có `dev` nào để truyền vào. Phải tự xin và tự giải phóng trong `module_exit()`.
- **Tài nguyên sống lâu hơn device.** Thứ phải tồn tại sau khi device bị gỡ, ví dụ cache dùng chung giữa nhiều instance, không được gắn vào devres của một device cụ thể.
- **Cần giải phóng sớm, giữa đời device.** Buffer chỉ dùng tạm trong `probe()` rồi bỏ: `devm_kzalloc` sẽ giữ nó đến khi device detach. Trường hợp này dùng `kzalloc`/`kfree` ngay trong hàm.
- **Thứ tự tháo đặc biệt.** devres tháo theo LIFO. Nếu hardware đòi một thứ tự khác với thứ tự xin, phải tự điều khiển hoặc chèn `devm_add_action` vào đúng điểm.
