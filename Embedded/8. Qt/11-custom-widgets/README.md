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

Bài này tập trung vào cách tự vẽ: cơ chế vẽ của Qt, các công cụ của `QPainter` rồi áp dụng vào một ví dụ hoàn chỉnh là widget pin `Battery`.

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
