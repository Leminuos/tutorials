## Tổng quan

Các widget có sẵn của Qt như `QLabel`, `QPushButton`, `QProgressBar` phục vụ tốt nút bấm, nhãn, thanh mức. Nhưng giao diện HMI thường cần những thành phần mà Qt không có:
- Đồng hồ đo (gauge) dạng kim chỉ cho nhiệt độ, áp suất, tốc độ.
- Đèn trạng thái tròn, xanh/đỏ/vàng, có thể nhấp nháy.
- Biểu tượng pin hiển thị phần trăm dung lượng.
- Đồ thị xu hướng (trend) hiển thị giá trị trong vài phút gần nhất.
- Sơ đồ quy trình đơn giản: bồn chứa, đường ống, van.

Có hai cách tạo widget riêng:

|   | Làm thế nào | Dùng khi |
| --- | --- | --- |
| Ghép widget (composite) | Kế thừa `QWidget`, bên trong đặt các widget có sẵn trong layout | Thành phần là tổ hợp của các widget có sẵn |
| Tự vẽ | Kế thừa `QWidget`, ghi đè `paintEvent()` và vẽ bằng `QPainter` | Hình dạng không có sẵn: đồng hồ đo, đèn, pin, đồ thị |

Bài này tập trung vào cách tự vẽ: cơ chế vẽ của Qt, các công cụ của `QPainter` rồi áp dụng vào một ví dụ hoàn chỉnh là widget pin `Battery`. Phần sau đi tiếp với các kỹ thuật vẽ nâng cao và ghép chúng vào ví dụ thứ hai là đồng hồ đo `Gauge`.

## Cơ chế vẽ

Ý tưởng cốt lõi: widget không tự quyết định lúc nào vẽ. Widget chỉ mô tả vẽ nó như thế nào trong hàm `paintEvent()`, còn Qt sẽ quyết định lúc nào gọi hàm đó.

Như đã nói, vẽ lại là một sự kiện. Khi Qt cần vẽ một widget, nó sẽ gửi sự kiện vẽ và hàm `paintEvent()` của widget được gọi. Mọi việc vẽ đều phải nằm trong hàm này.

```cpp
class LedIndicator : public QWidget
{
protected:
    void paintEvent(QPaintEvent *event) override
    {
        QPainter painter(this);
        // ... vẽ ở đây
    }
};
```

Qt gọi `paintEvent()` mỗi khi widget cần vẽ lại: khi widget hiện lần đầu, khi bị đổi kích thước, khi được che rồi lộ ra và khi chính ta yêu cầu vẽ lại:

```
setValue(72) --> update() --> [đánh dấu vùng cần vẽ]
                                    |
                                    v
                event loop --> paintEvent() --> QPainter vẽ
                                    |
                                    v
                backing store --> linuxfb --> /dev/fb1 --> ILI9341
```

Khi dữ liệu thay đổi hoặc cần vẽ lại, ta không bao giờ gọi `paintEvent()` trực tiếp. Thay vào đó, ta gọi:

| Hàm | Hoạt động |
| --- | --- |
| `update()` | Đặt yêu cầu vẽ lại vào hàng đợi. Nhiều lần `update()` liên tiếp được gộp thành một lần vẽ. |
| `update(const QRect &)` | Như trên, nhưng chỉ yêu cầu vẽ lại một vùng. |
| `repaint()` | Vẽ lại ngay lập tức, không gộp. |

Ta luôn dùng `update()`. Nếu giá trị cảm biến thay đổi 10 lần trước khi vòng lặp sự kiện kịp vẽ, `update()` chỉ tạo ra 1 lần vẽ còn `repaint()` sẽ vẽ đủ 10 lần, 9 lần trong số đó là vô ích.

Hệ quả quan trọng: `paintEvent()` có thể được gọi bất cứ lúc nào, nhiều lần. Vì vậy nó chỉ được đọc trạng thái và vẽ, không thay đổi dữ liệu, không đọc cảm biến, không chờ I/O.

## QPainter cơ bản

`QPainter` là đối tượng thực hiện việc vẽ. Nó được tạo bên trong `paintEvent()`, nhận widget cần vẽ làm tham số và tự kết thúc khi ra khỏi hàm.

Hệ tọa độ bắt đầu ở góc trên bên trái của widget, trục y hướng xuống:

![Hệ tọa độ của widget](img/coordinates.png)

Kích thước hiện tại lấy bằng `width()`, `height()` hoặc `rect()`. Luôn tính hình vẽ theo các giá trị này thay vì viết số cố định để widget tự co giãn theo layout.

**Bút (pen) và cọ (brush):**
- Pen quyết định đường viền: màu, độ dày, kiểu nét (liền, đứt). Pen cũng là màu của chữ khi gọi `drawText()`.
- Brush quyết định phần tô bên trong hình.

```cpp
painter.setPen(QPen(Qt::black, 2));        // viền đen, dày 2 px
painter.setBrush(QColor(0, 200, 0));       // tô màu xanh lá
painter.drawEllipse(10, 10, 40, 40);       // hình tròn có viền đen, tô xanh

painter.setPen(Qt::NoPen);                 // không viền
painter.setBrush(Qt::NoBrush);             // không tô
```

Hàng trên: cùng một hình tròn với pen, brush và cả hai. Hàng dưới: một số kiểu pen thường dùng:

![Pen, brush và các kiểu pen](img/pen-brush.png)

Pen và brush là trạng thái của painter: đặt một lần thì có hiệu lực cho mọi lệnh vẽ sau đó cho đến khi đặt lại. Quên đặt lại là lỗi hay gặp nhất, ví dụ hình sau bị tô màu của hình trước.

**Các hàm vẽ thường dùng:**

| Hàm | Vẽ |
| --- | -- |
| `drawLine(x1, y1, x2, y2)` | Đoạn thẳng |
| `drawRect(rect)` / `drawRoundedRect(rect, rx, ry)` | Hình chữ nhật / bo góc |
| `drawEllipse(rect)` | Hình elip, hình tròn nếu rect vuông |
| `drawArc(rect, startAngle, spanAngle)` | Cung tròn |
| `drawPie(rect, startAngle, spanAngle)` | Hình quạt |
| `drawPolyline(points)` | Đường gấp khúc nối nhiều điểm |
| `drawPolygon(points)` | Đa giác kín |
| `drawText(rect, alignment, text)` | Chữ, căn trong một vùng |
| `drawPixmap(x, y, pixmap)` | Hình ảnh |

Kết quả của từng hàm, cùng pen xanh dày 3 px và brush xanh nhạt:

![Các hàm vẽ thường dùng](img/draw-functions.png)

Các hàm nhận `QRect` (số nguyên) hoặc `QRectF` (số thực). Khi bật khử răng cưa nên dùng `QRectF` để vị trí không bị làm tròn.

**Góc trong `drawArc` và `drawPie`** có quy ước riêng, rất dễ nhầm:
- Đơn vị là 1/16 độ: 90° phải viết là `90 * 16`.
- Góc 0 nằm ở hướng 3 giờ.
- Góc dương đi ngược chiều kim đồng hồ.

![Quy ước góc của drawArc và drawPie](img/arc-angles.png)

Hàm nhận hai góc: `startAngle` là điểm bắt đầu, `spanAngle` là quét thêm bao nhiêu độ. `spanAngle` dương thì quét ngược chiều kim đồng hồ, âm thì quét cùng chiều kim đồng hồ:

```cpp
painter.drawArc(rect, 0, 180 * 16);   // từ 0° quét lên trên 180°: nửa trên hình tròn
painter.drawArc(rect, 0, -90 * 16);   // từ 0° quét xuống dưới 90°: 1/4 hình tròn
```

![Hai ví dụ drawArc: nửa trên và 1/4 dưới](img/arc-examples.png)

Chấm đen là điểm bắt đầu (0°), mũi tên là hướng quét.

**Khử răng cưa (antialiasing)** giúp đường cong và đường xiên mịn hơn:

```cpp
painter.setRenderHint(QPainter::Antialiasing);
```

Cùng một hình tròn và đường xiên, phóng to 4 lần để thấy từng pixel. Không khử răng cưa, mỗi pixel chỉ đen hoặc trắng nên đường bị răng cưa; có khử răng cưa, pixel ở mép được tô xám nhạt dần nên đường trông mịn:

![Không và có khử răng cưa](img/antialiasing.png)

Khử răng cưa tốn thêm CPU. Trên BBB, ta dùng nó cho các hình tròn, đường cong nhỏ và cân nhắc tắt khi vẽ các đồ thị có nhiều điểm.

## Ví dụ: widget Battery

### Mục tiêu

Một biểu tượng pin hiển thị dung lượng 0–100%. Phần năng lượng bên trong dài theo phần trăm và đổi màu theo mức:

![Widget Battery ở mức 15%, 45% và 75%](img/battery-levels.png)

| Mức | Màu |
| --- | --- |
| 0–20% | Đỏ |
| 21–50% | Vàng |
| 51–100% | Xanh lá |

Widget phải:
- Có thuộc tính `level`, đổi giá trị thì tự vẽ lại.
- Co giãn theo kích thước layout cấp cho nó, không dùng tọa độ cố định.
- Báo cho layout kích thước mong muốn.

### Khung của một custom widget

Mọi widget tự vẽ đều có chung bộ khung gồm 4 phần. `Battery` chỉ là một trường hợp cụ thể:

| Phần | Vai trò trong `Battery` |
| --- | --- |
| Dữ liệu | `m_level`: phần trăm hiện tại |
| Setter | `setLevel()`: kiểm tra giá trị, lưu lại, gọi `update()`, phát signal |
| Gợi ý kích thước | `sizeHint()`, `minimumSizeHint()`: cho layout biết widget muốn to bao nhiêu |
| `paintEvent()` | Đọc `m_level` và vẽ |

### Tính hình học

Pin được ghép từ 4 hình chữ nhật. Trước khi vẽ, ta tính vị trí từng hình theo kích thước hiện tại của widget (`width()`, `height()`):

![4 hình chữ nhật của widget Battery](img/battery-geometry.png)

Tính lần lượt:
1. **`cap`** (cực dương): một dải hẹp sát mép phải, rộng 1/12 widget, cao 40% widget và nằm giữa theo chiều dọc.
2. **`body`** (vỏ pin): toàn bộ phần còn lại bên trái. Chỉ vẽ viền, không tô.
3. **`inner`**: `body` thu nhỏ vào vài pixel ở mỗi phía để phần năng lượng không chạm viền. Hình này không vẽ, chỉ dùng để tính `fill`.
4. **`fill`** (phần năng lượng): lấy `inner` nhưng chỉ giữ `level`% chiều rộng. Ví dụ `inner` rộng 200 px, `level` = 75 thì `fill` rộng 150 px.

Vì mọi con số đều tính từ `width()` và `height()`, widget to hay nhỏ thì cả 4 hình cùng co giãn theo.

**Vì sao `body` phải lùi vào 1.5 px?** Viền dày 3 px được vẽ đè lên đường biên của hình: 1.5 px nằm trong, 1.5 px nằm ngoài. Nếu `body` sát mép widget, 1.5 px bên ngoài rơi ra khỏi widget và bị cắt mất, viền trông mỏng đi. Lùi `body` vào nửa độ dày viền (`penWidth / 2`) thì toàn bộ viền nằm trong widget.

![Viền bị cắt nửa và viền đủ khi lùi vào pen / 2](img/pen-edge.png)

### Source

Cấu trúc thư mục:

```
example/
+-- CMakeLists.txt
+-- battery.h
+-- battery.cpp
+-- main.cpp
```

:::: code-group
```cmake [CMakeLists.txt]
cmake_minimum_required(VERSION 3.16)
project(custom-widget VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)

find_package(Qt5 REQUIRED COMPONENTS Widgets)

add_executable(custom-widget
    battery.h
    battery.cpp
    main.cpp
)

target_link_libraries(custom-widget PRIVATE Qt5::Widgets)
```
::: explain [Giải thích chi tiết]
- `set(CMAKE_AUTOMOC ON)`: `Battery` có `Q_OBJECT` nên cần moc.
- Custom widget chỉ cần Qt Widgets; `QPainter` nằm trong Qt Gui, được kéo theo tự động.
:::

```cpp [battery.h]
#ifndef BATTERY_H
#define BATTERY_H

#include <QWidget>

// Biểu tượng pin hiển thị dung lượng 0..100%
class Battery : public QWidget
{
    Q_OBJECT
    Q_PROPERTY(int level READ level WRITE setLevel NOTIFY levelChanged)

public:
    explicit Battery(QWidget *parent = nullptr);

    int level() const { return m_level; }

    // Kích thước gợi ý cho layout
    QSize sizeHint() const override;
    QSize minimumSizeHint() const override;

public slots:
    void setLevel(int level);

signals:
    void levelChanged(int level);

protected:
    void paintEvent(QPaintEvent *event) override;

private:
    QColor levelColor() const;

    int m_level = 0;   // phần trăm dung lượng
};

#endif // BATTERY_H
```
::: explain [Giải thích chi tiết]
- `Q_PROPERTY(int level ...)`: khai báo `level` là thuộc tính của Qt. Nhờ đó có thể đặt giá trị từ Qt Designer, từ Style Sheets (`qproperty-level: 50;`) hoặc tạo hiệu ứng bằng `QPropertyAnimation`. Không bắt buộc, nhưng nên có cho mọi giá trị chính của widget.
- `setLevel()` khai báo trong `public slots` để nối thẳng được từ signal của slider, cảm biến...
- `levelChanged(int)`: báo ra ngoài khi giá trị thực sự đổi, theo đúng quy ước của widget Qt có sẵn (`QSlider::valueChanged`).
- `paintEvent()` để ở `protected`: chỉ Qt gọi nó, code bên ngoài không gọi.
- `levelColor()` tách riêng logic chọn màu khỏi code vẽ, đọc `paintEvent()` dễ hơn.
:::

```cpp [battery.cpp]
#include "battery.h"

#include <QPainter>

Battery::Battery(QWidget *parent)
    : QWidget(parent)
{
}

void Battery::setLevel(int level)
{
    level = qBound(0, level, 100);  // ép về khoảng hợp lệ
    if (level == m_level) return;   // không đổi thì không vẽ lại

    m_level = level;
    update();                       // xếp lịch vẽ lại
    emit levelChanged(m_level);
}

QSize Battery::sizeHint() const
{
    return QSize(120, 60);
}

QSize Battery::minimumSizeHint() const
{
    return QSize(60, 30);
}

QColor Battery::levelColor() const
{
    if (m_level <= 20) return QColor(220, 50, 50);  // đỏ
    if (m_level <= 50) return QColor(240, 180, 0);  // vàng
    return QColor(60, 180, 75);                     // xanh lá
}

void Battery::paintEvent(QPaintEvent *)
{
    QPainter painter(this);
    painter.setRenderHint(QPainter::Antialiasing);

    // 1. Tính hình học theo kích thước hiện tại
    const qreal penWidth = 3;
    const qreal capW = width() / 12.0;
    const QRectF body = QRectF(0, 0, width() - capW, height())
                        .adjusted(penWidth / 2, penWidth / 2, -penWidth / 2, -penWidth / 2);
    const QRectF cap(width() - capW, height() * 0.3, capW, height() * 0.4);
    const qreal gap = penWidth + 2;
    const QRectF inner = body.adjusted(gap, gap, -gap, -gap);

    const QColor frameColor(60, 60, 60);

    // 2. Vỏ pin: chỉ viền
    painter.setPen(QPen(frameColor, penWidth));
    painter.setBrush(Qt::NoBrush);
    painter.drawRoundedRect(body, 6, 6);

    // 3. Cực dương: chỉ tô
    painter.setPen(Qt::NoPen);
    painter.setBrush(frameColor);
    painter.drawRect(cap);

    // 4. Phần năng lượng: rộng theo phần trăm, màu theo mức
    if (m_level > 0) {
        QRectF fill = inner;
        fill.setWidth(inner.width() * m_level / 100.0);
        painter.setBrush(levelColor());
        painter.drawRoundedRect(fill, 3, 3);
    }

    // 5. Chữ phần trăm ở giữa vỏ, cỡ chữ theo chiều cao
    QFont font = painter.font();
    font.setPixelSize(qMax(8, int(body.height() * 0.4)));
    font.setBold(true);
    painter.setFont(font);
    painter.setPen(QColor(30, 30, 30));
    painter.drawText(body, Qt::AlignCenter, QString("%1%").arg(m_level));
}
```
::: explain [Giải thích chi tiết]
**`setLevel()`** là mẫu setter chuẩn của mọi custom widget:
1. `qBound(0, level, 100)`: giá trị ngoài khoảng bị ép về 0 hoặc 100, `paintEvent()` không bao giờ nhận dữ liệu sai.
2. So sánh với giá trị cũ: tránh vẽ lại và phát signal thừa khi cảm biến gửi cùng một giá trị liên tục.
3. Lưu giá trị, gọi `update()` (không phải `repaint()`), rồi `emit levelChanged()`.

**`sizeHint()` / `minimumSizeHint()`**: `QWidget` mặc định không có kích thước gợi ý, đặt vào layout thì widget có thể bị co về gần 0 và không thấy gì. `sizeHint()` là kích thước mong muốn, `minimumSizeHint()` là mức nhỏ nhất layout được phép co tới. Tỉ lệ 2:1 cho dáng pin nằm ngang.

**`paintEvent()`** đi theo thứ tự cố định: tính hình học trước, vẽ từ lớp dưới lên lớp trên.
- Bước 1: mọi kích thước suy ra từ `width()` và `height()`, kể cả cỡ chữ. Đổi kích thước widget thì hình tự co giãn theo. `body` được lùi vào `penWidth / 2` để viền không bị cắt (xem phần Tính hình học).
- Bước 2: vỏ dùng pen, `Qt::NoBrush` để không tô đè vùng bên trong.
- Bước 3: cực dương ngược lại, chỉ có brush. `cap` bắt đầu đúng tại `width() - capW`, chỗ mép ngoài viền của `body`, nên hai phần liền nhau.
- Bước 4: pen vẫn là `Qt::NoPen` từ bước 3, chỉ cần đổi brush. `fill` giữ gốc của `inner`, chỉ đổi chiều rộng. Mức 0% thì bỏ qua để không vẽ một hình rộng 0.
- Bước 5: `drawText()` dùng **pen** làm màu chữ, nên phải đặt lại pen (đang là `Qt::NoPen`, nếu quên thì chữ không hiện). `qMax(8, ...)` giữ chữ đọc được khi widget rất nhỏ. Vẽ chữ sau cùng để nằm trên phần năng lượng.
:::

```cpp [main.cpp]
#include <QApplication>
#include <QSlider>
#include <QVBoxLayout>

#include "battery.h"

int main(int argc, char *argv[])
{
    QApplication app(argc, argv);

    QWidget window;
    auto *battery = new Battery;
    auto *slider = new QSlider(Qt::Horizontal);
    slider->setRange(0, 100);

    // Đẩy pin và slider vào giữa màn hình theo chiều dọc
    auto *layout = new QVBoxLayout(&window);
    layout->addStretch();
    layout->addWidget(battery);
    layout->addWidget(slider);
    layout->addStretch();

    QObject::connect(slider, &QSlider::valueChanged, battery, &Battery::setLevel);

    slider->setValue(75);

    // Trên board: phủ toàn màn hình LCD; trên máy tính: cửa sổ thường
    if (QGuiApplication::platformName() == "linuxfb")
        window.showFullScreen();
    else
        window.show();

    return app.exec();
}
```
::: explain [Giải thích chi tiết]
- `Battery` được dùng như mọi widget có sẵn: tạo, thêm vào layout, nối signal.
- Slider đóng vai nguồn dữ liệu. Trên thiết bị thật, chỉ cần thay bằng signal từ lớp đọc ADC/fuel gauge nối vào `setLevel()`, `Battery` không cần sửa.
- `slider->setValue(75)` phát `valueChanged(75)`, pin hiện 75% ngay khi mở cửa sổ.
- `addStretch()` trên và dưới: phần thừa của màn hình dồn vào hai khoảng trống này, pin giữ chiều cao theo `sizeHint()` thay vì bị kéo dài hết màn hình.
- `platformName() == "linuxfb"`: đang chạy trên board thì phủ toàn màn hình LCD, trên máy tính thì hiện như cửa sổ thường.
:::
::::

### Build và chạy

```bash
cd example
cmake -S . -B build
cmake --build build
./build/custom-widget
```

Kéo slider: phần năng lượng dài ra, ngắn lại và đổi màu khi qua mốc 20% và 50%. Kéo giãn cửa sổ: pin và chữ co giãn theo.

### Chạy trên board

Cross-compile bằng SDK của image, copy file chạy lên board rồi chạy với plugin `linuxfb`, cảm ứng qua `tslib`:

```bash
./custom-widget -platform linuxfb -plugin tslib
```

Kết quả trên LCD 240x320. Màn hình hẹp nên pin co lại theo chiều ngang, chữ và phần năng lượng vẫn đúng tỉ lệ vì mọi kích thước đều tính từ `width()` và `height()`. Chạm và kéo slider để đổi mức:

![Widget Battery chạy trên LCD của BBB](img/battery-bbb.png)

## Vẽ nâng cao

`Battery` chỉ cần vài hình chữ nhật và một dòng chữ. Những widget HMI phức tạp hơn đòi hỏi thêm vài việc mà các hàm `drawRect()`, `drawEllipse()` không làm được. Lấy đồng hồ đo (gauge) ở ví dụ cuối bài làm mục tiêu, ta cần:

| Việc cần làm | Kỹ thuật | Trong ví dụ Gauge |
| --- | --- | --- |
| Vẽ hình không có sẵn: vành khuyên, hộp thoại có đuôi, tab bo hai góc | `QPainterPath` | Vành chứa cung giá trị |
| Chỉ cho phép vẽ trong một vùng, phần ra ngoài bị bỏ | Clip | Tô cung giá trị đúng trong vành |
| Đổi pen, clip, toạ độ tạm thời rồi trả lại như cũ | `save()` / `restore()` | Mọi bước vẽ vạch, số, kim |
| Vẽ 51 vạch chia quanh tâm mà không tính sin, cos | Biến đổi hệ toạ độ | Vạch chia, số, kim |
| Vẽ trước ảnh vào bộ nhớ, dùng lại nhiều lần | Vẽ lên `QPixmap` | Lớp nền, icon |
| Một icon đổi được nhiều màu | Composition mode | Icon nhiệt kế màu chữ hoặc đỏ |
| Đặt chữ đúng chỗ, rút gọn chữ dài, chữ nhiều dòng | `QFontMetrics`, elide, `QTextLayout` | Tên thiết bị trên tiêu đề |

### QPainterPath: ghép nhiều hình thành một

**Vấn đề.** Muốn vẽ một hộp thoại có đuôi nhọn, cách đầu tiên nghĩ tới là vẽ một hình chữ nhật bo góc rồi vẽ thêm một tam giác. Kết quả bị lộ đường viền ở chỗ hai hình chồng lên nhau vì mỗi lệnh vẽ có viền riêng của nó:

![Vẽ riêng hai hình so với ghép thành một hình](img/path-seam.png)

**Ý tưởng.** `QPainterPath` là một bản phác: ta thêm hình, kẻ đường vào nó, chưa có gì được vẽ ra. Khi đã có bản phác hoàn chỉnh, một lệnh `drawPath()` vẽ tất cả thành một hình với một đường viền. Cùng bản phác đó còn dùng được làm khuôn cắt (mục Clip) hoặc để kiểm tra một điểm chạm có nằm trong hình không.

Ba cách đưa nội dung vào một path:

**Cách 1: thêm hình có sẵn.**

Các hàm `addRect()`, `addRoundedRect()`, `addEllipse()`, `addPolygon()`, `addText()` thêm nguyên một hình vào path.

```cpp
QPainterPath box;
box.addRoundedRect(QRectF(25, 20, 100, 60), 10, 10);   // hình chữ nhật bo góc 10 px
```

**Cách 2: ghép hai path bằng phép toán.**

Giống như tập hợp trong toán: hợp, trừ, giao. Mỗi hàm trả về một path mới, path gốc không đổi.

![Phép hợp, trừ, giao giữa hai path](img/path-ops.png)

```cpp
QPainterPath tail;                                     // đuôi tam giác
tail.addPolygon(QPolygonF() << QPointF(50, 78) << QPointF(40, 108) << QPointF(80, 78));
tail.closeSubpath();

painter.drawPath(box.united(tail));                    // hộp thoại: một hình, một viền

// Vành khuyên: hình tròn lớn trừ đi hình tròn nhỏ ở giữa
QPainterPath outer, inner;
outer.addEllipse(QRectF(25, 15, 100, 100));
inner.addEllipse(QRectF(41, 31, 68, 68));
QPainterPath ring = outer.subtracted(inner);
```

**Cách 3: tự đi nét.**

Hình không ghép được từ các hình có sẵn thì mô tả từng đoạn, giống như cầm bút vẽ trên giấy: đặt bút ở một điểm (`moveTo`), kẻ đoạn thẳng tới điểm tiếp theo (`lineTo`), vẽ một cung (`arcTo`) và cuối cùng nối về điểm đầu (`closeSubpath`). Ví dụ một tab chỉ bo hai góc trên:

![Đi nét từng bước để tạo tab bo hai góc trên](img/path-steps.png)

```cpp
const QRectF t(30, 40, 150, 100);   // khung của tab
const qreal r = 20;                 // bán kính bo góc

QPainterPath tab;
tab.moveTo(t.bottomLeft());                                              // 1
tab.lineTo(t.left(), t.top() + r);                                       // 2
tab.arcTo(QRectF(t.left(), t.top(), 2 * r, 2 * r), 180, -90);            // 3: góc trên trái
tab.lineTo(t.right() - r, t.top());                                      // 4
tab.arcTo(QRectF(t.right() - 2 * r, t.top(), 2 * r, 2 * r), 90, -90);    // 5: góc trên phải
tab.lineTo(t.bottomRight());                                             // 6
tab.closeSubpath();                                                      // về điểm 1
```

`arcTo(rect, startAngle, sweepLength)` vẽ một cung của hình elip nội tiếp trong `rect` (ô vuông nét chấm trong ảnh). Góc tính bằng **độ**, 0° ở hướng 3 giờ, góc dương đi ngược chiều kim đồng hồ. Ở bước 3, cung bắt đầu ở 180° (hướng 9 giờ) và quét -90°, tức đi theo chiều kim đồng hồ lên tới hướng 12 giờ.

**Fill rule.** Khi một path chứa nhiều hình chồng lên nhau mà không ghép bằng phép toán, fill rule quyết định vùng nào được tô:

![OddEvenFill và WindingFill với hai hình tròn lồng nhau](img/fill-rule.png)

```cpp
QPainterPath path;
path.addEllipse(QRectF(25, 15, 100, 100));
path.addEllipse(QRectF(50, 40, 50, 50));   // hình tròn nhỏ nằm trong hình tròn lớn
path.setFillRule(Qt::OddEvenFill);         // mặc định
```

- `Qt::OddEvenFill` (mặc định): một điểm bị phủ số lẻ lần thì được tô, số chẵn lần thì không. Vùng giữa bị hai hình tròn phủ nên thành lỗ.
- `Qt::WindingFill`: tính theo chiều đi của đường viền. Hai hình tròn cùng chiều thì vùng giữa vẫn được tô.

Hai hình lồng nhau với `OddEvenFill` cho ra vành khuyên mà không tốn phép `subtracted()` nhưng chỉ đúng khi hình nhỏ nằm trọn trong hình lớn. Khi không chắc, dùng phép toán ở cách 2.

| Hàm | Dùng để |
| --- | --- |
| `drawPath(path)`, `fillPath(path, brush)`, `strokePath(path, pen)` | Vẽ cả viền và nền, chỉ nền, chỉ viền |
| `contains(point)` | Kiểm tra điểm chạm có nằm trong hình không như `hitButton()` ở [Bài 15](../15-hmi-architecture/README.md) |
| `boundingRect()` | Hình chữ nhật nhỏ nhất bao quanh path |

:::tip Tạo path một lần
Phép `united()`, `subtracted()` phải tính giao điểm giữa các đường cong nên tốn CPU. Path chỉ phụ thuộc kích thước widget thì tạo khi kích thước đổi (trong `resizeEvent()`, hoặc lúc dựng lại lớp nền) và lưu làm biến thành viên; `paintEvent()` chỉ dùng lại.
:::

Trong ví dụ Gauge, vành chứa cung giá trị là `outer.subtracted(inner)`, tạo một lần khi dựng lớp nền.

### Clip: giới hạn vùng vẽ

**Vấn đề.** Vòng tiến trình 72% gồm một vành xám và một đoạn vành màu xanh. Không có hàm nào vẽ một đoạn của vành khuyên. Cũng vậy với một ảnh chữ nhật cần hiện bo góc theo khung.

**Ý tưởng.** Clip là một cái khuôn đặt lên painter: sau khi đặt khuôn, mọi lệnh vẽ vẫn chạy bình thường nhưng chỉ phần nằm trong khuôn được ghi lên màn hình. Để vẽ đoạn vành 72%, ta lấy vành khuyên làm khuôn rồi vẽ một hình quạt 72% to hơn vành: phần quạt thừa ra ngoài bị khuôn cắt đi, chỉ còn lại đúng đoạn vành.

![Ba bước dùng clip để vẽ vòng tiến trình](img/clip-steps.png)

```cpp
painter.save();
painter.setClipPath(ring);                                // 1. đặt khuôn là vành khuyên
painter.fillRect(outerRect, QColor(220, 220, 220));       // 2. tô xám cả ô: chỉ vành được tô
painter.setPen(Qt::NoPen);
painter.setBrush(QColor(46, 157, 79));
painter.drawPie(outerRect.adjusted(-2, -2, 2, 2),         // 3. hình quạt 72%, to hơn vành 2 px
                90 * 16, -72 * 360 * 16 / 100);
painter.restore();                                        // 4. bỏ khuôn
```

- `drawPie()` dùng cùng quy ước góc với `drawArc()` ở mục QPainter cơ bản: đơn vị 1/16 độ, 0° ở hướng 3 giờ, dương là ngược chiều kim đồng hồ. Bắt đầu từ `90 * 16` (hướng 12 giờ), quét số âm để đi theo chiều kim đồng hồ.
- Hình quạt được nới ra 2 px mỗi phía để mép ngoài của nó nằm hẳn ngoài khuôn; mép hiện ra là mép của khuôn, tròn đều.

Bo góc một ảnh cũng theo cùng cách: khuôn là một hình chữ nhật bo góc rồi vẽ ảnh vào.

![Cắt ảnh bo góc và vòng tiến trình bằng clip](img/clip.png)

```cpp
painter.save();
QPainterPath rounded;
rounded.addRoundedRect(target, 16, 16);
painter.setClipPath(rounded);
painter.drawImage(target.topLeft(), photo);
painter.restore();
```

:::warning Clip theo đường cong tốn CPU
`setClipRect()` với hình chữ nhật gần như không tốn gì. `setClipPath()` với đường cong buộc painter kiểm tra từng điểm ảnh có nằm trong khuôn không. Trên BBB, một khuôn tròn phủ vùng lớn mà vẽ lại nhiều lần mỗi giây là thấy rõ CPU tăng. Phần nào nằm trong khuôn mà ít thay đổi thì vẽ sẵn vào `QPixmap` (mục Vẽ lên QPixmap).
:::

Trong ví dụ Gauge, hàm `fillArc()` dùng đúng cách này (khuôn vành khuyên, rồi một hình quạt nới rộng) cho rãnh xám, vùng cảnh báo và cung giá trị.

### save() và restore(): trạng thái của painter

**Vấn đề.** Khuôn ở mục trên vẫn còn hiệu lực sau khi vẽ xong vòng tiến trình. Nếu không bỏ khuôn, chữ "72%" vẽ tiếp theo cũng bị cắt theo vành khuyên và gần như biến mất:

![Quên restore(): chữ vẽ sau bị cắt theo khuôn](img/state-leak.png)

**Ý tưởng.** `QPainter` giữ một bộ trạng thái áp dụng cho mọi lệnh vẽ: pen, brush, font, clip, phép biến đổi toạ độ, render hint (khử răng cưa), composition mode, độ trong suốt. Mọi lệnh `set...()` thay đổi trạng thái đó cho tới khi bị đổi lại. `save()` cất toàn bộ trạng thái hiện tại vào một ngăn xếp, `restore()` lấy trạng thái trên cùng ra và áp lại.

```cpp
painter.setPen(Qt::black);

painter.save();                   // cất: pen đen, chưa có clip, chưa xoay
painter.setClipPath(ring);
painter.setPen(Qt::NoPen);
painter.rotate(30);
// ... vẽ trong khuôn, với pen và hệ toạ độ tạm thời
painter.restore();                // trả lại: pen đen, không clip, không xoay

painter.drawText(rect, Qt::AlignCenter, "72%");   // vẽ với trạng thái ban đầu
```

- `save()` và `restore()` luôn đi theo cặp. Có thể lồng nhiều cặp: mỗi `restore()` trả về đúng trạng thái của `save()` tương ứng.
- Viết thành khối rõ ràng: `save()`, các lệnh đổi trạng thái, các lệnh vẽ, `restore()`. Mỗi khối không làm ảnh hưởng tới phần vẽ sau nó.
- Với pen và brush, đặt lại trực tiếp trước mỗi hình (như `Battery`) là đủ. `save()` / `restore()` cần thiết nhất cho clip và phép biến đổi toạ độ, vì hai thứ này rất khó "đặt lại bằng tay".

### Biến đổi hệ toạ độ: translate, rotate, scale

**Vấn đề.** Mặt đồng hồ có 51 vạch chia xếp quanh tâm theo một cung 270°. Tính bằng lượng giác, mỗi vạch cần hai điểm đầu cuối:

```cpp
for (int i = 0; i <= 50; ++i) {
    const qreal a = qDegreesToRadians(135 + 270.0 * i / 50);
    const QPointF p1(cx + (radius - 14) * std::cos(a), cy + (radius - 14) * std::sin(a));
    const QPointF p2(cx + (radius - 3) * std::cos(a), cy + (radius - 3) * std::sin(a));
    painter.drawLine(p1, p2);
}
```

Code chạy đúng nhưng khó đọc, và mọi thứ vẽ quanh tâm (số, kim, vùng cảnh báo) đều phải lặp lại kiểu tính này.

**Ý tưởng.** Thay vì tính toạ độ cho bút, ta di chuyển và xoay tờ giấy. Hệ toạ độ của painter có thể dời gốc và xoay trục; sau đó mọi lệnh vẽ dùng hệ toạ độ mới:

![Từng bước biến đổi hệ toạ độ](img/transform-steps.png)

1. Ban đầu, gốc (0,0) ở góc trên trái widget, trục x sang phải, trục y xuống dưới.
2. `translate(w/2, h/2)` dời gốc về tâm widget.
3. `rotate(30)` xoay hai trục 30° quanh gốc mới. Vì trục y hướng xuống, góc dương xoay **theo** chiều kim đồng hồ.
4. Giờ `drawLine(40, 0, 55, 0)` là một đoạn nằm trên trục x đã xoay: đúng một vạch chia ở góc 30°.

Với cách này, vạch nào cũng là cùng một lệnh `drawLine()` trên trục x; chỉ có góc xoay thay đổi:

```cpp
painter.translate(width() / 2.0, height() / 2.0);   // gốc về tâm, đặt một lần

for (int i = 0; i <= 50; ++i) {
    const bool major = (i % 5 == 0);
    painter.save();                                  // nhớ hệ toạ độ chưa xoay
    painter.rotate(135 + 270.0 * i / 50);            // xoay trục x tới vị trí vạch thứ i
    painter.setPen(QPen(Qt::black, major ? 3 : 1));
    painter.drawLine(QPointF(radius - (major ? 14 : 8), 0), QPointF(radius - 3, 0));
    painter.restore();                               // bỏ phép xoay của vạch này
}
```

Kim đồng hồ cũng vậy: vẽ một tam giác nằm dọc trục x, rồi xoay theo giá trị.

```cpp
painter.save();
painter.rotate(135 + 270.0 * value / 100);
const QPointF needle[] = {{-10, -4}, {radius - 20, 0}, {-10, 4}};
painter.drawPolygon(needle, 3);
painter.restore();
```

![Mặt đồng hồ vẽ bằng translate và rotate](img/transform.png)

**Các phép biến đổi cộng dồn.** Mỗi phép mới áp dụng trên hệ toạ độ đã biến đổi. Hai lần `rotate(10)` là xoay 20°; vì vậy mỗi vạch phải nằm trong một cặp `save()` / `restore()`, nếu không vạch sau xoay tiếp từ vạch trước. Thứ tự cũng quan trọng: `translate()` rồi `rotate()` là xoay quanh điểm vừa dời tới; `rotate()` rồi `translate()` là dời theo hướng của trục đã xoay.

Dùng chính tính chất đó để viết số trên mặt đồng hồ mà chữ vẫn đứng thẳng:

```cpp
painter.save();
painter.rotate(angle);                 // 1. xoay trục x tới vị trí con số
painter.translate(labelRadius, 0);     // 2. đi dọc trục x đã xoay, vào tới chỗ đặt số
painter.rotate(-angle);                // 3. xoay ngược lại: trục trở về hướng cũ, gốc giữ nguyên chỗ mới
painter.drawText(QRectF(-14, -8, 28, 16), Qt::AlignCenter, QString::number(value));
painter.restore();
```

**Ba quy ước góc khác nhau** trong cùng `QPainter`, rất dễ nhầm:

| Hàm | Đơn vị | Chiều dương |
| --- | --- | --- |
| `rotate(a)` | Độ | Cùng chiều kim đồng hồ |
| `drawArc()`, `drawPie()`, `drawChord()` | 1/16 độ | Ngược chiều kim đồng hồ |
| `QPainterPath::arcTo()` | Độ | Ngược chiều kim đồng hồ |

Cả ba đều lấy 0° ở hướng 3 giờ.

| Hàm | Tác dụng |
| --- | --- |
| `translate(dx, dy)` | Dời gốc toạ độ |
| `rotate(a)` | Xoay quanh gốc hiện tại |
| `scale(sx, sy)` | Phóng to, thu nhỏ. Ví dụ vẽ theo một lưới cố định 100×100 rồi `scale(width() / 100.0, height() / 100.0)` để vừa mọi kích thước |
| `resetTransform()` | Bỏ mọi phép biến đổi |

Trong ví dụ Gauge, `rebuildBackground()` dời gốc về tâm một lần, rồi xoay cho từng vạch chia và từng con số; `paintEvent()` xoay cho kim.

### Vẽ lên QPixmap

**Vấn đề.** Có những thứ vẽ ra rất tốn công nhưng ít khi thay đổi: mặt đồng hồ với 51 vạch và 6 con số chỉ đổi khi đổi kích thước; một icon tô màu chỉ đổi khi đổi màu. Vẽ lại chúng trong mọi `paintEvent()` là tính đi tính lại cùng một kết quả.

**Ý tưởng.** `QPainter` không chỉ vẽ lên widget. Nó vẽ được lên mọi `QPaintDevice`, trong đó có `QPixmap` (ảnh trong bộ nhớ, tối ưu để hiện ra màn hình) và `QImage` (ảnh trong bộ nhớ, truy cập được từng điểm ảnh). Ta vẽ một lần lên pixmap, giữ lại, rồi mỗi lần `paintEvent()` chỉ chép pixmap lên widget.

```cpp
QPixmap background(size());
background.fill(Qt::transparent);        // nền trong suốt: chỗ không vẽ thì lộ widget phía sau

QPainter p(&background);                 // vẽ lên pixmap, không phải lên widget
p.setRenderHint(QPainter::Antialiasing);
drawFace(p);                             // mặt, vạch chia, số
p.end();                                 // kết thúc vẽ trước khi dùng pixmap

// Trong paintEvent():
QPainter painter(this);
painter.drawPixmap(0, 0, background);    // chép khối, rất nhanh
```

- Painter vẽ lên pixmap được tạo ở bất kỳ đâu, không bắt buộc trong `paintEvent()`. Chỉ painter vẽ lên **widget** mới bị giới hạn trong `paintEvent()`.
- `fill(Qt::transparent)` trước khi vẽ: `QPixmap` mới tạo chứa dữ liệu rác.
- Pixmap tốn RAM: 4 byte mỗi điểm ảnh, một pixmap 200×200 khoảng 160 KB.

Cách tổ chức một widget có phần tĩnh vẽ sẵn và phần động vẽ mỗi lần (khi nào tạo pixmap, khi nào bỏ đi) được trình bày ở mục [Tối ưu việc vẽ lại](#toi-uu-viec-ve-lai). Ví dụ Gauge áp dụng đúng cách đó: lớp nền là một pixmap, kim và cung giá trị vẽ lên trên mỗi lần.

![Lớp nền vẽ sẵn trên QPixmap và lớp kim vẽ mỗi lần](img/pixmap-cache.png)

### Composition mode: tô màu cho icon

**Vấn đề.** HMI dùng cùng một icon ở nhiều màu: xám khi bị vô hiệu hoá, xanh khi bình thường, đỏ khi cảnh báo, trắng trên thanh tiêu đề tối. Lưu mỗi màu một file PNG thì tốn bộ nhớ, và mỗi lần đổi màu chủ đạo phải làm lại cả bộ icon.

**Ý tưởng.** Chỉ lưu một icon màu đen trên nền trong suốt; màu thật được tô lúc chạy. Việc này dựa vào composition mode: quy tắc kết hợp điểm ảnh sắp vẽ (gọi là *source*) với điểm ảnh đã có trên giấy (gọi là *destination*).

- Mặc định là `SourceOver`: source phủ lên destination, như vẽ chồng bình thường. Tô một hình vuông đỏ lên icon thì được một hình vuông đỏ.
- `SourceIn`: lấy màu của source, nhưng chỉ ở những chỗ destination có điểm ảnh, và giữ độ trong suốt của destination. Tô hình vuông đỏ lên icon thì được icon màu đỏ.

![Destination, source, và kết quả với SourceOver, SourceIn](img/composition-steps.png)

```cpp
// Trả về bản sao của icon với mọi điểm ảnh đổi thành color, giữ nguyên độ trong suốt
QPixmap tinted(const QPixmap &icon, const QColor &color)
{
    QPixmap result(icon.size());
    result.fill(Qt::transparent);

    QPainter painter(&result);
    painter.drawPixmap(0, 0, icon);                                   // 1. destination: icon gốc
    painter.setCompositionMode(QPainter::CompositionMode_SourceIn);   // 2. từ giờ chỉ tô chỗ có icon
    painter.fillRect(result.rect(), color);                           // 3. source: phủ màu cả ô
    return result;
}
```

Hàm vẽ lên một `QPixmap` mới (mục trên) nên không làm hỏng icon gốc, và gọi được ở bất kỳ đâu. Mép icon được khử răng cưa có điểm ảnh bán trong suốt; `SourceIn` giữ nguyên độ trong suốt đó nên icon tô màu vẫn mịn:

![Một icon tô thành nhiều màu bằng SourceIn](img/sourcein.png)

| Composition mode | Kết quả |
| --- | --- |
| `SourceOver` (mặc định) | Vẽ chồng bình thường |
| `SourceIn` | Màu của source, chỉ ở chỗ destination có điểm ảnh: tô màu icon |
| `DestinationIn` | Giữ destination, chỉ ở chỗ source có điểm ảnh: dùng một hình làm mặt nạ cắt ảnh |
| `Clear` | Xoá về trong suốt |

Tạo các bản tô màu một lần cho mỗi màu và giữ lại; đừng gọi `tinted()` trong `paintEvent()`. Trong ví dụ Gauge, `setIcon()` tạo sẵn hai bản màu chữ và màu đỏ, `paintEvent()` chỉ chọn bản phù hợp với trạng thái.

### Chữ trong widget tự vẽ

`Battery` căn chữ giữa một hình chữ nhật bằng `drawText(rect, Qt::AlignCenter, text)`, và cách đó đủ cho đa số trường hợp. Ba tình huống dưới đây cần biết thêm về cách Qt đo và đặt chữ.

#### Đặt chữ ở một điểm: baseline

**Vấn đề.** `drawText(QPointF(x, y), text)` không đặt góc trên trái của chữ tại (x, y). Viết `drawText(QPointF(10, 30), ...)` với ý định chữ bắt đầu từ y = 30 thì chữ lại nằm **phía trên** đường y = 30:

![drawText(QPointF) đặt chữ theo baseline](img/text-baseline.png)

**Ý tưởng.** Chữ được đặt theo **baseline**: đường kẻ mà chân các chữ cái như "a", "T" nằm lên, phần đuôi của "g", "p" thò xuống dưới. Toạ độ y truyền vào là vị trí của baseline. `QFontMetrics` cho biết các khoảng cách quanh baseline:

![Các số đo của QFontMetrics quanh baseline](img/fontmetrics.png)

| Hàm | Ý nghĩa |
| --- | --- |
| `ascent()` | Từ baseline lên đỉnh mà font khai báo |
| `descent()` | Từ baseline xuống đáy các chữ có đuôi (g, p, y) |
| `height()` | `ascent() + descent()`: chiều cao một dòng chữ |
| `lineSpacing()` | Khoảng cách giữa hai baseline khi xuống dòng |
| `horizontalAdvance(text)` | Bề rộng của chuỗi: bút dịch sang phải bao nhiêu sau khi viết xong |

Muốn chữ bắt đầu ngay dưới đường y, cộng thêm `ascent()`; muốn đặt một icon ngay sau chữ, dùng `horizontalAdvance()`:

```cpp
const QFontMetrics fm(painter.font());
painter.drawText(QPointF(x, y + fm.ascent()), label);          // đỉnh chữ ở y
painter.drawPixmap(x + fm.horizontalAdvance(label) + 4, y, icon);   // icon cách chữ 4 px
```

Tiếng Việt có dấu chồng như "Ấ" chạm sát đỉnh `ascent()`, với một số font còn vượt lên trên. Khi tính chiều cao ô chứa chữ, dùng `height()` và chừa thêm vài pixel, đừng ước lượng bằng cỡ chữ. `QFontMetrics` cho số nguyên, `QFontMetricsF` cho số thực khi cần đặt chính xác.

#### Chuỗi dài hơn chỗ trống: elide

**Vấn đề.** Màn hình 240 px rất hẹp, tên thiết bị và nội dung cảnh báo thường dài hơn chỗ có. `drawText()` trong một hình chữ nhật hẹp chỉ cắt cụt ở mép, người đọc không biết là còn chữ phía sau.

**Ý tưởng.** Rút gọn chuỗi cho vừa bề rộng và thay phần bị bỏ bằng dấu "…", để người đọc thấy rõ chữ đã bị rút gọn. `QFontMetrics::elidedText()` làm việc này, với ba lựa chọn giữ lại phần nào:

![Cắt cụt so với ba kiểu elide](img/elide.png)

```cpp
const QFontMetrics fm(painter.font());
const QString shown = fm.elidedText(name, Qt::ElideRight, int(textRect.width()));
painter.drawText(textRect, Qt::AlignVCenter | Qt::AlignLeft, shown);
```

| Kiểu | Giữ lại | Dùng khi |
| --- | --- | --- |
| `Qt::ElideRight` | Phần đầu | Tên, tiêu đề: phần đầu quan trọng nhất |
| `Qt::ElideMiddle` | Đầu và cuối | Đường dẫn file, mã thiết bị có số thứ tự ở cuối |
| `Qt::ElideLeft` | Phần cuối | Phần cuối là thứ phân biệt các mục với nhau |

Bề rộng truyền vào là chỗ trống **thật** còn lại cho chữ, sau khi đã trừ icon và khoảng đệm. Vì bề rộng phụ thuộc kích thước widget, tính lại khi widget đổi kích thước. `QLabel` không tự rút gọn chữ; nhãn có thể chứa chuỗi dài thì tính `elidedText()` trước khi `setText()`.

Trong ví dụ Gauge, `drawHeader()` rút gọn tên thiết bị theo chỗ còn lại sau icon.

#### Nhiều dòng với bề rộng khác nhau: QTextLayout

**Vấn đề.** `drawText(rect, Qt::TextWordWrap, text)` tự xuống dòng, nhưng mọi dòng đều rộng bằng `rect`. Khi một icon chiếm góc trên trái, các dòng nằm cạnh icon phải hẹp hơn và lùi vào, các dòng bên dưới thì rộng hết khung.

**Ý tưởng.** `QTextLayout` tách việc bố cục chữ thành từng dòng do ta điều khiển: xin một dòng mới, đặt bề rộng cho nó, đặt vị trí cho nó, lặp lại tới khi hết chữ.

![Chữ chảy quanh icon bằng QTextLayout](img/textlayout.png)

```cpp
QTextLayout layout(text, font);
QTextOption option;
option.setWrapMode(QTextOption::WordWrap);          // ngắt dòng ở chỗ hết từ
layout.setTextOption(option);

layout.beginLayout();
qreal y = 0;
while (true) {
    QTextLine line = layout.createLine();           // xin một dòng mới
    if (!line.isValid())
        break;                                      // hết chữ
    const bool besideIcon = y < iconSize;           // dòng này còn nằm cạnh icon?
    line.setLineWidth(besideIcon ? box.width() - iconSize - gap : box.width());
    line.setPosition(QPointF(besideIcon ? iconSize + gap : 0, y));
    y += line.height();                             // dòng sau nằm ngay dưới
}
layout.endLayout();

layout.draw(&painter, box.topLeft());               // vẽ mọi dòng, dời theo góc của khung
```

- `setLineWidth()` quyết định dòng đó chứa được bao nhiêu chữ; `QTextLayout` tự ngắt ở chỗ hết từ.
- Sau vòng lặp, `y` là tổng chiều cao đoạn chữ: dùng cho `sizeHint()`, hoặc để biết có cần cuộn không.
- Bố cục chữ (tìm glyph, tìm chỗ ngắt từ) là phần tốn CPU nhất khi vẽ chữ. Chữ không đổi thì giữ `QTextLayout` làm biến thành viên, chỉ bố cục lại khi nội dung hoặc bề rộng thay đổi.

## Ví dụ: widget Gauge

### Mục tiêu

Một đồng hồ đo dạng kim cho nhiệt độ, áp suất hay tốc độ, ghép gần hết các kỹ thuật của phần Vẽ nâng cao vào một widget:

![Gauge ở trạng thái thường, gần ngưỡng và cảnh báo](img/gauge-states.png)

| Thành phần | Kỹ thuật |
| --- | --- |
| Vành giá trị quét 270°, vùng cảnh báo tô hồng | Vành khuyên bằng `QPainterPath::subtracted()`, dùng làm khuôn `setClipPath()` rồi `drawPie()` |
| Vạch chia, số, kim | `translate()` về tâm, `rotate()` cho từng vạch, bọc trong `save()`/`restore()` |
| Mặt, vạch chia, số, vùng cảnh báo | Vẽ một lần lên `QPixmap`, chỉ vẽ lại khi đổi kích thước, khoảng đo hoặc ngưỡng |
| Icon cạnh tên, đỏ khi cảnh báo | Một icon đơn sắc, tô sẵn hai màu bằng `CompositionMode_SourceIn` |
| Tên thiết bị dài | `QFontMetrics::elidedText()` theo chỗ còn lại sau icon |

Widget phải:
- Có property `value`, đổi giá trị thì tự vẽ lại, đúng mẫu setter của `Battery`.
- Có khoảng đo (`setRange`), ngưỡng cảnh báo (`setAlarmLimit`), tên, đơn vị và icon.
- Chỉ vẽ lại phần động (cung giá trị, kim, số) khi giá trị đổi; lớp nền lấy từ cache.

### Hai lớp vẽ

Mỗi lần `paintEvent()`, widget vẽ theo thứ tự từ dưới lên:

| Lớp | Vẽ khi nào | Nội dung |
| --- | --- | --- |
| Hàng tiêu đề | Mỗi lần | Icon theo trạng thái, tên đã rút gọn |
| Lớp nền (`m_background`) | Chỉ khi cache rỗng | Mặt, rãnh xám của vành, vùng cảnh báo, 51 vạch chia, 6 con số |
| Cung giá trị | Mỗi lần | Phần vành từ `min` tới `value`, xanh hoặc đỏ |
| Kim và số | Mỗi lần | Kim xoay theo giá trị, giá trị dạng số |

Cache bị xoá (gán `QPixmap()` rỗng) ở ba chỗ: `resizeEvent()`, `setRange()` và `setAlarmLimit()`, vì đó là ba thứ làm lớp nền thay đổi. `paintEvent()` thấy cache rỗng thì gọi `rebuildBackground()` trước khi vẽ.

Một chi tiết về góc: `rotate()` dùng độ và dương là cùng chiều kim đồng hồ, còn `drawPie()` dùng 1/16 độ và dương là ngược chiều kim đồng hồ. Gauge tính mọi góc theo quy ước của `rotate()` trong `angleFor()`, rồi đổi dấu và nhân 16 ở đúng một chỗ là `fillArc()`.

### Source

Cấu trúc thư mục:

```
example/
+-- CMakeLists.txt
+-- gauge.h
+-- gauge.cpp
+-- main.cpp
```

:::: code-group
```cmake [CMakeLists.txt]
cmake_minimum_required(VERSION 3.16)
project(gauge-widget VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)

find_package(Qt5 REQUIRED COMPONENTS Widgets)

add_executable(gauge-widget
    gauge.h
    gauge.cpp
    main.cpp
)

target_link_libraries(gauge-widget PRIVATE Qt5::Widgets)
install(TARGETS gauge-widget RUNTIME DESTINATION bin)
```
::: explain [Giải thích chi tiết]
- Giống ví dụ `Battery`: chỉ cần Qt Widgets; `QPainterPath`, `QPixmap`, `QFontMetrics` nằm trong Qt Gui, được kéo theo tự động.
- `install()`: để Qt Creator biết chép file chạy nào lên board, xem [Bài 18](../18-remote-deploy-debug/README.md).
:::

```cpp [gauge.h]
#ifndef GAUGE_H
#define GAUGE_H

#include <QPainterPath>
#include <QPixmap>
#include <QWidget>

// Đồng hồ đo dạng kim, quét 270°, có vùng cảnh báo và icon đổi màu theo trạng thái
class Gauge : public QWidget
{
    Q_OBJECT
    Q_PROPERTY(double value READ value WRITE setValue NOTIFY valueChanged)

public:
    explicit Gauge(QWidget *parent = nullptr);

    double value() const { return m_value; }
    bool isAlarm() const { return m_value >= m_alarmLimit; }

    void setRange(double min, double max);
    void setAlarmLimit(double limit);
    void setTitle(const QString &title);
    void setUnit(const QString &unit);
    void setIcon(const QPixmap &icon);

    QSize sizeHint() const override;
    QSize minimumSizeHint() const override;

public slots:
    void setValue(double value);

signals:
    void valueChanged(double value);

protected:
    void paintEvent(QPaintEvent *event) override;
    void resizeEvent(QResizeEvent *event) override;

private:
    QRectF dialRect() const;
    qreal angleFor(double value) const;
    void fillArc(QPainter &painter, double from, double to, const QColor &color) const;
    void rebuildBackground();
    void drawHeader(QPainter &painter, bool alarm);
    static QPixmap tinted(const QPixmap &source, const QColor &color);

    double m_min = 0;
    double m_max = 100;
    double m_value = 0;
    double m_alarmLimit = 80;
    QString m_title;
    QString m_unit;

    QPixmap m_iconNormal;     // icon đã tô màu sẵn cho từng trạng thái
    QPixmap m_iconAlarm;
    QPixmap m_background;     // cache: mặt, vành, vạch chia, số
    QPainterPath m_ring;      // vành khuyên, dùng làm khuôn clip
    QRectF m_ringRect;        // hình chữ nhật bao ngoài của vành
};

#endif // GAUGE_H
```
::: explain [Giải thích chi tiết]
- Phần công khai giống mọi widget Qt: property `value` với setter là slot và signal `valueChanged`, các hàm cấu hình, gợi ý kích thước.
- `isAlarm()` là hàm suy ra từ `m_value` và `m_alarmLimit`, không lưu thành biến riêng, nên không bao giờ lệch với giá trị.
- Nhóm biến cuối là cache: hai icon đã tô màu, pixmap lớp nền, path vành khuyên và hình chữ nhật bao của nó. Path và hình chữ nhật cũng chỉ phụ thuộc kích thước, nên được tính cùng lúc với lớp nền.
- `tinted()` là hàm `static` vì không dùng dữ liệu nào của đối tượng.
:::

```cpp [gauge.cpp]
#include "gauge.h"

#include <QFontMetrics>
#include <QPainter>

namespace {
const int HeaderHeight = 24;                  // hàng tiêu đề: icon + tên
const QColor TextColor(40, 40, 40);
const QColor NormalColor(46, 157, 79);
const QColor AlarmColor(224, 32, 32);
const QColor TrackColor(220, 220, 220);
const QColor AlarmZoneColor(246, 198, 198);
const qreal StartAngle = 135;                 // vị trí 7 giờ 30, chiều kim đồng hồ từ hướng 3 giờ
const qreal SweepAngle = 270;                 // quét tới vị trí 4 giờ 30
}

Gauge::Gauge(QWidget *parent)
    : QWidget(parent)
{
}

void Gauge::setValue(double value)
{
    value = qBound(m_min, value, m_max);
    if (value == m_value) return;

    m_value = value;
    update();                                 // chỉ lớp động phải vẽ lại
    emit valueChanged(m_value);
}

void Gauge::setRange(double min, double max)
{
    if (max <= min) return;
    m_min = min;
    m_max = max;
    m_value = qBound(m_min, m_value, m_max);
    m_background = QPixmap();                 // số trên mặt đổi: bỏ cache
    update();
}

void Gauge::setAlarmLimit(double limit)
{
    if (limit == m_alarmLimit) return;
    m_alarmLimit = limit;
    m_background = QPixmap();                 // vùng đỏ trên vành nằm trong lớp nền
    update();
}

void Gauge::setTitle(const QString &title)
{
    m_title = title;
    update();
}

void Gauge::setUnit(const QString &unit)
{
    m_unit = unit;
    update();
}

void Gauge::setIcon(const QPixmap &icon)
{
    // Tô màu một lần ở đây, không tô lại trong mỗi paintEvent()
    m_iconNormal = tinted(icon, TextColor);
    m_iconAlarm = tinted(icon, AlarmColor);
    update();
}

QSize Gauge::sizeHint() const
{
    return QSize(200, 230);
}

QSize Gauge::minimumSizeHint() const
{
    return QSize(120, 144);
}

void Gauge::resizeEvent(QResizeEvent *event)
{
    QWidget::resizeEvent(event);
    m_background = QPixmap();                 // chỉ xoá; lần vẽ tới sẽ tạo lại
}

QRectF Gauge::dialRect() const
{
    const qreal side = qMin<qreal>(width(), height() - HeaderHeight) - 4;
    return QRectF((width() - side) / 2, HeaderHeight + (height() - HeaderHeight - side) / 2,
                  side, side);
}

qreal Gauge::angleFor(double value) const
{
    return StartAngle + SweepAngle * (value - m_min) / (m_max - m_min);
}

void Gauge::fillArc(QPainter &painter, double from, double to, const QColor &color) const
{
    if (to <= from) return;
    const qreal a1 = angleFor(from);
    const qreal a2 = angleFor(to);

    painter.save();
    painter.setClipPath(m_ring);              // chỉ tô được trong vành khuyên
    painter.setPen(Qt::NoPen);
    painter.setBrush(color);
    // drawPie: đơn vị 1/16 độ, dương là ngược chiều kim đồng hồ -> đổi dấu góc của rotate()
    painter.drawPie(m_ringRect.adjusted(-2, -2, 2, 2), int(-a1 * 16), int(-(a2 - a1) * 16));
    painter.restore();
}

void Gauge::rebuildBackground()
{
    const QRectF dial = dialRect();
    const qreal radius = dial.width() / 2;
    const qreal thickness = radius * 0.14;

    // Vành khuyên: hình tròn ngoài trừ hình tròn trong
    m_ringRect = dial.adjusted(5, 5, -5, -5);
    QPainterPath outer;
    outer.addEllipse(m_ringRect);
    QPainterPath inner;
    inner.addEllipse(m_ringRect.adjusted(thickness, thickness, -thickness, -thickness));
    m_ring = outer.subtracted(inner);

    // Pixmap trong suốt, cùng kích thước widget
    const qreal dpr = devicePixelRatioF();
    m_background = QPixmap(size() * dpr);
    m_background.setDevicePixelRatio(dpr);
    m_background.fill(Qt::transparent);

    QPainter painter(&m_background);
    painter.setRenderHint(QPainter::Antialiasing);

    // 1. Mặt đồng hồ
    painter.setPen(QPen(QColor(90, 90, 90), 2));
    painter.setBrush(QColor(246, 246, 246));
    painter.drawEllipse(dial.adjusted(1, 1, -1, -1));

    // 2. Rãnh của vành và vùng cảnh báo
    fillArc(painter, m_min, m_max, TrackColor);
    fillArc(painter, qMax(m_alarmLimit, m_min), m_max, AlarmZoneColor);

    // 3. Vạch chia: gốc toạ độ về tâm, xoay cho từng vạch
    const qreal tickOuter = m_ringRect.width() / 2 - thickness - 3;
    painter.translate(dial.center());
    for (int i = 0; i <= 50; ++i) {
        const bool major = (i % 5 == 0);
        painter.save();
        painter.rotate(StartAngle + SweepAngle * i / 50);
        painter.setPen(QPen(TextColor, major ? 2 : 1));
        painter.drawLine(QPointF(tickOuter - radius * (major ? 0.12 : 0.06), 0),
                         QPointF(tickOuter, 0));
        painter.restore();
    }

    // 4. Số ở vạch lớn: xoay tới vị trí, dịch vào trong, xoay ngược để chữ đứng thẳng
    QFont font = painter.font();
    font.setPixelSize(qMax(8, int(radius * 0.11)));
    painter.setFont(font);
    painter.setPen(TextColor);
    const qreal labelRadius = tickOuter - radius * 0.24;
    for (int i = 0; i <= 10; i += 2) {
        const qreal angle = StartAngle + SweepAngle * i / 10;
        const double v = m_min + (m_max - m_min) * i / 10;
        painter.save();
        painter.rotate(angle);
        painter.translate(labelRadius, 0);
        painter.rotate(-angle);
        painter.drawText(QRectF(-20, -10, 40, 20), Qt::AlignCenter, QString::number(v, 'f', 0));
        painter.restore();
    }
}

void Gauge::drawHeader(QPainter &painter, bool alarm)
{
    const QPixmap &icon = alarm ? m_iconAlarm : m_iconNormal;
    qreal x = 0;
    if (!icon.isNull()) {
        const QSizeF s = QSizeF(icon.size()) / icon.devicePixelRatioF();   // kích thước logic
        painter.drawPixmap(QPointF(0, (HeaderHeight - s.height()) / 2), icon);
        x = s.width() + 4;
    }

    QFont font = painter.font();
    font.setPixelSize(14);
    font.setBold(true);
    painter.setFont(font);
    painter.setPen(alarm ? AlarmColor : TextColor);

    // Tên dài hơn chỗ trống thì rút gọn bằng dấu "…"
    const QRectF textRect(x, 0, width() - x, HeaderHeight);
    const QFontMetrics fm(font);
    painter.drawText(textRect, Qt::AlignVCenter | Qt::AlignLeft,
                     fm.elidedText(m_title, Qt::ElideRight, int(textRect.width())));
}

void Gauge::paintEvent(QPaintEvent *)
{
    if (m_background.isNull())
        rebuildBackground();                  // tạo cache khi cần (lần đầu, sau resize)

    QPainter painter(this);
    painter.setRenderHint(QPainter::Antialiasing);
    const bool alarm = isAlarm();
    const QColor stateColor = alarm ? AlarmColor : NormalColor;

    // 1. Hàng tiêu đề: icon tô màu theo trạng thái + tên đã rút gọn
    drawHeader(painter, alarm);

    // 2. Lớp nền: một lần chép pixmap
    painter.drawPixmap(0, 0, m_background);

    // 3. Cung giá trị trên vành
    fillArc(painter, m_min, m_value, stateColor);

    // 4. Kim: vẽ dọc trục x rồi xoay theo giá trị
    const QRectF dial = dialRect();
    const qreal radius = dial.width() / 2;
    painter.save();
    painter.translate(dial.center());
    painter.rotate(angleFor(m_value));
    painter.setPen(Qt::NoPen);
    painter.setBrush(QColor(50, 50, 50));
    const QPointF needle[] = {{-radius * 0.12, -3}, {radius * 0.62, 0}, {-radius * 0.12, 3}};
    painter.drawPolygon(needle, 3);
    painter.drawEllipse(QPointF(0, 0), radius * 0.07, radius * 0.07);
    painter.restore();

    // 5. Giá trị dạng số ở khoảng trống phía dưới, giữa hai đầu vành
    QFont font = painter.font();
    font.setPixelSize(qMax(9, int(radius * 0.18)));
    font.setBold(true);
    painter.setFont(font);
    painter.setPen(stateColor);
    const QRectF valueRect(dial.left(), dial.center().y() + radius * 0.5, dial.width(), radius * 0.3);
    painter.drawText(valueRect, Qt::AlignCenter, QString("%1 %2").arg(m_value, 0, 'f', 1).arg(m_unit));
}

QPixmap Gauge::tinted(const QPixmap &source, const QColor &color)
{
    QPixmap result(source.size());
    result.setDevicePixelRatio(source.devicePixelRatio());
    result.fill(Qt::transparent);
    QPainter painter(&result);
    painter.drawPixmap(0, 0, source);
    painter.setCompositionMode(QPainter::CompositionMode_SourceIn);
    painter.fillRect(QRectF(QPointF(0, 0), QSizeF(result.size())), color);
    return result;
}
```
::: explain [Giải thích chi tiết]
**Hằng số trong `namespace {}`**: màu và góc chỉ dùng trong file này. Namespace không tên giữ chúng không lộ ra file khác. Muốn đổi màu theo theme thì chuyển thành `Q_PROPERTY` và đặt bằng `qproperty-` trong QSS, xem [Bài 12](../12-style-sheets/README.md).

**Các setter**:

- `setValue()` đi đúng mẫu của `Battery`: ép về khoảng hợp lệ, bỏ qua khi không đổi, `update()`, rồi `emit`. Nó không đụng tới cache vì giá trị chỉ ảnh hưởng lớp động.
- `setRange()` và `setAlarmLimit()` xoá cache vì số trên mặt và vùng cảnh báo nằm trong lớp nền.
- `setIcon()` tô màu icon ngay khi nhận, mỗi màu một lần. `paintEvent()` chỉ chọn một trong hai pixmap đã có.

**`dialRect()`**: mặt đồng hồ là hình vuông lớn nhất vừa phần dưới hàng tiêu đề, căn giữa. Mọi kích thước khác (vành, vạch, chữ, kim) tính theo `radius` của hình vuông này, nên gauge co giãn theo layout giống `Battery`.

**`angleFor()`**: đổi giá trị sang góc theo quy ước của `rotate()`: `min` ở 135°, `max` ở 135° + 270° = 405°, tức 45°.

**`fillArc()`**: hàm dùng chung cho rãnh xám, vùng cảnh báo và cung giá trị. Đặt khuôn là vành khuyên, rồi vẽ hình quạt từ góc của `from` tới góc của `to`. Hình quạt được nới 2 px ra ngoài vành để mép cong ngoài cùng là mép của khuôn. `save()`/`restore()` bỏ khuôn ngay sau khi tô, nên kim và chữ vẽ sau không bị cắt.

**`rebuildBackground()`**:
- Tạo path vành khuyên trước vì `fillArc()` dùng nó. `thickness` bằng 14% bán kính.
- `QPixmap(size() * dpr)` và `setDevicePixelRatio(dpr)`: trên BBB `dpr` bằng 1. Trên màn hình máy tính có tỉ lệ 2 (HiDPI), pixmap có gấp đôi điểm ảnh để lớp nền không bị nhoè; toạ độ vẽ vẫn tính theo kích thước logic.
- `painter` ở đây vẽ lên pixmap, không phải lên widget, nên được tạo bên ngoài `paintEvent()`.
- Vạch chia và số dùng đúng kỹ thuật của mục Biến đổi hệ toạ độ. Chỉ ghi số ở các vạch lớn chẵn (0, 20, ..., 100) để chữ không chen nhau khi gauge nhỏ.

**`drawHeader()`**: kích thước logic của icon là `size() / devicePixelRatioF()`. Chỗ còn lại cho chữ là `width() - x`, đưa vào `elidedText()`. Khi cảnh báo, cả icon và chữ chuyển đỏ.

**`paintEvent()`** theo đúng bảng Hai lớp vẽ ở trên. Phần tốn nhất (51 vạch khử răng cưa, 6 chuỗi chữ, hai lần clip theo path cho rãnh và vùng cảnh báo) nằm trong lớp nền và chỉ chạy khi cache rỗng. Mỗi lần giá trị đổi còn lại: một lần chép pixmap, một lần clip để tô cung, một tam giác, một hình tròn và một chuỗi chữ.

**`tinted()`**: giống mục Composition mode, thêm `setDevicePixelRatio()` để icon tô màu có cùng tỉ lệ với icon gốc.
:::

```cpp [main.cpp]
#include <QApplication>
#include <QPainter>
#include <QPainterPath>
#include <QSlider>
#include <QVBoxLayout>

#include "gauge.h"

// Icon nhiệt kế đơn sắc, nền trong suốt.
// Trong ứng dụng thật, icon nằm trong file .qrc: QPixmap(":/icons/thermometer.png")
static QPixmap thermometerIcon(int size)
{
    QPixmap pm(size, size);
    pm.fill(Qt::transparent);
    QPainter p(&pm);
    p.setRenderHint(QPainter::Antialiasing);
    p.scale(size / 24.0, size / 24.0);       // vẽ trên lưới 24x24
    QPainterPath tube;
    tube.addRoundedRect(QRectF(9, 1, 6, 15), 3, 3);
    QPainterPath bulb;
    bulb.addEllipse(QRectF(6.5, 12.5, 11, 11));
    p.fillPath(tube.united(bulb), Qt::black);
    return pm;
}

int main(int argc, char *argv[])
{
    QApplication app(argc, argv);

    QWidget window;
    auto *gauge = new Gauge;
    gauge->setTitle("Nhiệt độ bồn chứa số 2 - tầng hầm");
    gauge->setUnit("°C");
    gauge->setRange(0, 100);
    gauge->setAlarmLimit(80);
    gauge->setIcon(thermometerIcon(20));

    // Slider 0..1000 tương ứng 0.0..100.0, bước 0.1
    auto *slider = new QSlider(Qt::Horizontal);
    slider->setRange(0, 1000);

    auto *layout = new QVBoxLayout(&window);
    layout->addWidget(gauge, 1);
    layout->addWidget(slider);

    QObject::connect(slider, &QSlider::valueChanged, gauge, [gauge](int v) { gauge->setValue(v / 10.0); });
    slider->setValue(655);

    if (QGuiApplication::platformName() == "linuxfb")
        window.showFullScreen();
    else
        window.show();

    return app.exec();
}
```
::: explain [Giải thích chi tiết]
- `thermometerIcon()`: vẽ icon bằng `QPainterPath` lên một `QPixmap` để ví dụ không cần file ảnh. Ống và bầu nhiệt kế ghép bằng `united()` thành một hình, tô đen. Gauge chỉ dùng độ trong suốt của icon, màu đen sẽ bị thay khi tô.
- `layout->addWidget(gauge, 1)`: gauge nhận toàn bộ chỗ trống, slider giữ chiều cao của nó.
- `QSlider` chỉ có giá trị nguyên, nên dùng khoảng 0–1000 rồi chia 10 trong lambda. Trên thiết bị thật, thay slider bằng signal của lớp đọc cảm biến nối vào `setValue()`.
- `slider->setValue(655)`: gauge hiện 65.5 °C ngay khi mở.
:::
::::

### Build và chạy

```bash
cd example
cmake -S . -B build
cmake --build build
./build/gauge-widget
```

Kéo slider: kim và cung xanh chạy theo. Qua mốc 80, cung, số, icon và tên cùng chuyển đỏ. Kéo hẹp cửa sổ: tên bị rút gọn bằng "…", mặt đồng hồ co lại theo cạnh ngắn hơn.

Kết quả trên màn hình 240×320 (chụp trên máy tính với cùng kích thước):

![Ví dụ Gauge trên màn hình 240x320](img/gauge-screen.png)

:::tip Kiểm tra cache có hoạt động
Thêm tạm `qDebug() << "rebuild";` vào đầu `rebuildBackground()`. Kéo slider liên tục: dòng này chỉ in một lần lúc mở cửa sổ. Kéo giãn cửa sổ: dòng này in theo mỗi lần đổi kích thước. Nếu nó in theo mỗi lần kéo slider, có một setter nào đó đang xoá cache sai chỗ.
:::

### Chạy trên board

```bash
./gauge-widget -platform linuxfb:fb=/dev/fb1 -plugin tslib
```

Trên BBB không có GPU, mọi điểm ảnh đều do CPU tính. Khi kéo slider, mỗi lần vẽ lại chỉ chép lớp nền và vẽ vài hình đơn giản, nên kim chạy theo tay mà không giật. Muốn thấy khác biệt, thử bỏ cache (gọi `rebuildBackground()` trong mọi lần `paintEvent()`) rồi kéo slider: CPU tăng rõ trong `top`, vì 51 vạch khử răng cưa và hai lần clip theo path bị tính lại ở mọi lần vẽ.

## Tối ưu việc vẽ lại

`update()` đánh dấu toàn bộ vùng của widget là cần vẽ lại. Ở lần vẽ tiếp theo, `paintEvent()` thực thi lại toàn bộ các lệnh vẽ, kể cả các phần không thay đổi. Với `Battery`, mỗi lần mức pin thay đổi thì vỏ, cực dương, phần năng lượng và chữ đều được vẽ lại.

Chi phí này vốn đã được giới hạn:

| Yếu tố | Tác dụng |
| --- | --- |
| `setLevel()` bỏ qua giá trị không đổi | Không phát sinh yêu cầu vẽ thừa |
| Gộp nhiều `update()` | Nhiều thay đổi liên tiếp chỉ tạo một lần vẽ |
| Vẽ lại theo widget | Chỉ `Battery` được vẽ lại, các widget khác giữ nguyên |
| Đẩy ra màn hình theo vùng | Chỉ vùng của `Battery` được chép từ backing store ra framebuffer |

`Battery` chỉ gồm vài hình chữ nhật và một dòng chữ nên vẽ lại toàn bộ vẫn đủ nhanh trên BBB. Hai kỹ thuật dưới đây dành cho widget nhiều chi tiết hơn như đồng hồ kim có hàng chục vạch chia hay đồ thị hàng trăm điểm.

### Lưu sẵn phần tĩnh

Phần tĩnh được vẽ một lần vào `QPixmap` khi kích thước thay đổi. Mỗi lần vẽ chỉ dán pixmap rồi vẽ phần động lên trên. Áp dụng cho `Battery`, bước 2–3 của `paintEvent()` được tách thành `drawFrame()`, bước 4–5 thành `drawLevel()`, phần tính hình học ở bước 1 dùng chung cho cả hai:

```cpp
// battery.h
protected:
    void resizeEvent(QResizeEvent *event) override;

private:
    QPixmap m_frame;   // vỏ và cực dương vẽ sẵn
```

```cpp
// battery.cpp
void Battery::resizeEvent(QResizeEvent *)
{
    // Kích thước đổi thì vẽ lại vỏ và cực dương một lần
    m_frame = QPixmap(size());
    m_frame.fill(Qt::transparent);
    QPainter painter(&m_frame);
    painter.setRenderHint(QPainter::Antialiasing);
    drawFrame(painter);
}

void Battery::paintEvent(QPaintEvent *)
{
    QPainter painter(this);
    painter.setRenderHint(QPainter::Antialiasing);
    painter.drawPixmap(0, 0, m_frame);   // phần tĩnh: dán ảnh có sẵn
    drawLevel(painter);                  // phần động: vẽ theo m_level
}
```

Qt gửi `resizeEvent()` trước lần vẽ đầu tiên, nên `m_frame` luôn có sẵn khi `paintEvent()` chạy. Đổi lại, widget tốn thêm bộ nhớ cho pixmap, khoảng `width × height × 4` byte.

### Vẽ lại theo vùng

`update(const QRect &)` chỉ đánh dấu vùng thay đổi:

```cpp
update(QRect(10, 10, 200, 40));
```

`paintEvent()` vẫn được gọi đầy đủ nhưng điểm ảnh chỉ được ghi trong vùng này và chỉ vùng này được đẩy ra màn hình. Vùng cần vẽ đọc từ `event->rect()`, dùng để bỏ qua các lệnh vẽ nằm ngoài vùng.

Kỹ thuật này hiệu quả khi phần thay đổi nhỏ so với widget, ví dụ kim đồng hồ hay một ô giá trị ở góc. Với `Battery`, phần năng lượng và chữ chiếm gần hết vỏ pin nên vẽ theo vùng không tiết kiệm đáng kể.

Cả hai kỹ thuật đều làm code phức tạp hơn, chỉ nên áp dụng khi đo được thời gian vẽ là nguyên nhân gây chậm.

## Quy tắc khi viết custom widget

| Quy tắc | Lý do |
| --- | --- |
| Chỉ vẽ trong `paintEvent()` | `QPainter` trên widget chỉ hợp lệ trong hàm này |
| Đổi dữ liệu thì gọi `update()`, không gọi `repaint()` hay `paintEvent()` | Gộp nhiều lần vẽ thành một |
| Setter kiểm tra giá trị và bỏ qua khi không đổi | Không vẽ lại và phát signal thừa |
| Tính hình theo `width()`, `height()`, không dùng số cố định | Widget co giãn đúng trong layout |
| Ghi đè `sizeHint()` và `minimumSizeHint()` | Layout biết cấp bao nhiêu chỗ |
| Đặt lại pen/brush trước mỗi hình | Pen/brush là trạng thái, giữ nguyên từ lệnh vẽ trước |
| Vẽ từ lớp dưới lên lớp trên | Hình vẽ sau đè lên hình vẽ trước |
| Bọc clip và transform trong `save()`/`restore()` | Clip và transform cộng dồn, ảnh hưởng mọi lệnh vẽ sau |
| Phần tĩnh vẽ một lần lên `QPixmap`, xoá cache khi kích thước đổi | Trên BBB, chép pixmap rẻ hơn nhiều so với vẽ lại đường cong |
| Path, icon tô màu, `QTextLayout` không đổi thì tạo một lần và lưu lại | Không tính lại những thứ giống hệt nhau trong mỗi lần vẽ |
| Đo chữ bằng `QFontMetrics`, chuỗi dài thì `elidedText()` | Chữ không bị cắt cụt hay tràn khỏi ô trên màn hình hẹp |
