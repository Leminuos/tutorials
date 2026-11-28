## Tổng quan

Qt Test là framework kiểm thử đơn vị (unit test) đi kèm Qt. Nó cung cấp:
- Bộ macro kiểm tra kết quả: `QVERIFY`, `QCOMPARE`,...
- Test theo bảng dữ liệu: một hàm test chạy với nhiều bộ dữ liệu.
- `QSignalSpy` để kiểm tra signal được phát ra bao nhiêu lần, với tham số gì.
- Giả lập thao tác người dùng: nhấn chuột, gõ phím vào widget.
- Chờ kết quả bất đồng bộ (timer, signal) mà không cần tự viết vòng lặp chờ.

Với thiết bị nhúng, lợi ích lớn nhất là kiểm tra logic **ngay trên máy tính**: ngưỡng cảnh báo, chuyển trạng thái, xử lý dữ liệu cảm biến. Mỗi lần sửa code chỉ cần chạy lại test trong vài mili giây, thay vì cross-compile, chép lên board rồi thử bằng tay.

Để test được, logic phải tách khỏi phần cứng và giao diện. Lớp nhận giá trị nhiệt độ qua một hàm `setTemperature()` thì test được; lớp tự đọc `/sys/bus/w1/...` bên trong thì không.

## Cấu trúc một test

Một test là một lớp kế thừa `QObject`. Mỗi **private slot** là một hàm test:

```cpp
#include <QtTest>

class TestTempAlarm : public QObject
{
    Q_OBJECT

private slots:
    void startsInactive();      // hàm test
    void emitsOnlyOnChange();   // hàm test
};

void TestTempAlarm::startsInactive()
{
    TempAlarm alarm(60.0);
    QVERIFY(!alarm.isActive());
}

QTEST_GUILESS_MAIN(TestTempAlarm)   // tạo hàm main() chạy mọi hàm test
#include "tst_tempalarm.moc"        // lớp test nằm trong .cpp nên phải include moc
```

Qt Test dùng meta-object system để tìm và gọi lần lượt các private slot, vì vậy lớp bắt buộc có `Q_OBJECT`. Mỗi lớp test được build thành một file chạy riêng.

**Macro tạo `main()`** chọn theo loại đối tượng ứng dụng mà test cần:

| Macro | Tạo | Dùng khi |
| --- | --- | --- |
| `QTEST_APPLESS_MAIN` | Không có đối tượng ứng dụng | Logic thuần, không dùng signal qua event loop, timer |
| `QTEST_GUILESS_MAIN` | `QCoreApplication` | Logic dùng `QObject`, signal/slot, timer |
| `QTEST_MAIN` | `QApplication` | Test có widget |

**Các hàm đặc biệt.** Ngoài hàm test, bốn private slot có tên định sẵn được gọi tự động:

| Hàm | Chạy khi | Dùng để |
| --- | --- | --- |
| `initTestCase()` | Một lần, trước hàm test đầu tiên | Chuẩn bị tài nguyên dùng chung: file cấu hình mẫu |
| `cleanupTestCase()` | Một lần, sau hàm test cuối cùng | Giải phóng tài nguyên dùng chung |
| `init()` | Trước **mỗi** hàm test | Tạo đối tượng cần test mới |
| `cleanup()` | Sau **mỗi** hàm test, kể cả khi test thất bại | Xóa đối tượng đó |

```
initTestCase()
    init() -> startsInactive()    -> cleanup()
    init() -> emitsOnlyOnChange() -> cleanup()
cleanupTestCase()
```

Dùng `init()`/`cleanup()` để mỗi hàm test bắt đầu từ một đối tượng sạch. Các test không phụ thuộc nhau, chạy riêng một hàm hay đổi thứ tự đều cho cùng kết quả.

## Macro kiểm tra

| Macro | Ý nghĩa |
| --- | --- |
| `QVERIFY(cond)` | `cond` phải đúng |
| `QVERIFY2(cond, message)` | Như trên, in thêm `message` khi sai |
| `QCOMPARE(actual, expected)` | Hai giá trị phải bằng nhau. Khi sai, in cả hai giá trị |
| `QTRY_VERIFY(cond)` / `QTRY_COMPARE(a, e)` | Như trên, nhưng chạy event loop và thử lại tới 5 giây |
| `QSKIP(message)` | Bỏ qua phần còn lại của hàm test, báo `SKIP` |
| `QEXPECT_FAIL(dataTag, comment, mode)` | Đánh dấu lần kiểm tra ngay sau là lỗi đã biết |
| `QBENCHMARK { ... }` | Đo thời gian chạy khối lệnh |

Khi so sánh hai giá trị, luôn dùng `QCOMPARE` thay vì `QVERIFY(a == b)`. Khi thất bại, `QVERIFY` chỉ báo "điều kiện sai", còn `QCOMPARE` in rõ giá trị thực tế và giá trị mong đợi:

```
FAIL!  : TestTempAlarm::activeAtLimit(at limit) Compared values are not the same
   Actual   (m_alarm->isActive()): 0
   Expected (expected)           : 1
   Loc: [tst_tempalarm.cpp(59)]
```

Với `double` và `float`, `QCOMPARE` tự so sánh có sai số nhỏ, không cần tự viết `qAbs(a - b) < 1e-9`.

Khi một macro kiểm tra thất bại, nó gọi `return` để thoát khỏi hàm test hiện tại, rồi Qt Test chạy sang hàm test kế tiếp. Vì vậy các macro này chỉ dùng được trong hàm trả về `void`.

`QSKIP` dùng cho test phụ thuộc môi trường, ví dụ chỉ chạy được trên board:

```cpp
if (!QFile::exists("/sys/bus/w1/devices"))
    QSKIP("No 1-Wire bus on this machine");
```

## Test theo bảng dữ liệu

Khi cùng một logic cần thử với nhiều giá trị, thay vì viết nhiều hàm gần giống nhau, ta viết **một** hàm test và **một** hàm cung cấp dữ liệu cùng tên, thêm hậu tố `_data`:

```cpp
// Bảng dữ liệu: mỗi hàng là một lần chạy activeAtLimit()
void TestTempAlarm::activeAtLimit_data()
{
    QTest::addColumn<double>("temperature");   // khai báo cột: kiểu + tên
    QTest::addColumn<bool>("expected");

    QTest::newRow("below")    << 59.9  << false;   // thêm hàng: tên + giá trị từng cột
    QTest::newRow("at limit") << 60.0  << true;
    QTest::newRow("above")    << 85.0  << true;
}

void TestTempAlarm::activeAtLimit()
{
    QFETCH(double, temperature);   // lấy giá trị cột của hàng hiện tại
    QFETCH(bool, expected);

    m_alarm->setTemperature(temperature);
    QCOMPARE(m_alarm->isActive(), expected);
}
```

```
activeAtLimit_data()  -->  bảng 3 hàng
                              |
          +-------------------+-------------------+
          v                   v                   v
  activeAtLimit(below)  activeAtLimit(at limit)  activeAtLimit(above)
```

- Kiểu và tên trong `QFETCH` phải khớp đúng với `addColumn`, sai thì test dừng với lỗi khi chạy.
- Tên hàng xuất hiện trong kết quả, ví dụ `activeAtLimit(at limit)`, nên đặt tên mô tả trường hợp đang thử.
- `init()` và `cleanup()` chạy quanh **mỗi hàng**, mỗi hàng có một đối tượng mới.

Thêm một trường hợp chỉ cần thêm một dòng `newRow`. Các giá trị biên (đúng bằng ngưỡng, sát dưới ngưỡng) là nơi lỗi hay xuất hiện nhất, nên luôn có hàng cho chúng.

## Kiểm tra signal: QSignalSpy

`QSignalSpy` nối vào một signal và ghi lại mọi lần signal được phát. Nó là một danh sách: mỗi phần tử là một lần phát, chứa các tham số dưới dạng `QList<QVariant>`.

```cpp
QSignalSpy spy(m_alarm, &TempAlarm::activeChanged);
QVERIFY(spy.isValid());          // kiểm tra nối thành công

m_alarm->setTemperature(70.0);   // phát activeChanged(true)
m_alarm->setTemperature(50.0);   // phát activeChanged(false)

QCOMPARE(spy.count(), 2);                    // phát 2 lần
QCOMPARE(spy.at(0).at(0).toBool(), true);    // lần 1, tham số 1
QCOMPARE(spy.at(1).at(0).toBool(), false);   // lần 2, tham số 1
```

```
spy
 +-- [0]: { true  }    <- lần phát thứ nhất, danh sách tham số
 +-- [1]: { false }    <- lần phát thứ hai
```

Kiểm tra signal **không** được phát cũng quan trọng như kiểm tra signal được phát: signal thừa làm giao diện vẽ lại thừa, ghi log thừa. `QCOMPARE(spy.count(), 0)` sau một thao tác không làm đổi trạng thái là cách kiểm tra điều đó.

## Giả lập thao tác người dùng

Namespace `QTest` có các hàm gửi sự kiện chuột và bàn phím thật tới widget, đi qua đúng đường mà một lần chạm màn hình đi qua:

| Hàm | Giả lập |
| --- | --- |
| `QTest::mouseClick(widget, Qt::LeftButton)` | Nhấn rồi thả chuột tại giữa widget |
| `QTest::mousePress()` / `mouseRelease()` | Chỉ nhấn / chỉ thả |
| `QTest::keyClick(widget, Qt::Key_Enter)` | Gõ một phím |
| `QTest::keyClicks(widget, "25.5")` | Gõ một chuỗi, từng ký tự |

```cpp
void TestGui::clickIncrements()
{
    QPushButton button("+");
    QLabel label("0");
    connect(&button, &QPushButton::clicked,
            [&] { label.setNum(label.text().toInt() + 1); });

    QTest::mouseClick(&button, Qt::LeftButton);
    QTest::mouseClick(&button, Qt::LeftButton);

    QCOMPARE(label.text(), QString("2"));
}
```

Test có widget cần `QTEST_MAIN` và link thêm `Qt5::Widgets`. Widget không cần `show()`. Trên máy không có màn hình (server CI, board chưa nối LCD), chạy với `QT_QPA_PLATFORM=offscreen`.

## Test bất đồng bộ

Kết quả đến từ timer hoặc signal của luồng khác chỉ xuất hiện khi event loop chạy. Kiểm tra ngay sau lệnh gọi sẽ luôn sai. Có hai cách chờ:

```cpp
// Cách 1: thử lại điều kiện, vừa chạy event loop, tối đa 5 giây
QTRY_COMPARE(label.text(), QString("ready"));

// Cách 2: chạy event loop cho tới khi signal được phát, tối đa 1000 ms
QSignalSpy spy(&timer, &QTimer::timeout);
timer.start(100);
QVERIFY(spy.wait(1000));
```

Cả hai trả về ngay khi điều kiện đúng, chỉ chờ hết thời gian khi thất bại. Không dùng `QThread::sleep()` để chờ: event loop không chạy trong lúc ngủ nên timer và signal queued không bao giờ được xử lý.

## Ví dụ

Test lớp `TempAlarm`: báo động khi nhiệt độ đạt hoặc vượt ngưỡng, phát `activeChanged(bool)` khi trạng thái báo động thay đổi. Những gì cần kiểm tra:

| Hàm test | Kiểm tra |
| --- | --- |
| `startsInactive` | Mới tạo thì chưa báo động, ngưỡng đúng giá trị đã truyền |
| `activeAtLimit` | Báo động đúng với từng nhiệt độ, nhất là tại đúng ngưỡng |
| `emitsOnlyOnChange` | Signal chỉ phát khi trạng thái đổi, đúng tham số |

Cấu trúc thư mục:

```
example/
+-- CMakeLists.txt
+-- tempalarm.h
+-- tempalarm.cpp
+-- tst_tempalarm.cpp
```

:::: code-group
```cmake [CMakeLists.txt]
cmake_minimum_required(VERSION 3.16)
project(qt-test VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)

find_package(Qt5 REQUIRED COMPONENTS Core Test)

enable_testing()

add_library(tempalarm STATIC
    tempalarm.h
    tempalarm.cpp
)
target_link_libraries(tempalarm PUBLIC Qt5::Core)

add_executable(tst_tempalarm tst_tempalarm.cpp)
target_link_libraries(tst_tempalarm PRIVATE tempalarm Qt5::Test)

add_test(NAME tst_tempalarm COMMAND tst_tempalarm)
```
::: explain [Giải thích chi tiết]
- `COMPONENTS Core Test`: lớp cần test chỉ dùng Qt Core; file test cần thêm Qt Test.
- `add_library(tempalarm STATIC ...)`: logic được build thành thư viện riêng. Ứng dụng thật và file test cùng link vào thư viện này, nên test kiểm tra đúng code chạy trên board, không phải một bản sao.
- `enable_testing()` và `add_test()`: đăng ký file test với CTest, để chạy mọi test của dự án bằng một lệnh `ctest`.
:::

```cpp [tempalarm.h]
#ifndef TEMPALARM_H
#define TEMPALARM_H

#include <QObject>

// Báo động khi nhiệt độ đạt hoặc vượt ngưỡng
class TempAlarm : public QObject
{
    Q_OBJECT

public:
    explicit TempAlarm(double limit, QObject *parent = nullptr);

    double limit() const { return m_limit; }
    bool isActive() const { return m_active; }

public slots:
    void setTemperature(double celsius);

signals:
    void activeChanged(bool active);

private:
    double m_limit;
    bool m_active = false;
};

#endif // TEMPALARM_H
```
::: explain [Giải thích chi tiết]
- Nhiệt độ được đưa vào qua `setTemperature()`, lớp không tự đọc cảm biến. Trên board, slot này được nối với lớp đọc cảm biến; trong test, ta gọi thẳng với giá trị tùy ý.
- `isActive()` và `activeChanged()` là hai thứ test sẽ quan sát: trạng thái hiện tại và thông báo khi trạng thái đổi.
:::

```cpp [tempalarm.cpp]
#include "tempalarm.h"

TempAlarm::TempAlarm(double limit, QObject *parent)
    : QObject(parent)
    , m_limit(limit)
{
}

void TempAlarm::setTemperature(double celsius)
{
    const bool active = celsius >= m_limit;
    if (active == m_active)
        return;   // trạng thái không đổi thì không báo

    m_active = active;
    emit activeChanged(m_active);
}
```
::: explain [Giải thích chi tiết]
- `celsius >= m_limit`: đúng bằng ngưỡng cũng báo động. Đây là chỗ dễ viết nhầm thành `>`, và hàng `"at limit"` trong test được thêm vào để bắt đúng lỗi này.
- Chỉ `emit` khi trạng thái đổi. `emitsOnlyOnChange` kiểm tra điều này.
:::

```cpp [tst_tempalarm.cpp]
#include <QtTest>

#include "tempalarm.h"

class TestTempAlarm : public QObject
{
    Q_OBJECT

private slots:
    void init();
    void cleanup();

    void startsInactive();
    void activeAtLimit_data();
    void activeAtLimit();
    void emitsOnlyOnChange();

private:
    TempAlarm *m_alarm = nullptr;
};

// Chạy trước mỗi hàm test: mỗi test có một đối tượng mới, ngưỡng 60 °C
void TestTempAlarm::init()
{
    m_alarm = new TempAlarm(60.0);
}

// Chạy sau mỗi hàm test, kể cả khi test thất bại
void TestTempAlarm::cleanup()
{
    delete m_alarm;
    m_alarm = nullptr;
}

void TestTempAlarm::startsInactive()
{
    QVERIFY(!m_alarm->isActive());
    QCOMPARE(m_alarm->limit(), 60.0);
}

// Bảng dữ liệu: mỗi hàng là một lần chạy activeAtLimit()
void TestTempAlarm::activeAtLimit_data()
{
    QTest::addColumn<double>("temperature");
    QTest::addColumn<bool>("expected");

    QTest::newRow("below")    << 59.9  << false;
    QTest::newRow("at limit") << 60.0  << true;
    QTest::newRow("above")    << 85.0  << true;
    QTest::newRow("negative") << -10.0 << false;
}

void TestTempAlarm::activeAtLimit()
{
    QFETCH(double, temperature);
    QFETCH(bool, expected);

    m_alarm->setTemperature(temperature);
    QCOMPARE(m_alarm->isActive(), expected);
}

void TestTempAlarm::emitsOnlyOnChange()
{
    QSignalSpy spy(m_alarm, &TempAlarm::activeChanged);
    QVERIFY(spy.isValid());

    m_alarm->setTemperature(70.0);   // tắt -> bật: phát signal
    m_alarm->setTemperature(75.0);   // vẫn bật: không phát
    m_alarm->setTemperature(50.0);   // bật -> tắt: phát signal

    QCOMPARE(spy.count(), 2);
    QCOMPARE(spy.at(0).at(0).toBool(), true);
    QCOMPARE(spy.at(1).at(0).toBool(), false);
}

QTEST_GUILESS_MAIN(TestTempAlarm)
#include "tst_tempalarm.moc"
```
::: explain [Giải thích chi tiết]
- `#include <QtTest>`: header gộp, gồm các macro kiểm tra, `QSignalSpy` và Qt Core.
- `init()`/`cleanup()`: mỗi hàm test, và mỗi hàng dữ liệu của `activeAtLimit`, nhận một `TempAlarm` mới chưa báo động. Nếu dùng chung một đối tượng, hàng `"above"` sẽ chạy trên trạng thái mà hàng `"at limit"` để lại.
- `activeAtLimit_data()`: bốn hàng gồm hai phía của ngưỡng, đúng ngưỡng và một giá trị âm.
- `emitsOnlyOnChange()`: lần gọi với 75 °C là phép thử chính, vì nó không được phát signal. `spy.count()` bằng 2 chứng minh điều đó.
- `QTEST_GUILESS_MAIN`: `TempAlarm` là `QObject` nhưng không có widget, `QCoreApplication` là đủ.
- `#include "tst_tempalarm.moc"`: lớp test khai báo trong file `.cpp`, không có header riêng, nên phải include file moc sinh ra ở cuối file.
:::
::::

### Build và chạy

```bash
cd example
cmake -S . -B build
cmake --build build
./build/tst_tempalarm
```

```
********* Start testing of TestTempAlarm *********
Config: Using QtTest library 5.15.3, Qt 5.15.3 (...)
PASS   : TestTempAlarm::initTestCase()
PASS   : TestTempAlarm::startsInactive()
PASS   : TestTempAlarm::activeAtLimit(below)
PASS   : TestTempAlarm::activeAtLimit(at limit)
PASS   : TestTempAlarm::activeAtLimit(above)
PASS   : TestTempAlarm::activeAtLimit(negative)
PASS   : TestTempAlarm::emitsOnlyOnChange()
PASS   : TestTempAlarm::cleanupTestCase()
Totals: 8 passed, 0 failed, 0 skipped, 0 blacklisted, 1ms
********* Finished testing of TestTempAlarm *********
```

`initTestCase()` và `cleanupTestCase()` luôn xuất hiện trong kết quả dù lớp test không định nghĩa chúng. Mã thoát của chương trình bằng số test thất bại, 0 nghĩa là tất cả đều đạt.

Thử đổi `>=` thành `>` trong `tempalarm.cpp` rồi build lại: chỉ hàng `"at limit"` thất bại, kèm giá trị thực tế, giá trị mong đợi và số dòng.

Chạy mọi test của dự án qua CTest:

```bash
cd build
ctest --output-on-failure
```

### Tùy chọn dòng lệnh

File test nhận tham số để chọn test và định dạng kết quả:

| Lệnh | Tác dụng |
| --- | --- |
| `./tst_tempalarm -functions` | Liệt kê các hàm test |
| `./tst_tempalarm activeAtLimit` | Chỉ chạy một hàm test |
| `./tst_tempalarm activeAtLimit:"at limit"` | Chỉ chạy một hàng dữ liệu |
| `./tst_tempalarm -v2` | In thêm từng macro kiểm tra đã chạy |
| `./tst_tempalarm -silent` | Chỉ in test thất bại |
| `./tst_tempalarm -o result.xml,junitxml` | Ghi kết quả dạng JUnit XML cho hệ thống CI |

### Chạy trên board

Test logic thuần nên chạy trên máy tính là chính. Chạy thêm trên board khi muốn chắc code cũng đúng với kiến trúc ARM và thư viện Qt trên image: build file test bằng cùng toolchain như ứng dụng ([Bài 14](../14-cross-compile-setup/README.md)), chép lên board và chạy trực tiếp. Test có widget thì thêm `-platform offscreen` để không vẽ đè lên màn hình đang hiển thị giao diện.

## Lỗi thường gặp

**Build báo `AutoMoc error ... contains a "Q_OBJECT" macro, but does not include "tst_tempalarm.moc"!`**

Thiếu `#include "tst_tempalarm.moc"` ở cuối file test. Lớp test nằm trong `.cpp` nên CMake không tự thêm file moc vào build.

**Hàm test không chạy, không có trong kết quả**

Hàm được khai báo ở `public slots`, `protected slots` hoặc là hàm thường. Qt Test chỉ chạy các **private slot**.

**Build báo `return-statement with no value, in function returning 'bool'`**

Các macro kiểm tra gọi `return;` khi thất bại nên chỉ dùng được trong hàm `void`. Để hàm phụ trả về `void`, hoặc trả về `bool` và kiểm tra bằng `QVERIFY` ở hàm test.

**Test dữ liệu dừng với `expected data of type 'double', got 'int' ...` rồi `Received a fatal error`**

Giá trị đưa vào `newRow` sai kiểu so với `addColumn`, hay gặp nhất là viết `85` (int) cho cột `double`; viết `85.0`. Toàn bộ file test dừng tại đó, các hàm test phía sau không chạy. Kiểu trong `QFETCH` cũng phải khớp với `addColumn`.

**Test bất đồng bộ luôn thất bại dù chạy tay thì đúng**

Kiểm tra kết quả ngay sau lệnh gọi, trước khi event loop kịp xử lý timer hay signal. Dùng `QTRY_COMPARE` hoặc `QSignalSpy::wait()`.

**Test có widget báo `qt.qpa.xcb: could not connect to display` rồi abort**

Máy không có màn hình. Chạy với `QT_QPA_PLATFORM=offscreen ./tst_gui`.
