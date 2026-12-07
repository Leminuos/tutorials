Mặc định compiler và linker tự quyết định mọi thứ nằm ở đâu: code vào `.text` trong Flash, biến có giá trị khởi tạo vào `.data` (startup chép giá trị từ Flash sang RAM), biến bằng 0 vào `.bss` (startup xóa về 0). Phần lớn thời gian như vậy là đủ. Nhưng có những tình huống ta cần kiểm soát chính xác hơn:

- Một biến phải giữ nguyên giá trị sau khi chip reset để biết lần trước bị crash ở đâu hoặc để nhắn cho bootloader.
- Một hàm phải chạy từ RAM vì trong lúc nó chạy, Flash đang bận xóa.
- Một mảng lớn nên nằm trong vùng RAM riêng để giải phóng RAM chính hoặc để truy cập nhanh hơn.

Cả ba đều làm bằng cùng một công cụ đã dùng ở bài tự đăng ký handler bằng section: `__attribute__((section(...)))` kết hợp với linker script.

## 1. Startup làm gì với RAM

Để hiểu vì sao cần section đặc biệt, ta nhớ lại `Reset_Handler` trong file startup STM32 làm gì trước khi gọi `main()`:

```
Flash                                RAM
+------------------+                 +------------------+
| .isr_vector      |                 |                  |
| .text            |    chép   +---> | .data            |  _sdata .. _edata
| .rodata          |           |     +------------------+
| giá trị đầu .data| ----------+     | .bss             |  _sbss .. _ebss
+------------------+                 +------------------+
                                     | heap / stack     |
                                     +------------------+
```

Sau mỗi lần reset, bất kể là cấp nguồn, nhấn nút reset, watchdog hay `NVIC_SystemReset()`, toàn bộ `.data` bị ghi đè bằng giá trị ban đầu và toàn bộ `.bss` bị xóa về 0. Biến toàn cục không thể nhớ được gì qua một lần reset.

Nhưng bản thân RAM thì không mất dữ liệu khi reset, miễn là chip vẫn còn được cấp điện. Chỉ là startup đã chủ động xóa nó. Nếu đặt biến vào một vùng mà startup không đụng tới, biến sẽ sống sót qua reset.

## 2. Section .noinit: biến không bị xóa khi reset

### 2.1. Khai báo vùng nhớ

Thêm vào linker script một output section mới, đặt sau `.bss`:

```ld
  .bss :
  {
    /* ... giữ nguyên ... */
  } >RAM

  .noinit (NOLOAD) :
  {
    . = ALIGN(4);
    *(.noinit)
    *(.noinit*)
    . = ALIGN(4);
  } >RAM
```

Từ khóa `NOLOAD` báo cho linker rằng section này không có nội dung ban đầu: không chiếm chỗ trong file `.bin` và không ai khởi tạo nó. Section nằm ngoài khoảng `_sdata.._edata` và `_sbss.._ebss` nên startup không chép, cũng không xóa.

Trong code:

```c
#define NOINIT __attribute__((section(".noinit")))
```

### 2.2. Ví dụ: đếm số lần reset và nguyên nhân

Khi cấp nguồn lần đầu, RAM chứa giá trị ngẫu nhiên. Vì vậy dữ liệu trong `.noinit` luôn đi kèm một số magic để phân biệt dữ liệu hợp lệ từ lần chạy trước với rác sau khi cấp nguồn:

```c
// retained.h
#define RETAINED_MAGIC  0x5AFEC0DEu

typedef struct {
    uint32_t magic;
    uint32_t boot_count;          // tổng số lần khởi động
    uint32_t watchdog_resets;     // số lần bị watchdog reset
    uint32_t fault_pc;            // thông tin HardFault lần gần nhất
    uint32_t fault_lr;
    uint32_t fault_cfsr;
    uint32_t fault_bfar;
    uint32_t boot_request;        // yêu cầu gửi cho bootloader
} retained_t;

extern retained_t retained;
void retained_init(void);
```

```c
// retained.c
NOINIT retained_t retained;

void retained_init(void)
{
    if (retained.magic != RETAINED_MAGIC) {
        memset(&retained, 0, sizeof(retained));
        retained.magic = RETAINED_MAGIC;
    }

    retained.boot_count++;

    if (__HAL_RCC_GET_FLAG(RCC_FLAG_IWDGRST)) {
        retained.watchdog_resets++;
    }
    __HAL_RCC_CLEAR_RESET_FLAGS();    // xóa cờ để lần sau đọc đúng
}
```

```c
// main.c
int main(void)
{
    HAL_Init();
    SystemClock_Config();
    retained_init();

    printf("boot #%lu, watchdog resets: %lu\r\n", retained.boot_count, retained.watchdog_resets);
    if (retained.fault_pc != 0) {
        printf("last HardFault at PC = 0x%08lX\r\n", retained.fault_pc);
        retained.fault_pc = 0;
    }
    // ...
}
```

Trường `fault_pc` được ghi trong HardFault handler ngay trước khi reset chip. Nhờ `.noinit`, sau khi chip khởi động lại ta vẫn in được địa chỉ gây lỗi, kể cả khi thiết bị đang chạy ngoài hiện trường và không có debugger.

### 2.3. Ví dụ: nhắn cho bootloader

Ứng dụng nhận lệnh cập nhật firmware qua UART và cần báo cho bootloader rằng lần khởi động tới hãy ở lại chế độ cập nhật thay vì nhảy vào ứng dụng:

```c
// Ứng dụng
#define BOOT_REQUEST_UPDATE  0xB007B007u

void enter_update_mode(void)
{
    retained.boot_request = BOOT_REQUEST_UPDATE;
    NVIC_SystemReset();
}
```

```c
// Bootloader
if (retained.boot_request == BOOT_REQUEST_UPDATE) {
    retained.boot_request = 0;
    run_update_mode();
} else {
    jump_to_application();
}
```

Bootloader và ứng dụng là hai chương trình được build riêng nên cả hai phải đặt `retained` ở cùng một địa chỉ. Cách chắc chắn nhất là tách hẳn một vùng nhỏ ở cuối RAM trong khối `MEMORY` của cả hai linker script:

```ld
MEMORY
{
  FLASH  (rx)  : ORIGIN = 0x08000000, LENGTH = 512K
  RAM    (xrw) : ORIGIN = 0x20000000, LENGTH = 128K - 256
  NOINIT (rw)  : ORIGIN = 0x2001FF00, LENGTH = 256
}

  .noinit (NOLOAD) :
  {
    *(.noinit)
  } >NOINIT
```

Như vậy vùng `.noinit` luôn bắt đầu ở `0x2001FF00`, không phụ thuộc vào kích thước `.data` hay `.bss` của từng chương trình. Struct `retained_t` dùng chung một header cho cả hai bên.

:::note Backup register
Nhiều dòng STM32 có các thanh ghi backup trong khối RTC (`RTC->BKP0R`, `RTC->BKP1R`...). Chúng cũng giữ giá trị qua reset, thậm chí giữ được cả khi mất nguồn chính nếu có pin VBAT. Với một cờ 32 bit đơn giản như `boot_request`, backup register là lựa chọn gọn hơn. `.noinit` phù hợp khi cần lưu nhiều dữ liệu hơn.
:::

:::warning RAM có ECC
Một số dòng như STM32H7, STM32G4 có ECC hoặc parity trên RAM. Đọc một ô nhớ chưa từng được ghi kể từ lúc cấp nguồn có thể gây lỗi ECC. Với các dòng này, đọc reference manual để biết vùng RAM nào an toàn để dùng làm `.noinit`.
:::

## 3. Section .RamFunc: chạy hàm từ RAM

### 3.1. Khi nào cần

Trên STM32F4 chỉ có một bank Flash, trong lúc xóa một sector, mọi lệnh đọc Flash đều bị chặn lại chờ. CPU lấy lệnh từ Flash nên cũng đứng yên theo. Không có ngắt nào được xử lý, kể cả ngắt UART đang nhận dữ liệu.

Nếu hàm điều khiển việc xóa/ghi và vòng lặp chờ nằm trong RAM, CPU vẫn tiếp tục chạy trong lúc Flash bận. Đây là yêu cầu bắt buộc với bootloader hoặc tính năng lưu cấu hình vào Flash khi hệ thống còn phải phản hồi trong lúc ghi.

Lý do thứ hai là tốc độ. Flash có wait state, dù bộ tăng tốc ART che bớt phần lớn độ trễ, thời gian thực thi vẫn không hoàn toàn cố định. RAM không có wait state nên các ISR cần thời gian thực thi chính xác đôi khi được đặt vào RAM.

### 3.2. Cách làm

Linker script sinh ra đã chuẩn bị sẵn chỗ cho việc này. Nhìn vào section `.data`:

```ld
  .data :
  {
    . = ALIGN(4);
    _sdata = .;
    *(.data)
    *(.data*)
    *(.RamFunc)        /* hàm đặt vào section .RamFunc */
    *(.RamFunc*)
    . = ALIGN(4);
    _edata = .;
  } >RAM AT> FLASH
```

Section `.RamFunc` nằm trong `.data`, nghĩa là được đối xử y như biến có giá trị khởi tạo: mã máy được lưu trong Flash (`AT> FLASH`), startup chép nó sang RAM cùng lúc với dữ liệu `.data` và mọi lời gọi hàm đều nhảy tới địa chỉ trong RAM (`>RAM`). Ta chỉ cần đặt hàm vào section đó:

```c
#define RAMFUNC __attribute__((section(".RamFunc"), noinline))

RAMFUNC static void flash_wait_busy(void)
{
    while (FLASH->SR & FLASH_SR_BSY) {

    }
}

RAMFUNC void flash_erase_sector(uint32_t sector)
{
    flash_wait_busy();
    FLASH->CR &= ~(FLASH_CR_PSIZE | FLASH_CR_SNB);
    FLASH->CR |= FLASH_PSIZE_WORD | FLASH_CR_SER | (sector << FLASH_CR_SNB_Pos);
    FLASH->CR |= FLASH_CR_STRT;
    flash_wait_busy();
    FLASH->CR &= ~FLASH_CR_SER;
}
```

`noinline` ngăn compiler chép thân hàm vào nơi gọi, nếu không hàm sẽ vẫn chạy từ Flash dù đã gắn section.

Kiểm tra bằng `arm-none-eabi-nm`, hàm phải có địa chỉ trong vùng `0x2000xxxx`:

```
$ arm-none-eabi-nm firmware.elf | grep flash_
20000120 T flash_erase_sector
200000f8 t flash_wait_busy
```

Một chi tiết thú vị: Flash nằm ở `0x08000000`, RAM ở `0x20000000`, cách nhau 384 MB. Lệnh `BL` của Thumb-2 chỉ nhảy được trong khoảng ±16 MB nên linker tự chèn một đoạn code nhỏ gọi là veneer để nhảy xa. Ta không phải làm gì nhưng sẽ thấy các symbol dạng `__flash_erase_sector_veneer` trong file map.

:::warning Mọi thứ được gọi trong lúc Flash busy cũng phải ở RAM
Nếu `flash_erase_sector` gọi một hàm khác nằm trong Flash (ví dụ `HAL_GetTick()` để kiểm tra timeout), CPU sẽ lại bị chặn khi gọi hàm đó. Tương tự, khi có ngắt xảy ra, CPU đọc địa chỉ ISR từ bảng vector trong Flash. Muốn ngắt vẫn chạy trong lúc xóa Flash thì cả bảng vector và các ISR liên quan đều phải nằm trong RAM. Nếu không cần phục vụ ngắt, cách đơn giản là tắt ngắt trong lúc xóa.
:::

HAL của ST cũng dùng kỹ thuật này: macro `__RAM_FUNC` trong `stm32xxxx_hal_def.h` đặt hàm vào `.RamFunc` và một số hàm Flash của HAL ở các dòng có tính năng tương ứng được khai báo bằng nó.

## 4. Vùng RAM riêng: CCM và DTCM

Nhiều dòng STM32 có nhiều vùng RAM nằm ở các địa chỉ khác nhau, với đặc tính khác nhau:

| Dòng | Vùng | Địa chỉ | Đặc điểm |
|---|---|---|---|
| STM32F405/407/429 | CCM RAM 64 KB | `0x10000000` | Chỉ CPU truy cập được, DMA không truy cập được |
| STM32F7/H7 | DTCM | `0x20000000` | Nối thẳng vào CPU, không qua cache, nhanh nhất |
| STM32F7/H7 | ITCM | `0x00000000` | Dành cho code cần chạy nhanh |

Linker script mặc định thường chỉ dùng vùng RAM chính. CCM 64 KB trên STM32F407 bị bỏ trống, trong khi đó là gần 1/3 tổng RAM của chip. Để dùng nó, khai báo vùng trong `MEMORY` và một section:

```ld
MEMORY
{
  CCMRAM (xrw) : ORIGIN = 0x10000000, LENGTH = 64K
  RAM    (xrw) : ORIGIN = 0x20000000, LENGTH = 128K
  FLASH  (rx)  : ORIGIN = 0x08000000, LENGTH = 1024K
}

  .ccmram (NOLOAD) :
  {
    . = ALIGN(4);
    *(.ccmram)
    *(.ccmram*)
    . = ALIGN(4);
  } >CCMRAM
```

```c
#define CCMRAM __attribute__((section(".ccmram")))

CCMRAM static float fft_work[2048];       // mảng làm việc 8 KB cho FFT
CCMRAM static uint8_t log_history[16384]; // lịch sử log
```

Section dùng `NOLOAD` nên startup không khởi tạo các biến này. Giá trị ban đầu là rác, nếu cần giá trị 0 thì tự `memset` trong hàm init.

Ứng dụng phổ biến là đặt heap của FreeRTOS vào CCM. Bật `configAPPLICATION_ALLOCATED_HEAP = 1` trong `FreeRTOSConfig.h` rồi tự khai báo mảng heap:

```c
CCMRAM uint8_t ucHeap[configTOTAL_HEAP_SIZE];
```

Toàn bộ stack của các task và các đối tượng FreeRTOS giờ nằm trong CCM, nhường RAM chính cho các buffer DMA.

:::warning DMA không truy cập được CCM
Trên STM32F4, CCM chỉ nối với bus dữ liệu của CPU. Nếu đặt buffer UART/SPI/ADC dùng DMA vào CCM, DMA sẽ báo lỗi truyền và dữ liệu không bao giờ tới. Lỗi này rất khó nhận ra khi heap FreeRTOS nằm trong CCM: một buffer cấp phát bằng `pvPortMalloc` hoặc khai báo trong stack của task rồi đưa cho DMA sẽ không hoạt động. Buffer DMA luôn phải nằm trong RAM chính.
:::

## 5. Xem kết quả trong file map

Sau khi build, kiểm tra xem các section đã nằm đúng chỗ chưa bằng `arm-none-eabi-size -A`:

```
$ arm-none-eabi-size -A firmware.elf
section           size         addr
.isr_vector        452    134217728
.text            18736    134218240
.rodata           1204    134236976
.data              312    536870912
.bss              2840    536871224
.noinit             20    536874064
.ccmram          24576    268435456
```

Địa chỉ được in ở hệ thập phân: `134217728` là `0x08000000` (Flash), `536870912` là `0x20000000` (RAM), `268435456` là `0x10000000` (CCM). File `.map` cho biết thêm từng biến, từng hàm nằm ở địa chỉ nào và đến từ file object nào.
