
Ở userspace, workflow debug rất quen thuộc: attach GDB, đặt breakpoint, chạy từng dòng, inspect biến. Workflow này gần như không áp dụng được trong kernel vì một lý do căn bản:

**Khi GDB dừng execution tại breakpoint, toàn bộ kernel dừng theo** - scheduler không chạy, interrupt không được xử lý, watchdog timer không được reset. Sau vài giây, hệ thống treo hoặc reboot.

## 1. Các lựa chọn debug kernel

**Trace32:** công cụ mạnh nhất, dùng trong môi trường professional. Kết nối qua JTAG, có hardware debug unit riêng nên có thể dừng CPU mà không làm treo hệ thống. Nhược điểm: cần mua cả hardware lẫn software license, chi phí cao.

**JTAG thông thường (OpenOCD + GDB):** đi qua hardware debug module của SoC, ổn định hơn software GDB thuần túy. Thường dùng trong giai đoạn bringup boa:rd debug bootloader, early kernel init. Vẫn có giới hạn khi kernel đang chạy đầy đủ.

**printk:** công cụ thực tế nhất cho driver development hàng ngày. Không cần hardware đặc biệt, luôn hoạt động, không làm thay đổi timing của hệ thống.

## 2. Chiến lược dùng printk hiệu quả

Khi dung `printk` thì log sẽ được lưu vào ring buffer của kernel, đọc khi cần - không in liên tục ra terminal.

Đối với `printk`, nó được gán với log level. Có tám log level, log level càng thấp thì độ ưu tiên càng cao.

Các log level này tương ứng với các macro được định nghĩa trong file header `kern_levels.h`.

![kernel-log-level](img/kernel-log-level.png)

Để có thể sử dụng log level, ta làm như sau:

```c
/* In với log level phù hợp */
printk(KERN_ERR  "Lỗi nghiêm trọng: ioremap failed\n");   /* Luôn hiện */
printk(KERN_INFO "Module loaded successfully\n");         /* Thông tin */
printk(KERN_DEBUG "GPIO val = 0x%08x\n", val);            /* Chỉ khi debug */
```

hoặc nếu không thêm log level như sau thì mặc định của nó là `CONFIG_MESSAGE_LOGLEVEL_DEFAULT` tương ứng với 4:

```c
printk(“Hello this is kernel code running \n”);
```

Chỉ bật `KERN_DEBUG` khi cần - log nhiều quá làm chậm hệ thống và che lấp log quan trọng:

```bash
# Bật log level debug cho module cụ thể
echo "module my_driver +p" > /sys/kernel/debug/dynamic_debug/control

# Đọc 20 log mới nhất
dmesg | tail -20

# Đọc 20 log đầu tiên
dmesg | head -20

# Theo dõi log real-time
dmesg -w
```

## 3. Heisenbug trong kernel - bug biến mất khi thêm log

Đây là hiện tượng ta sẽ gặp sớm hay muộn trong kernel development. Một bug race condition hoặc timing-sensitive chỉ xuất hiện khi không có log - vừa thêm `printk()` vào để debug, bug biến mất.

Lý do: `printk()` không phải là hàm nhanh. Nó acquire lock để ghi vào ring buffer, tạo ra memory barrier, và thay đổi timing của toàn bộ đoạn code xung quanh. Race condition vốn phụ thuộc vào timing chính xác - một `printk()` có thể làm thay đổi timing đủ để race không còn xảy ra nữa.

Khi gặp tình huống này:

```c
/* Thay vì printk trực tiếp, dùng trace_printk - nhanh hơn nhiều */
trace_printk("GPIO val = 0x%08x\n", val);
```

```bash
# Đọc trace buffer
cat /sys/kernel/debug/tracing/trace
```

`trace_printk()` ghi vào ftrace buffer thay vì ring buffer - nhanh hơn đáng kể, ít ảnh hưởng timing hơn.

## 4. Đọc kernel panic message

Khi kernel module crash, đây là thông tin quan trọng nhất anh có. Ví dụ một panic thực tế:

```
BUG: unable to handle kernel NULL pointer dereference at 00000000
IP: [<bf000018>] button_handler+0x18/0x30 [my_driver]
Call Trace:
 [<c0521234>] handle_irq_event+0x44/0x60
 [<c0522abc>] generic_handle_irq+0x2c/0x40
 [<c0523def>] irq_exit+0x8c/0xa0
```

Cách đọc:
- **`NULL pointer dereference`:** dereference con trỏ NULL
- **`button_handler+0x18`:** crash xảy ra tại offset `0x18` trong hàm `button_handler`
- **Call Trace:** chuỗi hàm dẫn đến crash, đọc từ trên xuống

Tìm chính xác dòng code bị crash:

```bash
# Dùng addr2line với file .ko có debug symbol
arm-none-linux-gnueabihf-addr2line -e my_driver.ko 0x18
# Output: /home/user/my_driver.c:42
```

## 5. Debug chuyên biệt ở các bài khác

Bài này tập trung vào công cụ debug dùng được cho mọi loại driver. Những mục debug gắn với một chủ đề cụ thể nằm ở chính bài đó:

| Chủ đề | Công cụ | Ở đâu |
|---|---|---|
| Device model, udev | `udevadm info`, `udevadm monitor`, bind/unbind | [bài 3](../3.%20device_model/README.md) |
| Interrupt | `/proc/interrupts` | [bài 5](../5.%20interrupt/README.md) |
| Device Tree | `/sys/firmware/devicetree`, `fdtget` | [bài 6](../6.%20device_tree/README.md) |
| Platform driver, probe | bind/unbind, `devices_deferred` | [bài 7](../7.%20platform_driver/README.md) |
| Pin muxing | `debugfs/pinctrl`, dump pad control register | [bài 9](../9.%20pin_muxing/README.md) |
