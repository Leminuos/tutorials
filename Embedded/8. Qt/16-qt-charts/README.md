Màn hình HMI hầu như luôn có một trang xu hướng: nhiệt độ, áp suất hay dòng điện trong vài phút gần nhất, để người vận hành thấy giá trị đang tăng hay giảm chứ không chỉ con số hiện tại. Ở [Bài 11](../11-custom-widgets/README.md) ta đã tự vẽ widget bằng `QPainter`; với đồ thị có trục, nhãn, lưới, Qt có sẵn module **Qt Charts**. Dùng nó trên máy tính rất dễ, nhưng thả nguyên cấu hình mặc định lên màn hình 240×320 của BBB thì đồ thị chiếm có một góc nhỏ, và cập nhật sai cách thì CPU bị ăn dần theo số điểm.

Bài này đi qua các thành phần của Qt Charts, cách cập nhật dữ liệu rẻ nhất, trục thời gian, cách lấy lại chỗ cho vùng vẽ, và các con số đo được về chi phí vẽ. Ví dụ cuối bài là đồ thị xu hướng 60 giây, 2 mẫu mỗi giây, có đường ngưỡng cảnh báo.

:::warning Giấy phép của Qt Charts
Trong Qt 5 bản mã nguồn mở, Qt Charts phát hành theo **GPLv3**, không phải LGPLv3 như Qt Core, Qt Gui, Qt Widgets. Sản phẩm link với Qt Charts phải tuân theo GPLv3 (công bố mã nguồn của ứng dụng cho người nhận thiết bị), hoặc phải mua giấy phép thương mại của Qt. Nếu điều đó không chấp nhận được, đồ thị đơn giản có thể tự vẽ bằng `QPainter` như ở [Bài 11](../11-custom-widgets/README.md).
:::

## Các thành phần

```
QChartView  (QGraphicsView: widget đặt vào layout)
   |
   +-- QChart  (QGraphicsWidget: nền, lề, legend, tiêu đề)
         |
         +-- trục:   QValueAxis, QDateTimeAxis, QCategoryAxis, QLogValueAxis...
         |
         +-- series: QLineSeries, QSplineSeries, QAreaSeries, QScatterSeries, QBarSeries...
                       (dữ liệu + cách vẽ; gắn vào một trục X và một trục Y)
```

| Lớp | Vai trò |
| --- | --- |
| `QChartView` | Widget hiển thị chart, đặt vào layout như mọi widget khác. Là một `QGraphicsView` |
| `QChart` | Toàn bộ đồ thị: nền, lề, legend, các trục, các series |
| `QLineSeries` | Dãy điểm nối bằng đoạn thẳng |
| `QAreaSeries` | Vùng giữa hai `QLineSeries` (trên và dưới) được tô màu |
| `QValueAxis` | Trục số |
| `QDateTimeAxis` | Trục thời gian, giá trị là mili giây kể từ epoch |

Mọi class của Qt Charts trong Qt 5 nằm trong namespace `QtCharts`. Thêm `QT_CHARTS_USE_NAMESPACE` sau các dòng include (hoặc viết `QtCharts::QChart`); quên dòng này là lỗi biên dịch đầu tiên ai cũng gặp.

```cmake
find_package(Qt5 REQUIRED COMPONENTS Widgets Charts)
target_link_libraries(app PRIVATE Qt5::Widgets Qt5::Charts)
```

Một đồ thị tối thiểu:

```cpp
#include <QChartView>
#include <QLineSeries>
#include <QValueAxis>

QT_CHARTS_USE_NAMESPACE

auto *chart = new QChart;
auto *axisX = new QValueAxis;
auto *axisY = new QValueAxis;
chart->addAxis(axisX, Qt::AlignBottom);
chart->addAxis(axisY, Qt::AlignLeft);

auto *series = new QLineSeries;
chart->addSeries(series);          // chart sở hữu series
series->attachAxis(axisX);         // gắn trục sau khi đã addSeries()
series->attachAxis(axisY);

auto *view = new QChartView(chart); // view sở hữu chart
```

`chart->createDefaultAxes()` tạo trục tự động cho nhanh, nhưng trục đó tự co giãn theo dữ liệu, không đặt được khoảng cố định và nhãn chung cho nhiều series. Trên HMI nên tự tạo trục bằng `addAxis()` rồi `attachAxis()` như trên. Các hàm cũ `setAxisX()`, `setAxisY()` đã lỗi thời từ Qt 5.12.

## QLineSeries và QAreaSeries

Cùng một dữ liệu, hai cách vẽ:

![QLineSeries và QAreaSeries với cùng dữ liệu](img/line-vs-area.png)

```cpp
// Vùng tô giữa đường dữ liệu và một đường đáy nằm ngang
auto *upper = new QLineSeries;
auto *lower = new QLineSeries;
lower->append(0, 15);
lower->append(119, 15);
auto *area = new QAreaSeries(upper, lower);
area->setBrush(QColor(45, 108, 223, 90));
```

`QAreaSeries` đẹp mắt nhưng mỗi lần vẽ phải dựng một đa giác kín từ cả hai đường rồi tô bên trong; với nhiều điểm, phần tô tốn hơn hẳn phần vẽ đường (xem bảng đo ở mục Hiệu năng). Trên BBB, dùng `QLineSeries` cho đồ thị cập nhật liên tục.

**Cập nhật dữ liệu** là chỗ dễ làm chậm chương trình nhất. Mỗi lần thêm hay xoá một điểm, series phát signal và chart tính lại hình học của đường:

| Cách | Số lần tính lại |
| --- | --- |
| `append(x, y)` | Một lần mỗi điểm |
| `remove(0)` | Một lần mỗi điểm |
| `clear()` rồi `append()` từng điểm | Một lần cho mỗi điểm được thêm |
| `replace(QVector<QPointF>)` | Một lần cho cả dãy |

Cách nhanh nhất: giữ dữ liệu trong một `QVector<QPointF>` của riêng mình, sửa vector đó, rồi `replace()` một lần. Khi nạp lại 1200 điểm, `clear()` rồi `append()` từng điểm mất khoảng 290 ms trên máy tính; `replace()` mất chưa tới 1 ms.

## Trục thời gian

Đồ thị xu hướng cần trục X là thời gian. Có hai cách:

**`QDateTimeAxis`: hiện giờ thực.** Giá trị x của mỗi điểm là mili giây kể từ epoch, trục tự đổi ra giờ phút giây:

```cpp
auto *axisX = new QDateTimeAxis;
axisX->setFormat("mm:ss");
axisX->setTickCount(4);

const qint64 now = QDateTime::currentMSecsSinceEpoch();
series->append(now, value);
axisX->setRange(QDateTime::fromMSecsSinceEpoch(now - 60000),
                QDateTime::fromMSecsSinceEpoch(now));
```

**`QValueAxis` từ -60 đến 0: "bao nhiêu giây trước".** Thời gian đo bằng `QElapsedTimer`, đồng hồ đơn điệu chỉ tăng; mỗi lần cập nhật, x của các điểm được đổi thành "cách hiện tại bao nhiêu giây".

| | `QDateTimeAxis` | `QValueAxis` -60..0 |
| --- | --- | --- |
| Nhãn | Giờ thực: 14:05, 14:25... | Tương đối: -60 s, -40 s... |
| Nguồn thời gian | `QDateTime::currentMSecsSinceEpoch()`, đồng hồ hệ thống | `QElapsedTimer`, đồng hồ đơn điệu |
| Khi giờ hệ thống bị chỉnh | Điểm mới nằm sai chỗ: đường kẻ quay ngược hoặc nhảy cóc | Không ảnh hưởng |
| Trục mỗi lần cập nhật | Đổi khoảng, nhãn tính lại | Cố định, nhãn không tính lại |

:::warning Đồng hồ hệ thống trên BBB không đáng tin
BBB không có pin giữ giờ: mỗi lần khởi động, giờ hệ thống bắt đầu từ một mốc cũ rồi nhảy tới giờ đúng khi NTP đồng bộ được, hoặc khi người vận hành đặt lại giờ. Với `QDateTimeAxis`, lúc đó các điểm cũ và mới nằm cách nhau hàng năm trên trục, hoặc điểm mới có thời gian nhỏ hơn điểm cũ và đường kẻ quay ngược lại. Khi viết bài này, chính ví dụ dùng `QDateTimeAxis` chạy trong WSL đã vẽ ra đoạn quay ngược như vậy vì đồng hồ của máy ảo được chỉnh giữa chừng. Nếu cần hiện giờ thực, phải phát hiện khi thời gian mới nhỏ hơn điểm cuối, hoặc lớn hơn điểm cuối quá một cửa sổ, và xử lý (bỏ lịch sử, hoặc dời toàn bộ lịch sử theo độ lệch). Đồ thị xu hướng ngắn trên HMI dùng trục tương đối thì không gặp vấn đề này.
:::

Ví dụ của bài dùng trục tương đối.

## Bỏ bớt trang trí

Cấu hình mặc định của `QChart` được làm cho màn hình máy tính: legend luôn hiện, nền bo góc, lề rộng. Đặt vào màn hình 240×200 thì vùng vẽ dữ liệu chỉ còn một góc nhỏ:

![Chart mặc định và chart đã bỏ trang trí, cùng kích thước](img/decoration.png)

| Thuộc tính | Mặc định (Qt 5.15) | Trên HMI |
| --- | --- | --- |
| Legend | Hiện | `chart->legend()->hide()` khi chỉ có một series, tên đã ghi ở tiêu đề trang |
| Lề của chart | `margins()` = 20 px mỗi phía | `chart->setMargins(QMargins(0, 4, 6, 0))` |
| Lề của layout bên trong chart | 9 px mỗi phía | `chart->layout()->setContentsMargins(0, 0, 0, 0)` |
| Nền bo góc | `backgroundRoundness()` = 5 | `setBackgroundRoundness(0)` |
| Animation | `NoAnimation` | Giữ nguyên, không bật |
| Bóng đổ của nền | Tắt | Giữ nguyên, không bật |
| Khử răng cưa của `QChartView` | Tắt | Chỉ bật nếu đồ thị ít điểm và cập nhật chậm |
| Nhãn trục | Font của theme, có thể bị rút gọn thành "2..." | `axis->setLabelsFont()` với cỡ chữ nhỏ, `setTickCount()` ít vạch |
| `setUseOpenGL(true)` | Tắt | Không dùng: BBB không có GPU cho OpenGL |

Trong ảnh, chart mặc định chỉ dành 17% diện tích cho dữ liệu, nhãn trục X còn bị rút gọn thành "2...", "5..." vì không đủ chỗ. Sau khi chỉnh, vùng vẽ chiếm 71%.

:::tip Theme đặt trước, chỉnh sau
`chart->setTheme(...)` đặt lại màu, font, bút vẽ của mọi thứ trong chart. Nếu dùng theme khác mặc định, gọi `setTheme()` trước, rồi mới đặt font nhãn, màu series; gọi sau thì mọi chỉnh sửa bị theme ghi đè.
:::

## Tự đặt vùng vẽ

Giữa mép widget và vùng dữ liệu (`plotArea()`) có ba lớp:

![Các lớp lề của QChart mặc định](img/plot-area.png)

1. **Contents margins của layout** bên trong `QChart` (9 px): `chart->layout()->setContentsMargins()`.
2. **`margins()`** của chart (20 px): `chart->setMargins()`.
3. **Legend và nhãn trục**: chart tự tính theo font và nội dung nhãn.

Cách thường dùng là đưa hai lớp đầu về gần 0 như ở mục trên, để chart tự tính lớp thứ ba. Khi cần kiểm soát tuyệt đối, ví dụ hai đồ thị xếp chồng phải có vùng vẽ thẳng hàng nhau dù nhãn trục Y dài ngắn khác nhau, đặt thẳng vùng vẽ:

```cpp
chart->setPlotArea(QRectF(34, 6, 196, 160));   // toạ độ trong chart
```

Sau lệnh này chart không tự tính bố cục nữa: nhãn trục dài hơn chỗ chừa sẵn sẽ bị cắt, và đổi kích thước widget không tự đặt lại vùng vẽ. Nên tính lại vùng vẽ trong `resizeEvent()` của view chứa chart.

## Hiệu năng trên BBB

Thời gian vẽ một khung hình của chart 240×200 (thay dữ liệu bằng `replace()` rồi vẽ lại toàn bộ), đo trên máy tính bằng Qt 5.15 với nền tảng offscreen. BBB chậm hơn máy tính nhiều lần, nên các con số dưới đây chỉ dùng để so sánh tương đối giữa các cách làm; trên board, đo lại bằng `QElapsedTimer`.

| Số điểm | `QLineSeries` | `QLineSeries` + khử răng cưa | `QAreaSeries` |
| --- | --- | --- | --- |
| 120 | ~0.5 ms | ~0.5 ms | ~0.6 ms |
| 1 200 | ~1.7 ms | ~1.9 ms | ~3.8 ms |
| 12 000 | ~13 ms | ~15 ms | ~63 ms |
| 12 000, giảm còn 460 điểm | ~2.0 ms | | |

Từ bảng này:
- Chi phí tăng gần theo số điểm. Vùng vẽ chỉ rộng khoảng 200 pixel, nên vẽ 12 000 điểm là vẽ hàng chục điểm trên cùng một cột pixel mà không thấy khác gì.
- `QAreaSeries` đắt hơn rõ khi nhiều điểm: ở 12 000 điểm đắt gấp gần 5 lần đường thường.
- Khử răng cưa tốn thêm một phần, tăng theo số đoạn thẳng phải vẽ.

**Giảm số điểm (decimation)** theo bề rộng vùng vẽ: chia dữ liệu thành các nhóm, mỗi nhóm ứng với một cột pixel, chỉ giữ điểm nhỏ nhất và lớn nhất của nhóm. Đường vẽ ra gần như giống hệt, các đỉnh nhọn không bị mất:

```cpp
// Giữ điểm nhỏ nhất và lớn nhất của mỗi cột pixel: hình dạng đường gần như không đổi
QVector<QPointF> decimate(const QVector<QPointF> &in, int columns)
{
    if (in.size() <= 2 * columns)
        return in;

    QVector<QPointF> out;
    out.reserve(2 * columns);
    const double perColumn = double(in.size()) / columns;
    for (int c = 0; c < columns; ++c) {
        const int begin = int(c * perColumn);
        const int end = qMin(in.size(), int((c + 1) * perColumn));
        int lo = begin, hi = begin;
        for (int i = begin; i < end; ++i) {
            if (in[i].y() < in[lo].y()) lo = i;
            if (in[i].y() > in[hi].y()) hi = i;
        }
        out.append(in[qMin(lo, hi)]);          // giữ đúng thứ tự theo x
        if (lo != hi)
            out.append(in[qMax(lo, hi)]);
    }
    return out;
}

series->replace(decimate(history, int(chart->plotArea().width())));
```

Với 12 000 điểm và 230 cột, chỉ còn 460 điểm, và khung hình nhanh hơn khoảng 6 lần kể cả thời gian giảm điểm.

Các việc khác:
- **Tần số cập nhật**: mắt người không đọc được đồ thị đổi 10 lần mỗi giây. Lấy mẫu nhanh bao nhiêu cũng được, nhưng gọi `replace()` 1–2 lần mỗi giây là đủ cho đồ thị xu hướng.
- **Trang bị ẩn**: đồ thị nằm trong `QStackedWidget` mà không hiện thì vẫn tốn CPU cho việc tính lại hình học mỗi lần `replace()`. Lưu mẫu vào vector như thường, chỉ `replace()` khi trang đang hiện, và `replace()` một lần ngay khi trang được mở lại ([Bài 15](../15-hmi-architecture/README.md)).
- **Trục cố định**: trục đổi khoảng mỗi lần cập nhật buộc chart tính lại nhãn và lưới. Trục tương đối -60..0 không bao giờ đổi.
- **Khi nào tự vẽ**: `QChartView` đi qua Graphics View Framework, có thêm một lớp scene và item. Với một đường xu hướng đơn giản trong ô nhỏ (sparkline), một widget tự vẽ bằng `drawPolyline()` như ở [Bài 11](../11-custom-widgets/README.md) nhẹ hơn và không phụ thuộc giấy phép GPLv3.

## Ví dụ

Trang xu hướng nhiệt độ: giá trị hiện tại ở trên, chuyển đỏ khi vượt ngưỡng 30 °C; bên dưới là đồ thị 60 giây gần nhất, 2 mẫu mỗi giây, đường ngưỡng nét đứt. Cảm biến được giả lập bằng một timer.

`TrendView` kế thừa `QChartView` và đóng gói toàn bộ cấu hình ở các mục trên; bên ngoài chỉ gọi `addSample(value)`.

![Trang xu hướng trên màn hình 240x320](img/trend.png)

```
example/
+-- CMakeLists.txt
+-- trendview.h
+-- trendview.cpp
+-- main.cpp
```

:::: code-group
```cmake [CMakeLists.txt]
cmake_minimum_required(VERSION 3.16)
project(trend-chart VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)

find_package(Qt5 REQUIRED COMPONENTS Widgets Charts)

add_executable(trend-chart
    trendview.h
    trendview.cpp
    main.cpp
)

target_link_libraries(trend-chart PRIVATE Qt5::Widgets Qt5::Charts)
install(TARGETS trend-chart RUNTIME DESTINATION bin)
```
::: explain [Giải thích chi tiết]
- `COMPONENTS Widgets Charts` và `Qt5::Charts`: module Charts là một thư viện riêng, không có sẵn trong Qt Widgets.
- `install()`: để Qt Creator biết chép file chạy nào lên board ([Bài 18](../18-remote-deploy-debug/README.md)).
:::

```cpp [trendview.h]
#ifndef TRENDVIEW_H
#define TRENDVIEW_H

#include <QChartView>
#include <QElapsedTimer>
#include <QVector>

QT_CHARTS_BEGIN_NAMESPACE
class QLineSeries;
class QValueAxis;
QT_CHARTS_END_NAMESPACE

QT_CHARTS_USE_NAMESPACE

// Đồ thị xu hướng: các mẫu trong WindowSec giây gần nhất, trục X là "bao nhiêu giây trước"
class TrendView : public QChartView
{
    Q_OBJECT

public:
    static constexpr int WindowSec = 60;

    explicit TrendView(QWidget *parent = nullptr);

    void setRange(double min, double max);
    void setLimit(double limit);

public slots:
    void addSample(double value);

private:
    QLineSeries *m_series;
    QLineSeries *m_limitSeries;
    QValueAxis *m_axisX;
    QValueAxis *m_axisY;
    QElapsedTimer m_clock;       // đồng hồ đơn điệu, không nhảy khi giờ hệ thống bị chỉnh
    QVector<QPointF> m_samples;  // x: giây kể từ m_clock.start(), y: giá trị
};

#endif // TRENDVIEW_H
```
::: explain [Giải thích chi tiết]
- `QT_CHARTS_BEGIN_NAMESPACE` ... `QT_CHARTS_END_NAMESPACE`: khai báo trước các class nằm trong namespace `QtCharts`, để header không phải include đầy đủ.
- `QT_CHARTS_USE_NAMESPACE` trong header giúp viết `QLineSeries` thay vì `QtCharts::QLineSeries`. Mọi file include header này cũng thấy namespace đó; trong dự án lớn có thể viết đầy đủ `QtCharts::` thay vì dùng macro trong header.
- Kế thừa `QChartView`: `TrendView` là một widget, đặt thẳng vào layout.
- `m_clock` là `QElapsedTimer`, đồng hồ đơn điệu; `m_samples` lưu x theo giây kể từ lúc tạo widget.
:::

```cpp [trendview.cpp]
#include "trendview.h"

#include <QGraphicsLayout>
#include <QLineSeries>
#include <QValueAxis>

TrendView::TrendView(QWidget *parent)
    : QChartView(new QChart, parent)
    , m_series(new QLineSeries)
    , m_limitSeries(new QLineSeries)
    , m_axisX(new QValueAxis)
    , m_axisY(new QValueAxis)
{
    QChart *c = chart();

    // 1. Bỏ phần trang trí: legend, nền bo góc, lề rộng
    c->legend()->hide();
    c->setBackgroundRoundness(0);
    c->setMargins(QMargins(0, 4, 6, 0));
    c->layout()->setContentsMargins(0, 0, 0, 0);

    // 2. Hai trục cố định, chữ nhỏ cho màn hình 240 px
    QFont labelFont = font();
    labelFont.setPixelSize(10);

    m_axisX->setRange(-WindowSec, 0);
    m_axisX->setTickCount(4);
    m_axisX->setLabelFormat("%d s");
    m_axisX->setLabelsFont(labelFont);

    m_axisY->setLabelFormat("%d");
    m_axisY->setTickCount(6);
    m_axisY->setLabelsFont(labelFont);

    c->addAxis(m_axisX, Qt::AlignBottom);
    c->addAxis(m_axisY, Qt::AlignLeft);

    // 3. Series dữ liệu và đường ngưỡng
    m_series->setPen(QPen(QColor(45, 108, 223), 2));
    m_limitSeries->setPen(QPen(QColor(224, 32, 32), 1, Qt::DashLine));

    for (QLineSeries *s : {m_series, m_limitSeries}) {
        c->addSeries(s);
        s->attachAxis(m_axisX);
        s->attachAxis(m_axisY);
    }

    // 4. Khung nhìn: không khử răng cưa, không viền
    setRenderHint(QPainter::Antialiasing, false);
    setFrameShape(QFrame::NoFrame);

    m_clock.start();
}

void TrendView::setRange(double min, double max)
{
    m_axisY->setRange(min, max);
}

void TrendView::setLimit(double limit)
{
    // Trục X cố định nên đường ngưỡng chỉ cần đặt một lần
    m_limitSeries->replace(QVector<QPointF>{QPointF(-WindowSec, limit), QPointF(0, limit)});
}

void TrendView::addSample(double value)
{
    const double now = m_clock.elapsed() / 1000.0;

    // Thêm mẫu mới, bỏ các mẫu đã ra khỏi cửa sổ
    m_samples.append(QPointF(now, value));
    while (!m_samples.isEmpty() && m_samples.first().x() < now - WindowSec)
        m_samples.removeFirst();

    // Đổi sang "bao nhiêu giây trước" rồi thay toàn bộ điểm trong một lần
    QVector<QPointF> points;
    points.reserve(m_samples.size());
    for (const QPointF &s : qAsConst(m_samples))
        points.append(QPointF(s.x() - now, s.y()));
    m_series->replace(points);
}
```
::: explain [Giải thích chi tiết]
**Constructor** đi theo các mục của bài:
- Bước 1: ẩn legend, bỏ bo góc, đưa `margins()` và lề layout về gần 0. Chừa 4 px phía trên và 6 px bên phải để nhãn trên cùng và nhãn "0 s" ở mép phải không bị cắt.
- Bước 2: hai trục `QValueAxis`. Trục X cố định từ -60 đến 0 với định dạng `"%d s"`; `setLabelFormat()` dùng cú pháp kiểu `printf`, chữ sau `%d` được giữ nguyên. Font nhãn 10 px để nhãn không bị rút gọn trên màn hình hẹp.
- Bước 3: đường dữ liệu xanh dày 2 px, đường ngưỡng đỏ nét đứt. Mỗi series phải `addSeries()` trước rồi mới `attachAxis()`.
- Bước 4: khung nhìn không khử răng cưa, không viền.

**`setLimit()`**: trục X không bao giờ đổi, nên đường ngưỡng chỉ là hai điểm cố định ở hai đầu trục, đặt một lần.

**`addSample()`**:
- `m_clock.elapsed() / 1000.0`: số giây từ lúc tạo widget, không bị ảnh hưởng khi giờ hệ thống bị chỉnh.
- Bỏ mẫu cũ khỏi đầu vector bằng `removeFirst()`. Với 120 điểm, chép dịch cả vector rất rẻ; nếu cửa sổ dài hàng nghìn điểm thì dùng bộ đệm vòng.
- Mỗi lần cập nhật dựng một vector mới với x = thời điểm của mẫu trừ thời điểm hiện tại, rồi `replace()` một lần. Đồ thị "trôi" sang trái mà trục không đổi.
- `qAsConst(m_samples)`: duyệt vector như hằng để vòng `for` không vô tình làm Qt tách bản sao của dữ liệu dùng chung ([Bài 6](../06-data-types/README.md)).
:::

```cpp [main.cpp]
#include <QApplication>
#include <QLabel>
#include <QRandomGenerator>
#include <QTimer>
#include <QVBoxLayout>

#include "trendview.h"

int main(int argc, char *argv[])
{
    QApplication app(argc, argv);

    QWidget window;
    auto *valueLabel = new QLabel;
    QFont valueFont = valueLabel->font();
    valueFont.setPixelSize(16);
    valueFont.setBold(true);
    valueLabel->setFont(valueFont);

    auto *trend = new TrendView;
    trend->setRange(15, 40);
    const double limit = 30.0;
    trend->setLimit(limit);

    auto *layout = new QVBoxLayout(&window);
    layout->setContentsMargins(4, 4, 4, 4);
    layout->setSpacing(4);
    layout->addWidget(valueLabel);
    layout->addWidget(trend, 1);

    // Cảm biến giả lập: 2 mẫu mỗi giây, dao động quanh giá trị trước
    double value = 26.0;
    auto *timer = new QTimer(&window);
    QObject::connect(timer, &QTimer::timeout, [&]() {
        value += (QRandomGenerator::global()->generateDouble() - 0.48) * 1.2;
        value = qBound(16.0, value, 39.0);
        trend->addSample(value);

        const bool alarm = value > limit;
        valueLabel->setText(QString("Temperature  %1 °C").arg(value, 0, 'f', 1));
        valueLabel->setStyleSheet(alarm ? "color: #e02020;" : "");
    });
    timer->start(500);

    if (QGuiApplication::platformName() == "linuxfb") {
        window.setWindowFlags(Qt::FramelessWindowHint);
        window.showFullScreen();
    } else {
        window.setFixedSize(240, 320);
        window.show();
    }

    return app.exec();
}
```
::: explain [Giải thích chi tiết]
- `layout->addWidget(trend, 1)`: đồ thị nhận toàn bộ chỗ còn lại dưới nhãn giá trị.
- Timer 500 ms giả lập cảm biến: giá trị đi ngẫu nhiên quanh giá trị trước, `qBound()` giữ trong khoảng đọc được. Trên thiết bị thật, nối signal của lớp đọc cảm biến vào `TrendView::addSample()`.
- Lambda bắt mọi thứ theo tham chiếu (`[&]`): `value`, `trend`, `valueLabel` là biến cục bộ của `main()`, sống cho tới khi `app.exec()` trả về, nên tham chiếu luôn hợp lệ khi timer chạy.
- Nhãn đổi màu bằng `setStyleSheet()` cho gọn. Với nhãn cập nhật 2 lần mỗi giây, cách rẻ hơn là chỉ đổi khi trạng thái cảnh báo thay đổi, như ở [Bài 12](../12-style-sheets/README.md#doi-giao-dien-theo-trang-thai).
:::
::::

### Build và chạy

Trên Ubuntu, cài thêm module Charts:

```bash
sudo apt install libqt5charts5-dev
cd example
cmake -S . -B build
cmake --build build
./build/trend-chart
```

Sau khoảng một phút, đường dữ liệu phủ kín chiều ngang và bắt đầu trôi sang trái; lúc giá trị vượt 30 °C, nhãn phía trên chuyển đỏ.

### Chạy trên board

Board cần thư viện Qt Charts:
- Debian trên board: `sudo apt install libqt5charts5`.
- Qt tự build như [Bài 17](../17-cross-compile-setup/README.md): build thêm module `qtcharts` bằng `qmake` của Qt đó, giống các module khác (`qmake ../qtcharts && make && make install`), rồi chép thư viện lên board cùng với Qt.

```bash
./trend-chart -platform linuxfb:fb=/dev/fb1
```

Theo dõi CPU bằng `top` trong lúc đồ thị chạy. Với 120 điểm và 2 lần cập nhật mỗi giây, phần vẽ đồ thị chỉ là một phần nhỏ thời gian CPU; nếu tăng cửa sổ lên vài nghìn điểm mà không giảm điểm, mức CPU tăng rõ theo số điểm.

## Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| `QChart` / `QLineSeries` was not declared | Class nằm trong namespace `QtCharts` | `QT_CHARTS_USE_NAMESPACE` sau include, hoặc viết `QtCharts::QChart` |
| Link lỗi `undefined reference to QtCharts::...` | Thiếu `Qt5::Charts` trong `target_link_libraries`, hoặc chưa cài `libqt5charts5-dev` | Thêm component `Charts` và link `Qt5::Charts` |
| Đường không hiện, hoặc hiện sai thang | Series chưa `attachAxis()`, hoặc `attachAxis()` trước `addSeries()` | `addSeries()` rồi `attachAxis()` cho cả hai trục |
| Đồ thị chỉ chiếm một góc nhỏ của widget | Lề mặc định 20 + 9 px mỗi phía và legend | Ẩn legend, `setMargins()`, `layout()->setContentsMargins()` |
| Nhãn trục bị rút gọn thành "2..." | Không đủ chỗ cho nhãn với font mặc định | Font nhãn nhỏ hơn, ít vạch hơn (`setTickCount()`), định dạng ngắn hơn |
| Đường kẻ quay ngược hoặc nhảy cóc trên `QDateTimeAxis` | Giờ hệ thống bị chỉnh (NTP, người dùng đặt giờ) | Trục tương đối với `QElapsedTimer`, hoặc phát hiện đồng hồ nhảy và xử lý lịch sử |
| Chỉnh font, màu xong thì mọi thứ trở về như cũ | `setTheme()` gọi sau khi chỉnh | Gọi `setTheme()` trước mọi chỉnh sửa khác |
| CPU tăng dần theo thời gian chạy | Không bỏ điểm cũ, series lớn mãi | Giữ cửa sổ cố định, bỏ điểm cũ trước khi `replace()` |
| Giao diện khựng mỗi lần nạp dữ liệu lịch sử | `clear()` rồi `append()` từng điểm | `replace()` một lần với cả vector |
