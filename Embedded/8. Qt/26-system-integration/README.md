Một ứng dụng HMI không chỉ vẽ giao diện. Nó phải chỉnh độ sáng màn hình, lưu cấu hình sao cho mất điện không làm hỏng file, hiện địa chỉ IP để kỹ thuật viên kết nối vào, báo thẻ nhớ sắp đầy, hiển thị đúng giờ địa phương và đôi khi gọi một chương trình có sẵn của hệ thống như `ping`. Trên máy tính, những việc này do hệ điều hành và môi trường desktop lo. Trên board, ứng dụng phải tự làm.

Bài này đi qua các lớp của Qt cho từng việc: `QSaveFile` để ghi file an toàn, đọc ghi sysfs bằng `QFile` để điều khiển đèn nền, `QProcess` để chạy chương trình khác mà không làm đứng giao diện, `QNetworkInterface`, `QStorageInfo`, và `QDateTime` cùng `QTimeZone`. Mỗi hành vi được kiểm tra bằng chương trình chạy thật trên Linux. Ví dụ cuối bài là trang "System" gom tất cả lại.

## Ghi file an toàn: QSaveFile

Cách ghi file quen thuộc:

```cpp
QFile file("/var/lib/hmi/settings.json");
file.open(QIODevice::WriteOnly);     // file bị cắt về 0 byte ngay tại đây
file.write(json);
file.close();
```

`QIODevice::WriteOnly` mở file với cờ cắt bỏ nội dung cũ. Nếu mất điện, chương trình crash, hoặc bị `kill` trong khoảng từ lúc mở tới lúc ghi xong, file còn lại là file rỗng hoặc ghi dở. Trên thiết bị mà người ta tắt nguồn bằng cầu dao, chuyện này sớm muộn cũng xảy ra, và lần khởi động sau ứng dụng đọc phải cấu hình hỏng.

`QSaveFile` giải quyết bằng cách không bao giờ đụng vào file cũ cho tới phút cuối:

```cpp
QSaveFile file("/var/lib/hmi/settings.json");
if (!file.open(QIODevice::WriteOnly))
    return false;
file.write(json);
if (!file.commit())          // thay file cũ bằng file mới; lỗi thì file cũ còn nguyên
    return false;
```

Chạy chương trình dưới `strace` trên Linux cho thấy `QSaveFile` làm ba bước: tạo file tạm ngay trong thư mục đích, `fdatasync()` để đẩy dữ liệu xuống đĩa, rồi `rename()` đè lên file cũ. Thao tác đổi tên trên cùng một hệ thống file là nguyên tử: ở bất kỳ thời điểm nào, đường dẫn đó trỏ tới hoặc file cũ đầy đủ, hoặc file mới đầy đủ.

Thử cho chương trình tự `abort()` ngay sau khi ghi được nửa nội dung:

| | Trước | Sau khi chết giữa chừng |
| --- | --- | --- |
| `QFile` | `{ "brightness": 80 }` | File rỗng, 0 byte |
| `QSaveFile` | `{ "brightness": 80 }` | `{ "brightness": 80 }`, không để lại file tạm |

Vài điểm cần biết:
- Gọi `commit()` thay cho `close()`. Hủy `QSaveFile` mà chưa `commit()`, hoặc gọi `cancelWriting()`, thì file tạm bị bỏ, file cũ giữ nguyên.
- Thư mục chứa file phải cho phép tạo file mới, vì file tạm nằm cạnh file đích.
- `QSaveFile` đồng bộ nội dung file nhưng không đồng bộ thư mục: mất điện ngay sau `commit()` có thể vẫn còn file cũ, nhưng không bao giờ ra file hỏng.
- Không dùng `QSaveFile` cho file thiết bị và sysfs (mục dưới): ở đó không tạo được file tạm và không đổi tên được.

:::tip Đừng ghi cấu hình mỗi lần giá trị đổi
Bộ nhớ flash (eMMC, thẻ SD) chịu được số lần ghi có hạn. Một slider độ sáng phát `valueChanged` hàng chục lần trong một lần kéo; ghi file ở mỗi lần đó vừa mòn flash vừa tốn CPU. Áp giá trị ngay để người dùng thấy, nhưng chỉ lưu khi người dùng thả tay (`sliderReleased`), hoặc gom lại và ghi sau vài giây không có thay đổi.
:::

## sysfs: điều khiển đèn backlight

Linux đưa nhiều thông số của driver ra thành file dưới `/sys`. Đọc file là đọc giá trị, ghi file là ra lệnh cho driver. Đèn backlight màn hình nằm ở `/sys/class/backlight/<thiết bị>/`:

| File | Ý nghĩa |
| --- | --- |
| `max_brightness` | Mức sáng lớn nhất driver hỗ trợ, chỉ đọc |
| `brightness` | Mức sáng muốn đặt, ghi một số nguyên từ 0 tới `max_brightness` |
| `actual_brightness` | Mức sáng driver thật sự đang dùng |
| `bl_power` | 0 là bật, 4 là tắt đèn backlight mà không đổi `brightness` |

Tên thư mục thiết bị tuỳ driver, nên code không viết cứng mà lấy thư mục con đầu tiên. Khoảng giá trị cũng tuỳ driver: đèn backlight điều khiển bằng PWM (`pwm-backlight` trong device tree) thường có hàng chục tới vài trăm mức. Đèn backlight nối vào một chân GPIO chỉ bật/tắt được, `max_brightness` bằng 1.

```cpp
// Ghi: mở, ghi số dạng chữ, đóng
QFile file(dir + "/brightness");
if (!file.open(QIODevice::WriteOnly | QIODevice::Unbuffered))
    qWarning() << file.errorString();          // thường gặp nhất: "Permission denied"
if (file.write(QByteArray::number(value)) < 0)
    qWarning() << file.errorString();          // driver từ chối giá trị
```

Nội dung file sysfs là chữ, kết thúc bằng xuống dòng (`"128\n"`): đọc bằng `readAll().trimmed().toInt()`. Mỗi lần ghi là một lệnh trọn vẹn, không có khái niệm ghi dở.

`QIODevice::Unbuffered` quan trọng với sysfs: `QFile` mặc định gom dữ liệu vào bộ đệm và chỉ thật sự ghi lúc `close()`, nên lỗi driver trả về (giá trị ngoài khoảng, thiết bị bận) xảy ra lúc đóng file và dễ bị bỏ qua. Không có bộ đệm, `write()` gọi thẳng xuống driver và trả về `-1` ngay khi bị từ chối. Thử ghi vào `/dev/full`, thiết bị luôn từ chối ghi: có bộ đệm thì `write()` trả về 3 như thành công và lỗi "No space left on device" chỉ xuất hiện sau `close()`; không bộ đệm thì `write()` trả về `-1` ngay.

**Quyền ghi.** File `brightness` mặc định chỉ root ghi được. Ứng dụng HMI không nên chạy bằng root, thay vào đó cho nhóm `video` quyền ghi bằng một luật udev, chạy mỗi khi thiết bị đèn nền xuất hiện:

```
# /etc/udev/rules.d/90-backlight.rules
ACTION=="add", SUBSYSTEM=="backlight", RUN+="/bin/chgrp video /sys/class/backlight/%k/brightness", RUN+="/bin/chmod g+w /sys/class/backlight/%k/brightness"
```

User chạy ứng dụng nằm trong nhóm `video` (đã thêm ở [Bài 18](../18-remote-deploy-debug/README.md)), sau lần khởi động tiếp theo là ghi được.

Hai quy tắc khi làm slider độ sáng:
- Không cho kéo về 0. Màn hình tắt đèn nền thì không ai nhìn thấy slider để kéo lên lại; đặt giá trị nhỏ nhất khoảng 10% `max_brightness`.
- Giảm sáng khi không có thao tác một lúc để tiết kiệm điện và tuổi thọ đèn nền: event filter phát hiện không có thao tác như ở [Bài 5](../05-event-loop-timer/README.md), hết thời gian thì đặt mức thấp, chạm vào thì trả lại mức cũ.

## QProcess: chạy chương trình khác

Nhiều việc trên Linux đã có chương trình làm sẵn: `ping` để kiểm tra kết nối, `timedatectl` để đặt giờ, `nmcli` để cấu hình mạng, `sync` để đẩy dữ liệu xuống đĩa. `QProcess` chạy chúng như một tiến trình con.

```cpp
auto *process = new QProcess(this);
connect(process, qOverload<int, QProcess::ExitStatus>(&QProcess::finished),
        this, [process](int exitCode, QProcess::ExitStatus status) {
            const QString output = QString::fromLocal8Bit(process->readAllStandardOutput());
            // xử lý kết quả
        });
connect(process, &QProcess::errorOccurred, this, [process](QProcess::ProcessError error) {
    if (error == QProcess::FailedToStart)
        qWarning() << process->errorString();   // "execvp: No such file or directory"
});
process->start("ping", {"-c", "1", "-W", "2", host});   // trả về ngay, không chờ
```

| Hàm / signal | Ý nghĩa |
| --- | --- |
| `start(program, arguments)` | Chạy chương trình, trả về ngay |
| `finished(int exitCode, ExitStatus)` | Tiến trình kết thúc; `CrashExit` nếu bị giết hoặc crash |
| `errorOccurred(ProcessError)` | `FailedToStart`: không có chương trình hoặc không có quyền chạy; `Timedout`, `Crashed`... |
| `readAllStandardOutput()`, `readAllStandardError()` | Đọc đầu ra; signal `readyReadStandardOutput()` nếu muốn đọc dần |
| `kill()`, `terminate()` | Giết ngay (SIGKILL), hoặc yêu cầu thoát (SIGTERM) |
| `setProcessEnvironment()`, `setWorkingDirectory()` | Biến môi trường, thư mục làm việc cho tiến trình con |
| `waitForFinished(ms)` | Chờ tới khi xong: **chặn** luồng gọi nó |

Quy tắc:
- **Không gọi `waitForFinished()` trên luồng giao diện.** Event loop dừng trong lúc chờ, giao diện đứng, chạm không phản hồi ([Bài 5](../05-event-loop-timer/README.md)). Dùng signal `finished`. `QProcess::execute()` cũng chặn như vậy.
- **Tham số truyền dạng danh sách, không qua shell.** `start("ping", {"-c", "1", host})` truyền thẳng từng tham số cho chương trình; không ký tự nào trong `host` bị hiểu thành lệnh shell. Tuyệt đối không ghép chuỗi kiểu `"sh -c 'ping " + host + "'"` với dữ liệu người dùng nhập.
- **Luôn có thời hạn.** Chương trình ngoài có thể treo; một `QTimer` gọi `kill()` sau vài giây, `finished` sẽ báo `CrashExit`.
- Đầu ra là byte theo bảng mã của hệ thống: chuyển bằng `QString::fromLocal8Bit()`.

## Thông tin mạng: QNetworkInterface

`QNetworkInterface` thuộc module Qt Network (`Qt5::Network`), liệt kê các card mạng và địa chỉ của chúng:

```cpp
for (const QNetworkInterface &iface : QNetworkInterface::allInterfaces()) {
    if (!(iface.flags() & QNetworkInterface::IsUp) || (iface.flags() & QNetworkInterface::IsLoopBack))
        continue;
    for (const QNetworkAddressEntry &entry : iface.addressEntries())
        qDebug() << iface.name() << entry.ip().toString() << entry.prefixLength();
}
```

| Thông tin | Hàm |
| --- | --- |
| Tên card: `eth0`, `usb0`, `wlan0` | `name()` |
| Đã bật / đang có kết nối vật lý | `flags() & IsUp`, `flags() & IsRunning` |
| Địa chỉ MAC | `hardwareAddress()` |
| Địa chỉ IP, mặt nạ mạng | `addressEntries()` → `ip()`, `netmask()`, `prefixLength()` |

Trên BBB, `usb0` là mạng qua cổng USB (máy tính thấy board ở 192.168.7.2), `eth0` là cổng Ethernet. `IsUp` nhưng không `IsRunning` thường là chưa cắm dây.

`QNetworkInterface` chỉ đọc. Không có signal báo IP đổi; đọc lại theo chu kỳ (vài giây một lần là đủ cho màn hình thông tin). Muốn đổi IP, đặt DHCP hay IP tĩnh, ứng dụng gọi công cụ quản lý mạng của image (`nmcli` của NetworkManager, `connmanctl` của ConnMan) qua `QProcess`.

## Bộ nhớ: QStorageInfo

```cpp
QStorageInfo root = QStorageInfo::root();    // hệ thống file chứa "/"
root.refresh();                              // số liệu được lưu lại lúc tạo; refresh() đọc lại
qint64 free = root.bytesAvailable();
```

| Hàm | Ý nghĩa |
| --- | --- |
| `QStorageInfo::root()`, `QStorageInfo(path)` | Hệ thống file chứa `/` hoặc chứa đường dẫn cho trước |
| `QStorageInfo::mountedVolumes()` | Mọi hệ thống file đang mount: thẻ SD, USB cắm vào |
| `bytesTotal()`, `bytesAvailable()`, `bytesFree()` | Tổng; còn trống cho chương trình thường; còn trống tính cả phần dành riêng cho root |
| `isReadOnly()`, `fileSystemType()`, `device()` | Mount chỉ đọc không; `ext4`, `vfat`...; thiết bị, ví dụ `/dev/mmcblk0p1` |

Hiện dung lượng theo `bytesAvailable()`: đó là chỗ ứng dụng không chạy bằng root thật sự dùng được. Image chạy hệ thống file gốc chỉ đọc (để mất điện không hỏng hệ thống) thì `isReadOnly()` của `/` là `true`; dữ liệu và cấu hình phải nằm ở một phân vùng ghi được riêng, và `QStorageInfo` nên hỏi đúng phân vùng đó.

## Thời gian: QDateTime và QTimeZone

BBB có đồng hồ thời gian thực trong chip nhưng không có pin giữ giờ: mất điện là mất giờ, khởi động lại thì giờ hệ thống bắt đầu từ một mốc cũ cho tới khi NTP đồng bộ được qua mạng hoặc người vận hành đặt lại. Ứng dụng phải sống được với chuyện giờ hệ thống nhảy.

| Việc | Dùng |
| --- | --- |
| Lưu, gửi đi, so sánh thời điểm | `QDateTime::currentDateTimeUtc()`: UTC, không phụ thuộc múi giờ |
| Hiển thị cho người xem | `utc.toTimeZone(QTimeZone::systemTimeZone())` hoặc `toLocalTime()` |
| Đo khoảng thời gian, timeout | `QElapsedTimer`: đồng hồ đơn điệu, không nhảy khi đặt giờ ([Bài 16](../16-qt-charts/README.md)) |
| Định dạng ngày giờ theo ngôn ngữ | `QLocale().toString(...)` ([Bài 25](../25-i18n-resources/README.md)) |

`QTimeZone` trên Linux đọc cơ sở dữ liệu múi giờ của hệ thống ở `/usr/share/zoneinfo` (gói `tzdata`). Image tối giản không có gói này thì mọi múi giờ đều không hợp lệ: `QTimeZone("Asia/Ho_Chi_Minh").isValid()` trả về `false` và giờ hiển thị sai. Múi giờ của hệ thống lấy bằng `QTimeZone::systemTimeZoneId()`; tên có thể là `Asia/Ho_Chi_Minh` hoặc tên cũ `Asia/Saigon`, cả hai cùng là UTC+7.

Đặt giờ và múi giờ hệ thống cần quyền root, nên ứng dụng gọi công cụ của hệ thống qua `QProcess`, với quyền được cấp riêng cho đúng lệnh đó (polkit cho `timedatectl`, hoặc `sudo` giới hạn một lệnh):

```cpp
process->start("timedatectl", {"set-time", "2026-11-29 14:05:00"});
process->start("timedatectl", {"set-timezone", "Asia/Ho_Chi_Minh"});
```

Với board không có pin RTC, đặt giờ bằng tay chỉ đúng tới lần mất điện tiếp theo; đồng bộ NTP khi có mạng là cách duy nhất giữ giờ đúng lâu dài.

## Ví dụ

Trang "System" gồm:
- Slider độ sáng: ghi sysfs ngay khi kéo, lưu vào file cấu hình bằng `QSaveFile` khi thả tay, khôi phục lúc khởi động.
- IP của các card mạng đang bật, đọc lại mỗi 5 giây.
- Dung lượng còn trống của hệ thống file gốc.
- Giờ địa phương kèm múi giờ, và giờ UTC.
- Nút Ping chạy `ping` bằng `QProcess` không chặn giao diện, có thời hạn 5 giây.

Các đường dẫn đổi được bằng biến môi trường, để chạy thử trên máy tính với một thư mục giả lập sysfs.

![Trang System, chụp trên máy tính với đèn nền giả lập](img/system-page.png)

Ảnh chụp trên máy tính nên IP và dung lượng là của máy tính; trên board, mục Network hiện `usb0  192.168.7.2/30` hay `eth0`, mục Storage hiện dung lượng thẻ nhớ hoặc eMMC.

```
example/
+-- CMakeLists.txt
+-- backlight.h, backlight.cpp     -> đọc ghi sysfs
+-- settings.h, settings.cpp       -> cấu hình JSON, ghi bằng QSaveFile
+-- systempage.h, systempage.cpp   -> trang giao diện
+-- main.cpp
```

:::: code-group
```cmake [CMakeLists.txt]
cmake_minimum_required(VERSION 3.16)
project(system-page VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)

find_package(Qt5 REQUIRED COMPONENTS Widgets Network)

add_executable(system-page
    backlight.h
    backlight.cpp
    settings.h
    settings.cpp
    systempage.h
    systempage.cpp
    main.cpp
)

target_link_libraries(system-page PRIVATE Qt5::Widgets Qt5::Network)
install(TARGETS system-page RUNTIME DESTINATION bin)
```
::: explain [Giải thích chi tiết]
- `Network`: `QNetworkInterface` nằm trong module Qt Network. `QSaveFile`, `QProcess`, `QStorageInfo`, `QTimeZone` thuộc Qt Core.
:::

```cpp [backlight.h]
#ifndef BACKLIGHT_H
#define BACKLIGHT_H

#include <QObject>

// Đèn nền màn hình qua sysfs: <classDir>/<thiết bị>/brightness, max_brightness
class Backlight : public QObject
{
    Q_OBJECT

public:
    explicit Backlight(const QString &classDir = "/sys/class/backlight",
                       QObject *parent = nullptr);

    bool isAvailable() const { return !m_dir.isEmpty(); }
    QString device() const;
    int maxBrightness() const { return m_max; }
    int brightness() const;
    QString errorString() const { return m_error; }

public slots:
    bool setBrightness(int value);

signals:
    void brightnessChanged(int value);

private:
    static bool readInt(const QString &path, int *value);

    QString m_dir;      // ví dụ /sys/class/backlight/backlight
    int m_max = 0;
    QString m_error;
};

#endif // BACKLIGHT_H
```
::: explain [Giải thích chi tiết]
- `classDir` mặc định là `/sys/class/backlight`; truyền thư mục khác để chạy thử trên máy tính không có đèn nền.
- `setBrightness()` trả về `bool` và giữ lại `errorString()`: giao diện hiện được lý do khi ghi thất bại, thay vì im lặng.
:::

```cpp [backlight.cpp]
#include "backlight.h"

#include <QDir>
#include <QFile>
#include <QFileInfo>

Backlight::Backlight(const QString &classDir, QObject *parent)
    : QObject(parent)
{
    // Mỗi thiết bị đèn nền là một thư mục con (trong sysfs là symlink tới thư mục thật)
    const QStringList devices = QDir(classDir).entryList(QDir::Dirs | QDir::NoDotAndDotDot);
    if (devices.isEmpty()) {
        m_error = QString("No backlight device in %1").arg(classDir);
        return;
    }

    const QString dir = classDir + "/" + devices.first();
    if (!readInt(dir + "/max_brightness", &m_max) || m_max <= 0) {
        m_error = QString("Cannot read %1/max_brightness").arg(dir);
        return;
    }
    m_dir = dir;
}

QString Backlight::device() const
{
    return QFileInfo(m_dir).fileName();
}

int Backlight::brightness() const
{
    int value = 0;
    return readInt(m_dir + "/brightness", &value) ? value : -1;
}

bool Backlight::setBrightness(int value)
{
    if (!isAvailable())
        return false;
    value = qBound(0, value, m_max);

    // sysfs: mở, ghi một số dạng chữ, đóng. Không dùng QSaveFile: sysfs không cho tạo file tạm.
    // Unbuffered: write() ghi thẳng xuống driver, lỗi (giá trị bị từ chối) trả về ngay tại đây
    QFile file(m_dir + "/brightness");
    if (!file.open(QIODevice::WriteOnly | QIODevice::Unbuffered)) {
        m_error = file.errorString();          // thường là "Permission denied"
        return false;
    }
    const QByteArray text = QByteArray::number(value);
    if (file.write(text) != text.size()) {
        m_error = file.errorString();          // driver từ chối giá trị
        return false;
    }
    file.close();

    emit brightnessChanged(value);
    return true;
}

bool Backlight::readInt(const QString &path, int *value)
{
    QFile file(path);
    if (!file.open(QIODevice::ReadOnly))
        return false;
    bool ok = false;
    *value = file.readAll().trimmed().toInt(&ok);   // nội dung dạng "128\n"
    return ok;
}
```
::: explain [Giải thích chi tiết]
- `entryList(QDir::Dirs | QDir::NoDotAndDotDot)`: các mục trong `/sys/class/backlight` là symlink tới thư mục của thiết bị; `QDir::Dirs` có tính symlink trỏ tới thư mục.
- Constructor đọc `max_brightness` một lần; đọc không được thì coi như không có đèn nền và ghi lại lý do.
- `setBrightness()` ép giá trị về khoảng hợp lệ, mở file bằng `QFile` thường (không phải `QSaveFile`) không qua bộ đệm, ghi số dạng chữ và kiểm tra số byte đã ghi: driver từ chối giá trị không hợp lệ bằng cách báo lỗi ngay khi ghi.
- `readInt()` bỏ ký tự xuống dòng cuối bằng `trimmed()` trước khi chuyển sang số.
:::

```cpp [settings.h]
#ifndef SETTINGS_H
#define SETTINGS_H

#include <QString>

// Cấu hình cần giữ qua các lần khởi động
struct Settings
{
    int brightness = -1;    // -1: chưa lưu, dùng giá trị hiện tại của đèn nền
};

bool loadSettings(const QString &path, Settings *settings);
bool saveSettings(const QString &path, const Settings &settings, QString *error = nullptr);

#endif // SETTINGS_H
```
::: explain [Giải thích chi tiết]
- Cấu hình là một `struct` thuần, đọc ghi bằng hai hàm tự do: phần còn lại của chương trình không cần biết file là JSON.
:::

```cpp [settings.cpp]
#include "settings.h"

#include <QDir>
#include <QFile>
#include <QFileInfo>
#include <QJsonDocument>
#include <QJsonObject>
#include <QSaveFile>

bool loadSettings(const QString &path, Settings *settings)
{
    QFile file(path);
    if (!file.open(QIODevice::ReadOnly))
        return false;                       // chưa có file: dùng giá trị mặc định

    const QJsonObject json = QJsonDocument::fromJson(file.readAll()).object();
    settings->brightness = json.value("brightness").toInt(-1);
    return true;
}

bool saveSettings(const QString &path, const Settings &settings, QString *error)
{
    QDir().mkpath(QFileInfo(path).absolutePath());

    // QSaveFile ghi vào file tạm cạnh file đích; commit() mới thay file cũ bằng file mới
    QSaveFile file(path);
    if (!file.open(QIODevice::WriteOnly)) {
        if (error) *error = file.errorString();
        return false;
    }

    QJsonObject json;
    json["brightness"] = settings.brightness;
    file.write(QJsonDocument(json).toJson());

    if (!file.commit()) {                   // lỗi ở bất kỳ bước nào: file cũ còn nguyên
        if (error) *error = file.errorString();
        return false;
    }
    return true;
}
```
::: explain [Giải thích chi tiết]
- `loadSettings()` trả về `false` khi chưa có file: lần chạy đầu tiên là bình thường, dùng giá trị mặc định.
- `json.value("brightness").toInt(-1)`: thiếu khoá hoặc sai kiểu thì nhận `-1`, không crash vì file cấu hình viết tay sai.
- `QDir().mkpath(...)`: tạo thư mục chứa file nếu chưa có.
- `QSaveFile` + `commit()`: như mục đầu bài. `commit()` thất bại (đầy đĩa, không có quyền) thì file cũ còn nguyên và lý do nằm trong `errorString()`.
:::

```cpp [systempage.h]
#ifndef SYSTEMPAGE_H
#define SYSTEMPAGE_H

#include <QProcess>
#include <QWidget>

class Backlight;
class QLabel;
class QProgressBar;
class QPushButton;
class QSlider;
class QTimer;

// Trang thông tin hệ thống: đèn nền, mạng, bộ nhớ, giờ, kiểm tra kết nối
class SystemPage : public QWidget
{
    Q_OBJECT

public:
    SystemPage(Backlight *backlight, const QString &settingsPath,
               const QString &pingHost, QWidget *parent = nullptr);

private:
    void updateNetwork();
    void updateStorage();
    void updateClock();
    void startPing();
    void pingFinished(int exitCode, QProcess::ExitStatus status);
    void saveBrightness();

    Backlight *m_backlight;
    QString m_settingsPath;
    QString m_pingHost;

    QSlider *m_brightness;
    QLabel *m_brightnessLabel;
    QLabel *m_network;
    QLabel *m_storage;
    QProgressBar *m_storageBar;
    QLabel *m_clock;
    QPushButton *m_ping;
    QLabel *m_pingResult;

    QProcess *m_process;
    QTimer *m_pingTimeout;
};

#endif // SYSTEMPAGE_H
```
::: explain [Giải thích chi tiết]
- `QProcess` và timer thời hạn là thành viên của trang: một tiến trình ping tại một thời điểm, tạo một lần, dùng lại.
:::

```cpp [systempage.cpp]
#include "systempage.h"
#include "backlight.h"
#include "settings.h"

#include <QDateTime>
#include <QHBoxLayout>
#include <QLabel>
#include <QNetworkInterface>
#include <QProgressBar>
#include <QPushButton>
#include <QRegularExpression>
#include <QSlider>
#include <QStorageInfo>
#include <QTimeZone>
#include <QTimer>
#include <QVBoxLayout>

static QLabel *heading(const QString &text)
{
    auto *label = new QLabel(text);
    QFont f = label->font();
    f.setBold(true);
    label->setFont(f);
    return label;
}

SystemPage::SystemPage(Backlight *backlight, const QString &settingsPath,
                       const QString &pingHost, QWidget *parent)
    : QWidget(parent)
    , m_backlight(backlight)
    , m_settingsPath(settingsPath)
    , m_pingHost(pingHost)
    , m_brightness(new QSlider(Qt::Horizontal))
    , m_brightnessLabel(new QLabel)
    , m_network(new QLabel)
    , m_storage(new QLabel)
    , m_storageBar(new QProgressBar)
    , m_clock(new QLabel)
    , m_ping(new QPushButton(QString("Ping %1").arg(pingHost)))
    , m_pingResult(new QLabel)
    , m_process(new QProcess(this))
    , m_pingTimeout(new QTimer(this))
{
    // 1. Đèn nền: không cho kéo về 0, màn hình tắt hẳn thì không ai bật lại được
    if (m_backlight->isAvailable()) {
        m_brightness->setRange(qMax(1, m_backlight->maxBrightness() / 10), m_backlight->maxBrightness());
        m_brightness->setValue(m_backlight->brightness());
    } else {
        m_brightness->setEnabled(false);
        m_brightnessLabel->setText(m_backlight->errorString());
    }
    connect(m_brightness, &QSlider::valueChanged, this, [this](int value) {
        if (m_backlight->setBrightness(value))
            m_brightnessLabel->setText(QString("%1%").arg(value * 100 / m_backlight->maxBrightness()));
        else
            m_brightnessLabel->setText(m_backlight->errorString());
    });
    // Chỉ ghi cấu hình khi thả tay, không ghi mỗi bước kéo
    connect(m_brightness, &QSlider::sliderReleased, this, &SystemPage::saveBrightness);
    if (m_backlight->isAvailable())
        m_brightnessLabel->setText(QString("%1%").arg(m_brightness->value() * 100 / m_backlight->maxBrightness()));

    // 2. Kiểm tra kết nối bằng chương trình ping của hệ thống
    m_ping->setMinimumHeight(36);
    m_pingResult->setWordWrap(true);
    m_pingTimeout->setSingleShot(true);
    connect(m_ping, &QPushButton::clicked, this, &SystemPage::startPing);
    connect(m_process, qOverload<int, QProcess::ExitStatus>(&QProcess::finished),
            this, &SystemPage::pingFinished);
    connect(m_process, &QProcess::errorOccurred, this, [this](QProcess::ProcessError error) {
        if (error == QProcess::FailedToStart) {   // không có chương trình, không có quyền chạy
            m_pingTimeout->stop();
            m_pingResult->setText("Cannot start ping: " + m_process->errorString());
            m_ping->setEnabled(true);
        }
    });
    connect(m_pingTimeout, &QTimer::timeout, m_process, &QProcess::kill);

    // 3. Bố cục
    auto *brightnessRow = new QHBoxLayout;
    brightnessRow->addWidget(m_brightness, 1);
    brightnessRow->addWidget(m_brightnessLabel);

    m_storageBar->setTextVisible(false);
    m_storageBar->setFixedHeight(8);

    auto *layout = new QVBoxLayout(this);
    layout->setContentsMargins(6, 6, 6, 6);
    layout->setSpacing(3);
    layout->addWidget(heading("Brightness"));
    layout->addLayout(brightnessRow);
    layout->addWidget(heading("Network"));
    layout->addWidget(m_network);
    layout->addWidget(heading("Storage"));
    layout->addWidget(m_storage);
    layout->addWidget(m_storageBar);
    layout->addWidget(heading("Time"));
    layout->addWidget(m_clock);
    layout->addStretch();
    layout->addWidget(m_ping);
    layout->addWidget(m_pingResult);

    // 4. Cập nhật định kỳ: giờ mỗi giây, mạng và bộ nhớ mỗi 5 giây
    auto *clockTimer = new QTimer(this);
    connect(clockTimer, &QTimer::timeout, this, &SystemPage::updateClock);
    clockTimer->start(1000);
    auto *slowTimer = new QTimer(this);
    connect(slowTimer, &QTimer::timeout, this, &SystemPage::updateNetwork);
    connect(slowTimer, &QTimer::timeout, this, &SystemPage::updateStorage);
    slowTimer->start(5000);

    updateClock();
    updateNetwork();
    updateStorage();
}

void SystemPage::updateNetwork()
{
    QStringList lines;
    for (const QNetworkInterface &iface : QNetworkInterface::allInterfaces()) {
        const auto flags = iface.flags();
        if (!(flags & QNetworkInterface::IsUp) || (flags & QNetworkInterface::IsLoopBack))
            continue;
        for (const QNetworkAddressEntry &entry : iface.addressEntries()) {
            if (entry.ip().protocol() != QAbstractSocket::IPv4Protocol)
                continue;
            lines << QString("%1  %2/%3%4")
                         .arg(iface.name(), entry.ip().toString())
                         .arg(entry.prefixLength())
                         .arg(flags & QNetworkInterface::IsRunning ? "" : "  (no link)");
        }
    }
    m_network->setText(lines.isEmpty() ? QString("No network") : lines.join('\n'));
}

void SystemPage::updateStorage()
{
    QStorageInfo root = QStorageInfo::root();
    root.refresh();                                   // đọc lại số liệu mới nhất
    const double total = root.bytesTotal() / 1e9;
    const double free = root.bytesAvailable() / 1e9;
    m_storage->setText(QString("%1 GB free of %2 GB%3")
                           .arg(free, 0, 'f', 1)
                           .arg(total, 0, 'f', 1)
                           .arg(root.isReadOnly() ? "  (read-only)" : ""));
    m_storageBar->setValue(total > 0 ? int(100 * (total - free) / total) : 0);
}

void SystemPage::updateClock()
{
    // Thời điểm lưu trữ và truyền đi: UTC. Hiển thị: giờ địa phương theo múi giờ của hệ thống
    const QDateTime utc = QDateTime::currentDateTimeUtc();
    const QTimeZone zone = QTimeZone::systemTimeZone();
    const QDateTime local = utc.toTimeZone(zone);
    m_clock->setText(QString("%1  %2\n%3  UTC")
                         .arg(local.toString("yyyy-MM-dd HH:mm:ss"), QString(zone.id()))
                         .arg(utc.toString("HH:mm:ss")));
}

void SystemPage::startPing()
{
    if (m_process->state() != QProcess::NotRunning)
        return;
    m_ping->setEnabled(false);
    m_pingResult->setText("...");

    // Chương trình và tham số tách riêng: không qua shell, không lo ký tự đặc biệt
    m_process->start("ping", {"-c", "1", "-W", "2", m_pingHost});
    m_pingTimeout->start(5000);           // phòng khi ping treo
}

void SystemPage::pingFinished(int exitCode, QProcess::ExitStatus status)
{
    m_pingTimeout->stop();
    m_ping->setEnabled(true);

    if (status == QProcess::CrashExit) {
        m_pingResult->setText("ping was stopped (timeout)");
        return;
    }
    const QString output = QString::fromLocal8Bit(m_process->readAllStandardOutput());
    const QRegularExpressionMatch m = QRegularExpression("time=([0-9.]+) ms").match(output);
    if (exitCode == 0 && m.hasMatch())
        m_pingResult->setText(QString("Reachable, %1 ms").arg(m.captured(1)));
    else
        m_pingResult->setText(QString("No reply (exit code %1)").arg(exitCode));
}

void SystemPage::saveBrightness()
{
    Settings settings;
    loadSettings(m_settingsPath, &settings);
    settings.brightness = m_brightness->value();
    QString error;
    if (!saveSettings(m_settingsPath, settings, &error))
        m_brightnessLabel->setText("Save failed: " + error);
}
```
::: explain [Giải thích chi tiết]
**Đèn nền**:
- Khoảng của slider bắt đầu từ 10% `max_brightness` (tối thiểu 1), không bao giờ là 0.
- `valueChanged` ghi sysfs ngay để người dùng thấy độ sáng đổi theo tay; `sliderReleased` mới lưu cấu hình.
- Không có đèn nền (máy tính, hoặc driver chưa nạp) thì slider bị vô hiệu hoá và nhãn hiện lý do.

**Ping**:
- `qOverload<int, QProcess::ExitStatus>`: `QProcess::finished` có hai overload trong Qt 5.
- `errorOccurred` chỉ xử lý `FailedToStart`: khi đó `finished` không bao giờ phát, nên phải trả nút về trạng thái bấm được ở đây.
- Timer 5 giây gọi `kill()`; `finished` báo `CrashExit` và trang hiện "stopped (timeout)".
- Kết quả đọc từ dòng `time=... ms` bằng `QRegularExpression`; mã thoát khác 0 nghĩa là không có phản hồi.

**Mạng, bộ nhớ, giờ**:
- `updateNetwork()` bỏ qua card chưa bật và loopback, chỉ lấy IPv4; card bật nhưng không có kết nối vật lý ghi thêm "(no link)".
- `updateStorage()` gọi `refresh()` trước khi đọc, vì `QStorageInfo` giữ số liệu từ lúc tạo.
- `updateClock()` lấy UTC rồi đổi sang múi giờ hệ thống để hiển thị, đúng cách dùng ở mục Thời gian.
- Giờ cập nhật mỗi giây, mạng và bộ nhớ mỗi 5 giây: không có lý do đọc lại danh sách card mạng mỗi giây.
:::

```cpp [main.cpp]
#include <QApplication>

#include "backlight.h"
#include "settings.h"
#include "systempage.h"

// Đường dẫn đổi được bằng biến môi trường để chạy thử trên máy tính
static QString env(const char *name, const QString &fallback)
{
    const QString value = qEnvironmentVariable(name);
    return value.isEmpty() ? fallback : value;
}

int main(int argc, char *argv[])
{
    QApplication app(argc, argv);

    const QString backlightDir = env("HMI_BACKLIGHT_DIR", "/sys/class/backlight");
    const QString settingsPath = env("HMI_SETTINGS", "/var/lib/hmi/settings.json");
    const QString pingHost = env("HMI_PING_HOST", "192.168.7.1");

    Backlight backlight(backlightDir);

    // Khôi phục độ sáng đã lưu từ lần chạy trước
    Settings settings;
    if (loadSettings(settingsPath, &settings) && settings.brightness > 0)
        backlight.setBrightness(settings.brightness);

    SystemPage page(&backlight, settingsPath, pingHost);

    if (QGuiApplication::platformName() == "linuxfb") {
        page.setWindowFlags(Qt::FramelessWindowHint);
        page.showFullScreen();
    } else {
        page.setFixedSize(240, 320);
        page.show();
    }

    return app.exec();
}
```
::: explain [Giải thích chi tiết]
- Ba biến môi trường `HMI_BACKLIGHT_DIR`, `HMI_SETTINGS`, `HMI_PING_HOST` đổi đường dẫn và địa chỉ; không đặt thì dùng giá trị cho board.
- Độ sáng đã lưu được áp lại trước khi tạo trang, nên slider hiện đúng mức đã khôi phục.
- `192.168.7.1` là máy tính khi nối với BBB qua cáp USB.
:::
::::

### Build và chạy

Trên máy tính không có `/sys/class/backlight`, tạo một thư mục giả lập có cùng cấu trúc:

```bash
mkdir -p /tmp/fake-backlight/lcd
echo 255 > /tmp/fake-backlight/lcd/max_brightness
echo 128 > /tmp/fake-backlight/lcd/brightness

cd example
cmake -S . -B build
cmake --build build
HMI_BACKLIGHT_DIR=/tmp/fake-backlight HMI_SETTINGS=/tmp/hmi/settings.json \
HMI_PING_HOST=127.0.0.1 ./build/system-page
```

Kéo slider rồi xem file giả lập đổi theo: `cat /tmp/fake-backlight/lcd/brightness`. Thả tay rồi xem file cấu hình: `cat /tmp/hmi/settings.json`. Chạy lại chương trình: slider ở đúng mức đã lưu.

### Chạy trên board

Chuẩn bị một lần:

```bash
sudo mkdir -p /var/lib/hmi && sudo chown debian: /var/lib/hmi   # thư mục cấu hình ghi được
sudo cp 90-backlight.rules /etc/udev/rules.d/                     # quyền ghi đèn nền
sudo reboot
ls /sys/class/backlight/                                          # tên thiết bị đèn nền
```

```bash
./system-page -platform linuxfb:fb=/dev/fb1
```

Nếu mục Brightness báo "No backlight device", driver màn hình chưa đăng ký đèn nền (device tree chưa khai báo, hoặc đèn nền nối thẳng nguồn); nếu báo "Permission denied", luật udev chưa chạy hoặc user chưa ở nhóm `video`.

## Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| File cấu hình rỗng sau một lần mất điện | Ghi bằng `QFile` với `WriteOnly`, file bị cắt về 0 trước khi ghi xong | `QSaveFile` + `commit()` |
| `QSaveFile::commit()` thất bại, thư mục có quyền ghi file nhưng không tạo được file mới | `QSaveFile` cần tạo file tạm trong cùng thư mục | Cấp quyền ghi cho thư mục, không chỉ cho file |
| Ghi `brightness` báo "Permission denied" | Chỉ root ghi được sysfs | Luật udev cho nhóm `video`, user trong nhóm `video` |
| Ghi sysfs bằng `QSaveFile` luôn thất bại | sysfs không cho tạo file tạm và đổi tên | Dùng `QFile` thường cho sysfs và file thiết bị |
| Màn hình tối đen, không chỉnh lại được | Slider cho phép mức 0 | Mức nhỏ nhất khoảng 10% |
| Giao diện đứng vài giây khi bấm Ping | `waitForFinished()` hoặc `QProcess::execute()` trên luồng giao diện | Signal `finished`, timer thời hạn |
| `QProcess` không báo gì, nút không bấm lại được | Chương trình không tồn tại: chỉ có `errorOccurred(FailedToStart)`, không có `finished` | Xử lý `FailedToStart` |
| Tên host có ký tự lạ làm lệnh chạy sai | Ghép chuỗi lệnh qua `sh -c` | Truyền tham số dạng danh sách, không qua shell |
| Giờ hiển thị lệch 7 tiếng | Hiển thị giờ UTC, hoặc image thiếu `tzdata` | `toTimeZone(QTimeZone::systemTimeZone())`, cài `tzdata`, đặt múi giờ hệ thống |
| Sau khi khởi động, giờ về một ngày cũ | BBB không có pin giữ giờ | Đồng bộ NTP; ứng dụng dùng `QElapsedTimer` cho khoảng thời gian |
| IP hiển thị không cập nhật khi cắm dây mạng | `QNetworkInterface` không phát signal | Đọc lại theo chu kỳ |
| Dung lượng còn trống không đổi dù đã ghi nhiều | `QStorageInfo` giữ số liệu lúc tạo | Gọi `refresh()` trước khi đọc |
