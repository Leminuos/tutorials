Cortex-M4F và M7 có bộ xử lý số thực (FPU), phép tính `float` chạy gần nhanh như số nguyên. Nhưng Cortex-M0, M0+ và M3, vốn có mặt trong rất nhiều chip giá rẻ như STM32F0, STM32G0, STM32F1, STM32L0, thì không có FPU. Trên các chip này mỗi phép tính `float` được thư viện giả lập bằng phần mềm, tốn hàng chục tới hàng trăm chu kỳ và kéo theo vài KB Flash cho thư viện số thực.

**Số fixed-point** là cách biểu diễn số thực bằng số nguyên để mọi phép tính chỉ dùng lệnh số nguyên. Bài này trình bày từ cách đơn giản nhất tới định dạng Q tổng quát, với các ví dụ đọc ADC, lọc tín hiệu trên STM32.

## 1. Cách đơn giản nhất

Trước khi nghĩ tới fixed-point, hãy xem bài toán có tránh được số thực không. Rất nhiều trường hợp chỉ cần đổi đơn vị: dùng milivolt thay cho volt, phần trăm độ C thay cho độ C, miliampe thay cho ampe.

Đọc cảm biến LM35 (10 mV/°C) qua ADC 12 bit, điện áp tham chiếu 3.3 V:

```c
// raw = 315
// Dùng float
float volt = raw * 3.3f / 4095.0f;
float temp = volt * 100.0f;                      // 25.38 °C

// Dùng số nguyên: milivolt và phần trăm độ
int32_t mv         = (int32_t)raw * 3300 / 4095; // 253 mV
int32_t temp_centi = mv * 10;                    // 2530 = 25.30 °C
```

Khi in ra thì tách phần nguyên và phần thập phân:

```c
printf("%ld.%02ld C\r\n", temp_centi / 100, temp_centi % 100);   // 25.30 C
```

Cách này không cần thư viện số thực, không cần cờ `-u _printf_float` và mọi người đọc code đều hiểu. Chú ý thứ tự phép tính: luôn nhân trước, chia sau để không mất độ chính xác và kiểm tra kết quả nhân không vượt quá giới hạn của kiểu dữ liệu.

Nhưng đổi đơn vị chỉ phù hợp khi phép tính chủ yếu là cộng trừ và nhân/chia với hằng số. Với bộ lọc, bộ điều khiển PID hay các phép nhân hai số thực với nhau, cần một cách biểu diễn tổng quát hơn.

## 2. Định dạng Q

### Ý tưởng

Thay vì nhân với 10 hay 100, ta nhân với lũy thừa của 2. Một số Q16.16 là một số nguyên 32 bit có dấu, trong đó 16 bit cao là phần nguyên và 16 bit thấp là phần thập phân. Giá trị thật bằng giá trị nguyên chia cho 2^16 = 65536:

```
giá trị thật = raw / 65536

1.0     -> raw = 65536       = 0x0001_0000
1.5     -> raw = 98304       = 0x0001_8000
0.25    -> raw = 16384       = 0x0000_4000
-2.25   -> raw = -147456     = 0xFFFD_C000
```

Dùng lũy thừa của 2 vì phép nhân/chia cho 2^16 chỉ là phép dịch bit 16 vị trí, nhanh hơn nhiều so với nhân/chia cho 100.

Ký hiệu Q*m*.*n* nghĩa là *m* bit phần nguyên (tính cả bit dấu) và *n* bit phần thập phân. Mỗi định dạng đánh đổi giữa phạm vi và độ phân giải:

| Định dạng | Kiểu lưu trữ | Phạm vi | Độ phân giải |
|---|---|---|---|
| Q15 (Q1.15) | `int16_t` | -1 tới gần 1 | 1/32768 ≈ 0.00003 |
| Q31 (Q1.31) | `int32_t` | -1 tới gần 1 | ≈ 0.0000000005 |
| Q16.16 | `int32_t` | -32768 tới gần 32768 | 1/65536 ≈ 0.000015 |
| Q24.8 | `int32_t` | khoảng ±8 triệu | 1/256 ≈ 0.004 |

Q15 và Q31 dùng nhiều trong xử lý tín hiệu (âm thanh, bộ lọc) vì tín hiệu thường được chuẩn hóa về khoảng -1..1. Q16.16 là lựa chọn đa dụng cho đại lượng vật lý.

### Các phép tính cơ bản

```c
// q16.h
typedef int32_t q16_t;

#define Q16_ONE             (1 << 16)
#define Q16_FROM_INT(x)     ((q16_t)((x) * Q16_ONE))
#define Q16_FROM_FLOAT(x)   ((q16_t)((x) * 65536.0 + ((x) >= 0 ? 0.5 : -0.5)))

static inline q16_t q16_mul(q16_t a, q16_t b)
{
    return (q16_t)(((int64_t)a * b) >> 16);
}

static inline q16_t q16_div(q16_t a, q16_t b)
{
    return (q16_t)(((int64_t)a * Q16_ONE) / b);
}

static inline int32_t q16_to_int(q16_t x)
{
    return x >> 16;          // làm tròn xuống: -1.5 -> -2
}
```

**Cộng và trừ** dùng thẳng toán tử `+`, `-` của số nguyên. Hai số cùng hệ số tỉ lệ 65536 thì tổng của chúng cũng có hệ số 65536.

**Nhân** thì khác. Nhân hai số Q16.16 cho ra kết quả có hệ số 65536 × 65536 nên phải dịch phải 16 bit để đưa về Q16.16. Kết quả trung gian có thể cần tới 64 bit, vì vậy phải ép một toán hạng sang `int64_t` trước khi nhân:

```
1.5 × (-2.25):
raw:  98304 × (-147456) = -14495514624     (cần 64 bit)
>> 16                   = -221184
-221184 / 65536         = -3.375           (đúng)
```

**Chia** thì ngược lại: chia hai số Q16.16 làm mất hệ số nên phải nhân số bị chia với 65536 trước. Dùng phép nhân `* Q16_ONE` thay vì dịch trái `<< 16`, vì dịch trái một số âm là hành vi không xác định trong C.

`Q16_FROM_FLOAT` chỉ nên dùng với hằng số: compiler tính sẵn lúc biên dịch nên không sinh ra phép tính số thực nào trong chương trình.

```c
static const q16_t ALPHA = Q16_FROM_FLOAT(0.1);   // = 6554, tính lúc biên dịch
```

### Chi phí trên Cortex-M

- **Cortex-M3/M4**: có lệnh `SMULL` nhân hai số 32 bit ra kết quả 64 bit trong 1 lệnh. `q16_mul` chỉ tốn vài chu kỳ.
- **Cortex-M0/M0+**: chỉ có phép nhân 32 × 32 -> 32 bit. Phép nhân 64 bit được thư viện (`__aeabi_lmul`) thực hiện bằng vài phép nhân 32 bit, vẫn nhanh hơn nhiều so với `float` giả lập.
- **Phép chia 64 bit** (`q16_div`) tốn kém trên mọi dòng Cortex-M vì phải gọi hàm thư viện `__aeabi_ldivmod`. Khi chia cho một hằng số, hãy tính sẵn nghịch đảo và nhân với nó.

```c
// Chậm: chia 64 bit mỗi lần
q16_t avg = q16_div(sum, Q16_FROM_INT(n));

// Nhanh: nhân với nghịch đảo tính sẵn
static const q16_t INV_N = Q16_FROM_FLOAT(1.0 / 16);
q16_t avg = q16_mul(sum, INV_N);
```

## 3. Ví dụ: bộ lọc trung bình trượt hàm mũ

Giá trị ADC đọc từ cảm biến luôn có nhiễu. Bộ lọc thông thấp đơn giản nhất là trung bình trượt hàm mũ (EMA):

```
y = y + alpha × (x - y)
```

`alpha` từ 0 tới 1: càng nhỏ thì tín hiệu càng mượt nhưng phản ứng càng chậm. Với `float`:

```c
float y = 0.0f;
const float alpha = 0.1f;

y = y + alpha * (x - y);
```

Với Q16.16:

```c
typedef struct {
    q16_t y;
    q16_t alpha;
} ema_t;

static inline void ema_init(ema_t *f, q16_t alpha, q16_t initial)
{
    f->alpha = alpha;
    f->y     = initial;
}

static inline q16_t ema_update(ema_t *f, q16_t x)
{
    f->y += q16_mul(f->alpha, x - f->y);
    return f->y;
}
```

```c
static ema_t adc_filter;

void sensor_init(void)
{
    ema_init(&adc_filter, Q16_FROM_FLOAT(0.1), 0);
}

void sensor_poll(void)
{
    uint32_t raw = HAL_ADC_GetValue(&hadc1);
    q16_t filtered = ema_update(&adc_filter, Q16_FROM_INT(raw));

    int32_t mv = q16_to_int(q16_mul(filtered, Q16_FROM_FLOAT(3300.0 / 4095.0)));
    printf("ADC %4lu -> %4ld mV\r\n", raw, mv);
}
```

Toàn bộ quá trình lọc và đổi ra milivolt không có phép tính số thực nào. Hằng số `3300.0 / 4095.0` được compiler tính lúc biên dịch và đổi sẵn thành số Q16.16.

## 4. Tràn số và bão hòa

Fixed-point có phạm vi giới hạn và khi vượt quá thì số nguyên quay vòng chứ không dừng ở giá trị lớn nhất. Q16.16 chỉ chứa được tới khoảng 32767, nên:

```c
q16_t a = Q16_FROM_INT(200);
q16_t b = q16_mul(a, a);      // 40000 vượt quá 32767: kết quả quay vòng thành số âm
```

Với tín hiệu điều khiển, một giá trị đột ngột đổi dấu có thể khiến động cơ đảo chiều. Hai cách phòng tránh:

**Chọn định dạng theo phạm vi.** Trước khi viết code, ước lượng giá trị lớn nhất của mọi đại lượng trung gian. Nếu tích của hai số có thể vượt 32767 thì Q16.16 không đủ, cần dùng Q24.8 hoặc đổi đơn vị.

**Bão hòa thay vì quay vòng.** Khi kết quả vượt giới hạn, giữ nó ở giá trị lớn nhất hoặc nhỏ nhất:

```c
static inline q16_t q16_mul_sat(q16_t a, q16_t b)
{
    int64_t r = ((int64_t)a * b) >> 16;
    if (r > INT32_MAX) return INT32_MAX;
    if (r < INT32_MIN) return INT32_MIN;
    return (q16_t)r;
}
```

Cortex-M3/M4 có lệnh `SSAT` làm việc này trong một chu kỳ cho số có độ rộng tùy chọn. CMSIS cung cấp hàm `__SSAT(x, bits)`. Ví dụ đưa một giá trị 32 bit về phạm vi Q15:

```c
int16_t q15 = (int16_t)__SSAT(x, 16);     // giới hạn trong -32768..32767
```

## 5. CMSIS-DSP

Với xử lý tín hiệu nghiêm túc (bộ lọc FIR/IIR, FFT, ma trận, PID), không cần tự viết. Thư viện CMSIS-DSP của ARM có sẵn phiên bản Q15 và Q31 cho hầu hết hàm, được tối ưu bằng lệnh SIMD trên Cortex-M4/M7:

```c
#include "arm_math.h"

q15_t input[64], output[64];
q15_t coeffs[NUM_TAPS];
q15_t state[NUM_TAPS + 64];
arm_fir_instance_q15 fir;

arm_fir_init_q15(&fir, NUM_TAPS, coeffs, state, 64);
arm_fir_q15(&fir, input, output, 64);
```

Các kiểu `q15_t`, `q31_t` chính là `int16_t` và `int32_t`, với quy ước giá trị như đã trình bày ở trên.

## 6. Khi nào dùng fixed-point

- Chip không có FPU (Cortex-M0/M0+/M3) và cần tính toán số thực thường xuyên, đặc biệt trong ISR hoặc vòng điều khiển tần số cao.
- Cần kết quả giống hệt nhau trên mọi nền tảng. Số thực có thể cho kết quả khác nhau một chút giữa PC và MCU, fixed-point thì không.
- Cần tiết kiệm Flash trên chip nhỏ: bỏ được thư viện số thực có thể tiết kiệm vài KB.

Trên Cortex-M4F/M7 có FPU, `float` thường là lựa chọn đơn giản và đủ nhanh. Chú ý dùng `float` (đơn) chứ không phải `double`, vì FPU của M4F chỉ hỗ trợ số thực đơn, `double` vẫn bị giả lập bằng phần mềm. Viết hằng số là `0.1f` thay vì `0.1` để tránh phép tính bị ép lên `double`.
