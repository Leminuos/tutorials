Bài trước đã xây được lớp cha `sensor_t` và hai lớp con `lm75_t`, `ntc_t` bằng cách nhúng struct. Nhưng mới chỉ dùng chung được dữ liệu. Còn hành vi thì khác nhau: LM75 đọc nhiệt độ qua I2C, NTC đọc ADC rồi tính theo công thức. Bài này giải quyết câu hỏi: làm sao gọi `sensor_read(s)` mà không cần biết `s` là loại cảm biến nào và mỗi loại tự chạy đúng code của mình. Đó là đa hình và công cụ để làm nó trong C là bảng hàm ảo (vtable).

## 1. Vấn đề

Cách đầu tiên ai cũng có thể nghĩ tới là thêm một trường `type` và rẽ nhánh:

```c
typedef enum { SENSOR_LM75, SENSOR_NTC } sensor_type_t;

int sensor_read(sensor_t *s, float *celsius)
{
    switch (s->type) {
    case SENSOR_LM75: return lm75_read((lm75_t *)s, celsius);
    case SENSOR_NTC:  return ntc_read((ntc_t *)s, celsius);
    }

    return -1;
}
```

Cách này chạy được nhưng không mở rộng tốt. Ngoài `read` còn có `init`, `sleep`, `self_test`... và hàm nào cũng có một `switch` như vậy. Thêm cảm biến SHT31 nghĩa là phải sửa tất cả các `switch` đó và module `sensor.c` phải include header của mọi driver cụ thể. Phần chung lại phụ thuộc vào phần riêng, ngược lại với mong muốn.

## 2. Virtual table

Thay vì `switch`, mỗi đối tượng tự mang theo con trỏ tới hàm của nó:

```c
typedef struct sensor sensor_t;

struct sensor {
    const char *name;
    int  (*read)(sensor_t *self, float *celsius);
    void (*sleep)(sensor_t *self);
};

// Nơi gọi không cần biết kiểu cụ thể
s->read(s, &t);
```

Đã có đa hình. Nhưng mỗi đối tượng phải chứa đủ N con trỏ hàm. Với 3 hàm là 12 byte cho mỗi đối tượng mà các đối tượng cùng loại thì các con trỏ này giống hệt nhau. Hơn nữa chúng nằm trong RAM, một lỗi tràn bộ đệm ghi đè lên là chương trình nhảy vào địa chỉ rác.

Vì mọi đối tượng LM75 đều dùng chung một bộ hàm, ta gom bộ hàm đó vào một struct duy nhất cho mỗi loại, gọi là bảng virtual table (vtable) hay trong Linux thường gọi là `ops`. Mỗi đối tượng chỉ giữ một con trỏ tới bảng của loại mình:

```c
// sensor.h
typedef struct sensor sensor_t;

typedef struct {
    int  (*init)(sensor_t *self);
    int  (*read)(sensor_t *self, float *celsius);
    void (*sleep)(sensor_t *self);
} sensor_ops_t;

struct sensor {
    const sensor_ops_t *ops;         // con trỏ tới vtable
    const char         *name;
    uint32_t            read_count;
    float               temperature; // nhiệt độ gần nhất (°C)
};
```

Phần module cung cấp một hàm khởi tạo lớp cha để mọi lớp con gọi trong constructor của mình:

```c
// sensor.h
static inline void sensor_ctor(sensor_t *s, const sensor_ops_t *ops, const char *name)
{
    s->ops         = ops;
    s->name        = name;
    s->read_count  = 0;
    s->temperature = 0.0f;
}
```

Và định nghĩa các hàm wrapper để nơi gọi không phải viết `s->ops->read(s, ...)`:

```c
// sensor.h
static inline int sensor_init(sensor_t *s)
{
    return s->ops->init(s);
}

static inline int sensor_read(sensor_t *s, float *celsius)
{
    int err = s->ops->read(s, celsius);
    if (err == 0) {
        s->read_count++;
        s->temperature = *celsius;
    }

    return err;
}

static inline void sensor_sleep(sensor_t *s)
{
    if (s->ops->sleep != NULL) {
        s->ops->sleep(s);
    }
}
```

Hàm wrapper còn là chỗ lý tưởng để đặt phần logic chung cho mọi loại, như đếm số lần đọc và lưu lại nhiệt độ ở trên. Driver cụ thể không phải lặp lại việc đó.

:::tip Vtable nằm trong Flash
Khai báo vtable là `static const` thì compiler đặt nó vào `.rodata`, và trên STM32 `.rodata` nằm trong Flash. Bảng hàm không tốn byte RAM nào, cũng không thể bị ghi đè lúc chạy. Mỗi đối tượng chỉ tốn đúng 4 byte cho con trỏ `ops`.
:::

**Driver LM75**

```c
// lm75.h
#include "sensor.h"

typedef struct {
    sensor_t           base;
    I2C_HandleTypeDef *hi2c;
    uint8_t            addr;
} lm75_t;

void lm75_create(lm75_t *dev, const char *name, I2C_HandleTypeDef *hi2c, uint8_t addr);
```

```c
// lm75.c
#include "lm75.h"

#define LM75_REG_TEMP   0x00
#define LM75_REG_CONF   0x01
#define LM75_TIMEOUT_MS 10

static int lm75_init(sensor_t *self)
{
    lm75_t *dev = (lm75_t *)self;
    uint8_t conf = 0x00;
    if (HAL_I2C_Mem_Write(dev->hi2c, dev->addr << 1, LM75_REG_CONF,
                          I2C_MEMADD_SIZE_8BIT, &conf, 1, LM75_TIMEOUT_MS) != HAL_OK) {
        return -1;
    }
    return 0;
}

static int lm75_read(sensor_t *self, float *celsius)
{
    lm75_t *dev = (lm75_t *)self;
    uint8_t buf[2];

    if (HAL_I2C_Mem_Read(dev->hi2c, dev->addr << 1, LM75_REG_TEMP,
                         I2C_MEMADD_SIZE_8BIT, buf, 2, LM75_TIMEOUT_MS) != HAL_OK) {
        return -1;
    }
    int16_t raw = (int16_t)((buf[0] << 8) | buf[1]) >> 7;
    *celsius = raw * 0.5f;
    return 0;
}

static void lm75_sleep(sensor_t *self)
{
    lm75_t *dev = (lm75_t *)self;
    uint8_t conf = 0x01;
    HAL_I2C_Mem_Write(dev->hi2c, dev->addr << 1, LM75_REG_CONF,
                      I2C_MEMADD_SIZE_8BIT, &conf, 1, LM75_TIMEOUT_MS);
}

static const sensor_ops_t lm75_ops = {
    .init  = lm75_init,
    .read  = lm75_read,
    .sleep = lm75_sleep,
};

void lm75_create(lm75_t *dev, const char *name, I2C_HandleTypeDef *hi2c, uint8_t addr)
{
    sensor_ctor(&dev->base, &lm75_ops, name);
    dev->hi2c = hi2c;
    dev->addr = addr;
}
```

Hãy chú ý hai điểm:

- Các hàm `lm75_init`, `lm75_read`, `lm75_sleep` đều là `static`. Bên ngoài không ai gọi trực tiếp được, chỉ có thể đi qua vtable.
- Phép downcast `(lm75_t *)self` ở đây an toàn. Lý do: con trỏ tới `lm75_read` chỉ nằm trong `lm75_ops` và `lm75_ops` chỉ được gắn vào đối tượng tạo bởi `lm75_create`. Không có đường nào để `lm75_read` nhận một `ntc_t`.

**Driver NTC**

NTC nối theo kiểu cầu phân áp: VCC $\rightarrow$ điện trở cố định $\rightarrow$ chân ADC $\rightarrow$ NTC $\rightarrow$ GND. Driver không có chế độ ngủ nên để `sleep` là `NULL`.

```c
// ntc.c
#include <math.h>
#include "ntc.h"

#define ADC_MAX       4095.0f
#define R_SERIES      10000.0f
#define R0            10000.0f
#define T0_KELVIN     298.15f

static int ntc_init(sensor_t *self)
{
    ntc_t *dev = (ntc_t *)self;
    return HAL_ADCEx_Calibration_Start(dev->hadc) == HAL_OK ? 0 : -1;
}

static int ntc_read(sensor_t *self, float *celsius)
{
    ntc_t *dev = (ntc_t *)self;

    HAL_ADC_Start(dev->hadc);
    if (HAL_ADC_PollForConversion(dev->hadc, 10) != HAL_OK) return -1;

    float raw = (float)HAL_ADC_GetValue(dev->hadc);
    if (raw >= ADC_MAX) return -2;

    float r_ntc = R_SERIES * raw / (ADC_MAX - raw);
    float inv_t = 1.0f / T0_KELVIN + logf(r_ntc / R0) / dev->beta;
    *celsius = 1.0f / inv_t - 273.15f;
    return 0;
}

static const sensor_ops_t ntc_ops = {
    .init  = ntc_init,
    .read  = ntc_read,
    .sleep = NULL,
};

void ntc_create(ntc_t *dev, const char *name, ADC_HandleTypeDef *hadc, float beta)
{
    sensor_ctor(&dev->base, &ntc_ops, name);
    dev->hadc = hadc;
    dev->beta = beta;
}
```

## 3. Ứng dụng

```c
// app.c
#include "lm75.h"
#include "ntc.h"

#define ARRAY_SIZE(a) (sizeof(a) / sizeof((a)[0]))

static lm75_t board_temp;
static ntc_t  motor_temp;

static sensor_t *const sensors[] = {
    &board_temp.base,
    &motor_temp.base,
};

void app_init(void)
{
    lm75_create(&board_temp, "board", &hi2c1, 0x48);
    ntc_create(&motor_temp, "motor", &hadc1, 3950.0f);

    for (size_t i = 0; i < ARRAY_SIZE(sensors); i++) {
        sensor_init(sensors[i]);
    }
}

void app_poll(void)
{
    for (size_t i = 0; i < ARRAY_SIZE(sensors); i++) {
        float t;
        if (sensor_read(sensors[i], &t) == 0) {
            printf("%s: %.1f C\n", sensors[i]->name, t);
        }
    }
}

void app_enter_low_power(void)
{
    for (size_t i = 0; i < ARRAY_SIZE(sensors); i++) {
        sensor_sleep(sensors[i]);
    }
}
```

## 4. Lợi ích thực tế

Vì logic ứng dụng chỉ phụ thuộc vào `sensor_t`, ta có thể viết một cảm biến giả trả về giá trị tùy ý và chạy test trên PC:

```c
// test/mock_sensor.c
typedef struct {
    sensor_t base;
    float    value;
    int      error;
} mock_sensor_t;

static int mock_read(sensor_t *self, float *celsius)
{
    mock_sensor_t *m = (mock_sensor_t *)self;
    *celsius = m->value;
    return m->error;
}

static int mock_init(sensor_t *self) { (void)self; return 0; }

static const sensor_ops_t mock_ops = { .init = mock_init, .read = mock_read };

void test_overheat_triggers_fan(void)
{
    mock_sensor_t s = {
        .base = { 
            .ops = &mock_ops,
            .name = "mock"
        },
        .value = 95.0f
    };
    thermal_check(&s.base);
    assert(fan_is_on());
}
```

Đây cũng chính là cách viết lớp HAL để cùng một code ứng dụng chạy được trên nhiều dòng chip: mỗi dòng chip cung cấp một vtable riêng.

## 5. Ghi đè một phần và gọi lại hàm lớp cha

Đôi khi lớp con chỉ muốn bổ sung hành vi chứ không thay thế hoàn toàn. Ví dụ `lm75_alarm_t` đọc nhiệt độ như LM75 bình thường nhưng sau đó so sánh với ngưỡng. Để lớp con dùng lại được, `lm75.c` bỏ `static` ở các hàm cần chia sẻ và khai báo chúng trong header:

```c
// lm75.h
int  lm75_init(sensor_t *self);
int  lm75_read(sensor_t *self, float *celsius);
void lm75_sleep(sensor_t *self);
```

```c
// lm75_alarm.h
typedef struct {
    lm75_t  base;
    float   limit;
    void  (*on_alarm)(float celsius);
} lm75_alarm_t;
```

```c
// lm75_alarm.c
static int lm75_alarm_read(sensor_t *self, float *celsius)
{
    lm75_alarm_t *dev = (lm75_alarm_t *)self;

    int err = lm75_read(self, celsius);         // gọi hàm của lớp cha, như Base::read()
    if (err == 0 && *celsius > dev->limit && dev->on_alarm != NULL) {
        dev->on_alarm(*celsius);
    }
    return err;
}

static const sensor_ops_t lm75_alarm_ops = {
    .init  = lm75_init,               // dùng lại nguyên hàm của cha
    .read  = lm75_alarm_read,         // ghi đè
    .sleep = lm75_sleep,              // dùng lại nguyên hàm của cha
};

void lm75_alarm_create(lm75_alarm_t *dev, const char *name, I2C_HandleTypeDef *hi2c,
                       uint8_t addr, float limit, void (*on_alarm)(float))
{
    lm75_create(&dev->base, name, hi2c, addr);  // constructor lớp cha (gắn lm75_ops)
    dev->base.base.ops = &lm75_alarm_ops;       // rồi thay bằng vtable của lớp con
    dev->limit    = limit;
    dev->on_alarm = on_alarm;
}
```

Lời gọi `lm75_read(self, ...)` hoạt động vì `lm75_alarm_t` nhúng `lm75_t` ở đầu nên `self` vẫn trỏ đúng vào một `lm75_t` hợp lệ. Thứ tự gọi constructor cha rồi ghi đè vtable cũng chính là điều C++ làm ngầm: trong lúc constructor lớp cha chạy, `vptr` trỏ vào vtable của cha, sau đó mới được đổi sang vtable của con.
