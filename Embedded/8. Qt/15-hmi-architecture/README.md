Các bài trước dựng từng màn hình riêng lẻ: màn hình chính ở [Bài 7](../07-widgets-layout/README.md), màn hình giám sát ở [Bài 10](../10-model-view/README.md), danh sách thiết bị ở [Bài 14](../14-touch-input/README.md). Một HMI thật có hàng chục màn hình như vậy, cùng thanh chuyển tab, các trang cài đặt lồng nhau, những câu hỏi xác nhận trước khi dừng máy. Nếu mỗi màn hình tự quyết định chuyển sang đâu và tự đọc phần cứng, chương trình nhanh chóng thành một mớ con trỏ trỏ chéo nhau mà không ai dám sửa.

Bài này dựng bộ khung cho một app nhiều màn hình: một lớp duy nhất lo điều hướng, các trang chỉ hiển thị và phát signal, hộp xác nhận là lớp phủ thay cho cửa sổ `QDialog`, nút bấm tự vẽ cho ngón tay và toàn bộ logic nằm trong một thư viện riêng chạy được cả khi không có màn hình.

## Tổng quan

```
+---------------------------- AppShell -----------------------------+
| header:   [‹ Back]  Tiêu đề trang                                 |
|                                                                   |
| QStackedWidget                                                    |
|   OverviewPage | EventsPage | SettingsPage | NetworkPage | ...    |
|        |  signal: stopRequested()          |  signal: openRequested("network")
|        v                                   v                      |
|   AppShell quyết định: mở BottomSheet, pushPage(), popPage()...   |
|                                                                   |
| tab bar:  [Overview] [Events] [Settings]   (QButtonGroup)         |
|                                                                   |
| BottomSheet: lớp phủ, con của AppShell, không nằm trong layout    |
+-------------------------------------------------------------------+
          |  gọi slot, nối signal
          v
+------------------- hmicore (static lib, chỉ Qt Core) -------------+
|   MotorController            EventLog (QAbstractListModel)        |
+-------------------------------------------------------------------+
```

| Thành phần | Việc của nó | Không được làm |
| --- | --- | --- |
| `AppShell` | Tạo mọi trang, giữ `QStackedWidget`, tab bar, lịch sử để back, lớp phủ; nối signal của trang với lõi | Vẽ nội dung của trang |
| Trang (`OverviewPage`...) | Hiển thị dữ liệu, phát signal khi người dùng yêu cầu điều gì đó | Tự chuyển trang, tự mở hộp thoại, biết trang khác tồn tại |
| `BottomSheet` | Hỏi xác nhận, gọi lại hàm được truyền vào khi người dùng đồng ý | Biết câu hỏi dùng cho việc gì |
| `TouchButton` | Nút tự vẽ, vùng chạm phù hợp với ngón tay | Chứa logic của app |
| Lõi (`hmicore`) | Trạng thái và logic: motor, nhật ký | Include bất kỳ header nào của Qt Widgets |

Nguyên tắc chung đã gặp ở [Bài 8](../08-hmi-widgets/README.md#qstackedwidget): trang chỉ phát signal, lớp chứa `QStackedWidget` quyết định chuyển tới đâu. Bài này mở rộng nguyên tắc đó cho tab bar, trang con, lớp phủ và cả phần logic bên dưới.

## Khung ứng dụng

`AppShell` là widget gốc của cả app, chiếm toàn màn hình. Nó được chia làm ba phần xếp dọc: header, vùng trang, tab bar.

- **Mọi trang được tạo một lần** trong constructor rồi thêm vào `QStackedWidget`. Chuyển trang chỉ là ẩn trang cũ, hiện trang mới; không `new`/`delete` widget lúc chạy, không phân mảnh bộ nhớ trên thiết bị chạy nhiều tuần.
- **Tiêu đề của trang** lưu ngay trong trang bằng `setWindowTitle("Overview")`. Với widget con, `windowTitle` chỉ là một property, không hiện ở đâu cả; `AppShell` đọc nó để đặt lên header, không cần bảng tra riêng.
- **Mọi `connect` giữa trang và lõi nằm trong `AppShell`.** Muốn biết bấm nút STOP dẫn tới đâu, chỉ cần đọc một file.

```cpp
// Trang chỉ báo "người dùng muốn dừng"; AppShell quyết định phải hỏi lại trước
connect(overview, &OverviewPage::stopRequested, this, [this, motor]() {
    m_sheet->ask("Stop motor?", "The motor ramps down to 0 rpm.", "Stop", [motor]() { motor->stop(); });
});
```

## Tab bar

Tab bar là một hàng nút checkable trong `QButtonGroup`. Nhóm ở chế độ exclusive (mặc định), nên luôn chỉ đúng một tab được chọn, chạm lại tab đang chọn không bỏ chọn nó:

```cpp
for (int i = 0; i < names.size(); ++i) {
    auto *tab = new TouchButton(names.at(i));
    tab->setCheckable(true);
    tab->setFixedHeight(44);
    m_tabs->addButton(tab, i);          // id của nút = chỉ số tab
    tabBar->addWidget(tab);
}
connect(m_tabs, &QButtonGroup::idClicked, this, &AppShell::showTab);
```

`idClicked(int)` có từ Qt 5.15. Với Qt cũ hơn, dùng `buttonClicked(int)`, signal này bị overload nên phải viết `qOverload<int>(&QButtonGroup::buttonClicked)`.

Qt có sẵn `QTabWidget` gộp tab bar và các trang, nhưng tab của nó nằm phía trên, rộng theo chữ và được thiết kế cho chuột. Tự ghép từ nút và `QStackedWidget` cho toàn quyền về vị trí (dưới đáy, nơi ngón cái với tới), chiều cao 44 px và cách vẽ.

## Trang con và nút back

Settings có các trang con Network, About. Từ trang con phải quay lại được trang đã mở nó. `AppShell` giữ một danh sách các trang đã đi qua, dùng như ngăn xếp:

```cpp
void AppShell::pushPage(QWidget *page)
{
    m_history.append(m_stack->currentWidget());   // nhớ trang hiện tại
    m_stack->setCurrentWidget(page);
    updateHeader();
}

void AppShell::popPage()
{
    if (m_history.isEmpty())
        return;
    m_stack->setCurrentWidget(m_history.takeLast());
    updateHeader();
}

void AppShell::updateHeader()
{
    m_title->setText(m_stack->currentWidget()->windowTitle());
    m_back->setVisible(!m_history.isEmpty());     // trang gốc của tab: không có back
}
```

- Đổi tab thì xoá lịch sử: mỗi tab bắt đầu lại từ trang gốc của nó, back không bao giờ nhảy sang tab khác.
- Nút back chỉ hiện khi có chỗ để quay lại. Trên HMI không có nút back cứng như điện thoại, nên nút này phải luôn nằm cùng một chỗ trên header.
- Trang con không biết ai đã mở nó; cùng một `InfoPage` có thể được mở từ nhiều nơi.

## Bottom sheet thay cho QDialog

Trước khi dừng motor, app phải hỏi lại. Cách quen thuộc là `QMessageBox` hoặc một lớp kế thừa `QDialog` ([Bài 8](../08-hmi-widgets/README.md#qmessagebox-va-qdialog)). Trên HMI chạy `linuxfb`, cách đó có mấy điểm bất tiện:

| | `QDialog` | Lớp phủ (widget con) |
| --- | --- | --- |
| Bản chất | Cửa sổ top-level riêng | Widget con của `AppShell`, cùng một cửa sổ |
| Trên `linuxfb` | Không có window manager: không viền, không bóng, Qt tự đặt cửa sổ lên framebuffer | Vẽ như mọi widget khác |
| Làm mờ phần phía sau | Phải tự làm thêm | Một lệnh `fillRect` với màu bán trong suốt |
| Chặn chạm vào phía sau | Nhờ cơ chế modal | Lớp phủ che toàn màn hình nên nhận hết mọi lần chạm |
| Chờ kết quả | `exec()` chạy event loop lồng nhau | Gọi lại hàm khi người dùng chọn, không chặn gì |
| Giao diện | Theo style riêng của dialog, khó đồng bộ | Cùng QSS, cùng font với app |

`BottomSheet` là một widget con phủ kín `AppShell`:
- `paintEvent()` tô cả vùng bằng màu đen trong suốt 43%, phần app phía sau vẫn thấy mờ mờ.
- Một `QFrame` đặt sát đáy bằng `addStretch()` chứa tiêu đề, câu hỏi, hai nút.
- `ask()` nhận một `std::function<void()>`: việc cần làm khi người dùng đồng ý. `BottomSheet` không biết câu hỏi dùng cho việc gì, nên dùng lại được cho mọi câu hỏi xác nhận.
- Chạm vào vùng mờ ngoài khung coi như Cancel.

![BottomSheet hỏi xác nhận trước khi dừng motor](img/bottom-sheet.png)

Đây chính là kỹ thuật đặt toạ độ tuyệt đối cho lớp phủ ở [Bài 7](../07-widgets-layout/README.md#khi-nao-duoc-dat-toa-do-tuyet-doi): widget con không nằm trong layout, kích thước theo `rect()` của cha, gọi `raise()` để nằm trên cùng. Khác ở chỗ lớp phủ phải theo kích thước của cha, nên nó cài event filter lên cha và đặt lại kích thước mỗi khi cha nhận `QEvent::Resize`.

:::tip Hiệu ứng trượt lên
Có thể cho khung trượt từ dưới lên bằng `QPropertyAnimation` trên property `pos`. Trên BBB, mỗi khung hình của hiệu ứng là một lần vẽ lại cả màn hình kèm lớp mờ, nên hiệu ứng 200 ms ở 30 fps tốn 6 lần vẽ toàn màn hình. Nếu thấy giật, hiện ngay không hiệu ứng là lựa chọn an toàn; người dùng HMI cần phản hồi nhanh hơn là đẹp.
:::

## Custom button với QAbstractButton

Ở [Bài 11](../11-custom-widgets/README.md), widget tự vẽ kế thừa `QWidget` và tự làm mọi thứ. Với nút bấm, tự xử lý nhấn, thả, kéo ra ngoài rồi thả, phím tắt, checkable... rất dễ sai. `QAbstractButton` là lớp cha của `QPushButton`, `QCheckBox`, `QRadioButton`; nó đã làm hết phần hành vi, chỉ chừa lại phần vẽ:

| `QAbstractButton` có sẵn | Lớp con phải làm |
| --- | --- |
| Signal `clicked()`, `pressed()`, `released()`, `toggled()` | `paintEvent()`: vẽ theo `isDown()`, `isChecked()`, `isEnabled()` |
| `setCheckable()`, dùng được trong `QButtonGroup` | `sizeHint()`: kích thước mong muốn |
| Nhấn rồi kéo ra ngoài thì nhả, thả ở ngoài không phát `clicked()` | `hitButton()` (tuỳ chọn): điểm nào được tính là trong nút |
| `setAutoRepeat()`, `setShortcut()` | |

`TouchButton` trong ví dụ vẽ hai dạng: chữ nhật cho tab bar, tròn cho nút START/STOP. Màu nhấn (`accent`) đặt từ ngoài:

![TouchButton ở các trạng thái](img/touchbutton-states.png)

**`hitButton()`** quyết định một lần nhấn có thuộc về nút không. Mặc định, toàn bộ hình chữ nhật của widget là vùng chạm. `TouchButton` dùng điều này theo hai cách:

- **Nút chữ nhật** vẽ lùi vào 3 px (`Gap`) để các tab trông tách rời nhau, nhưng không ghi đè `hitButton()`, nên khe 3 px đó vẫn tính là chạm vào nút. Ngón tay chạm trúng khe giữa hai tab vẫn chọn được một tab, không rơi vào khoảng trống.
- **Nút tròn** nằm trong một widget vuông. Bốn góc vuông ngoài hình tròn không phải là nút, nên `hitButton()` chỉ nhận điểm nằm trong vòng tròn, nới thêm 8 px (`RoundTolerance`) để dễ chạm hơn hình vẽ một chút.

![Vùng vẽ và vùng nhận chạm của TouchButton](img/hitbutton.png)

```cpp
bool TouchButton::hitButton(const QPoint &pos) const
{
    if (m_shape == Shape::Rect)
        return QAbstractButton::hitButton(pos);   // cả widget

    const QRectF circle = visualRect();
    const QPointF d = QPointF(pos) - circle.center();
    const qreal r = circle.width() / 2 + RoundTolerance;
    return d.x() * d.x() + d.y() * d.y() <= r * r;
}
```

`hitButton()` được gọi cả lúc nhấn lẫn lúc di chuyển: ngón tay trượt ra ngoài vòng tròn thì nút nhả ra (`isDown()` thành `false`), thả ở ngoài thì không có `clicked()`. Vùng chạm chỉ thu nhỏ được trong phạm vi widget, không mở rộng ra ngoài được, vì sự kiện ngoài widget không bao giờ tới nó; muốn vùng chạm lớn hơn hình vẽ thì làm widget lớn hơn rồi vẽ nhỏ lại, như cả hai dạng nút ở trên.

## Tách lõi ra static lib

Logic của app (motor chạy hay dừng, tốc độ, nhật ký) không liên quan gì tới nút bấm hay màu sắc. Đặt nó trong một static lib riêng, chỉ link với Qt Core:

```
example/
+-- core/     -> hmicore (static lib): MotorController, EventLog. Chỉ Qt5::Core
+-- ui/       -> các trang, TouchButton, BottomSheet, AppShell. Qt5::Widgets
+-- tests/    -> test cho hmicore, chạy không cần màn hình
+-- main.cpp
```

```cmake
add_library(hmicore STATIC core/eventlog.cpp core/motorcontroller.cpp ...)
target_include_directories(hmicore PUBLIC core)
target_link_libraries(hmicore PUBLIC Qt5::Core)

target_link_libraries(hmi-app PRIVATE hmicore Qt5::Widgets)
target_link_libraries(tst_motorcontroller PRIVATE hmicore Qt5::Test)
```

| Lợi ích | Vì sao |
| --- | --- |
| Lõi không thể vô tình phụ thuộc giao diện | `hmicore` không link `Qt5::Widgets`, nên `#include <QWidget>` trong lõi báo lỗi biên dịch ngay |
| Test chạy trên máy tính, trong CI | Test chỉ link lõi và Qt Test, không cần màn hình, như ở [Bài 24](../24-qt-test/README.md) |
| Test kiểm tra đúng code chạy trên board | App và test link cùng một thư viện, không có bản sao |
| Đổi giao diện không đụng tới logic | Sau này chuyển sang QML ([Bài 22](../22-cpp-qml-integration/README.md)), lõi giữ nguyên |

`target_include_directories(hmicore PUBLIC core)` và `target_link_libraries(hmicore PUBLIC Qt5::Core)` dùng `PUBLIC`: mọi target link `hmicore` tự nhận thư mục header và Qt Core, không phải khai báo lại.

:::note Resource trong static lib
Nếu static lib chứa file `.qrc` (icon, QSS, bản dịch), linker có thể bỏ phần resource vì không có code nào gọi tới nó; khi đó phải gọi `Q_INIT_RESOURCE()` trong app. Bài về đa ngôn ngữ và resource sẽ nói kỹ trường hợp này.
:::

## Ví dụ

App điều khiển một motor giả lập, gồm 3 tab:
- **Overview**: tốc độ, trạng thái, nút tròn START/STOP. Bấm START chạy ngay; bấm STOP hiện bottom sheet hỏi lại. Tốc độ tăng giảm 50 rpm mỗi 100 ms tới 1450 rpm.
- **Events**: nhật ký các lần chạy và dừng, mới nhất ở trên, kéo để cuộn.
- **Settings**: hai mục Network và About, mỗi mục mở một trang con có nút back.

Trang Overview khi motor đang chạy, và trang con Network mở từ Settings, có nút back trên header. Bottom sheet khi bấm STOP đã có ở mục [Bottom sheet thay cho QDialog](#bottom-sheet-thay-cho-qdialog).

![Trang Overview khi motor đang chạy](img/overview.png)

![Trang con Network có nút back](img/subpage.png)

```
example/
+-- CMakeLists.txt
+-- core/
|   +-- eventlog.h, eventlog.cpp
|   +-- motorcontroller.h, motorcontroller.cpp
+-- ui/
|   +-- touchbutton.h, touchbutton.cpp
|   +-- bottomsheet.h, bottomsheet.cpp
|   +-- pages.h, pages.cpp
|   +-- appshell.h, appshell.cpp
+-- tests/
|   +-- tst_motorcontroller.cpp
+-- main.cpp
```

:::: code-group
```cmake [CMakeLists.txt]
cmake_minimum_required(VERSION 3.16)
project(hmi-app VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)

option(HMI_BUILD_TESTS "Build unit tests for hmicore" ON)

find_package(Qt5 REQUIRED COMPONENTS Widgets)

# Lõi: dữ liệu và logic, chỉ phụ thuộc Qt Core
add_library(hmicore STATIC
    core/eventlog.h
    core/eventlog.cpp
    core/motorcontroller.h
    core/motorcontroller.cpp
)
target_include_directories(hmicore PUBLIC core)
target_link_libraries(hmicore PUBLIC Qt5::Core)

# Giao diện: các trang, widget tự viết, khung ứng dụng
add_executable(hmi-app
    ui/touchbutton.h
    ui/touchbutton.cpp
    ui/bottomsheet.h
    ui/bottomsheet.cpp
    ui/pages.h
    ui/pages.cpp
    ui/appshell.h
    ui/appshell.cpp
    main.cpp
)
target_include_directories(hmi-app PRIVATE ui)
target_link_libraries(hmi-app PRIVATE hmicore Qt5::Widgets)
install(TARGETS hmi-app RUNTIME DESTINATION bin)

# Test cho lõi: chạy được trên máy tính, không cần màn hình
if(HMI_BUILD_TESTS)
    find_package(Qt5 REQUIRED COMPONENTS Test)
    enable_testing()
    add_executable(tst_motorcontroller tests/tst_motorcontroller.cpp)
    target_link_libraries(tst_motorcontroller PRIVATE hmicore Qt5::Test)
    add_test(NAME tst_motorcontroller COMMAND tst_motorcontroller)
endif()
```
::: explain [Giải thích chi tiết]
- `option(HMI_BUILD_TESTS ...)`: bật mặc định trên máy tính. Khi cross-compile cho board mà sysroot không có Qt Test, tắt bằng `-DHMI_BUILD_TESTS=OFF`.
- `find_package(Qt5 ... Widgets)` kéo theo Qt Core và Qt Gui. Qt Test chỉ tìm khi bật test.
- `hmicore` link `PUBLIC Qt5::Core`, app link thêm `Qt5::Widgets`, test link thêm `Qt5::Test`. Lõi không bao giờ thấy header của Widgets.
- `CMAKE_AUTOMOC ON` áp dụng cho cả static lib: `MotorController`, `EventLog` có `Q_OBJECT` nên cần moc.
:::

```cpp [core/eventlog.h]
#ifndef EVENTLOG_H
#define EVENTLOG_H

#include <QAbstractListModel>
#include <QTime>
#include <QVector>

// Nhật ký sự kiện: mới nhất ở trên, giữ tối đa MaxEvents mục
class EventLog : public QAbstractListModel
{
    Q_OBJECT

public:
    static constexpr int MaxEvents = 50;

    explicit EventLog(QObject *parent = nullptr);

    int rowCount(const QModelIndex &parent = QModelIndex()) const override;
    QVariant data(const QModelIndex &index, int role = Qt::DisplayRole) const override;

    void addEvent(const QString &text);

private:
    struct Event
    {
        QTime time;
        QString text;
    };
    QVector<Event> m_items;
};

#endif // EVENTLOG_H
```
::: explain [Giải thích chi tiết]
- Cùng mẫu với `AlarmModel` của [Bài 10](../10-model-view/README.md): list model, mới nhất ở đầu, giới hạn số mục để bộ nhớ không tăng mãi.
- `QAbstractListModel` nằm trong Qt Core, nên model là một phần của lõi; view (`QListView`) mới thuộc giao diện.
:::

```cpp [core/eventlog.cpp]
#include "eventlog.h"

EventLog::EventLog(QObject *parent)
    : QAbstractListModel(parent)
{
}

int EventLog::rowCount(const QModelIndex &parent) const
{
    return parent.isValid() ? 0 : m_items.size();
}

QVariant EventLog::data(const QModelIndex &index, int role) const
{
    if (!index.isValid() || index.row() >= m_items.size() || role != Qt::DisplayRole)
        return QVariant();

    const Event &e = m_items.at(index.row());
    return e.time.toString("HH:mm:ss") + "  " + e.text;
}

void EventLog::addEvent(const QString &text)
{
    beginInsertRows(QModelIndex(), 0, 0);
    m_items.prepend({QTime::currentTime(), text});
    endInsertRows();

    if (m_items.size() > MaxEvents) {
        const int last = m_items.size() - 1;
        beginRemoveRows(QModelIndex(), last, last);
        m_items.removeLast();
        endRemoveRows();
    }
}
```
::: explain [Giải thích chi tiết]
- `beginInsertRows(QModelIndex(), 0, 0)`: báo trước cho view sẽ chèn một hàng ở đầu.
- Vượt `MaxEvents` thì bỏ mục cũ nhất bằng cặp `beginRemoveRows`/`endRemoveRows`.
:::

```cpp [core/motorcontroller.h]
#ifndef MOTORCONTROLLER_H
#define MOTORCONTROLLER_H

#include <QObject>
#include <QTimer>

class EventLog;

// Motor giả lập: start()/stop() đổi trạng thái, tốc độ tăng giảm dần mỗi 100 ms
class MotorController : public QObject
{
    Q_OBJECT
    Q_PROPERTY(bool running READ isRunning NOTIFY runningChanged)
    Q_PROPERTY(int speed READ speed NOTIFY speedChanged)

public:
    static constexpr int RatedSpeed = 1450;   // rpm
    static constexpr int RampStep = 50;       // rpm mỗi bước

    explicit MotorController(EventLog *log, QObject *parent = nullptr);

    bool isRunning() const { return m_running; }
    int speed() const { return m_speed; }

public slots:
    void start();
    void stop();

signals:
    void runningChanged(bool running);
    void speedChanged(int speed);

private:
    void rampStep();

    EventLog *m_log;
    QTimer m_ramp;
    bool m_running = false;
    int m_speed = 0;
};

#endif // MOTORCONTROLLER_H
```
::: explain [Giải thích chi tiết]
- Hai `Q_PROPERTY` có `NOTIFY`: giao diện Widgets nối thẳng vào signal; nếu sau này dùng QML, binding cũng tự cập nhật.
- `QTimer m_ramp` là biến thành viên, không phải con trỏ: sống và chết cùng `MotorController`.
- `MotorController` nhận `EventLog *` để ghi nhật ký. Cả hai cùng nằm trong lõi, nên lõi tự đủ để test.
:::

```cpp [core/motorcontroller.cpp]
#include "motorcontroller.h"
#include "eventlog.h"

MotorController::MotorController(EventLog *log, QObject *parent)
    : QObject(parent)
    , m_log(log)
{
    m_ramp.setInterval(100);
    connect(&m_ramp, &QTimer::timeout, this, &MotorController::rampStep);
}

void MotorController::start()
{
    if (m_running) return;
    m_running = true;
    m_log->addEvent("Motor started");
    emit runningChanged(true);
    m_ramp.start();
}

void MotorController::stop()
{
    if (!m_running) return;
    m_running = false;
    m_log->addEvent("Motor stopped by operator");
    emit runningChanged(false);
    m_ramp.start();
}

void MotorController::rampStep()
{
    const int target = m_running ? RatedSpeed : 0;
    if (m_speed < target)
        m_speed = qMin(m_speed + RampStep, target);
    else if (m_speed > target)
        m_speed = qMax(m_speed - RampStep, target);

    emit speedChanged(m_speed);
    if (m_speed == target)
        m_ramp.stop();
}
```
::: explain [Giải thích chi tiết]
- `start()`/`stop()` bỏ qua khi trạng thái không đổi: gọi `start()` hai lần chỉ phát `runningChanged` một lần, nhật ký chỉ có một dòng.
- `rampStep()` đi một bước về phía tốc độ đích (1450 khi chạy, 0 khi dừng) và tự dừng timer khi tới nơi. Timer chỉ chạy lúc đang tăng giảm tốc, lúc ổn định không tốn CPU.
- Với motor thật, chỗ này là nơi gửi lệnh xuống biến tần qua Modbus hay CAN; phần giao diện không phải sửa gì.
:::

```cpp [tests/tst_motorcontroller.cpp]
#include <QSignalSpy>
#include <QtTest>

#include "eventlog.h"
#include "motorcontroller.h"

class TstMotorController : public QObject
{
    Q_OBJECT

private slots:
    void startsStopped()
    {
        EventLog log;
        MotorController motor(&log);
        QVERIFY(!motor.isRunning());
        QCOMPARE(motor.speed(), 0);
    }

    void startTwiceEmitsOnce()
    {
        EventLog log;
        MotorController motor(&log);
        QSignalSpy spy(&motor, &MotorController::runningChanged);

        motor.start();
        motor.start();
        QCOMPARE(spy.count(), 1);
        QCOMPARE(spy.at(0).at(0).toBool(), true);
        QCOMPARE(log.rowCount(), 1);
    }

    void rampsUpAndDown()
    {
        EventLog log;
        MotorController motor(&log);

        motor.start();
        QTRY_COMPARE_WITH_TIMEOUT(motor.speed(), int(MotorController::RatedSpeed), 5000);

        motor.stop();
        QVERIFY(!motor.isRunning());
        QTRY_COMPARE_WITH_TIMEOUT(motor.speed(), 0, 5000);
        QCOMPARE(log.rowCount(), 2);
    }
};

QTEST_GUILESS_MAIN(TstMotorController)
#include "tst_motorcontroller.moc"
```
::: explain [Giải thích chi tiết]
- `QTEST_GUILESS_MAIN`: test chỉ dùng Qt Core, không tạo `QApplication`, chạy được trên máy không có màn hình.
- `QTRY_COMPARE_WITH_TIMEOUT`: chạy event loop cho tới khi điều kiện đúng hoặc hết 5 giây, nhờ đó `QTimer` của `MotorController` vẫn hoạt động trong lúc chờ ([Bài 24](../24-qt-test/README.md#test-bat-dong-bo)).
- `int(MotorController::RatedSpeed)`: ép hằng `static constexpr` thành giá trị `int` tạm thời để `QCOMPARE` so sánh hai `int`.
:::

```cpp [ui/touchbutton.h]
#ifndef TOUCHBUTTON_H
#define TOUCHBUTTON_H

#include <QAbstractButton>

// Nút tự vẽ cho màn hình cảm ứng: hình chữ nhật hoặc hình tròn, một màu nhấn
class TouchButton : public QAbstractButton
{
    Q_OBJECT

public:
    enum class Shape { Rect, Round };

    static constexpr int Gap = 3;             // khe giữa các nút chữ nhật, vẫn tính là vùng chạm
    static constexpr int RoundTolerance = 8;  // nút tròn nhận chạm rộng hơn hình vẽ 8 px

    explicit TouchButton(const QString &text, QWidget *parent = nullptr);

    Shape shape() const { return m_shape; }
    void setShape(Shape shape);
    void setAccent(const QColor &color);

    QRectF visualRect() const;
    QSize sizeHint() const override;

protected:
    void paintEvent(QPaintEvent *event) override;
    bool hitButton(const QPoint &pos) const override;

private:
    Shape m_shape = Shape::Rect;
    QColor m_accent = QColor(45, 108, 223);
};

#endif // TOUCHBUTTON_H
```
::: explain [Giải thích chi tiết]
- Kế thừa `QAbstractButton`: `clicked`, checkable, `QButtonGroup`... có sẵn. `paintEvent()` là hàm thuần ảo của `QAbstractButton` nên bắt buộc phải viết.
- `visualRect()` là public để code bên ngoài (ví dụ chương trình vẽ ảnh minh hoạ) biết hình được vẽ ở đâu.
- `Gap` và `RoundTolerance` là hằng `static constexpr`: thấy ngay trong header khoảng cách nào đang được dùng.
:::

```cpp [ui/touchbutton.cpp]
#include "touchbutton.h"

#include <QPainter>

TouchButton::TouchButton(const QString &text, QWidget *parent)
    : QAbstractButton(parent)
{
    setText(text);
}

void TouchButton::setShape(Shape shape)
{
    m_shape = shape;
    updateGeometry();
    update();
}

void TouchButton::setAccent(const QColor &color)
{
    m_accent = color;
    update();
}

QSize TouchButton::sizeHint() const
{
    return m_shape == Shape::Round ? QSize(120, 120) : QSize(72, 44);
}

QRectF TouchButton::visualRect() const
{
    if (m_shape == Shape::Round) {
        const qreal side = qMin(width(), height()) - 2 * RoundTolerance;
        return QRectF((width() - side) / 2, (height() - side) / 2, side, side);
    }
    return QRectF(rect()).adjusted(Gap, Gap, -Gap, -Gap);
}

bool TouchButton::hitButton(const QPoint &pos) const
{
    // Nút chữ nhật: cả widget, kể cả khe Gap quanh hình vẽ (hành vi mặc định)
    if (m_shape == Shape::Rect)
        return QAbstractButton::hitButton(pos);

    // Nút tròn: chỉ trong hình tròn, nới thêm RoundTolerance; bốn góc vuông không tính
    const QRectF circle = visualRect();
    const QPointF d = QPointF(pos) - circle.center();
    const qreal r = circle.width() / 2 + RoundTolerance;
    return d.x() * d.x() + d.y() * d.y() <= r * r;
}

void TouchButton::paintEvent(QPaintEvent *)
{
    QPainter painter(this);
    painter.setRenderHint(QPainter::Antialiasing);

    QColor fill, border, textColor;
    if (!isEnabled()) {
        fill = QColor(235, 235, 235);
        border = QColor(190, 190, 190);
        textColor = QColor(160, 160, 160);
    } else if (isDown()) {
        fill = m_accent.darker(130);
        border = fill;
        textColor = Qt::white;
    } else if (isChecked()) {
        fill = m_accent;
        border = m_accent;
        textColor = Qt::white;
    } else {
        fill = QColor(250, 250, 250);
        border = m_accent;
        textColor = m_accent;
    }

    const QRectF r = visualRect().adjusted(1, 1, -1, -1);   // viền 2 px nằm trọn trong visualRect
    painter.setPen(QPen(border, 2));
    painter.setBrush(fill);
    if (m_shape == Shape::Round)
        painter.drawEllipse(r);
    else
        painter.drawRoundedRect(r, 6, 6);

    QFont f = font();
    f.setBold(true);
    f.setPixelSize(m_shape == Shape::Round ? 18 : 13);
    painter.setFont(f);
    painter.setPen(textColor);
    painter.drawText(r, Qt::AlignCenter, text());
}
```
::: explain [Giải thích chi tiết]
- `setShape()` gọi `updateGeometry()` vì `sizeHint()` đổi theo dạng nút; layout cần biết để cấp lại chỗ.
- `visualRect()` của nút tròn chừa `RoundTolerance` mỗi phía, để vùng chạm nới thêm vẫn nằm trong widget.
- `paintEvent()` chọn màu theo thứ tự ưu tiên: bị vô hiệu hoá, đang nhấn, đang chọn, bình thường. Đang nhấn dùng `m_accent.darker(130)`: phản hồi thị giác khi chạm, việc quan trọng nhất của một nút trên màn hình cảm ứng.
- Viền dày 2 px được vẽ trong `visualRect().adjusted(1, 1, -1, -1)` để không bị cắt, cùng lý do với `Battery` ở [Bài 11](../11-custom-widgets/README.md#tinh-hinh-hoc).
:::

```cpp [ui/bottomsheet.h]
#ifndef BOTTOMSHEET_H
#define BOTTOMSHEET_H

#include <QWidget>
#include <functional>

class QFrame;
class QLabel;
class QPushButton;

// Lớp phủ toàn màn hình: nền mờ + khung xác nhận trượt từ dưới lên, thay cho QDialog
class BottomSheet : public QWidget
{
    Q_OBJECT

public:
    explicit BottomSheet(QWidget *host);

    void ask(const QString &title, const QString &text, const QString &confirmText,
             std::function<void()> onConfirm);
    void dismiss();

protected:
    void paintEvent(QPaintEvent *event) override;
    void mousePressEvent(QMouseEvent *event) override;
    bool eventFilter(QObject *watched, QEvent *event) override;

private:
    QFrame *m_panel;
    QLabel *m_title;
    QLabel *m_text;
    QPushButton *m_confirm;
    std::function<void()> m_onConfirm;
};

#endif // BOTTOMSHEET_H
```
::: explain [Giải thích chi tiết]
- Constructor nhận `host`: widget sẽ bị phủ. `BottomSheet` là con của `host` nên được xoá cùng nó.
- `std::function<void()>`: nhận lambda, con trỏ hàm hay slot đều được, không cần khai báo signal riêng cho từng câu hỏi.
:::

```cpp [ui/bottomsheet.cpp]
#include "bottomsheet.h"

#include <QEvent>
#include <QFrame>
#include <QHBoxLayout>
#include <QLabel>
#include <QMouseEvent>
#include <QPainter>
#include <QPushButton>
#include <QVBoxLayout>

BottomSheet::BottomSheet(QWidget *host)
    : QWidget(host)
    , m_panel(new QFrame)
    , m_title(new QLabel)
    , m_text(new QLabel)
    , m_confirm(new QPushButton)
{
    m_panel->setObjectName("sheetPanel");

    QFont titleFont = m_title->font();
    titleFont.setPixelSize(16);
    titleFont.setBold(true);
    m_title->setFont(titleFont);
    m_text->setWordWrap(true);

    auto *cancel = new QPushButton("Cancel");
    cancel->setObjectName("sheetButton");
    m_confirm->setObjectName("sheetButton");

    auto *buttons = new QHBoxLayout;
    buttons->addWidget(cancel);
    buttons->addWidget(m_confirm);

    auto *panelLayout = new QVBoxLayout(m_panel);
    panelLayout->setContentsMargins(12, 12, 12, 12);
    panelLayout->setSpacing(8);
    panelLayout->addWidget(m_title);
    panelLayout->addWidget(m_text);
    panelLayout->addLayout(buttons);

    // Khung nằm sát đáy, phần trên là nền mờ
    auto *layout = new QVBoxLayout(this);
    layout->setContentsMargins(0, 0, 0, 0);
    layout->addStretch();
    layout->addWidget(m_panel);

    connect(cancel, &QPushButton::clicked, this, &BottomSheet::dismiss);
    connect(m_confirm, &QPushButton::clicked, this, [this]() {
        auto onConfirm = std::move(m_onConfirm);
        dismiss();
        if (onConfirm)
            onConfirm();
    });

    host->installEventFilter(this);   // theo dõi kích thước của host
    hide();
}

void BottomSheet::ask(const QString &title, const QString &text, const QString &confirmText,
                      std::function<void()> onConfirm)
{
    m_title->setText(title);
    m_text->setText(text);
    m_confirm->setText(confirmText);
    m_onConfirm = std::move(onConfirm);

    setGeometry(parentWidget()->rect());   // phủ toàn bộ host
    raise();                               // nằm trên mọi widget con khác
    show();
}

void BottomSheet::dismiss()
{
    hide();
    m_onConfirm = nullptr;
}

void BottomSheet::paintEvent(QPaintEvent *)
{
    QPainter painter(this);
    painter.fillRect(rect(), QColor(0, 0, 0, 110));
}

void BottomSheet::mousePressEvent(QMouseEvent *event)
{
    // Chạm vào nền mờ ngoài khung: đóng, coi như Cancel
    if (!m_panel->geometry().contains(event->pos()))
        dismiss();
}

bool BottomSheet::eventFilter(QObject *watched, QEvent *event)
{
    if (watched == parentWidget() && event->type() == QEvent::Resize)
        setGeometry(parentWidget()->rect());
    return QWidget::eventFilter(watched, event);
}
```
::: explain [Giải thích chi tiết]
- `layout->addStretch()` rồi `addWidget(m_panel)`: khoảng co giãn đẩy khung xuống sát đáy.
- Nút xác nhận chuyển `m_onConfirm` ra biến tạm trước khi `dismiss()`, vì `dismiss()` xoá hàm đã lưu; gọi hàm sau cùng để nếu hàm đó lại mở một câu hỏi mới thì không bị đóng mất.
- `host->installEventFilter(this)` và `eventFilter()`: mỗi khi `host` đổi kích thước (ví dụ lúc `showFullScreen()`), lớp phủ đổi theo. Event filter trả về giá trị của `QWidget::eventFilter()`, tức không chặn sự kiện của `host`.
- `paintEvent()` chỉ tô một màu bán trong suốt. Widget con không bật `autoFillBackground`, nên Qt vẽ phần app phía dưới trước rồi mới vẽ lớp phủ lên.
- `mousePressEvent()` chỉ nhận được lần nhấn rơi vào vùng mờ hoặc nền của khung: nút Cancel và Stop là widget con, tự nhận lần nhấn của chúng.
:::

```cpp [ui/pages.h]
#ifndef PAGES_H
#define PAGES_H

#include <QPair>
#include <QVector>
#include <QWidget>

class EventLog;
class MotorController;
class QLabel;
class TouchButton;

// Các trang chỉ hiển thị và phát signal yêu cầu; việc chuyển trang do AppShell quyết định

class OverviewPage : public QWidget
{
    Q_OBJECT

public:
    explicit OverviewPage(MotorController *motor, QWidget *parent = nullptr);

signals:
    void startRequested();
    void stopRequested();

private:
    void updateState();

    MotorController *m_motor;
    QLabel *m_speed;
    QLabel *m_state;
    TouchButton *m_power;
};

class EventsPage : public QWidget
{
    Q_OBJECT

public:
    explicit EventsPage(EventLog *log, QWidget *parent = nullptr);
};

class SettingsPage : public QWidget
{
    Q_OBJECT

public:
    explicit SettingsPage(QWidget *parent = nullptr);

signals:
    void openRequested(const QString &key);
};

// Trang con dạng "nhãn: giá trị", dùng cho Network và About
class InfoPage : public QWidget
{
    Q_OBJECT

public:
    InfoPage(const QString &title, const QVector<QPair<QString, QString>> &rows,
             QWidget *parent = nullptr);
};

#endif // PAGES_H
```
::: explain [Giải thích chi tiết]
- Bốn trang trong cùng một file vì mỗi trang chỉ vài chục dòng. Khi một trang lớn lên, tách nó ra file riêng.
- Không trang nào có con trỏ tới trang khác hay tới `AppShell`. Trang giao tiếp với bên ngoài qua signal, và đọc dữ liệu từ lõi qua con trỏ được truyền vào.
- `InfoPage` nhận danh sách cặp nhãn/giá trị nên dùng chung cho Network và About.
:::

```cpp [ui/pages.cpp]
#include "pages.h"
#include "eventlog.h"
#include "motorcontroller.h"
#include "touchbutton.h"

#include <QFormLayout>
#include <QLabel>
#include <QListView>
#include <QPushButton>
#include <QScroller>
#include <QVBoxLayout>

OverviewPage::OverviewPage(MotorController *motor, QWidget *parent)
    : QWidget(parent)
    , m_motor(motor)
    , m_speed(new QLabel)
    , m_state(new QLabel)
    , m_power(new TouchButton(QString()))
{
    setWindowTitle("Overview");

    QFont speedFont = m_speed->font();
    speedFont.setPixelSize(30);
    speedFont.setBold(true);
    m_speed->setFont(speedFont);
    m_speed->setAlignment(Qt::AlignCenter);
    m_state->setAlignment(Qt::AlignCenter);

    m_power->setShape(TouchButton::Shape::Round);
    m_power->setFixedSize(120, 120);

    auto *layout = new QVBoxLayout(this);
    layout->addStretch();
    layout->addWidget(m_speed);
    layout->addWidget(m_state);
    layout->addSpacing(8);
    layout->addWidget(m_power, 0, Qt::AlignHCenter);
    layout->addStretch();

    // Trang không tự gọi motor->stop(): việc dừng cần xác nhận, do AppShell lo
    connect(m_power, &TouchButton::clicked, this, [this]() {
        if (m_motor->isRunning())
            emit stopRequested();
        else
            emit startRequested();
    });
    connect(motor, &MotorController::runningChanged, this, &OverviewPage::updateState);
    connect(motor, &MotorController::speedChanged, this, &OverviewPage::updateState);
    updateState();
}

void OverviewPage::updateState()
{
    const bool running = m_motor->isRunning();
    const QColor accent = running ? QColor(224, 32, 32) : QColor(46, 157, 79);

    m_speed->setText(QString("%1 rpm").arg(m_motor->speed()));
    m_state->setText(running ? "Running" : "Stopped");
    m_power->setText(running ? "STOP" : "START");
    m_power->setAccent(accent);
}

EventsPage::EventsPage(EventLog *log, QWidget *parent)
    : QWidget(parent)
{
    setWindowTitle("Events");

    auto *list = new QListView;
    list->setModel(log);
    list->setSelectionMode(QAbstractItemView::NoSelection);
    list->setFocusPolicy(Qt::NoFocus);
    list->setVerticalScrollMode(QAbstractItemView::ScrollPerPixel);
    QScroller::grabGesture(list->viewport(), QScroller::LeftMouseButtonGesture);

    auto *layout = new QVBoxLayout(this);
    layout->setContentsMargins(4, 4, 4, 4);
    layout->addWidget(list);
}

SettingsPage::SettingsPage(QWidget *parent)
    : QWidget(parent)
{
    setWindowTitle("Settings");

    auto *layout = new QVBoxLayout(this);
    layout->setContentsMargins(4, 4, 4, 4);
    layout->setSpacing(4);

    const QVector<QPair<QString, QString>> entries = {{"network", "Network"}, {"about", "About"}};
    for (const auto &entry : entries) {
        auto *row = new QPushButton(entry.second + "  ›");
        row->setObjectName("settingsRow");
        connect(row, &QPushButton::clicked, this, [this, key = entry.first]() {
            emit openRequested(key);
        });
        layout->addWidget(row);
    }
    layout->addStretch();
}

InfoPage::InfoPage(const QString &title, const QVector<QPair<QString, QString>> &rows,
                   QWidget *parent)
    : QWidget(parent)
{
    setWindowTitle(title);

    auto *form = new QFormLayout;
    form->setVerticalSpacing(10);
    for (const auto &row : rows)
        form->addRow(row.first + ":", new QLabel(row.second));

    auto *layout = new QVBoxLayout(this);
    layout->setContentsMargins(10, 10, 10, 10);
    layout->addLayout(form);
    layout->addStretch();
}
```
::: explain [Giải thích chi tiết]
**`OverviewPage`**:
- Nút tròn không gọi thẳng `motor->stop()`: trang không biết việc dừng cần xác nhận hay không. Nó chỉ phát `startRequested()` hoặc `stopRequested()`.
- `updateState()` được nối với cả `runningChanged` và `speedChanged`, nên chữ, màu và nhãn nút luôn khớp với trạng thái của lõi.

**`EventsPage`**: `QListView` dùng thẳng `EventLog` làm model, cuộn bằng `QScroller` như [Bài 14](../14-touch-input/README.md).

**`SettingsPage`**: mỗi mục là một `QPushButton`. Lambda bắt `key = entry.first` theo giá trị (init capture của C++14) để mỗi nút giữ khoá của riêng nó. `›` là ký tự "›".

**`InfoPage`**: `QFormLayout` xếp cặp nhãn/giá trị thành hai cột thẳng hàng.
:::

```cpp [ui/appshell.h]
#ifndef APPSHELL_H
#define APPSHELL_H

#include <QVector>
#include <QWidget>

class BottomSheet;
class EventLog;
class MotorController;
class QButtonGroup;
class QLabel;
class QPushButton;
class QStackedWidget;

// Khung ứng dụng: header + vùng trang + tab bar, và là nơi duy nhất quyết định chuyển trang
class AppShell : public QWidget
{
    Q_OBJECT

public:
    AppShell(MotorController *motor, EventLog *log, QWidget *parent = nullptr);

private:
    void showTab(int index);
    void pushPage(QWidget *page);
    void popPage();
    void updateHeader();

    QStackedWidget *m_stack;
    QLabel *m_title;
    QPushButton *m_back;
    QButtonGroup *m_tabs;
    BottomSheet *m_sheet;

    QVector<QWidget *> m_rootPages;    // trang gốc của từng tab
    QVector<QWidget *> m_history;      // các trang đã đi qua, để back
    QWidget *m_network;
    QWidget *m_about;
};

#endif // APPSHELL_H
```
::: explain [Giải thích chi tiết]
- `showTab()`, `pushPage()`, `popPage()` là private: chỉ `AppShell` điều hướng. Code bên ngoài muốn chuyển trang phải đi qua signal của trang.
- `m_rootPages` giữ trang gốc của từng tab theo chỉ số, khớp với id của nút trong `QButtonGroup`.
:::

```cpp [ui/appshell.cpp]
#include "appshell.h"
#include "bottomsheet.h"
#include "motorcontroller.h"
#include "pages.h"
#include "touchbutton.h"

#include <QButtonGroup>
#include <QHBoxLayout>
#include <QLabel>
#include <QPushButton>
#include <QStackedWidget>
#include <QVBoxLayout>

AppShell::AppShell(MotorController *motor, EventLog *log, QWidget *parent)
    : QWidget(parent)
    , m_stack(new QStackedWidget)
    , m_title(new QLabel)
    , m_back(new QPushButton("‹ Back"))
    , m_tabs(new QButtonGroup(this))
{
    // Header: nút back (chỉ hiện ở trang con) và tiêu đề trang hiện tại
    m_back->setObjectName("backButton");
    QFont titleFont = m_title->font();
    titleFont.setPixelSize(15);
    titleFont.setBold(true);
    m_title->setFont(titleFont);

    auto *header = new QHBoxLayout;
    header->setContentsMargins(6, 4, 6, 4);
    header->addWidget(m_back);
    header->addWidget(m_title, 1);

    // Mọi trang được tạo một lần, chuyển trang chỉ là ẩn/hiện
    auto *overview = new OverviewPage(motor);
    auto *events = new EventsPage(log);
    auto *settings = new SettingsPage;
    m_network = new InfoPage("Network", {{"Interface", "eth0"},
                                         {"IP", "192.168.7.2"},
                                         {"Netmask", "255.255.255.0"},
                                         {"MAC", "b0:d5:cc:12:34:56"}});
    m_about = new InfoPage("About", {{"Version", "1.0.0"},
                                     {"Qt", QT_VERSION_STR},
                                     {"Board", "BeagleBone Black"}});
    m_rootPages = {overview, events, settings};
    for (QWidget *page : m_rootPages + QVector<QWidget *>{m_network, m_about})
        m_stack->addWidget(page);

    // Tab bar: nút checkable trong QButtonGroup exclusive, luôn đúng một tab được chọn
    auto *tabBar = new QHBoxLayout;
    tabBar->setContentsMargins(2, 0, 2, 2);
    tabBar->setSpacing(0);
    const QStringList names = {"Overview", "Events", "Settings"};
    for (int i = 0; i < names.size(); ++i) {
        auto *tab = new TouchButton(names.at(i));
        tab->setCheckable(true);
        tab->setFixedHeight(44);
        m_tabs->addButton(tab, i);
        tabBar->addWidget(tab);
    }
    connect(m_tabs, &QButtonGroup::idClicked, this, &AppShell::showTab);

    auto *layout = new QVBoxLayout(this);
    layout->setContentsMargins(0, 0, 0, 0);
    layout->setSpacing(0);
    layout->addLayout(header);
    layout->addWidget(m_stack, 1);
    layout->addLayout(tabBar);

    // Lớp phủ: con của AppShell nhưng không nằm trong layout
    m_sheet = new BottomSheet(this);

    // Các trang chỉ phát signal; AppShell quyết định làm gì
    connect(m_back, &QPushButton::clicked, this, &AppShell::popPage);
    connect(overview, &OverviewPage::startRequested, motor, &MotorController::start);
    connect(overview, &OverviewPage::stopRequested, this, [this, motor]() {
        m_sheet->ask("Stop motor?", "The motor ramps down to 0 rpm.", "Stop",
                     [motor]() { motor->stop(); });
    });
    connect(settings, &SettingsPage::openRequested, this, [this](const QString &key) {
        pushPage(key == "network" ? m_network : m_about);
    });

    m_tabs->button(0)->setChecked(true);
    showTab(0);
}

void AppShell::showTab(int index)
{
    m_history.clear();                 // đổi tab: bỏ lịch sử của tab cũ
    m_sheet->dismiss();
    m_stack->setCurrentWidget(m_rootPages.at(index));
    updateHeader();
}

void AppShell::pushPage(QWidget *page)
{
    m_history.append(m_stack->currentWidget());
    m_stack->setCurrentWidget(page);
    updateHeader();
}

void AppShell::popPage()
{
    if (m_history.isEmpty())
        return;
    m_stack->setCurrentWidget(m_history.takeLast());
    updateHeader();
}

void AppShell::updateHeader()
{
    m_title->setText(m_stack->currentWidget()->windowTitle());
    m_back->setVisible(!m_history.isEmpty());
}
```
::: explain [Giải thích chi tiết]
- `m_rootPages + QVector<QWidget *>{m_network, m_about}`: ghép hai danh sách cùng kiểu `QWidget *` để thêm vào stack. Viết `{overview, events, settings, m_network, m_about}` trực tiếp trong vòng `for` không biên dịch được vì các con trỏ khác kiểu nhau.
- `m_sheet = new BottomSheet(this)` được tạo sau khi layout đã có: lớp phủ không nằm trong layout và được `raise()` mỗi lần hiện.
- Lambda của `stopRequested` truyền vào `ask()` một lambda khác: "khi người dùng đồng ý thì gọi `motor->stop()`". Câu hỏi và hành động nằm cạnh nhau, đọc là hiểu.
- `showTab()` đóng bottom sheet đang mở và xoá lịch sử; `m_tabs->button(0)->setChecked(true)` chọn sẵn tab đầu.
- `QT_VERSION_STR`: chuỗi phiên bản Qt lúc biên dịch, ví dụ `"5.15.3"`.
:::

```cpp [main.cpp]
#include <QApplication>

#include "appshell.h"
#include "eventlog.h"
#include "motorcontroller.h"

static const char *Style = R"(
QPushButton#backButton { border: none; color: #2d6cdf; font-size: 14px; padding: 0 6px 0 0; }
QPushButton#settingsRow { text-align: left; padding-left: 10px; min-height: 44px; font-size: 14px; }
QPushButton#sheetButton { min-height: 44px; font-size: 14px; }
QFrame#sheetPanel {
    background: white;
    border-top-left-radius: 12px;
    border-top-right-radius: 12px;
}
)";

int main(int argc, char *argv[])
{
    QApplication app(argc, argv);
    app.setStyleSheet(Style);

    // Lõi tạo trước, sống lâu hơn giao diện
    EventLog log;
    MotorController motor(&log);
    AppShell shell(&motor, &log);

    if (QGuiApplication::platformName() == "linuxfb") {
        shell.setWindowFlags(Qt::FramelessWindowHint);
        shell.showFullScreen();
    } else {
        shell.setFixedSize(240, 320);
        shell.show();
    }

    return app.exec();
}
```
::: explain [Giải thích chi tiết]
- QSS ngắn cho các nút dùng `QPushButton` (back, mục cài đặt, nút trong sheet) và nền bo góc của khung sheet, chọn theo `objectName` ([Bài 12](../12-style-sheets/README.md)). `TouchButton` tự vẽ nên không cần QSS.
- `EventLog` và `MotorController` được tạo trước `AppShell` và trên stack của `main()`: lõi sống lâu hơn giao diện, giao diện chỉ giữ con trỏ tới lõi.
:::
::::

### Build và chạy

```bash
cd example
cmake -S . -B build
cmake --build build
./build/hmi-app

cd build && ctest --output-on-failure    # test của lõi, khoảng 6 giây
```

### Chạy trên board

Khi cross-compile, tắt test nếu sysroot không có Qt Test:

```bash
cmake -S . -B build-bbb -DCMAKE_TOOLCHAIN_FILE=... -DHMI_BUILD_TESTS=OFF
cmake --build build-bbb
```

Chạy trên board với cảm ứng như ở [Bài 14](../14-touch-input/README.md):

```bash
./hmi-app -platform linuxfb:fb=/dev/fb1:mmsize=43x57
```

Trên BBB, chuyển tab là một lần vẽ lại vùng trang, hiện bottom sheet là một lần vẽ lại cả màn hình. Trang bị ẩn không được vẽ, nhưng timer trong trang đó vẫn chạy: trang nào có timer cập nhật dữ liệu (đồ thị, đồng hồ) nên nối `QStackedWidget::currentChanged` để dừng timer khi trang bị ẩn và chạy lại khi trang hiện.

## Quy tắc

| Quy tắc | Lý do |
| --- | --- |
| Một lớp duy nhất (`AppShell`) quyết định chuyển trang | Đọc một file là biết mọi đường đi giữa các màn hình |
| Trang chỉ phát signal, không giữ con trỏ tới trang khác | Thêm, bỏ, sắp xếp lại trang không phải sửa trang khác |
| Tạo mọi trang một lần lúc khởi động | Chuyển trang nhanh, không cấp phát bộ nhớ lúc chạy |
| Đổi tab thì xoá lịch sử back | Back không bao giờ nhảy sang tab khác |
| Hỏi xác nhận bằng lớp phủ con, không dùng `QDialog::exec()` | Cùng một cửa sổ, cùng QSS, không có event loop lồng nhau |
| Nút tự vẽ kế thừa `QAbstractButton`, không kế thừa `QWidget` | Hành vi nhấn, thả, checkable, nhóm nút có sẵn và đúng |
| Vùng chạm ít nhất 44 px; muốn chạm rộng hơn hình vẽ thì vẽ nhỏ lại trong widget lớn | `hitButton()` chỉ thu hẹp được, không mở rộng ra ngoài widget |
| Logic nằm trong static lib chỉ link Qt Core | Lõi không phụ thuộc giao diện, test chạy không cần màn hình |
| Dừng timer của trang bị ẩn | Trên BBB, mọi việc không cần thiết đều lấy CPU của trang đang hiện |
