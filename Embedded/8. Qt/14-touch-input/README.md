Trên máy tính, ta thử giao diện bằng chuột và mọi thứ chạy đúng. Chạy trên BBB với màn hình cảm ứng thì có vài vấn đề xảy ra: chạm một chỗ mà con trỏ nhảy tới chỗ khác, danh sách không cuộn được và khi cố kéo danh sách thì nút nằm dưới ngón tay lại bị bấm. Cả ba đều không phải lỗi của giao diện mà nằm ở đường đi của sự kiện chạm từ phần cứng tới widget.

Bài này đi theo đường đi đó: kernel báo chạm thế nào, Qt đọc bằng plugin nào, hiệu chỉnh màn hình ra sao rồi cuộn bằng `QScroller` và cách phân biệt kéo với chạm. Ví dụ cuối bài là một danh sách thiết bị cuộn được bằng tay kèm màn hình kiểm tra cảm ứng.

## Đường đi của một lần chạm

```
Touch panel ──SPI/I2C──> driver kernel (ads7846,...)
                                │
                                v
                        /dev/input/eventX
                                │ BTN_TOUCH
                                v
                        Qt: plugin input
                                │  đổi sang toạ độ màn hình
                                v
                    QTouchEvent hoặc QMouseEvent
                                │
                                v
                widget dưới ngón tay (QPushButton...)
```

- Mọi driver cảm ứng trên Linux đều xuất ra cùng một giao diện: file thiết bị `/dev/input/eventX`, mỗi lần chạm là một chuỗi sự kiện `ABS_X`, `ABS_Y` (toạ độ), `BTN_TOUCH` (nhấn/thả). Toạ độ này là toạ độ thô của touch panel, ví dụ 0–4095 với màn hình điện trở dùng chip XPT2046, không phải pixel.
- Plugin input của Qt đọc file đó rồi đổi toạ độ thô thành toạ độ màn hình, sao đó tạo sự kiện cho widget.
- Widget thường (nút, slider) chỉ xử lý mouse event. Khi plugin gửi touch event, Qt tự sinh thêm mouse event tương ứng cho widget không nhận touch nên `QPushButton` vẫn bấm được.

Trước khi đụng tới Qt, kiểm tra tầng kernel bằng `evtest`:

```bash
cat /proc/bus/input/devices          # tìm thiết bị cảm ứng và eventX của nó
sudo evtest /dev/input/event1        # chạm vào màn hình, phải thấy ABS_X, ABS_Y thay đổi
```

Nếu `evtest` không in gì khi chạm thì lỗi nằm ở phía driver hoặc device tree, Qt không giúp được gì.

## Ba bộ đọc cảm ứng của linuxfb

Plugin `linuxfb` tự tạo bộ đọc input khi khởi động. Trong Qt 5.15, nó chọn theo thứ tự:

1. Qt được build với libinput và không đặt `QT_QPA_FB_NO_LIBINPUT=1`: dùng libinput.
2. Qt được build với tslib và đặt `QT_QPA_FB_TSLIB=1`: dùng tslib.
3. Còn lại: dùng evdevtouch có sẵn trong Qt.

Màn hình điện dung thường báo toạ độ đã đúng với điểm ảnh, chỉ cần khớp chiều xoay. Màn hình điện trở thì báo giá trị ADC thô, lệch theo từng panel và rung nhẹ khi đè tay. Loại này cần hiệu chỉnh và lọc nhiễu, đó là việc tslib làm tốt nhất.

### evdevtouch

evdevtouch đọc thẳng `/dev/input/eventX` và ánh xạ khoảng giá trị mà driver khai báo lên toàn bộ màn hình theo tỉ lệ. Các tham số đặt bằng một biến môi trường, cách nhau bằng dấu hai chấm:

```bash
export QT_QPA_FB_NO_LIBINPUT=1                                   # tắt libinput nếu Qt có
export QT_QPA_EVDEV_TOUCHSCREEN_PARAMETERS=/dev/input/event1:rotate=90:invertx
```

| Tham số | Ý nghĩa |
| --- | --- |
| `/dev/input/eventX` | Thiết bị cần đọc. Bỏ trống thì Qt tự tìm mọi thiết bị cảm ứng |
| `rotate=90` (0, 90, 180, 270) | Xoay toạ độ, dùng khi màn hình được xoay dọc mà touch panel vẫn báo theo chiều ngang |
| `invertx`, `inverty` | Lật một trục |

Khi chạm mà con trỏ chạy ngược chiều ngón tay, thử lần lượt `invertx`, `inverty` rồi `rotate`. Nếu toạ độ vẫn lệch một khoảng hoặc bị co lại (chạm sát mép mà toạ độ chưa tới mép), evdevtouch không sửa được: đó là lúc cần hiệu chỉnh bằng tslib hoặc libinput. Một số driver cũng nhận thuộc tính chung trong device tree như `touchscreen-inverted-x`, `touchscreen-swapped-x-y`, `touchscreen-size-x`, sửa ngay ở tầng kernel.

### tslib

tslib là thư viện đứng giữa kernel và ứng dụng: đọc sự kiện thô, cho qua một chuỗi module lọc và biến đổi rồi trả ra toạ độ đã hiệu chỉnh. Chuỗi module khai báo trong `/etc/ts.conf`:

```
module_raw input
module pthres pmin=1
module median depth=3
module dejitter delta=100
module linear
```

| Module | Tác dụng |
| --- | --- |
| `input` | Đọc từ `/dev/input/eventX` |
| `pthres` | Bỏ các điểm có áp lực thấp hơn ngưỡng (chạm hờ) |
| `median` | Lọc trung vị qua vài mẫu liên tiếp, bỏ các điểm nhảy bất thường |
| `dejitter` | Làm mượt rung nhỏ khi giữ tay |
| `linear` | Áp phép biến đổi hiệu chỉnh đọc từ file `pointercal` |

tslib đọc cấu hình từ các biến môi trường:

| Biến | Ý nghĩa | Ví dụ |
| --- | --- | --- |
| `TSLIB_TSDEVICE` | Thiết bị cảm ứng | `/dev/input/event1` |
| `TSLIB_CONFFILE` | File cấu hình module | `/etc/ts.conf` |
| `TSLIB_CALIBFILE` | File hiệu chỉnh | `/etc/pointercal` |
| `TSLIB_PLUGINDIR` | Thư mục chứa module | `/usr/lib/arm-linux-gnueabihf/ts` |
| `TSLIB_FBDEVICE` | Framebuffer để `ts_calibrate`, `ts_test` vẽ lên | `/dev/fb1` |
| `TSLIB_CONSOLEDEVICE` | Console mà công cụ tslib chiếm khi chạy; `none` để không đụng tới | `none` |

## Hiệu chỉnh

Tấm cảm ứng điện trở và màn hình là hai linh kiện riêng, dán chồng lên nhau. Không tấm nào khớp tuyệt đối với màn hình: lệch vài milimét, co giãn khác nhau theo hai trục, có khi hơi xoay. Kết quả là toạ độ driver báo về khác với điểm ngón tay đang chạm và mỗi tấm lệch một kiểu:

![5 điểm hiệu chỉnh và toạ độ báo về khi chưa hiệu chỉnh](img/calibration.png)

Hiệu chỉnh nghĩa là đo độ lệch đó rồi tính một phép biến đổi để sửa. tslib dùng phép biến đổi affine, đủ để sửa lệch, co giãn, xoay và nghiêng:

```
x_đúng = (c + a·x + b·y) / s
y_đúng = (f + d·x + e·y) / s
```

Bảy hệ số được lưu thành một dòng trong file `pointercal` theo thứ tự `a b c d e f s` (bản tslib mới ghi thêm độ phân giải màn hình ở cuối dòng). Để tính 6 ẩn cần ít nhất 3 điểm; `ts_calibrate` dùng 5 điểm (4 góc và tâm) để sai số đo ở một điểm không làm hỏng cả phép biến đổi.

```bash
export TSLIB_TSDEVICE=/dev/input/event1
export TSLIB_FBDEVICE=/dev/fb1
export TSLIB_CONSOLEDEVICE=none
export TSLIB_CALIBFILE=/etc/pointercal
sudo -E ts_calibrate        # chạm lần lượt 5 dấu thập
ts_test                     # vẽ thử
```

- Chạy ứng dụng Qt sau khi đã có `pointercal`. Module `linear` chỉ đọc file này lúc khởi động.
- Chỉ cần hiệu chỉnh khi thay touch panel hoặc khi đổi chiều xoay của màn hình. Copy `pointercal` sang các board cùng lô chỉ đúng tương đối vì mỗi tấm panel lệch một kiểu.
- Với libinput, phép biến đổi tương tự được khai báo bằng udev: `ENV{LIBINPUT_CALIBRATION_MATRIX}="a b c d e f"`, hệ số tính theo toạ độ chuẩn hoá 0–1 thay vì pixel.

Một ứng dụng HMI nên có màn hình kiểm tra cảm ứng để dev dùng tại chỗ: vẽ lưới, dấu ở 4 góc và tâm, in toạ độ chạm.

## Cuộn bằng QScroller

`QScrollArea`, `QListView`, `QTableView` được thiết kế cho chuột. Kéo ngón tay trên nội dung không làm gì cả hoặc tệ hơn, bôi chọn các dòng. `QScroller` thêm kiểu cuộn kéo và vuốt giống điện thoại: nội dung chạy theo ngón tay, vuốt nhanh rồi thả thì nội dung tiếp tục trôi và chậm dần.

```cpp
QScroller::grabGesture(scrollArea->viewport(), QScroller::LeftMouseButtonGesture);
```

- Gắn vào viewport (vùng hiển thị nội dung), không phải vào chính `QScrollArea`.
- `LeftMouseButtonGesture`: cuộn khi kéo bằng nút chuột trái. Vì touch event được Qt đổi thành mouse event cho widget thường, cách này chạy được với cả tslib (chỉ có mouse event) lẫn evdevtouch, libinput. Thử trên máy tính bằng chuột cũng được. `TouchGesture` chỉ phản ứng với touch event thật, không dùng được với tslib.
- `QAbstractItemView` (bảng, danh sách) nên đặt thêm `setVerticalScrollMode(QAbstractItemView::ScrollPerPixel)` để nội dung cuộn mượt theo pixel thay vì nhảy từng dòng như đã làm ở [Bài 10](../10-model-view/README.md).

Hành vi cuộn chỉnh bằng `QScrollerProperties`:

```cpp
QScroller *scroller = QScroller::scroller(viewport);
QScrollerProperties props = scroller->scrollerProperties();
props.setScrollMetric(QScrollerProperties::DragStartDistance, 0.004);
props.setScrollMetric(QScrollerProperties::FrameRate, QVariant::fromValue(QScrollerProperties::Fps30));
scroller->setScrollerProperties(props);
```

| Thuộc tính | Mặc định | Ý nghĩa |
| --- | --- | --- |
| `DragStartDistance` | 0.005 (5 mm) | Ngón tay phải đi xa bao nhiêu mới tính là kéo |
| `MousePressEventDelay` | 0.25 s | Giữ lại lần nhấn bao lâu trước khi gửi cho widget bên dưới |
| `DecelerationFactor` | 0.125 | Lớn hơn thì nội dung trôi ngắn hơn sau khi thả |
| `MaximumVelocity` | 0.5 m/s | Tốc độ trôi tối đa |
| `MaximumClickThroughVelocity` | 0.0665 m/s | Đang trôi chậm hơn mức này thì một lần chạm vừa dừng cuộn vừa bấm được widget |
| `VerticalOvershootPolicy`, `HorizontalOvershootPolicy` | `OvershootWhenScrollable` | Có cho kéo quá mép không |
| `FrameRate` | `Standard` (60 fps) | Số lần cập nhật vị trí mỗi giây khi đang trôi: `Fps60`, `Fps30`, `Fps20` |

:::warning Khoảng cách tính bằng mét, đổi ra pixel theo DPI
`DragStartDistance` và các vận tốc dùng đơn vị mét, Qt đổi ra pixel theo DPI vật lý của màn hình. Driver framebuffer của màn hình SPI thường không báo kích thước vật lý, khi đó linuxfb giả định 100 dpi: 5 mm thành khoảng 20 px. Màn hình 2.8" 240×320 thật ra có khoảng 142 dpi, 5 mm là 28 px. Khai báo kích thước thật bằng `-platform linuxfb:fb=/dev/fb1:mmsize=43x57` (đã gặp ở [Bài 7](../07-widgets-layout/README.md)) để các khoảng cách của `QScroller` đúng với ngón tay.
:::

**Overshoot** là khi kéo tới mép mà vẫn kéo tiếp: nội dung dịch ra để lộ khoảng trống, thả tay thì bật về. Hiệu ứng này cho người dùng biết đã tới cuối danh sách nhưng có giá trên BBB: mỗi khung hình bật về là một lần vẽ lại cả viewport.

![Danh sách ở mép trên và khi bị kéo quá mép](img/scroller-overshoot.png)

:::tip QScroller trên BBB
Mỗi khung hình khi đang cuộn là một lần vẽ lại toàn bộ viewport bằng CPU rồi đẩy qua SPI. Ba chỉnh sửa giúp cuộn đỡ giật:
- `FrameRate` = `Fps30`: giảm một nửa số lần vẽ so với mặc định 60 fps. Màn hình SPI ILI9341 cũng khó đẩy được hơn 30 khung hình đầy đủ mỗi giây.
- Tắt overshoot (`OvershootAlwaysOff`) cho cả hai chiều: bớt các khung hình bật về.
- Mỗi hàng càng ít widget và càng ít QSS (`border-radius`, gradient) càng tốt. Danh sách dài vài trăm dòng thì dùng `QListView` với model ([Bài 10](../10-model-view/README.md)): view chỉ vẽ những dòng đang hiện, thay vì giữ hàng trăm widget.
:::

## Phân biệt kéo với chạm

Ngón tay không bao giờ đứng yên tuyệt đối: một lần chạm để bấm nút cũng có thể lệch vài pixel từ lúc nhấn tới lúc thả, nhất là trên màn hình điện trở. Ngược lại, kéo để cuộn luôn bắt đầu bằng một lần nhấn, đúng lúc ngón tay đang nằm trên một nút nào đó. Qt phải quyết định: lần nhấn này là **chạm** (gửi cho nút) hay **kéo** (cuộn nội dung, nút không được bấm)?

![Ngưỡng DragStartDistance: chạm và kéo](img/drag-vs-tap.png)

Với widget nằm trong viewport đã gắn `QScroller`, việc này diễn ra như sau:

1. Ngón tay nhấn xuống. `QScroller` giữ lại sự kiện nhấn, chưa gửi cho nút.
2. Nếu ngón tay đi xa hơn `DragStartDistance` trong lúc đó: chuyển sang trạng thái `Dragging`, nội dung cuộn theo tay, nút không bao giờ biết đã có lần nhấn.
3. Nếu ngón tay đứng yên quá `MousePressEventDelay`: gửi lần nhấn cho nút, nút hiện trạng thái nhấn. Nếu sau đó ngón tay mới vượt ngưỡng, `QScroller` gửi cho nút một sự kiện thả ở ngoài vùng của nút nên nút trở lại bình thường mà không phát `clicked()`.
4. Nếu ngón tay thả ra trong vòng tròn: nút nhận đủ nhấn và thả, phát `clicked()`.

Từ đó có vài quy tắc:

| Quy tắc | Lý do |
| --- | --- |
| Lệnh gửi xuống thiết bị nối vào `clicked()`, không nối vào `pressed()` | `pressed()` có thể đã phát ở bước 3 trước khi Qt biết đây là kéo |
| Giảm `MousePressEventDelay` xuống khoảng 0.1–0.15 s | 0.25 s mặc định làm nút phản hồi chậm thấy rõ khi chạm |
| Màn hình điện trở rung nhiều thì tăng `DragStartDistance`, không giảm | Rung nhỏ vượt ngưỡng sẽ biến chạm thành kéo, nút "lúc được lúc không" |
| Widget tự viết xử lý `mousePressEvent()` thì tự áp ngưỡng như dưới đây | Ngoài viewport có `QScroller`, không ai lọc giúp |

Với widget tự viết cần phân biệt chạm và vuốt, ví dụ một ô vuốt sang trái để xoá cảnh báo, ta dùng ngưỡng chung của ứng dụng `QApplication::startDragDistance()` (mặc định 10 px):

```cpp
void SwipeTile::mousePressEvent(QMouseEvent *event)
{
    m_pressPos = event->pos();
    m_dragging = false;
}

void SwipeTile::mouseMoveEvent(QMouseEvent *event)
{
    if (!m_dragging
        && (event->pos() - m_pressPos).manhattanLength() >= QApplication::startDragDistance())
        m_dragging = true;              // từ đây trở đi là vuốt, không còn là chạm
    if (m_dragging)
        setOffset(event->pos().x() - m_pressPos.x());
}

void SwipeTile::mouseReleaseEvent(QMouseEvent *)
{
    if (!m_dragging)
        emit tapped();                  // thả trong ngưỡng: là chạm
    else if (m_offset < -width() / 3)
        emit dismissed();               // vuốt đủ xa: xoá
    setOffset(0);
}
```

`manhattanLength()` là `|dx| + |dy|`, rẻ hơn tính căn bậc hai mà đủ dùng cho ngưỡng. Đổi ngưỡng cho cả ứng dụng bằng `QApplication::setStartDragDistance()`.

## Ví dụ

Một ứng dụng gồm hai màn hình, chọn bằng tham số dòng lệnh:

- **`DeviceList`** (mặc định): danh sách 30 máy bơm, mỗi hàng có nút ON/OFF. Kéo trên danh sách để cuộn, kể cả khi bắt đầu kéo ngay trên một nút; chạm vào nút để bật/tắt. Dòng trạng thái dưới cùng đếm số lần chạm được tính và số lần kéo để thấy ngay khi một lần kéo bị nhầm thành chạm.
- **`TouchTest`** (`--touch-test`): màn hình kiểm tra cảm ứng, vẽ lưới, dấu ở 4 góc và tâm, vết ngón tay và toạ độ, đồng thời cho biết widget đang nhận `QTouchEvent` hay `QMouseEvent`.

![Màn hình DeviceList](img/touch-list.png)

![Màn hình TouchTest](img/touch-test.png)

```
example/
+-- CMakeLists.txt
+-- devicelist.h
+-- devicelist.cpp
+-- touchtest.h
+-- touchtest.cpp
+-- main.cpp
```

:::: code-group
```cmake [CMakeLists.txt]
cmake_minimum_required(VERSION 3.16)
project(touch-input VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)

find_package(Qt5 REQUIRED COMPONENTS Widgets)

add_executable(touch-input
    devicelist.h
    devicelist.cpp
    touchtest.h
    touchtest.cpp
    main.cpp
)

target_link_libraries(touch-input PRIVATE Qt5::Widgets)
install(TARGETS touch-input RUNTIME DESTINATION bin)
```
::: explain [Giải thích chi tiết]
- `QScroller` và `QScrollerProperties` nằm trong Qt Widgets, không cần module riêng.
- Việc chọn libinput, evdevtouch hay tslib xảy ra lúc chạy, trong plugin `linuxfb`; code và file build không phụ thuộc vào lựa chọn đó.
:::

```cpp [devicelist.h]
#ifndef DEVICELIST_H
#define DEVICELIST_H

#include <QWidget>

class QLabel;
class QScrollArea;

// Danh sách 30 thiết bị, cuộn bằng cách kéo
class DeviceList : public QWidget
{
    Q_OBJECT

public:
    explicit DeviceList(QWidget *parent = nullptr);

    QScrollArea *scrollArea() const { return m_scrollArea; }

private:
    QWidget *createRow(const QString &name, const QString &zone);
    void setupScroller();
    void updateStatus(const QString &lastAction);

    QScrollArea *m_scrollArea;
    QLabel *m_status;
    int m_taps = 0;     // số lần chạm được tính
    int m_drags = 0;    // số lần kéo
};

#endif // DEVICELIST_H
```
::: explain [Giải thích chi tiết]
- `scrollArea()` cho phép code bên ngoài (ví dụ test) điều khiển vị trí cuộn.
- `m_taps` và `m_drags` chỉ để minh hoạ: đếm số lần chạm và số lần kéo, hiện ở dòng trạng thái.
:::

```cpp [devicelist.cpp]
#include "devicelist.h"

#include <QFrame>
#include <QHBoxLayout>
#include <QLabel>
#include <QPushButton>
#include <QScrollArea>
#include <QScroller>
#include <QScrollerProperties>
#include <QVBoxLayout>

DeviceList::DeviceList(QWidget *parent)
    : QWidget(parent)
    , m_scrollArea(new QScrollArea)
    , m_status(new QLabel)
{
    auto *title = new QLabel("Devices (30)");
    QFont titleFont = title->font();
    titleFont.setPixelSize(16);
    titleFont.setBold(true);
    title->setFont(titleFont);

    // Nội dung cuộn: 30 hàng xếp dọc
    auto *content = new QWidget;
    auto *rows = new QVBoxLayout(content);
    rows->setContentsMargins(0, 0, 0, 0);
    rows->setSpacing(0);
    const QStringList zones = {"Zone A", "Zone B", "Zone C"};
    for (int i = 1; i <= 30; ++i)
        rows->addWidget(createRow(QString("Pump %1").arg(i, 2, 10, QChar('0')), zones[i % 3]));

    m_scrollArea->setWidget(content);
    m_scrollArea->setWidgetResizable(true);              // hàng rộng bằng viewport
    m_scrollArea->setFrameShape(QFrame::NoFrame);
    m_scrollArea->setHorizontalScrollBarPolicy(Qt::ScrollBarAlwaysOff);
    m_scrollArea->setStyleSheet(
        "QFrame#row { border-bottom: 1px solid #d0d0d0; }"
        "QLabel#zone { color: #707070; font-size: 11px; }"
        "QScrollBar:vertical { width: 6px; }");          // thanh cuộn chỉ để báo vị trí
    setupScroller();

    auto *layout = new QVBoxLayout(this);
    layout->setContentsMargins(4, 4, 4, 4);
    layout->setSpacing(4);
    layout->addWidget(title);
    layout->addWidget(m_scrollArea, 1);
    layout->addWidget(m_status);

    updateStatus("Kéo để cuộn, chạm nút để bật/tắt");
}

QWidget *DeviceList::createRow(const QString &name, const QString &zone)
{
    auto *row = new QFrame;
    row->setObjectName("row");

    auto *nameLabel = new QLabel(name);
    auto *zoneLabel = new QLabel(zone);
    zoneLabel->setObjectName("zone");

    auto *button = new QPushButton("OFF");
    button->setCheckable(true);
    button->setFixedSize(64, 36);

    // clicked chỉ phát khi nhấn VÀ thả trên nút. Kéo để cuộn thì QScroller huỷ lần nhấn đó
    connect(button, &QPushButton::clicked, this, [this, button, name](bool on) {
        button->setText(on ? "ON" : "OFF");
        ++m_taps;
        updateStatus(QString("Chạm: %1 -> %2").arg(name, button->text()));
    });

    auto *text = new QVBoxLayout;
    text->setSpacing(0);
    text->addWidget(nameLabel);
    text->addWidget(zoneLabel);

    auto *layout = new QHBoxLayout(row);
    layout->setContentsMargins(6, 4, 6, 4);
    layout->addLayout(text, 1);
    layout->addWidget(button);
    return row;
}

void DeviceList::setupScroller()
{
    // Kéo bằng "chuột trái": chạy được với cả tslib (chỉ có mouse event)
    // lẫn evdevtouch/libinput (touch event được Qt đổi thành mouse event cho widget)
    QWidget *viewport = m_scrollArea->viewport();
    QScroller::grabGesture(viewport, QScroller::LeftMouseButtonGesture);

    QScroller *scroller = QScroller::scroller(viewport);
    QScrollerProperties props = scroller->scrollerProperties();
    // Khoảng cách tính bằng mét, thời gian bằng giây, vận tốc bằng m/s
    props.setScrollMetric(QScrollerProperties::DragStartDistance, 0.004);     // 4 mm mới tính là kéo
    props.setScrollMetric(QScrollerProperties::MousePressEventDelay, 0.15);   // giữ lần nhấn 150 ms
    props.setScrollMetric(QScrollerProperties::DecelerationFactor, 0.2);      // dừng nhanh hơn mặc định
    props.setScrollMetric(QScrollerProperties::MaximumVelocity, 0.4);
    props.setScrollMetric(QScrollerProperties::VerticalOvershootPolicy,
                          QVariant::fromValue(QScrollerProperties::OvershootAlwaysOff));
    props.setScrollMetric(QScrollerProperties::HorizontalOvershootPolicy,
                          QVariant::fromValue(QScrollerProperties::OvershootAlwaysOff));
    props.setScrollMetric(QScrollerProperties::FrameRate,
                          QVariant::fromValue(QScrollerProperties::Fps30));
    scroller->setScrollerProperties(props);

    connect(scroller, &QScroller::stateChanged, this, [this](QScroller::State state) {
        if (state == QScroller::Dragging) {
            ++m_drags;
            updateStatus("Đang kéo: lần nhấn bị huỷ");
        }
    });
}

void DeviceList::updateStatus(const QString &lastAction)
{
    m_status->setText(QString("%1\nChạm: %2   Kéo: %3").arg(lastAction).arg(m_taps).arg(m_drags));
}
```
::: explain [Giải thích chi tiết]
**Constructor**:
- Nội dung cuộn là một `QWidget` chứa 30 hàng trong `QVBoxLayout`, đặt vào `QScrollArea` bằng `setWidget()`.
- `setWidgetResizable(true)`: nội dung luôn rộng bằng viewport, hàng không bị cắt ngang và không có thanh cuộn ngang.
- QSS đặt **một lần** trên `QScrollArea` cho mọi hàng bên trong, chọn theo `objectName` (`#row`, `#zone`), thay vì gọi `setStyleSheet()` trên từng hàng ([Bài 12](../12-style-sheets/README.md)). Thanh cuộn dọc thu còn 6 px: không ai kéo nó bằng tay, nó chỉ báo vị trí.
- `QString("Pump %1").arg(i, 2, 10, QChar('0'))`: số có 2 chữ số, thêm số 0 phía trước (01, 02...).

**`createRow()`**:
- Nút `64×36` đủ lớn cho ngón tay mà vẫn chừa chỗ cho tên ở màn hình rộng 240 px.
- Nối `clicked(bool)`, không nối `pressed()` hay `toggled()`. `clicked()` chỉ phát khi người dùng nhấn và thả trên nút, nên một lần kéo bắt đầu trên nút sẽ không bật/tắt máy bơm. `toggled()` thì phát cả khi code gọi `setChecked()`.
- Lambda bắt `button` và `name` theo giá trị: nút và chuỗi tên thuộc về hàng, sống cùng `DeviceList`, nên con trỏ luôn hợp lệ khi lambda chạy.

**`setupScroller()`**:
- `grabGesture(viewport, LeftMouseButtonGesture)`: lý do chọn chuột trái đã nói ở mục QScroller.
- `DragStartDistance` 4 mm và `MousePressEventDelay` 150 ms: nút phản hồi nhanh hơn mặc định, ngưỡng kéo vẫn đủ lớn để rung tay không thành kéo.
- `DecelerationFactor` 0.2 và `MaximumVelocity` 0.4: danh sách 30 hàng không cần trôi xa; vuốt mạnh cũng không bay qua cả danh sách.
- Overshoot tắt và `Fps30`: giảm số khung hình phải vẽ khi cuộn trên BBB.
- `QVariant::fromValue(...)`: giá trị của các thuộc tính kiểu enum phải bọc trong `QVariant` đúng kiểu enum, không truyền số nguyên.
- `stateChanged` sang `Dragging`: thời điểm `QScroller` quyết định đây là kéo. Dùng để đếm, và trong ứng dụng thật có thể dùng để huỷ những việc đã bắt đầu từ lúc nhấn (ví dụ tô sáng hàng).
:::

```cpp [touchtest.h]
#ifndef TOUCHTEST_H
#define TOUCHTEST_H

#include <QHash>
#include <QPolygonF>
#include <QVector>
#include <QWidget>

// Màn hình kiểm tra cảm ứng: vẽ vết chạm, toạ độ và loại sự kiện nhận được
class TouchTest : public QWidget
{
    Q_OBJECT

public:
    explicit TouchTest(QWidget *parent = nullptr);

protected:
    bool event(QEvent *event) override;
    void mousePressEvent(QMouseEvent *event) override;
    void mouseMoveEvent(QMouseEvent *event) override;
    void mouseReleaseEvent(QMouseEvent *event) override;
    void paintEvent(QPaintEvent *event) override;

private:
    void handlePoint(int id, const QPointF &pos, Qt::TouchPointState state);

    QHash<int, QPolygonF> m_active;    // vết đang chạm, theo id điểm chạm
    QVector<QPolygonF> m_finished;     // các vết đã thả, giữ tối đa 20
    QPointF m_last;
    QString m_source = "-";            // "QTouchEvent" hoặc "QMouseEvent"
    int m_presses = 0;
};

#endif // TOUCHTEST_H
```
::: explain [Giải thích chi tiết]
- `event()` được ghi đè để nhận `QTouchEvent`: `QWidget` không có hàm ảo riêng cho touch như `mousePressEvent()`.
- Ba hàm mouse vẫn cần cho trường hợp tslib, vốn chỉ gửi mouse event.
- `m_active` lưu theo **id** của điểm chạm: với màn hình đa điểm, mỗi ngón tay có một id riêng và một vết riêng.
:::

```cpp [touchtest.cpp]
#include "touchtest.h"

#include <QMouseEvent>
#include <QPainter>
#include <QTouchEvent>

TouchTest::TouchTest(QWidget *parent)
    : QWidget(parent)
{
    // Nhận QTouchEvent; khi đó Qt không đổi touch thành mouse event cho widget này nữa
    setAttribute(Qt::WA_AcceptTouchEvents);
}

bool TouchTest::event(QEvent *event)
{
    switch (event->type()) {
    case QEvent::TouchBegin:
    case QEvent::TouchUpdate:
    case QEvent::TouchEnd: {
        const auto *touch = static_cast<QTouchEvent *>(event);
        m_source = "QTouchEvent";
        for (const QTouchEvent::TouchPoint &point : touch->touchPoints())
            handlePoint(point.id(), point.pos(), point.state());
        update();
        return true;                       // đã xử lý, không đổi sang mouse event
    }
    case QEvent::TouchCancel:
        m_active.clear();
        update();
        return true;
    default:
        return QWidget::event(event);
    }
}

// tslib chỉ sinh mouse event: một điểm chạm, coi như id -1
void TouchTest::mousePressEvent(QMouseEvent *event)
{
    m_source = "QMouseEvent";
    handlePoint(-1, event->localPos(), Qt::TouchPointPressed);
    update();
}

void TouchTest::mouseMoveEvent(QMouseEvent *event)
{
    handlePoint(-1, event->localPos(), Qt::TouchPointMoved);
    update();
}

void TouchTest::mouseReleaseEvent(QMouseEvent *event)
{
    handlePoint(-1, event->localPos(), Qt::TouchPointReleased);
    update();
}

void TouchTest::handlePoint(int id, const QPointF &pos, Qt::TouchPointState state)
{
    m_last = pos;
    switch (state) {
    case Qt::TouchPointPressed:
        m_active[id] = QPolygonF() << pos;
        ++m_presses;
        break;
    case Qt::TouchPointMoved:
        m_active[id] << pos;
        break;
    case Qt::TouchPointReleased:
        m_active[id] << pos;
        m_finished.append(m_active.take(id));
        if (m_finished.size() > 20)
            m_finished.removeFirst();
        break;
    default:                               // Stationary: điểm không đổi
        break;
    }
}

void TouchTest::paintEvent(QPaintEvent *)
{
    QPainter painter(this);
    painter.fillRect(rect(), Qt::white);

    // Lưới 40 px để ước lượng độ lệch bằng mắt
    painter.setPen(QColor(232, 232, 232));
    for (int x = 40; x < width(); x += 40)
        painter.drawLine(x, 0, x, height());
    for (int y = 40; y < height(); y += 40)
        painter.drawLine(0, y, width(), y);

    // Dấu ở 4 góc và tâm: chạm đúng vào đây rồi so toạ độ in ra
    painter.setPen(QPen(QColor(45, 108, 223), 2));
    const int m = 10;
    const QPoint targets[] = {{m, m}, {width() - 1 - m, m}, {width() - 1 - m, height() - 1 - m},
                              {m, height() - 1 - m}, {width() / 2, height() / 2}};
    for (const QPoint &t : targets) {
        painter.drawLine(t.x() - 6, t.y(), t.x() + 6, t.y());
        painter.drawLine(t.x(), t.y() - 6, t.x(), t.y() + 6);
    }

    // Vết đã thả: xám; vết đang chạm: xanh, có dấu thập đỏ ở điểm cuối
    painter.setRenderHint(QPainter::Antialiasing);
    painter.setPen(QPen(QColor(170, 170, 170), 2));
    for (const QPolygonF &stroke : m_finished)
        painter.drawPolyline(stroke);
    for (const QPolygonF &stroke : m_active) {
        painter.setPen(QPen(QColor(45, 108, 223), 3));
        painter.drawPolyline(stroke);
        const QPointF p = stroke.last();
        painter.setPen(QPen(QColor(224, 32, 32), 1));
        painter.drawLine(QPointF(0, p.y()), QPointF(width(), p.y()));
        painter.drawLine(QPointF(p.x(), 0), QPointF(p.x(), height()));
    }

    // Thông tin ở giữa phía trên
    painter.setPen(QColor(40, 40, 40));
    QFont font = painter.font();
    font.setPixelSize(12);
    painter.setFont(font);
    const QString info = QString("%1\nx=%2  y=%3\nchạm: %4  đang giữ: %5")
                             .arg(m_source)
                             .arg(m_last.x(), 0, 'f', 0)
                             .arg(m_last.y(), 0, 'f', 0)
                             .arg(m_presses)
                             .arg(m_active.size());
    painter.drawText(QRect(0, 24, width(), 60), Qt::AlignHCenter | Qt::AlignTop, info);
}
```
::: explain [Giải thích chi tiết]
- `setAttribute(Qt::WA_AcceptTouchEvents)`: nếu không có, widget không bao giờ nhận `QTouchEvent`, chỉ nhận mouse event mà Qt tự sinh. Có rồi thì Qt không sinh mouse event cho widget này nữa, nên dòng đầu màn hình cho biết chính xác plugin đang gửi loại sự kiện nào.
- `event()` trả về `true` cho các touch event để báo đã xử lý; mọi loại sự kiện khác chuyển cho `QWidget::event()`, nếu không thì `paintEvent()`, `mousePressEvent()`... sẽ không được gọi.
- `TouchCancel`: hệ thống huỷ lần chạm giữa chừng, ví dụ một cửa sổ khác giành quyền nhận sự kiện. Xoá mọi vết đang dở.
- Mouse event dùng id -1, đi chung đường xử lý với touch qua `handlePoint()`.
- `paintEvent()` vẽ lưới 40 px và dấu thập ở 4 góc, cách mép 10 px, và ở tâm. Chạm đúng vào dấu thập rồi đọc toạ độ in ra: lệch vài pixel là bình thường, lệch hàng chục pixel thì cần hiệu chỉnh lại. Hai đường đỏ đi qua điểm chạm hiện tại giúp thấy ngay trục nào bị lệch.
- Chỉ giữ 20 vết đã thả để màn hình không rối và việc vẽ lại không chậm dần theo thời gian.
:::

```cpp [main.cpp]
#include <QApplication>
#include <memory>

#include "devicelist.h"
#include "touchtest.h"

int main(int argc, char *argv[])
{
    QApplication app(argc, argv);

    // --touch-test: màn hình kiểm tra cảm ứng; mặc định: danh sách thiết bị
    std::unique_ptr<QWidget> screen;
    if (app.arguments().contains("--touch-test"))
        screen = std::make_unique<TouchTest>();
    else
        screen = std::make_unique<DeviceList>();

    if (QGuiApplication::platformName() == "linuxfb") {
        screen->showFullScreen();
    } else {
        screen->setFixedSize(240, 320);   // giả lập màn hình 240x320 trên máy tính
        screen->show();
    }

    return app.exec();
}
```
::: explain [Giải thích chi tiết]
- `app.arguments()` lấy tham số dòng lệnh sau khi Qt đã lấy đi các tham số của nó như `-platform`, nên `--touch-test` đặt ở đâu cũng được.
- `std::unique_ptr<QWidget>`: cửa sổ không có cha, được xoá tự động khi `main()` kết thúc, sau khi `app.exec()` trả về.
:::
::::

### Build và chạy

```bash
cd example
cmake -S . -B build
cmake --build build
./build/touch-input                 # danh sách thiết bị
./build/touch-input --touch-test    # màn hình kiểm tra cảm ứng
```

Trên máy tính, dùng chuột thay ngón tay: kéo trên danh sách, kể cả kéo bắt đầu từ một nút ON/OFF, nội dung cuộn và nút không đổi trạng thái; dòng trạng thái tăng số lần kéo. Bấm và thả tại chỗ trên một nút thì nút đổi trạng thái và số lần chạm tăng. Màn hình kiểm tra hiện `QMouseEvent` vì chuột chỉ sinh mouse event.

### Chạy trên board

Chép file chạy lên board, cho user quyền đọc thiết bị cảm ứng (`sudo usermod -aG input debian`, đăng nhập lại), rồi chạy theo bộ đọc cảm ứng của Qt trên board.

**evdevtouch**, màn hình điện dung hoặc chỉ cần xoay:

```bash
export QT_QPA_FB_NO_LIBINPUT=1
export QT_QPA_EVDEV_TOUCHSCREEN_PARAMETERS=/dev/input/event1:rotate=90
./touch-input --touch-test -platform linuxfb:fb=/dev/fb1:mmsize=43x57
```

**tslib**, màn hình điện trở, sau khi đã chạy `ts_calibrate`:

```bash
export TSLIB_TSDEVICE=/dev/input/event1
export TSLIB_CONFFILE=/etc/ts.conf
export TSLIB_CALIBFILE=/etc/pointercal
export QT_QPA_FB_NO_LIBINPUT=1
export QT_QPA_FB_TSLIB=1
./touch-input --touch-test -platform linuxfb:fb=/dev/fb1:mmsize=43x57
```

Chạy `--touch-test` trước: chạm vào 4 góc và tâm, toạ độ in ra phải gần với dấu thập, vết vẽ phải nằm dưới ngón tay. Dòng đầu cho biết bộ đọc đang chạy: `QTouchEvent` với libinput, evdevtouch; `QMouseEvent` với tslib. Khi màn hình kiểm tra đã đúng, chạy lại không có `--touch-test` để thử cuộn.

Các biến môi trường nên đặt trong unit systemd hoặc script khởi động của ứng dụng (Qt Creator: **Projects -> Run -> Environment**, xem [Bài 18](../18-remote-deploy-debug/README.md)), không đặt tay mỗi lần chạy.

## Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Chạm không có phản ứng gì | User không có quyền đọc `/dev/input/eventX` | Thêm user vào nhóm `input`; kiểm tra bằng `ls -l /dev/input/` |
| Đặt `QT_QPA_EVDEV_TOUCHSCREEN_PARAMETERS` mà không có tác dụng | Qt có libinput nên linuxfb dùng libinput, không dùng evdevtouch | Thêm `QT_QPA_FB_NO_LIBINPUT=1` |
| Đặt `QT_QPA_FB_TSLIB=1` mà không có tác dụng | Qt không được build với tslib, hoặc libinput vẫn đang được chọn | Kiểm tra dòng `tslib` khi `configure` Qt; thêm `QT_QPA_FB_NO_LIBINPUT=1` |
| Mỗi lần chạm thành hai lần nhấn, nút bật rồi tắt ngay | Hai bộ đọc cùng đọc một thiết bị, ví dụ `-plugin tslib` (plugin chung) chạy song song với bộ đọc có sẵn của linuxfb | Dùng `QT_QPA_FB_TSLIB=1` thay cho `-plugin tslib`, hoặc tắt bộ đọc có sẵn bằng `QT_QPA_FB_DISABLE_INPUT=1` |
| Chạm sang phải mà con trỏ chạy sang trái | Trục bị lật so với màn hình | `invertx` / `inverty` (evdevtouch), hoặc chạy lại `ts_calibrate` (tslib) |
| Chạm sát mép mà toạ độ chưa tới mép, hoặc lệch đều một khoảng | Tấm cảm ứng điện trở chưa hiệu chỉnh, evdevtouch không sửa được | Dùng tslib và `ts_calibrate`, hoặc ma trận hiệu chỉnh của libinput |
| Đang hiệu chỉnh đúng, xoay màn hình thì lệch hẳn | `pointercal` tính cho chiều cũ | Chạy lại `ts_calibrate` sau khi đổi chiều xoay |
| Kéo danh sách thì nút bên dưới bị bấm | Lệnh nối vào `pressed()`, hoặc widget tự viết không áp ngưỡng kéo | Nối vào `clicked()`; widget tự viết dùng `startDragDistance()` |
| Nút "lúc ăn lúc không" trên màn hình điện trở | Rung tay vượt `DragStartDistance`, lần chạm bị coi là kéo | Tăng `DragStartDistance`, thêm `dejitter`/`median` trong `ts.conf`, khai báo `mmsize` đúng |
| Cuộn giật, CPU lên cao khi kéo | Vẽ lại cả viewport 60 lần mỗi giây, mỗi hàng nhiều widget và QSS | `Fps30`, tắt overshoot, hàng đơn giản hơn, danh sách dài dùng `QListView` |
