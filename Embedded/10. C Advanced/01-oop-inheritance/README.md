C không có `class`, không có `virtual`, không có từ khóa `extends`. Thế nhưng những dự án C lớn nhất như Linux kernel hay Zephyr đều được tổ chức theo tư duy hướng đối tượng: có lớp cha, lớp con, hàm được ghi đè và gọi qua một giao diện chung. Tất cả được làm bằng những thứ rất cơ bản của C: `struct`, con trỏ và một chút kỷ luật khi viết code.

Bài này trình bày hai nền móng đầu tiên: đóng gói (gom dữ liệu và hàm xử lý thành một đối tượng) và kế thừa (xây đối tượng mới từ đối tượng có sẵn). Bài sau sẽ dùng chúng để làm đa hình với bảng hàm ảo (vtable).

## 1. Đối tượng trong C

Trong C++, một class gồm dữ liệu và các hàm thành viên. Khi gọi `led.toggle()` thì compiler ngầm truyền địa chỉ của object `led` vào hàm dưới dạng con trỏ `this`. Trong C ta làm đúng việc đó, chỉ khác là viết ra một cách tường minh hơn:

```c
// led.h
typedef struct {
    GPIO_TypeDef *port;
    uint16_t      pin;
    bool          active;
} led_t;

void led_init(led_t *self, GPIO_TypeDef *port, uint16_t pin, bool active);
void led_on(led_t *self);
void led_off(led_t *self);
void led_toggle(led_t *self);
```

```c
// led.c
void led_init(led_t *self, GPIO_TypeDef *port, uint16_t pin, bool active)
{
    self->port       = port;
    self->pin        = pin;
    self->active = active;
    led_off(self);
}

void led_on(led_t *self)
{
    HAL_GPIO_WritePin(self->port, self->pin, self->active ? GPIO_PIN_RESET : GPIO_PIN_SET);
}
```

```c
// main.c
static led_t led_status;
static led_t led_error;

led_init(&led_status, GPIOA, GPIO_PIN_5, false);
led_init(&led_error,  GPIOB, GPIO_PIN_0, true);

led_toggle(&led_status);    // tương đương với led_status.toggle() trong C++
```

Ba quy ước giúp code dạng này dễ đọc:

- Tên hàm có tiền tố là tên lớp: `led_init`, `led_on`,... Đây là cách thay thế namespace.
- Tham số đầu tiên luôn là con trỏ tới đối tượng, thường đặt tên là `self` hoặc `me`.
- Mỗi lớp có một hàm `xxx_init` đóng vai trò constructor. Không ai được tự gán từng trường bên ngoài hàm này.

:::tip Dùng const cho hàm chỉ đọc
Hàm không sửa đối tượng nên nhận `const led_t *self`. Đây là phiên bản C của hàm thành viên `const` trong C++.
:::

`led_t` chỉ có 3 trường nên truyền từng tham số vào `led_init` vẫn dễ đọc. Nhưng thử với một nút nhấn có debounce và phát hiện nhấn giữ:

```c
button_init(&btn_user, GPIOC, GPIO_PIN_13, false, 20, 1000, on_press, on_long_press);
```

Nhìn vào lời gọi này không ai biết `20` và `1000` là gì. Tệ hơn là nếu đổi chỗ hai số đó cho nhau thì compiler cũng không báo lỗi vì chúng cùng kiểu. Mỗi lần thêm một tùy chọn mới, mọi lời gọi `button_init` trong dự án đều phải sửa.

Cách làm phổ biến là chia các trường thành hai nhóm:

- **Cấu hình**: người dùng quyết định, không đổi sau khi khởi tạo. Nhóm này gom vào một struct riêng `xxx_config_t`.
- **Trạng thái nội bộ**: do module tự quản lý. Người dùng không bao giờ gán trực tiếp.

```c
// button.h
typedef struct {
    GPIO_TypeDef *port;
    uint16_t      pin;
    bool          active;             // true: nhấn thì chân lên mức cao
    uint16_t      debounce_ms;        // 0: dùng mặc định 20 ms
    uint16_t      long_press_ms;      // 0: không phát hiện nhấn giữ
    void        (*on_press)(void);
    void        (*on_long_press)(void);
} button_config_t;

typedef struct {
    button_config_t cfg;
    bool            pressed;
    uint32_t        change_tick;
    bool            long_fired;
} button_t;

int  button_init(button_t *self, const button_config_t *cfg);
void button_poll(button_t *self);
```

Nơi dùng khai báo cấu hình bằng **designated initializer** (C99): ghi rõ tên trường, không cần đúng thứ tự, trường nào không ghi thì tự động bằng 0.

```c
// main.c
static button_t btn_user;

static const button_config_t btn_user_cfg = {
    .port          = GPIOC,
    .pin           = GPIO_PIN_13,
    .active   = false,
    .long_press_ms = 1000,
    .on_press      = toggle_led,
    .on_long_press = enter_setup_mode,
    // .debounce_ms không ghi: bằng 0, hàm init sẽ dùng giá trị mặc định
};

button_init(&btn_user, &btn_user_cfg);
```

Hàm `init` sao chép cấu hình, điền giá trị mặc định cho trường bằng 0, kiểm tra tính hợp lệ rồi tự khởi tạo toàn bộ phần trạng thái:

```c
// button.c
#define BUTTON_DEBOUNCE_DEFAULT_MS  20

int button_init(button_t *self, const button_config_t *cfg)
{
    if (cfg->port == NULL) return -1;

    memset(self, 0, sizeof(*self));
    self->cfg = *cfg;

    if (self->cfg.debounce_ms == 0) {
        self->cfg.debounce_ms = BUTTON_DEBOUNCE_DEFAULT_MS;
    }

    return 0;
}
```

Cách làm này có một vài lợi ích:

- Lời gọi tự giải thích, không thể nhầm thứ tự tham số.
- Thêm tùy chọn mới chỉ cần thêm trường vào `button_config_t`. Code cũ không ghi trường đó thì nó bằng 0 và nhận giá trị mặc định, không phải sửa gì.
- Cấu hình khai báo `static const` nên nằm trong flash. Bảng cấu hình cho nhiều nút có thể viết thành một mảng `button_config_t[]`.
- Hàm `init` là nơi duy nhất ghi vào phần trạng thái, đúng quy ước ở trên.

Nếu giá trị 0 cũng là một giá trị hợp lệ thì không dùng được quy ước "0 là mặc định". Khi đó module cung cấp sẵn một macro chứa cấu hình mặc định, người dùng sao chép rồi chỉ sửa những gì cần:

```c
// button.h
#define BUTTON_CONFIG_DEFAULT  { .active = false, .debounce_ms = 20, .long_press_ms = 0 }

// main.c
button_config_t cfg = BUTTON_CONFIG_DEFAULT;
cfg.port     = GPIOC;
cfg.pin      = GPIO_PIN_13;
cfg.on_press = toggle_led;
button_init(&btn_user, &cfg);
```

## 2. Đóng gói với opaque pointer

Với cách trên, file nào include `led.h` cũng thấy và sửa được `port`, `pin`. Khi cần giấu hẳn cấu trúc bên trong giống `private` trong C++, ta chỉ khai báo tên struct trong header còn định nghĩa đầy đủ thì để trong file `.c`:

```c
// ringbuf.h
typedef struct ringbuf ringbuf_t;          // chỉ khai báo, không có nội dung

ringbuf_t *ringbuf_create(size_t size);
bool       ringbuf_put(ringbuf_t *rb, uint8_t byte);
bool       ringbuf_get(ringbuf_t *rb, uint8_t *byte);
```

```c
// ringbuf.c
struct ringbuf {
    uint8_t *buf;
    size_t   size;
    size_t   head;
    size_t   tail;
};
```

File khác chỉ cầm được con trỏ `ringbuf_t *` và gọi hàm, không thể đọc `rb->head` vì compiler không biết bên trong có gì. `FILE *` của thư viện chuẩn C cũng là kiểu như vậy.

Cái giá phải trả là nơi dùng không thể tự khai báo biến `ringbuf_t rb;` vì compiler không biết kích thước nên đối tượng phải được tạo bên trong module, thường bằng `malloc`. Trên vi điều khiển không dùng heap, module thường tự giữ một mảng tĩnh các đối tượng và cấp phát từ đó. Vì lý do này, nhiều driver nhúng chọn cách công khai struct và chỉ quy ước không đụng vào trường bên trong, đánh đổi một chút an toàn để lấy sự đơn giản.

## 3. Kế thừa bằng cách nhúng struct

Giả sử board có hai loại cảm biến nhiệt độ: LM75 giao tiếp I2C và NTC đọc qua ADC. Cả hai đều có chung một số thông tin: tên, số lần đọc, giá trị nhiệt độ đọc được gần nhất. Phần chung này là lớp cha `sensor_t`:

```c
// sensor.h
typedef struct {
    const char *name;
    uint32_t    read_count;
    float       temperature;   // nhiệt độ gần nhất (°C)
} sensor_t;

void sensor_init(sensor_t *self, const char *name);
void sensor_print_stats(const sensor_t *self);
```

Lớp con được tạo bằng cách **đặt struct cha làm thành viên đầu tiên** của struct con rồi thêm các trường riêng vào phía sau:

```c
// lm75.h
typedef struct {
    sensor_t           base;
    I2C_HandleTypeDef *hi2c;
    uint8_t            addr;
} lm75_t;

// ntc.h
typedef struct {
    sensor_t           base;
    ADC_HandleTypeDef *hadc;
    float              beta;
} ntc_t;
```

Bố cục trong bộ nhớ của một `lm75_t`:

```
lm75_t board_temp
+----------------------+ <-- &board_temp == &board_temp.base
| base.name            |
| base.read_count      |   phần sensor_t (lớp cha)
| base.temperature     |
+----------------------+
| hi2c                 |   phần riêng của lm75_t
| addr                 |
+----------------------+
```

Chuẩn C11 đảm bảo không có padding trước thành viên đầu tiên và con trỏ tới một struct sau khi ép kiểu sẽ trỏ đúng vào thành viên đầu tiên của nó. Nghĩa là địa chỉ của `board_temp` và địa chỉ của `board_temp.base` là một. Mọi hàm viết cho `sensor_t` đều dùng được cho `lm75_t` và `ntc_t`.

### 3.1. Constructor của lớp con gọi constructor của lớp cha

```c
// sensor.c
void sensor_init(sensor_t *self, const char *name)
{
    self->name        = name;
    self->read_count  = 0;
    self->temperature = 0.0f;
}

// lm75.c
void lm75_init(lm75_t *self, const char *name, I2C_HandleTypeDef *hi2c, uint8_t addr)
{
    sensor_init(&self->base, name);   // khởi tạo phần lớp cha trước
    self->hi2c = hi2c;                // rồi tới phần riêng
    self->addr = addr;
}

// ntc.c
void ntc_init(ntc_t *self, const char *name, I2C_HandleTypeDef *hi2c, float beta)
{
    sensor_init(&self->base, name);
    self->hi2c = hi2c;
    self->beta = beta;
}
```

Đây chính là việc C++ tự làm khi constructor lớp con chạy: gọi constructor lớp cha trước rồi mới khởi tạo phần của mình.

### 3.2. Upcast

```c
static lm75_t board_temp;
static ntc_t  motor_temp;

lm75_init(&board_temp, "board", &hi2c1, 0x48);
ntc_init(&motor_temp, "motor", &hadc1, 3950.0f);

sensor_print_stats(&board_temp.base);   // cách 1: lấy địa chỉ thành viên base
sensor_print_stats(&motor_temp.base);

sensor_print_stats((sensor_t *)&board_temp);   // cách 2: ép kiểu, kết quả như nhau
```

Nên ưu tiên cách 1. Nếu sau này ai đó đổi tên hoặc bỏ trường `base`, cách 1 sẽ báo lỗi biên dịch ngay còn cách 2 vẫn biên dịch êm và chạy sai.

### 3.3. Downcast

Chiều ngược lại xảy ra khi một hàm chỉ nhận `sensor_t *` nhưng cần truy cập phần riêng:

```c
void lm75_set_alarm(sensor_t *s, float limit)
{
    lm75_t *dev = (lm75_t *)s;
}
```

Compiler không thể kiểm tra phép ép kiểu này. Nếu truyền vào `&motor_temp.base`, hàm sẽ đọc `hi2c` từ vùng nhớ của `ntc_t` và gửi I2C với một handle rác. Vì vậy downcast chỉ nên xảy ra ở nơi chắc chắn biết kiểu thật của đối tượng. Bài sau sẽ cho thấy vtable giải quyết việc này gọn gàng: hàm `lm75_xxx` chỉ được gọi qua bảng hàm của LM75 nên đối tượng truyền vào luôn là `lm75_t`.

### 3.4. Kế thừa nhiều tầng

Một biến thể LM75 có thêm chân báo động OS nối vào ngắt ngoài vẫn là một `lm75_t` nên ta lại nhúng tiếp:

```c
typedef struct {
    lm75_t   base;        // lm75_t lại có sensor_t ở đầu
    uint16_t os_pin;
    void   (*on_alarm)(void);
} lm75_alarm_t;

lm75_alarm_t cpu_temp;
sensor_print_stats(&cpu_temp.base.base);   // đi ngược hai tầng
```

Vì mỗi tầng đều đặt cha ở đầu nên địa chỉ của `cpu_temp`, `cpu_temp.base` và `cpu_temp.base.base` trùng nhau.

## 4. container_of

Quy tắc cha phải ở đầu chỉ áp dụng được cho một cha duy nhất. Thực tế, một đối tượng thường cần kế thừa nhiều thứ cùng lúc. Ví dụ ta muốn quản lý mọi cảm biến trong một danh sách liên kết nên mỗi `sensor_t` cần thêm một nút danh sách:

```c
typedef struct list_node {
    struct list_node *next;
} list_node_t;

typedef struct {
    const char  *name;
    uint32_t     read_count;
    float        temperature;
    list_node_t  node;
} sensor_t;
```

Ta không muốn viết lại code danh sách liên kết cho từng loại đối tượng: một bản cho cảm biến, một bản cho nút nhấn, một bản cho timer.... Vì vậy code danh sách được viết một lần trong module `list` riêng và các hàm của nó chỉ làm việc với `list_node_t *`:

```c
// list.h: không include sensor.h, không biết sensor_t là gì
static inline void list_push(list_node_t **head, list_node_t *node)
{
    node->next = *head;      // node mới trỏ tới node đang đứng đầu
    *head      = node;       // node mới trở thành đầu danh sách
}
```

Hàm `list_push` nhận `list_node_t *` nên khi đăng ký một cảm biến ta không thể truyền `s` (kiểu `sensor_t *`) vào được. Thứ ta truyền vào là địa chỉ của trường `node` nằm bên trong cảm biến:

```c
// sensor.c
static list_node_t *sensor_list = NULL;

void sensor_register(sensor_t *s)
{
    list_push(&sensor_list, &s->node);
}
```

Cùng hàm `list_push` đó dùng được cho bất kỳ struct nào có chứa một `list_node_t`:

```c
// soft_timer.c
typedef struct {
    uint32_t     period_ms;
    void       (*callback)(void);
    list_node_t  node;
} soft_timer_t;

static list_node_t *timer_list = NULL;

void soft_timer_start(soft_timer_t *t)
{
    list_push(&timer_list, &t->node);
}
```

Hệ quả là danh sách chỉ lưu địa chỉ của các trường `node`. Sau khi đăng ký hai cảm biến:

```c
static sensor_t board = { .name = "board" };
static sensor_t motor = { .name = "motor" };

sensor_register(&board);
sensor_register(&motor);
```

Bộ nhớ trông như sau:

```
sensor_list
    |
    |      motor (sensor_t)                 board (sensor_t)
    |      +----------------+               +----------------+
    |      | name           |               | name           |
    |      | read_count     |               | read_count     |
    |      | temperature    |               | temperature    |
    +----> | node.next  ----+-------------> | node.next = NULL
           +----------------+               +----------------+
```

Giờ ta muốn viết hàm in tên và nhiệt độ của mọi cảm biến. Duyệt danh sách nghĩa là đi theo các con trỏ `next`, bắt đầu từ `sensor_list`:

```c
void sensor_print_all(void)
{
    for (list_node_t *n = sensor_list; n != NULL; n = n->next) {
        printf("%s\n", n->name); // lỗi biên dịch: 'list_node_t' has no member named 'name'
    }
}
```

Biến `n` trong vòng lặp có kiểu `list_node_t *` vì danh sách chỉ chứa các `list_node_t`. Mà `list_node_t` chỉ có đúng một trường `next`, không có `name` hay `temperature`. Thứ ta cần là con trỏ `sensor_t *` tới cảm biến chứa node đó. Câu hỏi là: từ `n`, làm sao tính ra con trỏ đó? Hãy xem với địa chỉ cụ thể của cảm biến `motor`:

```
Địa chỉ       Trường              Vị trí so với đầu struct
0x20000100    name                0
0x20000104    read_count          4
0x20000108    temperature         8
0x2000010C    node.next           12    <-- n trỏ vào đây
```

`n` bằng `0x2000010C` còn cảm biến bắt đầu ở `0x20000100`. Nếu ép kiểu thẳng:

```c
sensor_t *s = (sensor_t *)n;     // SAI
printf("%s", s->name);           // đọc 4 byte tại 0x2000010C, tức là node.next rồi coi đó là chuỗi
```

Ép kiểu không thay đổi địa chỉ. Nó chỉ bảo compiler hãy coi địa chỉ này là một `sensor_t`. Mà `0x2000010C` không phải đầu của một `sensor_t` nên mọi trường đọc ra đều lệch 12 byte.

Ở các ví dụ kế thừa phía trên, ép kiểu đúng được là vì struct cha nằm ở vị trí 0, địa chỉ của cha trùng với địa chỉ của con. Ở đây `node` nằm ở vị trí 12 nên cách đó không dùng được.

Muốn có địa chỉ đầu struct, ta lấy địa chỉ của `node` rồi lùi lại 12 byte:

```
0x2000010C - 12 = 0x20000100     <-- đúng địa chỉ của sensor_t
```

Con số 12 không nên tự đếm bằng tay vì thêm hay bớt một trường là nó thay đổi. Macro `offsetof(kiểu, trường)` trong `<stddef.h>` để compiler tính giúp:

```c
offsetof(sensor_t, node)        // = 12: node nằm cách đầu sensor_t 12 byte
```

Ghép lại thành phép tính:

```c
sensor_t *s = (sensor_t *)((char *)n - offsetof(sensor_t, node));
//                          ^^^^^^^^^   ^^^^^^^^^^^^^^^^^^^^^^^^
//                             (1)                (2)
// (1) đổi n sang char * để phép trừ tính theo byte
// (2) lùi lại 12 byte -> 0x20000100
// (3) cuối cùng coi địa chỉ đó là sensor_t *
```

Bước (1) là bắt buộc. Trong C, cộng trừ con trỏ tính theo số phần tử chứ không phải số byte: `n - 12` với `n` kiểu `list_node_t *` sẽ lùi 12 × `sizeof(list_node_t)` = 48 byte. Đổi sang `char *` (mỗi phần tử 1 byte) thì `- 12` mới đúng là lùi 12 byte.

Phép tính trên dùng ở rất nhiều nơi nên được viết thành macro. Tên `container_of` có nghĩa là struct chứa trường này:

```c
#include <stddef.h>

#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))
```

Đọc là: `ptr` đang trỏ tới trường `member` nằm bên trong một `type`, hãy trả về con trỏ tới `type` đó. Với ví dụ trên, `container_of(n, sensor_t, node)` mở rộng đúng thành phép tính ba bước vừa viết.

Giờ duyệt danh sách và lấy lại từng cảm biến:

```c
void sensor_print_all(void)
{
    for (list_node_t *n = sensor_list; n != NULL; n = n->next) {
        sensor_t *s = container_of(n, sensor_t, node);   // node -> sensor_t chứa nó
        printf("%s: %.1f C\n", s->name, s->temperature);
    }
}
```

Nếu đặt `node` làm trường đầu tiên thì ép kiểu thẳng cũng đúng. Nhưng một struct chỉ có một vị trí đầu tiên, trong khi một đối tượng thường cần tham gia nhiều thứ cùng lúc. Ví dụ một cảm biến vừa nằm trong danh sách mọi cảm biến, vừa nằm trong danh sách cảm biến đang báo động:

```c
typedef struct {
    const char  *name;
    float        temperature;
    list_node_t  all_node;       // nằm trong danh sách mọi cảm biến
    list_node_t  alarm_node;     // nằm trong danh sách đang báo động
} sensor_t;
```

Hai trường node không thể cùng nằm ở đầu. Với `container_of` thì vị trí không quan trọng: từ danh sách nào cũng quay về được đúng cảm biến.
