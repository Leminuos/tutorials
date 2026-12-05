`HardFault_Handler` mặc định trong mọi project STM32 chỉ có một vòng lặp vô hạn:

```c
void HardFault_Handler(void)
{
    while (1) {
    }
}
```

Khi chương trình bị treo trong đó, ta chỉ biết là có lỗi, không biết lỗi ở đâu. Nếu đang cắm debugger, call stack trong IDE thường chỉ hiện `HardFault_Handler` và một khung `<signal handler called>`. Nếu thiết bị đang chạy ngoài hiện trường thì còn tệ hơn: nó chỉ đơn giản là ngừng hoạt động.

Bài này trình bày cách viết HardFault handler để tìm ra chính xác dòng code gây lỗi, cách đọc các thanh ghi lỗi của Cortex-M để biết nguyên nhân, và cách lưu thông tin lỗi qua lần reset để phân tích sau. Nội dung áp dụng cho Cortex-M3/M4/M7 (STM32F1, F4, F7, L4, G4, H7...).

## 1. CPU tự lưu lại hiện trường

Khi xảy ra exception (bao gồm cả HardFault), trước khi nhảy vào handler, phần cứng Cortex-M tự động đẩy 8 thanh ghi lên stack đang dùng. Khối dữ liệu này gọi là exception stack frame:

```
Địa chỉ        Thanh ghi
SP + 0x00      R0
SP + 0x04      R1
SP + 0x08      R2
SP + 0x0C      R3
SP + 0x10      R12
SP + 0x14      LR     địa chỉ trả về của hàm đang chạy khi lỗi xảy ra
SP + 0x18      PC     địa chỉ lệnh gây lỗi
SP + 0x1C      xPSR
```

Thanh ghi `PC` được lưu ở `SP + 0x18` chính là thứ ta cần: địa chỉ của lệnh đang chạy khi lỗi xảy ra. `LR` cho biết hàm đó được gọi từ đâu.

Vấn đề là stack đang dùng có thể là một trong hai stack. Cortex-M có hai stack pointer:

- **MSP** (Main Stack Pointer): dùng trong `main()` khi không có RTOS, và trong mọi ISR.
- **PSP** (Process Stack Pointer): RTOS như FreeRTOS dùng cho các task.

Lỗi xảy ra trong một task FreeRTOS thì stack frame nằm trên PSP. Lỗi xảy ra trong `main()` hoặc trong một ISR thì nằm trên MSP. Để biết stack nào, CPU để lại một dấu hiệu trong `LR` lúc vào handler: `LR` chứa một giá trị đặc biệt gọi là `EXC_RETURN` và bit 2 của nó bằng 0 nếu stack frame nằm trên MSP, bằng 1 nếu nằm trên PSP.

## 2. Viết HardFault handler

Handler gồm hai phần. Phần đầu viết bằng assembly để chọn đúng stack pointer vì C không đọc trực tiếp được `LR` và `SP` một cách tin cậy. Phần sau viết bằng C, nhận con trỏ tới stack frame:

```c
// fault.c
typedef struct {
    uint32_t r0, r1, r2, r3, r12, lr, pc, xpsr;
} exc_frame_t;

__attribute__((naked)) void HardFault_Handler(void)
{
    __asm volatile(
        "tst   lr, #4          \n"   // kiểm tra bit 2 của EXC_RETURN
        "ite   eq              \n"
        "mrseq r0, msp         \n"   // bit 2 = 0: frame trên MSP
        "mrsne r0, psp         \n"   // bit 2 = 1: frame trên PSP
        "b     hardfault_c     \n"   // r0 là tham số thứ nhất của hàm C
    );
}
```

`naked` báo cho compiler không sinh ra phần mở đầu/kết thúc hàm (không đẩy thanh ghi lên stack, không thay đổi `SP`) nên khi lệnh đầu tiên chạy, `LR` và `SP` vẫn còn nguyên giá trị CPU để lại. Theo quy ước gọi hàm của ARM, `r0` là tham số thứ nhất nên `hardfault_c` nhận được con trỏ tới stack frame.

```c
__attribute__((used)) void hardfault_c(exc_frame_t *frame)
{
    volatile uint32_t cfsr  = SCB->CFSR;    // nguyên nhân chi tiết
    volatile uint32_t hfsr  = SCB->HFSR;    // trạng thái HardFault
    volatile uint32_t mmfar = SCB->MMFAR;   // địa chỉ gây lỗi MemManage
    volatile uint32_t bfar  = SCB->BFAR;    // địa chỉ gây lỗi BusFault
    volatile uint32_t pc    = frame->pc;
    volatile uint32_t lr    = frame->lr;

    (void)cfsr; (void)hfsr; (void)mmfar; (void)bfar; (void)pc; (void)lr;

    __BKPT(0);                              // dừng tại đây nếu có debugger
    while (1) {
    }
}
```

`used` cần thiết vì `hardfault_c` chỉ được gọi từ assembly, compiler không thấy lời gọi nào và có thể xóa hàm. Các biến khai báo `volatile` để không bị tối ưu mất khi debugger dừng ở `__BKPT` có thể xem ngay giá trị của chúng trong cửa sổ Variables.

:::note Cortex-M0/M0+
Cortex-M0/M0+ không có lệnh `ite` và các lệnh có điều kiện. Phần assembly phải viết bằng lệnh rẽ nhánh:

```c
"movs r0, #4      \n"
"mov  r1, lr      \n"
"tst  r0, r1      \n"
"beq  1f          \n"
"mrs  r0, psp     \n"
"b    hardfault_c \n"
"1:               \n"
"mrs  r0, msp     \n"
"b    hardfault_c \n"
```

Cortex-M0 cũng không có các thanh ghi `CFSR`, `HFSR`, `MMFAR`, `BFAR` nên chỉ có `PC` và `LR` trong stack frame để phân tích.
:::

## 3. Từ PC ra dòng code

Giả sử debugger dừng lại và cho thấy:

```
pc = 0x08001A3C
lr = 0x08000F21
```

Dùng công cụ `addr2line` của toolchain để tra ngược địa chỉ ra hàm và dòng code. File `.elf` phải được build với `-g`:

```
$ arm-none-eabi-addr2line -e Debug/firmware.elf -f -p 0x08001A3C 0x08000F20
sensor_read_all at ../Core/Src/sensor.c:87
app_poll at ../Core/Src/app.c:42
```

Lỗi xảy ra ở dòng 87 của `sensor.c` trong hàm `sensor_read_all` được gọi từ dòng 42 của `app.c`.

`LR` luôn có bit 0 bằng 1 (đánh dấu chế độ Thumb) nên trừ đi 1 trước khi tra: `0x08000F21` thành `0x08000F20`. `LR` trỏ tới lệnh ngay sau lệnh gọi hàm nên dòng được in ra là dòng gọi hàm hoặc dòng ngay sau nó.

Nếu cần xem chính xác lệnh máy nào gây lỗi thì dùng `objdump`:

```
$ arm-none-eabi-objdump -d -S Debug/firmware.elf | grep -B 10 "8001a3c:"
```

Trong GDB, lệnh `info line *0x08001A3C` và `list *0x08001A3C` làm cùng việc.

## 4. Đọc nguyên nhân từ CFSR

`PC` cho biết lỗi ở đâu, thanh ghi `CFSR` (Configurable Fault Status Register, địa chỉ `0xE000ED28`) cho biết lỗi là gì. Nó gồm ba phần, mỗi phần ứng với một loại lỗi:

```
CFSR
31                 16 15          8 7           0
+--------------------+-------------+-------------+
|   UFSR (Usage)     | BFSR (Bus)  | MMFSR (Mem) |
+--------------------+-------------+-------------+
```

Các bit thường gặp và nguyên nhân tương ứng:

| Bit | Tên | Ý nghĩa | Nguyên nhân thường gặp |
|---|---|---|---|
| 0 | IACCVIOL | MemManage: lấy lệnh từ vùng cấm | Nhảy tới vùng không được thực thi (MPU) |
| 1 | DACCVIOL | MemManage: truy cập dữ liệu vùng cấm | Vi phạm vùng bảo vệ MPU, tràn stack có MPU guard |
| 7 | MMARVALID | `MMFAR` chứa địa chỉ gây lỗi | |
| 8 | IBUSERR | BusFault khi lấy lệnh | Nhảy tới địa chỉ không tồn tại |
| 9 | PRECISERR | BusFault chính xác khi đọc/ghi dữ liệu | Đọc/ghi địa chỉ không tồn tại, con trỏ rác |
| 10 | IMPRECISERR | BusFault không chính xác | Ghi vào địa chỉ không tồn tại (qua bộ đệm ghi) |
| 12 | STKERR | BusFault khi đẩy stack frame | Tràn stack |
| 15 | BFARVALID | `BFAR` chứa địa chỉ gây lỗi | |
| 16 | UNDEFINSTR | Lệnh không xác định | Nhảy vào vùng dữ liệu, stack bị hỏng, con trỏ hàm rác |
| 17 | INVSTATE | Trạng thái không hợp lệ | Gọi con trỏ hàm có bit 0 bằng 0, thường là con trỏ hàm `NULL` |
| 18 | INVPC | Giá trị trả về không hợp lệ | `EXC_RETURN` bị hỏng, stack bị ghi đè |
| 19 | NOCP | Không có coprocessor | Dùng lệnh FPU khi FPU chưa được bật |
| 24 | UNALIGNED | Truy cập không căn lề | `LDRD`/`LDM` vào địa chỉ lẻ, ép kiểu con trỏ sai |
| 25 | DIVBYZERO | Chia cho 0 | Chỉ khi đã bật bẫy chia cho 0 |

Thanh ghi `HFSR` bổ sung thêm: bit 30 (`FORCED`) bằng 1 nghĩa là lỗi thật sự là một trong các lỗi ở `CFSR` nhưng bị "nâng cấp" thành HardFault vì handler riêng của nó chưa được bật. Bit 1 (`VECTTBL`) bằng 1 nghĩa là CPU không đọc được bảng vector ngắt.

### Một số tình huống điển hình

**Gọi con trỏ hàm NULL**:

```
CFSR = 0x00020000   (INVSTATE)
pc   = 0x00000000
lr   = 0x08000F21
```

`PC` bằng 0 nên không tra được gì, nhưng `LR` cho biết nơi đã gọi con trỏ hàm đó. Khi `PC` là giá trị vô nghĩa, hãy nhìn `LR`.

**Đọc qua con trỏ chưa khởi tạo**:

```
CFSR = 0x00008200   (PRECISERR + BFARVALID)
BFAR = 0xCCCCCCCC
pc   = 0x08001A3C
```

`BFAR` cho biết địa chỉ đã cố truy cập. Một giá trị như `0xCCCCCCCC` hay `0xA5A5A5A5` là dấu hiệu của bộ nhớ chưa khởi tạo hoặc đã bị ghi đè bằng mẫu tô (FreeRTOS tô stack bằng `0xA5`).

**Ghi vào địa chỉ không tồn tại**:

```
CFSR = 0x00000400   (IMPRECISERR)
```

Lỗi "không chính xác" xảy ra vì Cortex-M3/M4 có bộ đệm ghi: lệnh ghi được đưa vào bộ đệm và CPU chạy tiếp vài lệnh trước khi bus báo lỗi. `PC` lúc này trỏ tới một lệnh sau lệnh gây lỗi và `BFAR` không hợp lệ. Để tìm đúng lệnh, tạm tắt bộ đệm ghi khi debug, lỗi sẽ trở thành `PRECISERR` với `PC` chính xác:

```c
SCnSCB->ACTLR |= SCnSCB_ACTLR_DISDEFWBUF_Msk;   // chỉ dùng khi debug, làm chậm CPU
```

Cách này áp dụng cho Cortex-M3/M4. Cortex-M7 có cơ chế khác, không dùng bit này.

## 5. Bật các fault handler riêng và bẫy thêm lỗi

Mặc định, UsageFault, BusFault và MemManage đều bị tắt, mọi lỗi đều thành HardFault. Bật chúng lên để có handler riêng cho từng loại (nên dùng chung một hàm phân tích như `hardfault_c`):

```c
SCB->SHCSR |= SCB_SHCSR_USGFAULTENA_Msk
            | SCB_SHCSR_BUSFAULTENA_Msk
            | SCB_SHCSR_MEMFAULTENA_Msk;
```

Hai lỗi mặc định không được báo mà nên bật trong giai đoạn phát triển:

```c
SCB->CCR |= SCB_CCR_DIV_0_TRP_Msk;      // chia số nguyên cho 0 gây UsageFault
SCB->CCR |= SCB_CCR_UNALIGN_TRP_Msk;    // mọi truy cập không căn lề gây UsageFault
```

Không có `DIV_0_TRP`, phép chia số nguyên cho 0 trên Cortex-M3/M4 âm thầm trả về 0, chương trình chạy tiếp với kết quả sai mà không ai biết. Bật `UNALIGN_TRP` cần cẩn thận vì một số thư viện (kể cả `memcpy` tối ưu) cố ý dùng truy cập không căn lề, nên chỉ bật khi debug.

## 6. Lưu thông tin lỗi qua lần reset

Với thiết bị chạy ngoài hiện trường, không có debugger để dừng ở `__BKPT`. Cách làm là ghi thông tin lỗi vào vùng RAM `.noinit` (xem bài về section đặc biệt), reset chip, và in ra hoặc gửi về server ở lần khởi động tiếp theo:

```c
__attribute__((used)) void hardfault_c(exc_frame_t *frame)
{
    retained.fault_pc   = frame->pc;
    retained.fault_lr   = frame->lr;
    retained.fault_cfsr = SCB->CFSR;
    retained.fault_bfar = SCB->BFAR;

    if (CoreDebug->DHCSR & CoreDebug_DHCSR_C_DEBUGEN_Msk) {
        __BKPT(0);                  // có debugger: dừng lại để xem
    }
    NVIC_SystemReset();             // không có debugger: khởi động lại
}
```

```c
// main.c, sau retained_init()
if (retained.fault_pc != 0) {
    printf("Last crash: PC=0x%08lX LR=0x%08lX CFSR=0x%08lX BFAR=0x%08lX\r\n",
           retained.fault_pc, retained.fault_lr, retained.fault_cfsr, retained.fault_bfar);
    retained.fault_pc = 0;
}
```

Kiểm tra `C_DEBUGEN` trước khi gọi `__BKPT` là cần thiết: thực thi lệnh `BKPT` khi không có debugger kết nối sẽ gây ra một HardFault khác ngay bên trong HardFault handler, CPU rơi vào trạng thái lockup và chỉ thoát ra được khi reset.

Chỉ với `PC`, `LR` và file `.elf` của đúng phiên bản firmware đó, `addr2line` sẽ chỉ ra dòng code gây lỗi. Vì vậy hãy lưu lại file `.elf` của mọi bản firmware đã phát hành.

## 7. Với FreeRTOS

Lỗi trong task FreeRTOS thường do tràn stack của task, khi đó stack frame có thể đã bị hỏng và `PC` không đáng tin. Bật kiểm tra tràn stack trong `FreeRTOSConfig.h` để bắt lỗi trước khi nó thành HardFault:

```c
#define configCHECK_FOR_STACK_OVERFLOW  2
```

```c
void vApplicationStackOverflowHook(TaskHandle_t task, char *name)
{
    (void)task;
    printf("Stack overflow in task %s\r\n", name);
    __disable_irq();
    while (1) {
    }
}
```

Mức 2 kiểm tra cả con trỏ stack lẫn 16 byte cuối của vùng stack (được tô sẵn bằng mẫu `0xA5`) mỗi lần chuyển task. Hàm `uxTaskGetStackHighWaterMark()` cho biết mỗi task còn dư bao nhiêu stack, giúp chọn kích thước stack hợp lý thay vì đoán.
