Khi chưa chỉnh gì, widget của Qt được vẽ theo một style mặc định. Trên máy tính, style này bắt chước giao diện của hệ điều hành. Trên BBB chạy `linuxfb`, Qt dùng style Fusion với tông xám trung tính. Cả hai đều được thiết kế cho ứng dụng văn phòng dùng chuột, không phù hợp với HMI: nút nhỏ, màu nhạt, khó phân biệt trạng thái từ xa.

Ở các bài trước, ta đã chỉnh giao diện bằng code: `setFont()`, `setMinimumHeight()`,...Nếu tiếp tục làm theo cách đó cho mọi widget, các thiết lập giao diện sẽ nằm rải rác khắp chương trình, rất khó thay đổi đồng bộ.

Qt Style Sheets (QSS) giải quyết vấn đề này bằng cú pháp gần giống CSS của web. Toàn bộ phần trình bày như màu sắc, font chữ, viền, kích thước tối thiểu,...được gom vào một chỗ, tách khỏi phần logic. Muốn đổi giao diện cả ứng dụng, ta chỉ sửa một file.

## Cú pháp cơ bản

Một style sheet gồm các quy tắc, mỗi quy tắc gồm selector cho biết áp dụng cho widget nào và một khối khai báo thuộc tính:

```css
QPushButton {
    background-color: #2d6cdf;
    color: white;
    font-size: 16px;
    min-height: 44px;
    border-radius: 6px;
}
```

Quy tắc trên có nghĩa: mọi `QPushButton` có nền xanh, chữ trắng, cỡ chữ 16 pixel, cao tối thiểu 44 pixel, bo góc 6 pixel. Chú thích trong QSS viết bằng `/* ... */`.

![Nút mặc định và nút với QSS trên BBB](img/basic.png)

## Apply style sheet

**Cấp ứng dụng,** áp dụng cho mọi widget:

```cpp
app.setStyleSheet("QPushButton { min-height: 44px; }");
```

**Cấp widget,** áp dụng cho widget đó và toàn bộ widget con của nó:

```cpp
settingsScreen->setStyleSheet("QLabel { color: gray; }");
```

Khi cả hai cùng có quy tắc cho một widget, quy tắc gần widget hơn (cấp widget) được ưu tiên.

Cách nên dùng là đặt một style sheet duy nhất ở cấp ứng dụng và chỉ dùng cấp widget cho các trường hợp thật đặc biệt. Như vậy, mọi thiết lập giao diện đều nằm ở một nơi.

Viết style sheet dài trong chuỗi C++ rất bất tiện. Ta đặt toàn bộ QSS trong một file `.qss` riêng, nạp một lần lúc khởi động. Thay giao diện chỉ cần sửa file, không phải sửa code C++.

Để file `.qss` đi cùng chương trình, ta dùng **Qt Resource System**: file `.qrc` liệt kê các file cần nhúng; `CMAKE_AUTORCC` biên dịch chúng vào file chạy.

Trong chương trình, file nhúng được mở bằng đường dẫn bắt đầu bằng `:/`, ví dụ `":/style.qss"`. Đọc file nhúng bằng `QFile` giống hệt đọc file trên đĩa: `open()` rồi `readAll()`:

```cpp
QFile file(":/styles/light.qss");
if (file.open(QIODevice::ReadOnly))
    app.setStyleSheet(QString::fromUtf8(file.readAll()));
```

## Selector

Các selector hay dùng:

| Selector | Áp dụng cho |
|---|---|
| `QPushButton` | Mọi `QPushButton` và các lớp kế thừa nó |
| `.QPushButton` | Chỉ đúng lớp `QPushButton`, không gồm lớp con |
| `#startButton` | Widget có `objectName` là `startButton` |
| `QPushButton#startButton` | `QPushButton` có `objectName` là `startButton` |
| `QFrame[tile="true"]` | `QFrame` có property `tile` bằng `true` |
| `#header QLabel` | `QLabel` nằm bên trong `#header` |
| `QFrame > QLabel` | `QLabel` là con trực tiếp của một `QFrame` |
| `*` | Mọi widget |

Nhiều bộ chọn dùng chung một khối khai báo thì cách nhau bằng dấu phẩy:

```css
QSpinBox, QDoubleSpinBox, QLineEdit {
    min-height: 36px;
    font-size: 16px;
}
```

Khi nhiều quy tắc cùng áp cho một widget, quy tắc cụ thể hơn thắng: `#id` mạnh hơn property, property mạnh hơn tên lớp.

## Trạng thái (pseudo-state)

Widget có nhiều trạng thái và mỗi trạng thái có thể có giao diện riêng. Trạng thái được viết sau selector, bắt đầu bằng dấu hai chấm:

```css
QPushButton:pressed  { background-color: #1a4fa8; }   /* đang bị nhấn */
QPushButton:checked  { background-color: #2e9d4f; }   /* nút checkable đang bật */
QPushButton:disabled { background-color: #b0b0b0; color: #707070; }   /* bị vô hiệu hóa */
```

![Nút ở các trạng thái pressed, checked, disabled](img/states.png)

| Trạng thái | Ý nghĩa |
| --- | --- |
| `:pressed` | Đang bị nhấn giữ |
| `:checked` / `:!checked` | Đang bật / không bật (dấu `!` là phủ định) |
| `:disabled` / `:enabled` | Bị vô hiệu hóa / hoạt động |
| `:focus` | Đang giữ tiêu điểm bàn phím |
| `:hover` | Con trỏ chuột đang nằm trên widget |

Có thể ghép nhiều trạng thái: `QPushButton:checked:disabled`.

Với màn hình cảm ứng, trạng thái `:pressed` rất quan trọng: nó cho người dùng phản hồi thị giác rằng lần chạm đã được nhận. Ngược lại, không nên dùng `:hover`: cảm ứng được coi như chuột nên sau khi chạm, Qt vẫn nghĩ con trỏ đang nằm ở vị trí cuối cùng và widget đó bị kẹt ở trạng thái hover cho tới lần chạm tiếp theo ở chỗ khác.

## Thành phần con (sub-control)

Nhiều widget được ghép từ các phần nhỏ: thanh trượt có rãnh và tay nắm, thanh cuộn có tay kéo, ô đánh dấu có ô vuông. QSS cho phép định dạng từng phần, viết sau selector bằng hai dấu hai chấm `::`:

```css
/* Thanh trượt: rãnh dày hơn, tay nắm to hơn */
QSlider::groove:horizontal {
    height: 8px;
    background: #c8c8c8;
    border-radius: 4px;
}
QSlider::handle:horizontal {
    width: 32px;
    margin: -12px 0;          /* tay nắm tràn ra ngoài rãnh theo chiều dọc */
    background: #2d6cdf;
    border-radius: 16px;
}

/* Ô đánh dấu to hơn */
QCheckBox::indicator {
    width: 28px;
    height: 28px;
}

/* Thanh cuộn rộng, dễ kéo bằng tay */
QScrollBar:vertical {
    width: 24px;
}
QScrollBar::handle:vertical {
    min-height: 40px;
    background: #909090;
    border-radius: 6px;
}

/* Phần đã chạy của thanh tiến trình */
QProgressBar::chunk {
    background-color: #2e9d4f;
}

/* Tiêu đề cột của bảng */
QHeaderView::section {
    padding: 4px;
    font-weight: bold;
}
```

Thanh trượt, ô đánh dấu và thanh tiến trình trước và sau khi định dạng thành phần con:

![Sub-control mặc định và sau khi định dạng](img/subcontrol.png)

Một số thành phần con hay dùng:

| Widget | Sub-control |
| --- | --- |
| `QSlider` | `::groove`, `::handle`, `::add-page`, `::sub-page` |
| `QScrollBar` | `::handle`, `::add-line`, `::sub-line` |
| `QCheckBox`, `QRadioButton` | `::indicator` |
| `QSpinBox` | `::up-button`, `::down-button` |
| `QComboBox` | `::drop-down`, `::down-arrow` |
| `QProgressBar` | `::chunk` |
| `QHeaderView` | `::section` |
| `QTableView`, `QListView` | `::item` |

Thành phần con cũng kết hợp được với trạng thái: `QSlider::handle:pressed`, `QCheckBox::indicator:checked`.

## Mô hình hộp

Mỗi widget được vẽ theo mô hình hộp giống CSS:

![Mô hình hộp: margin, border, padding, content](img/boxmodel.png)

Ảnh trên là một `QLabel` có `margin: 18px; border: 8px solid; padding: 22px;`. Nền xám của widget cha lộ ra ở phần margin; `background` tô cả padding và content.

- margin: khoảng trống bên ngoài viền.
- border: đường viền.
- padding: khoảng trống giữa viền và nội dung.
- content: chữ, biểu tượng.

```css
QFrame#card {
    border: 1px solid #a0a0a0;
    border-radius: 6px;
    padding: 2px;
    margin: 0px;
}
```

## Các thuộc tính hay dùng

| Thuộc tính | Ví dụ |
| --- | --- |
| `color` | `color: white;` |
| `background-color` | `background-color: #202020;` |
| `border` | `border: 2px solid red;` |
| `border-radius` | `border-radius: 6px;` |
| `font-size` | `font-size: 16px;` |
| `font-weight` | `font-weight: bold;` |
| `font-family` | `font-family: "DejaVu Sans";` |
| `padding`, `margin` | `padding: 4px 8px;` (trên-dưới 4, trái-phải 8) |
| `min-height`, `min-width` | `min-height: 44px;` |
| `qproperty-<tên>` | `qproperty-alignment: AlignCenter;` |
| `selection-background-color` | màu nền hàng đang chọn trong bảng, danh sách |
| `alternate-background-color` | màu hàng xen kẽ khi dùng `setAlternatingRowColors` |

Màu viết dạng `#rrggbb`, dạng tên (red, white) hoặc `rgb(45, 108, 223)`.

Tiền tố `qproperty-` cho phép đặt bất kỳ property nào khai báo bằng `Q_PROPERTY`, kể cả của widget tự viết. Nhờ vậy, màu của widget tự vẽ cũng được quản lý chung trong style sheet thay vì viết cứng trong code.

## Ảnh 9-slice với border-image

`border-radius` và gradient cho ra nút phẳng, gọn. Khi nhà thiết kế giao diện muốn nút có độ nổi, card có bóng đổ hoặc khung có hoạ tiết, những thứ QSS không vẽ được, cách làm quen thuộc là dùng ảnh. Vấn đề: ảnh có một kích thước cố định, còn nút thì rộng hẹp tuỳ chữ và layout. Phóng to cả ảnh làm góc bo bị kéo méo.

Kỹ thuật **9-slice** chia ảnh nguồn thành 9 vùng bằng 4 đường cắt rồi mỗi vùng được kéo giãn theo cách riêng:

![Ảnh nguồn chia 9 vùng và kết quả](img/nine-slice.png)

- 4 góc: giữ nguyên kích thước nên góc bo luôn tròn đều.
- 4 cạnh: cạnh trên, dưới kéo theo chiều ngang; cạnh trái, phải kéo theo chiều dọc.
- Vùng giữa: kéo theo cả hai chiều.

Thuộc tính `border-image` của QSS làm đúng việc này:

```css
QPushButton {
    border-image: url(:/img/btn-normal.png) 10 10 10 10 stretch stretch;
    border-width: 10px;
}
QPushButton:pressed {
    border-image: url(:/img/btn-pressed.png) 10 10 10 10 stretch stretch;
    padding-top: 2px;   /* chữ dịch xuống theo mặt nút */
}
```

- Bốn số sau `url()` là khoảng cắt tính từ mép trên, phải, dưới, trái của ảnh nguồn, đơn vị là điểm ảnh của ảnh.
- `border-width` là độ dày của viền khi vẽ ra. Để cạnh không bị co giãn, đặt bằng đúng khoảng cắt. Thiếu `border-width` thì viền có độ dày 0 và chỉ vùng giữa được vẽ.
- Hai từ khoá cuối là cách lấp cạnh theo chiều ngang và chiều dọc: `stretch` (kéo giãn), `repeat` (lặp lại, có thể cắt ở cuối), `round` (lặp lại, co cho vừa số lần nguyên).
- `border-width` cũng là một phần của mô hình hộp, nên nội dung tự lùi vào trong đúng bằng phần viền ảnh.

Kết hợp với trạng thái như mọi thuộc tính khác: mỗi trạng thái một ảnh. Ảnh pressed dưới đây tối hơn, mất phần chân bên dưới, còn chữ dịch xuống 2 px nhờ `padding-top` nên nút trông như bị ấn xuống. Card bên dưới có bóng đổ nằm sẵn trong ảnh: viền ảnh rộng 16 px gồm 8 px bóng mờ và 8 px góc bo:

![Nút và card dùng border-image](img/border-image.png)

```css
QFrame#card {
    border-image: url(:/img/card.png) 16 16 16 16 stretch stretch;
    border-width: 16px;
}
```

:::tip Bóng đổ trong ảnh rẻ hơn bóng tính lúc chạy
Qt có `QGraphicsDropShadowEffect` để tạo bóng đổ cho widget. Hiệu ứng này vẽ widget ra ảnh tạm rồi làm mờ ảnh đó, mỗi lần widget vẽ lại. Trên BBB không có GPU, làm mờ là phép tính nặng: một card có hiệu ứng bóng có thể vẽ chậm hơn hàng chục lần. Với `border-image`, bóng đã được làm mờ sẵn khi tạo ảnh; lúc chạy chỉ còn 9 lần chép ảnh nhỏ.
:::

Ảnh nguồn nên nhỏ, chỉ cần lớn hơn hai lần khoảng cắt một chút (ảnh nút ở đây là 32×32, card 48×48) và đặt trong file `.qrc`. Trên thiết bị nhúng có thể vẽ ảnh bằng bất kỳ công cụ đồ hoạ nào; chỉ cần nền trong suốt và ghi lại khoảng cắt khi xuất ảnh.

## Theme token

Một file QSS thật cho cả ứng dụng có vài trăm dòng, mã màu `#2d6cdf` lặp lại ở hàng chục chỗ. Muốn đổi màu chủ đạo, hoặc có thêm một theme tối cho ca đêm, ta phải tìm và thay từng chỗ. QSS không có biến như CSS của web, nên ta tự làm một bước thay thế lúc nạp:

- File QSS viết **token** thay cho giá trị: `@primary`, `@text`, `@border`.
- Mỗi theme là một file JSON gán giá trị cho các token.
- Lúc khởi động hoặc khi đổi theme, đọc cả hai, thay token bằng giá trị, rồi `setStyleSheet()`.

:::: code-group
```css [style.qss]
QWidget#screen { background: @background; }
QWidget#header { background: @primary; }
QWidget#header QLabel { color: @on-primary; font-weight: bold; }
QLabel { color: @text; }
QPushButton {
    background: @surface; color: @text;
    border: 1px solid @border; border-radius: 6px; min-height: 36px;
}
QPushButton:checked { background: @primary; color: @on-primary; border-color: @primary; }
```

```json [light.json]
{
  "background": "#f2f4f7", "surface": "#ffffff", "border": "#c4c9d2",
  "primary": "#2d6cdf", "on-primary": "#ffffff",
  "text": "#1d2430", "text-muted": "#6b7380"
}
```

```json [dark.json]
{
  "background": "#14181e", "surface": "#232a33", "border": "#3a4350",
  "primary": "#4f8df5", "on-primary": "#0b1220",
  "text": "#e6eaf0", "text-muted": "#8a94a3"
}
```

```cpp [theme.cpp]
#include <QApplication>
#include <QDebug>
#include <QFile>
#include <QJsonDocument>
#include <QJsonObject>
#include <QRegularExpression>
#include <algorithm>

// Thay mọi @tên trong QSS bằng giá trị trong JSON
QString applyTokens(QString qss, const QJsonObject &tokens)
{
    // Thay tên dài trước, để "@primary" không ăn mất một phần của "@primary-dark"
    QStringList keys = tokens.keys();
    std::sort(keys.begin(), keys.end(),
              [](const QString &a, const QString &b) { return a.size() > b.size(); });
    for (const QString &key : keys)
        qss.replace('@' + key, tokens.value(key).toString());

    // QSS im lặng bỏ qua giá trị sai, nên tự báo token còn sót
    const QRegularExpression leftover("@[A-Za-z][\\w-]*");
    auto it = leftover.globalMatch(qss);
    while (it.hasNext())
        qWarning() << "Theme: token chưa có giá trị" << it.next().captured(0);
    return qss;
}

QString readFile(const QString &path)
{
    QFile file(path);
    if (!file.open(QIODevice::ReadOnly))
        return {};
    return QString::fromUtf8(file.readAll());
}

void loadTheme(QApplication &app, const QString &name)
{
    const QJsonObject tokens =
        QJsonDocument::fromJson(readFile(":/styles/" + name + ".json").toUtf8()).object();
    app.setStyleSheet(applyTokens(readFile(":/styles/style.qss"), tokens));
}
```
::: explain [Giải thích chi tiết]
- `std::sort` theo độ dài giảm dần: nếu có cả `primary` và `primary-dark`, thay `@primary` trước sẽ biến `@primary-dark` thành `#2d6cdf-dark`. Thay tên dài trước thì tránh được.
- Token không có trong JSON được giữ nguyên dạng `@tên`. Qt gặp giá trị không hợp lệ thì lặng lẽ bỏ qua đúng khai báo đó, các khai báo khác vẫn áp dụng, và không in cảnh báo gì. Vì vậy hàm tự tìm các `@tên` còn sót bằng `QRegularExpression` và in ra, để phát hiện ngay khi theme mới thiếu một token.
- `loadTheme(app, "dark")` gọi được lúc đang chạy để đổi theme. Đây là một lần `setStyleSheet()` cho cả ứng dụng, chỉ dùng khi người dùng đổi theme, không dùng cho trạng thái thay đổi liên tục.
:::
::::

Cùng một màn hình, chỉ khác file JSON:

![Một file QSS với hai bộ token sáng và tối](img/theme-tokens.png)

Đặt tên token theo vai trò (`primary`, `surface`, `text-muted`), không theo màu (`blue`, `gray`). Theme tối có `primary` là một màu xanh sáng hơn chứ không phải màu khác hẳn; tên theo vai trò vẫn đúng ở mọi theme.

Mã màu trong JSON cũng dùng được cho widget tự vẽ: truyền giá trị vào `qproperty-` trong QSS (`Gauge { qproperty-needleColor: @primary; }`), hoặc đọc thẳng `QJsonObject` khi tạo widget.

## Widget tự viết và QSS

Widget tự viết (như `Battery` ở [Bài 11](../11-custom-widgets/README.md)) cũng là một lớp nên có thể chọn bằng tên lớp trong QSS. Nhưng có vài điều kiện mà lớp có sẵn của Qt đã làm hộ:

![Lớp con của QWidget với QSS: bốn trường hợp](img/custom-qss.png)

Cả bốn ô trong ảnh dùng cùng một quy tắc:

```css
hmi--StatusTile, PlainTile {
    background: #fff3cd;
    border: 2px solid #f0aa00;
    border-radius: 8px;
}
hmi--StatusTile { qproperty-ledColor: #2e9d4f; }
```

### Selector theo tên lớp

- Tên lớp trong QSS là tên mà meta-object báo, tức tên moc sinh ra từ `Q_OBJECT`. Lớp thiếu `Q_OBJECT` thì meta-object của nó là của lớp cha, nên với QSS, `PlainTile` vẫn là `QWidget` và selector `PlainTile` không khớp (ô 4).
- Lớp nằm trong namespace thì viết `::` thành `--`: `hmi::StatusTile` là `hmi--StatusTile`.
- Như mọi lớp khác, selector theo tên lớp cũng khớp các lớp con: `hmi--StatusTile` áp cho mọi lớp kế thừa nó. Thêm dấu chấm ở đầu (`.hmi--StatusTile`) để chỉ khớp đúng lớp đó.

### Vẽ nền theo QSS

Ô 1 có `Q_OBJECT`, selector khớp, mà vẫn không có nền và viền. Lý do: với `QWidget` thông thường, QSS chỉ thay đổi cách style vẽ. Ai đó phải gọi style để vẽ. Các widget có sẵn như `QPushButton`, `QFrame` gọi trong `paintEvent()` của chúng. Lớp kế thừa trực tiếp từ `QWidget` thì có hai cách:

**Không tự vẽ gì:** bật thuộc tính để Qt vẽ nền theo QSS trước khi gọi `paintEvent()` (ô 2):

```cpp
tile->setAttribute(Qt::WA_StyledBackground);
```

**Có tự vẽ:** trong `paintEvent()`, nhờ style vẽ nền trước, rồi mới vẽ phần riêng lên trên (ô 3):

```cpp
void StatusTile::paintEvent(QPaintEvent *)
{
    QPainter painter(this);

    // 1. Nền, viền, bo góc theo QSS
    QStyleOption option;
    option.initFrom(this);
    style()->drawPrimitive(QStyle::PE_Widget, &option, &painter, this);

    // 2. Phần riêng: đèn LED, màu lấy từ qproperty-ledColor
    painter.setRenderHint(QPainter::Antialiasing);
    painter.setPen(Qt::NoPen);
    painter.setBrush(m_ledColor);
    painter.drawEllipse(QPointF(18, height() / 2.0), 8, 8);
}
```

- `QStyleOption::initFrom(this)` chép trạng thái của widget (kích thước, enabled, palette) vào option để style biết vẽ cái gì, ở đâu.
- `PE_Widget` là "phần tử nền của một widget". Khi có QSS, style vẽ đúng `background`, `border`, `border-radius` của quy tắc khớp với widget.
- `m_ledColor` là `Q_PROPERTY(QColor ledColor ...)`, được QSS đặt qua `qproperty-ledColor`. Như vậy cả nền lẫn màu riêng của widget tự vẽ đều nằm trong file QSS, đổi theme không cần sửa code.

:::note qproperty- chỉ áp dụng một lần
Giá trị `qproperty-` được ghi vào property khi widget được polish, thường là lúc widget hiện lần đầu. Đổi property bằng code sau đó thì giá trị trong code thắng, cho tới lần polish tiếp theo (`setStyleSheet()` mới hoặc `unpolish`/`polish`).
:::

## Đổi giao diện theo trạng thái

HMI hay cần đổi màu theo trạng thái: nhãn nhiệt độ hiển thị màu bình thường nhưng chuyển sang nền đỏ khi vượt ngưỡng. Cách không nên làm là gọi `setStyleSheet()` mỗi lần giá trị thay đổi:

```c++
label->setStyleSheet(value > 40 ? "background: red;" : "");   // tốn kém
```

Mỗi lần gọi `setStyleSheet()`, Qt phải phân tích lại chuỗi QSS và tính lại giao diện cho widget cùng các con của nó. Với nhãn cập nhật mỗi giây thì chi phí này khá đáng kể.

Cách đúng là dùng selector theo property. Style sheet ứng dụng khai báo sẵn giao diện cho từng trạng thái:

```css
QLabel#tempValue[alarm="true"] {
    background-color: #e02020;
    color: white;
}
```

![Cùng một nhãn với alarm false và true](img/alarm.png)

Trong code, ta chỉ đổi property. Tuy nhiên, Qt không tự áp dụng lại style khi property thay đổi; ta phải yêu cầu nó tính lại giao diện cho widget:

```cpp
void setAlarmState(QWidget *w, bool alarm)
{
    if (w->property("alarm").toBool() == alarm)
        return;                      // không đổi thì không làm gì
    w->setProperty("alarm", alarm);
    w->style()->unpolish(w);         // bỏ giao diện cũ
    w->style()->polish(w);           // tính lại theo property mới
}
```

Hàm trên được gọi chỉ khi trạng thái cảnh báo thay đổi, không phải mỗi lần giá trị thay đổi và không phải phân tích lại chuỗi QSS nào.

:::warning QSS tốn CPU trên board không có GPU
Mỗi lần polish, Qt phải tìm các quy tắc match với widget. Mỗi lần vẽ, các hiệu ứng như `border-radius`, gradient phải tính cho từng điểm ảnh. Trên BBB, style sheet phức tạp áp cho hàng trăm widget có thể làm chậm rõ rệt lúc khởi động và lúc chuyển trang. Giữ QSS đơn giản, chỉ đổi property ở widget thật sự cần đổ và không gọi `setStyleSheet()` liên tục lúc chạy.
:::
