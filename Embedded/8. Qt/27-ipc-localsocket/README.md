Ở các bài trước, giao diện tự đọc cảm biến: timer trong cùng chương trình gọi xuống phần cứng. Với thiết bị chạy thật lâu ngày, cách đó có một điểm yếu: giao diện là phần phức tạp nhất, dễ lỗi nhất và khi nó crash thì việc đọc cảm biến, ghi lịch sử, điều khiển relay dừng theo. Cách làm phổ biến trên thiết bị nhúng là tách đôi: một tiến trình nền (daemon) không có giao diện mà chỉ lo phần cứng và dữ liệu, còn chương trình giao diện chỉ hiển thị và gửi lệnh, nói chuyện với daemon qua **IPC**.

Bài này dùng `QLocalServer` và `QLocalSocket` cho kênh truyền, JSON Lines làm định dạng bản tin, xử lý chuyển dữ liệu, tự kết nối lại khi daemon khởi động và đọc lịch sử mà daemon ghi vào SQLite ở chế độ chỉ đọc.

## Vì soa tách giao diện và tiến trình nền

```
+--------------- hmi (Qt Widgets) ----------------+          +------------ sensord (Qt Core) ---------+
| DaemonClient --- QLocalSocket ------------------+--------->| QLocalServer                           |
|   <- {..."type":"reading","value":25.84}\n      |  JSON    |   đọc cảm biến mỗi giây                |
|   -> {"client":"hmi","type":"hello"}\n          |  Lines   |   gửi cho mọi client                   |
|                                                 |          |   ghi lịch sử                          |
| History --- SQLite, chỉ đọc --+                 |          +------------------+---------------------+
+-------------------------------|-----------------+                             |
                                +---------------- /tmp/hmi-history.db <---------+  (WAL)
```

| Lợi ích | Vì sao |
| --- | --- |
| Giao diện crash không làm dừng thiết bị | Daemon vẫn đọc cảm biến, ghi lịch sử |
| Phân quyền | Chỉ daemon cần quyền với GPIO, I2C, cổng serial. Giao diện HMI chạy bằng user thường |
| Nhiều client | Giao diện trên màn hình, một công cụ dòng lệnh, một dịch vụ web cùng nói chuyện với một daemon |
| Test daemon không cần màn hình | Gửi bản tin bằng `nc -U` từ terminal hoặc viết test với Qt Test ([Bài 24](../24-qt-test/README.md)) |
| Đổi công nghệ giao diện | Chuyển giao diện sang QML ([Bài 22](../22-cpp-qml-integration/README.md)) không đụng tới daemon |

Traceoff: hai chương trình phải thống nhất định dạng bản tin và giao diện phải chịu được lúc daemon chưa chạy hay vừa khởi động lại.

## QLocalServer và QLocalSocket

Trên Linux, `QLocalServer` và `QLocalSocket` là Unix domain socket: kênh truyền giữa hai tiến trình trên cùng máy, đi qua kernel, không qua mạng, nhanh hơn TCP và không mở cổng nào ra ngoài. Cả hai nằm trong module Qt Network.

```cpp
// Daemon
QLocalServer server;
QLocalServer::removeServer("hmi-sensord");
server.listen("hmi-sensord");             // tạo file socket /tmp/hmi-sensord
connect(&server, &QLocalServer::newConnection, ...);

// Giao diện
QLocalSocket socket;
socket.connectToServer("hmi-sensord");
```

| Tên truyền vào | File socket |
| --- | --- |
| `"hmi-sensord"` (không phải đường dẫn tuyệt đối) | Thư mục tạm của hệ thống: `/tmp/hmi-sensord` |
| `"/run/hmi/sensord.sock"` | Đúng đường dẫn đó |

Giao tiếp của `QLocalSocket` giống `QTcpSocket`: `write()`, signal `readyRead()`, `connected()`, `disconnected()`, `errorOccurred()` (signal này có từ Qt 5.15; bản cũ hơn tên là `error()` và bị overload).

**File socket còn sót.** File socket do `listen()` tạo chỉ được xoá khi server đóng cẩn thận. Daemon bị `kill -9`, crash hay mất điện để lại file đó và lần chạy sau `listen()` thất bại:

```
listen without removeServer: false QAbstractSocket::AddressInUseError "QLocalServer::listen: Address in use"
listen after removeServer: true
```

Vì vậy daemon gọi `QLocalServer::removeServer(name)` trước `listen()`. Hàm này xoá file socket bất kể có server nào đang dùng nó hay không: nếu lỡ chạy hai daemon cùng lúc, cái chạy sau sẽ cướp tên của cái chạy trước. Hãy để systemd quản lý daemon để luôn chỉ có một bản đang chạy.

**Quyền truy cập.** File socket là một file trong hệ thống file, ai có quyền ghi vào nó thì kết nối được. `setSocketOptions(QLocalServer::UserAccessOption | QLocalServer::GroupAccessOption)` giới hạn cho user và nhóm của daemon. Trên thiết bị thật, đặt socket trong một thư mục riêng như `/run/hmi/` (systemd tạo bằng `RuntimeDirectory=`) thay vì `/tmp` mà mọi user đều ghi được.

## JSON Lines

Socket chỉ truyền một dòng byte liên tục; hai bên phải thống nhất cách chia dòng byte đó thành từng bản tin. **JSON Lines** là cách đơn giản nhất: mỗi bản tin là một object JSON viết trên một dòng, kết thúc bằng ký tự xuống dòng `\n`.

```
{"sensor":"tank2","ts":1764396590754,"type":"reading","value":25.84}
{"client":"hmi","type":"hello"}
{"type":"welcome","version":1}
```

`QJsonObject` sắp các khoá theo thứ tự chữ cái khi ghi ra nên `type` không nhất thiết đứng đầu; bên nhận đọc theo tên khoá nên thứ tự không quan trọng.

- Đọc được bằng mắt, gõ tay được để thử: `nc -U /tmp/hmi-sensord` in ra từng dòng daemon gửi.
- JSON dạng `QJsonDocument::Compact` không bao giờ chứa ký tự xuống dòng thật: xuống dòng bên trong chuỗi được viết thành hai ký tự `\n`. Nên `\n` luôn là ranh giới bản tin, không cần độ dài hay ký tự thoát nào khác.
- Mỗi bản tin có trường `type` để bên nhận biết cách xử lý; thêm loại bản tin mới không làm hỏng bên nhận cũ (nó bỏ qua `type` lạ).

```cpp
// Gửi
const QByteArray line = QJsonDocument(message).toJson(QJsonDocument::Compact) + '\n';
socket->write(line);

// Nhận một dòng
QJsonParseError error;
const QJsonDocument doc = QJsonDocument::fromJson(line, &error);
if (error.error != QJsonParseError::NoError || !doc.isObject())
    qWarning() << error.errorString();          // ví dụ "unterminated object"
const QJsonObject message = doc.object();
const double value = message.value("value").toDouble();
```

Số trong JSON là `double`. Mốc thời gian tính bằng mili giây từ epoch (khoảng 1.7×10¹²) vẫn nằm trong phạm vi `double` biểu diễn chính xác, nhưng số nguyên 64 bit lớn hơn 2⁵³ thì không; khi cần, gửi chúng dạng chuỗi. Đọc trường bằng `value("x").toInt(mặc định)`: thiếu trường hay sai kiểu thì nhận giá trị mặc định chứ không crash.

## Đóng khung khi đọc thiếu

Lỗi hay gặp nhất khi mới làm IPC là coi mỗi lần `readyRead()` là một bản tin:

```cpp
// SAI: một lần readyRead không phải một bản tin
connect(socket, &QLocalSocket::readyRead, [socket]() {
    const QJsonDocument doc = QJsonDocument::fromJson(socket->readAll());
});
```

Socket là dòng byte, không có khái niệm bản tin. Một lần `readyRead()` có thể chứa nửa dòng, đúng một dòng, hay vài dòng rưỡi, tuỳ bên gửi ghi bao nhiêu mỗi lần, kernel gom thế nào, và event loop chạy lúc nào. Trên máy tính, với bản tin nhỏ, gần như lần nào cũng đúng một dòng, nên lỗi này không lộ ra khi thử; lên board, lúc CPU bận, nó xuất hiện.

Cách làm đúng: giữ một bộ đệm. Mỗi lần có dữ liệu, nối vào bộ đệm, cắt ra mọi dòng hoàn chỉnh, giữ lại phần dòng còn dở cho lần sau.

```cpp
m_buffer.append(m_socket->readAll());

int start = 0;
for (;;) {
    const int end = m_buffer.indexOf('\n', start);
    if (end < 0)
        break;                                // phần còn lại chưa đủ một dòng
    handleLine(m_buffer.mid(start, end - start));
    start = end + 1;
}
m_buffer.remove(0, start);                    // giữ lại phần dòng còn dở
```

Thử gửi bốn mảnh cố tình cắt ngang giữa các dòng, kèm một dòng hỏng:

| Mảnh gửi | Nội dung |
| --- | --- |
| 1 | `{"type":"a","v":1}\n{"type":"b",` |
| 2 | `"v":2}\n{"type":"c","v":3}\n{"type":"d"` |
| 3 | `,"v":4}\n{"type":\n` |
| 4 | `{"type":"e","v":5}\n` |

Bên nhận được 4 lần `readyRead()` và tách ra đúng `a=1, b=2, c=3, d=4`, một lỗi "unterminated object" cho dòng hỏng, rồi `e=5`. Dòng hỏng chỉ làm mất chính nó, không kéo theo các dòng sau.

Hai chi tiết nữa:
- **Giới hạn độ dài dòng.** Bên kia bị lỗi và gửi mãi không có `\n` thì bộ đệm lớn mãi tới hết RAM. Vượt giới hạn (64 KB trong ví dụ) thì coi kết nối hỏng và cắt.
- **Xoá bộ đệm khi kết nối lại.** Phần dòng dở của kết nối cũ không được ghép với dữ liệu của kết nối mới.

`QIODevice` có sẵn `canReadLine()` và `readLine()` làm gần giống việc này; tự giữ bộ đệm như trên cho phép kiểm soát giới hạn độ dài và xử lý dòng hỏng theo ý mình.

## Tự kết nối lại

Giao diện không được giả định daemon luôn sẵn sàng: lúc khởi động, giao diện có thể chạy trước daemon; daemon có thể crash và được systemd khởi động lại. Lớp `DaemonClient` trong ví dụ là một máy trạng thái nhỏ:

```
          start()                    connected()
Waiting ----------> Connecting --------------------> Connected
   ^                    |                                |
   |  hết thời gian chờ | errorOccurred()                | disconnected()
   +--------------------+--------------------------------+
        (chờ 0.5 s, 1 s, 2 s, 4 s, 8 s, 8 s...)
```

- Mỗi lần thất bại, thời gian chờ gấp đôi, tối đa 8 giây: daemon vừa khởi động lại thì kết nối nhanh, daemon chết hẳn thì không thử dồn dập tốn CPU.
- Kết nối được thì thời gian chờ trở về 0.5 giây.
- Khi đang kết nối mà thất bại (daemon chưa chạy), `QLocalSocket` chỉ phát `errorOccurred()`, không phát `disconnected()`, vì chưa bao giờ kết nối. Khi đang kết nối mà mất (daemon chết), có `disconnected()`. Phải xử lý cả hai, và một lỗi có thể phát nhiều signal nên chỉ hẹn giờ thử lại một lần.

Diễn biến thật khi chạy giao diện trước, bật daemon ở giây thứ 3, `kill -9` daemon ở giây thứ 7, bật lại ở giây thứ 10:

| Thời điểm | Trạng thái |
| --- | --- |
| 0 ms | Connecting -> Waiting, thử lại sau 0.5 s |
| 537 ms | Connecting -> Waiting, thử lại sau 1 s |
| 1558 ms | Connecting -> Waiting, thử lại sau 2 s |
| 3561 ms | Connecting -> Connected, nhận `welcome` |
| 7013 ms | Daemon bị giết -> Waiting, thử lại sau 0.5 s |
| 7567, 8569 ms | Connecting -> Waiting (1 s, 2 s) |
| 10598 ms | Connecting -> Connected, nhận `welcome` |

Giao diện phải cho người vận hành thấy trạng thái này: khi mất kết nối, không hiện giá trị cuối cùng như thể vẫn còn mới, mà hiện rõ là không có dữ liệu.

![Màn hình khi daemon đang chạy và ngay sau khi daemon bị tắt](img/connection-states.png)

Lịch sử bên dưới vẫn hiện được khi daemon đã tắt, vì nó đọc thẳng từ file SQLite, không qua socket.

## Đọc SQLite ở chế độ chỉ đọc

Daemon ghi mọi giá trị vào SQLite để giao diện xem lại lịch sử. Giao diện chỉ cần đọc, nên mở cơ sở dữ liệu ở chế độ chỉ đọc:

```cpp
QSqlDatabase db = QSqlDatabase::addDatabase("QSQLITE", "history");
db.setDatabaseName("/tmp/hmi-history.db");
db.setConnectOptions("QSQLITE_OPEN_READONLY;QSQLITE_BUSY_TIMEOUT=200");
db.open();
```

| Lựa chọn | Tác dụng |
| --- | --- |
| `QSQLITE_OPEN_READONLY` | Mọi lệnh ghi bị từ chối: giao diện không thể làm hỏng dữ liệu của daemon, kể cả do lỗi code |
| `QSQLITE_BUSY_TIMEOUT=200` | File đang bị khoá thì chờ tối đa 200 ms rồi mới báo lỗi, thay vì báo lỗi ngay |
| Tên kết nối riêng (`"history"`) | Không đụng tới kết nối mặc định nếu chương trình còn dùng SQLite cho việc khác |

Phía daemon bật chế độ **WAL** (write-ahead log) một lần sau khi mở:

```sql
PRAGMA journal_mode=WAL;
```

Ở chế độ mặc định, lúc daemon ghi, file bị khoá và giao diện đọc phải chờ. Với WAL, dữ liệu mới được ghi vào file `-wal` bên cạnh; người đọc vẫn đọc được trong lúc người ghi đang ghi. Chế độ này lưu trong file cơ sở dữ liệu, nên phía đọc không cần đặt lại; SQLite tự tạo hai file `hmi-history.db-wal` và `hmi-history.db-shm` cạnh file chính.

Kết quả chạy trong lúc daemon đang ghi mỗi giây:

```
read-only latest(3): 3 rows, error: ""
insert through read-only connection: false "attempt to write a readonly database Unable to fetch row"
journal_mode seen by reader: "wal"
missing file: "unable to open database file Error opening database"
```

Vài quy tắc:
- Giao diện mở cơ sở dữ liệu khi cần và chịu được lúc file chưa tồn tại (daemon chưa chạy lần nào): báo lỗi trên màn hình, thử lại lần sau.
- Truy vấn ngắn, đọc xong là xong: một `QSqlQuery` còn đang mở giữ khoá đọc, và với WAL thì làm SQLite không gộp được file `-wal` vào file chính.
- Mỗi kết nối `QSqlDatabase` chỉ dùng trên luồng đã tạo nó. Nếu truy vấn lâu, chạy trong luồng riêng với kết nối riêng ([Bài 13](../13-threads/README.md)).
- Lịch sử lớn dần mãi: daemon phải xoá dữ liệu cũ định kỳ (`DELETE FROM readings WHERE ts < ?`). Ghi nhiều giá trị mỗi giây thì gom vào một transaction để đỡ mòn flash.

## Ví dụ

Hai chương trình trong cùng một dự án:
- **`sensord`**: không có giao diện, chỉ dùng Qt Core, Qt Network, Qt SQL. Mỗi giây sinh một giá trị nhiệt độ giả lập, gửi cho mọi client đang kết nối và ghi vào SQLite. Trả lời bản tin `hello` bằng `welcome`.
- **`hmi`**: màn hình 240×320 với nhãn trạng thái kết nối, giá trị trực tiếp nhận qua socket, và 8 giá trị gần nhất đọc từ SQLite mỗi giây.

Phần đóng khung JSON Lines là static lib `ipccommon`, dùng chung cho cả hai.

```
example/
+-- CMakeLists.txt
+-- common/
|   +-- jsonlinesocket.h, jsonlinesocket.cpp     -> ipccommon (static lib)
+-- sensord/
|   +-- main.cpp
+-- hmi/
    +-- daemonclient.h, daemonclient.cpp         -> kết nối, tự kết nối lại
    +-- history.h, history.cpp                   -> SQLite chỉ đọc
    +-- monitorscreen.h, monitorscreen.cpp
    +-- main.cpp
```

:::: code-group
```cmake [CMakeLists.txt]
cmake_minimum_required(VERSION 3.16)
project(hmi-ipc VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)

find_package(Qt5 REQUIRED COMPONENTS Widgets Network Sql)

# Giao thức dùng chung: JSON Lines trên QLocalSocket
add_library(ipccommon STATIC
    common/jsonlinesocket.h
    common/jsonlinesocket.cpp
)
target_include_directories(ipccommon PUBLIC common)
target_link_libraries(ipccommon PUBLIC Qt5::Network)

# Tiến trình nền: đọc cảm biến, phát dữ liệu, ghi lịch sử. Không có giao diện
add_executable(sensord sensord/main.cpp)
target_link_libraries(sensord PRIVATE ipccommon Qt5::Sql)

# Giao diện
add_executable(hmi
    hmi/daemonclient.h
    hmi/daemonclient.cpp
    hmi/history.h
    hmi/history.cpp
    hmi/monitorscreen.h
    hmi/monitorscreen.cpp
    hmi/main.cpp
)
target_link_libraries(hmi PRIVATE ipccommon Qt5::Widgets Qt5::Sql)

install(TARGETS sensord hmi RUNTIME DESTINATION bin)
```
::: explain [Giải thích chi tiết]
- `Network` cho `QLocalServer`/`QLocalSocket`, `Sql` cho `QSqlDatabase`; `sensord` không link `Qt5::Widgets`, chạy được trên image không có thư viện giao diện.
- `ipccommon` link `PUBLIC Qt5::Network`: cả hai chương trình nhận Qt Network qua thư viện này.
- `install(TARGETS sensord hmi ...)`: deploy cả hai lên board cùng lúc.
:::

```cpp [common/jsonlinesocket.h]
#ifndef JSONLINESOCKET_H
#define JSONLINESOCKET_H

#include <QByteArray>
#include <QJsonObject>
#include <QObject>

class QLocalSocket;

// JSON Lines trên QLocalSocket: mỗi bản tin là một object JSON trên một dòng, kết thúc bằng '\n'
class JsonLineSocket : public QObject
{
    Q_OBJECT

public:
    static constexpr int MaxLineBytes = 64 * 1024;   // dòng dài hơn: coi như bên kia hỏng

    // Nhận quyền sở hữu socket
    explicit JsonLineSocket(QLocalSocket *socket, QObject *parent = nullptr);

    QLocalSocket *socket() const { return m_socket; }
    bool send(const QJsonObject &message);
    void clear();                                     // bỏ phần dòng còn dở, khi kết nối lại

signals:
    void messageReceived(const QJsonObject &message);
    void protocolError(const QString &reason);

private:
    void readAvailable();

    QLocalSocket *m_socket;
    QByteArray m_buffer;                              // dữ liệu đã nhận nhưng chưa đủ một dòng
};

#endif // JSONLINESOCKET_H
```
::: explain [Giải thích chi tiết]
- Lớp bọc một `QLocalSocket` và nhận quyền sở hữu nó: socket bị xoá cùng `JsonLineSocket`.
- Hai signal: `messageReceived` cho mỗi bản tin hợp lệ, `protocolError` cho dòng hỏng hay dòng quá dài. Bên dùng không phải biết gì về bộ đệm.
- `clear()` để `DaemonClient` bỏ phần dòng dở khi kết nối lại.
:::

```cpp [common/jsonlinesocket.cpp]
#include "jsonlinesocket.h"

#include <QJsonDocument>
#include <QLocalSocket>

JsonLineSocket::JsonLineSocket(QLocalSocket *socket, QObject *parent)
    : QObject(parent)
    , m_socket(socket)
{
    m_socket->setParent(this);
    connect(m_socket, &QLocalSocket::readyRead, this, &JsonLineSocket::readAvailable);
}

bool JsonLineSocket::send(const QJsonObject &message)
{
    // Compact không bao giờ chứa ký tự xuống dòng: '\n' trong chuỗi được viết thành "\n"
    const QByteArray line = QJsonDocument(message).toJson(QJsonDocument::Compact) + '\n';
    return m_socket->write(line) == line.size();
}

void JsonLineSocket::clear()
{
    m_buffer.clear();
}

void JsonLineSocket::readAvailable()
{
    // Một lần readyRead có thể chứa nửa dòng, đúng một dòng, hay nhiều dòng
    m_buffer.append(m_socket->readAll());

    int start = 0;
    for (;;) {
        const int end = m_buffer.indexOf('\n', start);
        if (end < 0)
            break;                                    // phần còn lại chưa đủ một dòng: chờ lần sau
        const QByteArray line = m_buffer.mid(start, end - start).trimmed();
        start = end + 1;
        if (line.isEmpty())
            continue;

        QJsonParseError error;
        const QJsonDocument doc = QJsonDocument::fromJson(line, &error);
        if (error.error != QJsonParseError::NoError || !doc.isObject()) {
            emit protocolError(QString("Bad line: %1").arg(error.errorString()));
            continue;                                 // bỏ dòng hỏng, đọc tiếp dòng sau
        }
        emit messageReceived(doc.object());
    }
    m_buffer.remove(0, start);                        // giữ lại phần dòng còn dở

    if (m_buffer.size() > MaxLineBytes) {
        emit protocolError("Line too long");
        m_buffer.clear();
        m_socket->abort();
    }
}
```
::: explain [Giải thích chi tiết]
- `send()` dùng `Compact` rồi thêm `'\n'`, so số byte đã ghi với độ dài dòng.
- `readAvailable()` là đoạn đóng khung ở mục trên: nối vào bộ đệm, cắt mọi dòng hoàn chỉnh, giữ phần dở. `trimmed()` bỏ khoảng trắng và `\r` nếu bên gửi dùng `\r\n`; dòng trống bị bỏ qua.
- Dòng hỏng: phát `protocolError` rồi `continue`, đọc tiếp các dòng sau.
- Bộ đệm vượt `MaxLineBytes` mà vẫn chưa có `\n`: `abort()` kết nối. Phía giao diện sẽ thấy `disconnected` và tự kết nối lại.
:::

```cpp [sensord/main.cpp]
// sensord: đọc cảm biến (giả lập), phát giá trị cho mọi client, ghi lịch sử vào SQLite
#include <QCoreApplication>
#include <QDateTime>
#include <QDebug>
#include <QJsonObject>
#include <QLocalServer>
#include <QLocalSocket>
#include <QRandomGenerator>
#include <QSqlDatabase>
#include <QSqlError>
#include <QSqlQuery>
#include <QTimer>
#include <cmath>

#include "jsonlinesocket.h"

static QString env(const char *name, const QString &fallback)
{
    const QString value = qEnvironmentVariable(name);
    return value.isEmpty() ? fallback : value;
}

int main(int argc, char *argv[])
{
    QCoreApplication app(argc, argv);
    const QString serverName = env("HMI_SOCKET", "hmi-sensord");
    const QString dbPath = env("HMI_DB", "/tmp/hmi-history.db");

    // 1. SQLite: chế độ WAL để giao diện đọc được trong lúc tiến trình này ghi
    QSqlDatabase db = QSqlDatabase::addDatabase("QSQLITE");
    db.setDatabaseName(dbPath);
    if (!db.open()) {
        qCritical() << "Cannot open" << dbPath << db.lastError().text();
        return 1;
    }
    QSqlQuery setup(db);
    setup.exec("PRAGMA journal_mode=WAL");
    setup.exec("CREATE TABLE IF NOT EXISTS readings ("
               " ts INTEGER NOT NULL, sensor TEXT NOT NULL, value REAL NOT NULL)");
    QSqlQuery insert(db);
    insert.prepare("INSERT INTO readings (ts, sensor, value) VALUES (?, ?, ?)");

    // 2. Server: xoá file socket còn sót nếu lần chạy trước bị kill, rồi mới listen
    QLocalServer server;
    server.setSocketOptions(QLocalServer::UserAccessOption | QLocalServer::GroupAccessOption);
    QLocalServer::removeServer(serverName);
    if (!server.listen(serverName)) {
        qCritical() << "Cannot listen:" << server.errorString();
        return 1;
    }
    qInfo() << "Listening on" << server.fullServerName();

    QList<JsonLineSocket *> clients;
    QObject::connect(&server, &QLocalServer::newConnection, [&]() {
        while (QLocalSocket *socket = server.nextPendingConnection()) {
            auto *client = new JsonLineSocket(socket, &server);
            clients.append(client);

            QObject::connect(socket, &QLocalSocket::disconnected, client, [&clients, client]() {
                clients.removeOne(client);
                client->deleteLater();
            });
            QObject::connect(client, &JsonLineSocket::messageReceived, client,
                             [client](const QJsonObject &message) {
                if (message.value("type").toString() == "hello")
                    client->send({{"type", "welcome"}, {"version", 1}});
            });
            QObject::connect(client, &JsonLineSocket::protocolError, client, [](const QString &reason) {
                qWarning() << "Client protocol error:" << reason;
            });
        }
    });

    // 3. Mỗi giây: một giá trị mới, gửi cho mọi client và ghi lịch sử
    double value = 26.0;
    QTimer timer;
    QObject::connect(&timer, &QTimer::timeout, [&]() {
        value += (QRandomGenerator::global()->generateDouble() - 0.5) * 0.8;
        const double rounded = std::round(value * 100) / 100;
        const qint64 ts = QDateTime::currentMSecsSinceEpoch();

        insert.addBindValue(ts);
        insert.addBindValue("tank2");
        insert.addBindValue(rounded);
        if (!insert.exec())
            qWarning() << "Insert failed:" << insert.lastError().text();

        const QJsonObject message{{"type", "reading"}, {"sensor", "tank2"},
                                  {"value", rounded}, {"ts", ts}};
        for (JsonLineSocket *client : qAsConst(clients))
            client->send(message);
    });
    timer.start(1000);

    return app.exec();
}
```
::: explain [Giải thích chi tiết]
**Bước 1, SQLite**: mở cơ sở dữ liệu mặc định, bật WAL, tạo bảng nếu chưa có. `insert` được `prepare()` một lần, mỗi giây chỉ gắn giá trị mới bằng `addBindValue()` rồi `exec()`.

**Bước 2, server**:
- `setSocketOptions()` trước `listen()`: chỉ user và nhóm của daemon kết nối được.
- `removeServer()` trước `listen()`: dọn file socket do lần chạy trước bị giết để lại.
- Mỗi kết nối mới được bọc trong một `JsonLineSocket` và cất vào `clients`. Khi client ngắt, gỡ khỏi danh sách và `deleteLater()`: không xoá ngay trong slot của chính đối tượng đó ([Bài 4](../04-parent-child/README.md)).
- Các lambda nhận `client` làm context object: client bị xoá thì kết nối tự hủy.

**Bước 3, timer**: giá trị đi ngẫu nhiên quanh giá trị trước, làm tròn 2 chữ số, ghi vào SQLite rồi gửi cho mọi client. Daemon không biết có bao nhiêu client hay client là gì.
:::

```cpp [hmi/daemonclient.h]
#ifndef DAEMONCLIENT_H
#define DAEMONCLIENT_H

#include <QJsonObject>
#include <QLocalSocket>
#include <QObject>
#include <QTimer>

class JsonLineSocket;

// Kết nối tới sensord, tự kết nối lại khi mất, thời gian chờ tăng dần 0.5 s -> 8 s
class DaemonClient : public QObject
{
    Q_OBJECT

public:
    enum class State { Connecting, Connected, Waiting };
    Q_ENUM(State)

    static constexpr int FirstDelayMs = 500;
    static constexpr int MaxDelayMs = 8000;

    explicit DaemonClient(const QString &serverName, QObject *parent = nullptr);

    void start();
    State state() const { return m_state; }
    int nextRetryMs() const { return m_retry.remainingTime(); }
    bool send(const QJsonObject &message);

signals:
    void stateChanged(DaemonClient::State state);
    void messageReceived(const QJsonObject &message);

private:
    void connectNow();
    void scheduleRetry();
    void setState(State state);

    QString m_serverName;
    QLocalSocket *m_socket;
    JsonLineSocket *m_lines;
    QTimer m_retry;
    int m_delayMs = FirstDelayMs;
    State m_state = State::Waiting;
};

#endif // DAEMONCLIENT_H
```
::: explain [Giải thích chi tiết]
- `State` có `Q_ENUM`: in bằng `qDebug()` ra tên (`DaemonClient::State::Connected`) thay vì số.
- `nextRetryMs()` cho giao diện hiện đếm ngược tới lần thử tiếp theo.
- `QTimer m_retry` là biến thành viên dạng single-shot, dùng lại cho mọi lần chờ.
:::

```cpp [hmi/daemonclient.cpp]
#include "daemonclient.h"
#include "jsonlinesocket.h"

DaemonClient::DaemonClient(const QString &serverName, QObject *parent)
    : QObject(parent)
    , m_serverName(serverName)
    , m_socket(new QLocalSocket)
    , m_lines(new JsonLineSocket(m_socket, this))
{
    m_retry.setSingleShot(true);
    connect(&m_retry, &QTimer::timeout, this, &DaemonClient::connectNow);

    connect(m_socket, &QLocalSocket::connected, this, [this]() {
        m_delayMs = FirstDelayMs;                     // kết nối được: lần mất sau lại chờ ngắn
        setState(State::Connected);
        send({{"type", "hello"}, {"client", "hmi"}});
    });
    // Đang kết nối mà thất bại: chỉ có errorOccurred, không có disconnected
    connect(m_socket, &QLocalSocket::errorOccurred, this, [this]() {
        if (m_socket->state() != QLocalSocket::ConnectedState)
            scheduleRetry();
    });
    connect(m_socket, &QLocalSocket::disconnected, this, &DaemonClient::scheduleRetry);
    connect(m_lines, &JsonLineSocket::messageReceived, this, &DaemonClient::messageReceived);
}

void DaemonClient::start()
{
    connectNow();
}

bool DaemonClient::send(const QJsonObject &message)
{
    return m_state == State::Connected && m_lines->send(message);
}

void DaemonClient::connectNow()
{
    m_lines->clear();                                 // không ghép dữ liệu cũ với kết nối mới
    setState(State::Connecting);
    m_socket->connectToServer(m_serverName);
}

void DaemonClient::scheduleRetry()
{
    if (m_retry.isActive())
        return;                                       // một lỗi có thể báo nhiều signal
    m_retry.start(m_delayMs);
    m_delayMs = qMin(m_delayMs * 2, MaxDelayMs);
    setState(State::Waiting);
}

void DaemonClient::setState(State state)
{
    if (state == m_state)
        return;
    m_state = state;
    emit stateChanged(state);
}
```
::: explain [Giải thích chi tiết]
- `connected`: đặt lại thời gian chờ, chuyển sang `Connected`, gửi `hello`.
- `errorOccurred` chỉ hẹn thử lại khi chưa kết nối: lỗi lúc đang kết nối bình thường được báo qua `disconnected`.
- `scheduleRetry()` bỏ qua nếu đã có hẹn giờ: một lần mất kết nối có thể phát cả `errorOccurred` lẫn `disconnected`.
- `connectNow()` gọi `clear()` trước khi kết nối lại; dùng lại cùng một `QLocalSocket` cho mọi lần kết nối.
- `send()` chỉ gửi khi đang `Connected`, trả về `false` thay vì ghi vào socket chưa kết nối.
:::

```cpp [hmi/history.h]
#ifndef HISTORY_H
#define HISTORY_H

#include <QDateTime>
#include <QString>
#include <QVector>

struct Reading
{
    QDateTime time;
    QString sensor;
    double value = 0;
};

// Đọc lịch sử do sensord ghi, mở SQLite ở chế độ chỉ đọc
class History
{
public:
    explicit History(const QString &path);
    ~History();

    QVector<Reading> latest(int count, QString *error = nullptr);

private:
    bool ensureOpen(QString *error);

    QString m_connection;      // tên kết nối riêng, không đụng kết nối mặc định
};

#endif // HISTORY_H
```
::: explain [Giải thích chi tiết]
- `History` không giữ `QSqlDatabase` làm biến thành viên mà chỉ giữ tên kết nối, lấy ra bằng `QSqlDatabase::database(tên)` khi cần: đúng cách Qt khuyên dùng, để `removeDatabase()` trong destructor không báo "connection is still in use".
:::

```cpp [hmi/history.cpp]
#include "history.h"

#include <QSqlDatabase>
#include <QSqlError>
#include <QSqlQuery>
#include <QVariant>

History::History(const QString &path)
    : m_connection("history")
{
    QSqlDatabase db = QSqlDatabase::addDatabase("QSQLITE", m_connection);
    db.setDatabaseName(path);
    // Chỉ đọc: giao diện không bao giờ ghi nhầm; chờ tối đa 200 ms nếu file đang bị khoá
    db.setConnectOptions("QSQLITE_OPEN_READONLY;QSQLITE_BUSY_TIMEOUT=200");
}

History::~History()
{
    // Đóng và gỡ kết nối khi không còn QSqlDatabase nào dùng nó
    QSqlDatabase::database(m_connection, false).close();
    QSqlDatabase::removeDatabase(m_connection);
}

bool History::ensureOpen(QString *error)
{
    QSqlDatabase db = QSqlDatabase::database(m_connection, false);
    if (db.isOpen())
        return true;
    if (db.open())
        return true;
    if (error)
        *error = db.lastError().text();      // ví dụ sensord chưa tạo file
    return false;
}

QVector<Reading> History::latest(int count, QString *error)
{
    QVector<Reading> rows;
    if (!ensureOpen(error))
        return rows;

    QSqlQuery query(QSqlDatabase::database(m_connection, false));
    query.prepare("SELECT ts, sensor, value FROM readings ORDER BY ts DESC LIMIT ?");
    query.addBindValue(count);
    if (!query.exec()) {
        if (error)
            *error = query.lastError().text();
        return rows;
    }
    while (query.next())
        rows.append({QDateTime::fromMSecsSinceEpoch(query.value(0).toLongLong()),
                     query.value(1).toString(), query.value(2).toDouble()});
    return rows;
}
```
::: explain [Giải thích chi tiết]
- Constructor chỉ khai báo kết nối và lựa chọn, chưa mở: file có thể chưa tồn tại lúc giao diện khởi động.
- `ensureOpen()` mở khi cần; mở không được thì trả lỗi để màn hình hiện, lần gọi sau thử lại.
- Truy vấn dùng `prepare()` và `addBindValue()`: không ghép số vào chuỗi SQL.
- Cột `ts` lưu mili giây từ epoch, đổi lại bằng `QDateTime::fromMSecsSinceEpoch()`.
- `#include <QVariant>`: `query.value()` trả về `QVariant`, header của Qt SQL không include sẵn định nghĩa đầy đủ của nó.
:::

```cpp [hmi/monitorscreen.h]
#ifndef MONITORSCREEN_H
#define MONITORSCREEN_H

#include <QWidget>

#include "daemonclient.h"

class History;
class QLabel;
class QListWidget;

// Giá trị trực tiếp từ sensord, trạng thái kết nối, 8 giá trị gần nhất đọc từ SQLite
class MonitorScreen : public QWidget
{
    Q_OBJECT

public:
    MonitorScreen(DaemonClient *client, History *history, QWidget *parent = nullptr);

private:
    void updateStatus();
    void showReading(const QJsonObject &message);
    void refreshHistory();

    DaemonClient *m_client;
    History *m_history;
    QLabel *m_status;
    QLabel *m_value;
    QListWidget *m_list;
};

#endif // MONITORSCREEN_H
```
::: explain [Giải thích chi tiết]
- Màn hình nhận `DaemonClient` và `History` qua con trỏ, không tự tạo: `main()` sở hữu cả hai, màn hình chỉ hiển thị.
:::

```cpp [hmi/monitorscreen.cpp]
#include "monitorscreen.h"
#include "history.h"

#include <QJsonObject>
#include <QLabel>
#include <QListWidget>
#include <QTimer>
#include <QVBoxLayout>

MonitorScreen::MonitorScreen(DaemonClient *client, History *history, QWidget *parent)
    : QWidget(parent)
    , m_client(client)
    , m_history(history)
    , m_status(new QLabel)
    , m_value(new QLabel("--.- °C"))
    , m_list(new QListWidget)
{
    m_status->setAlignment(Qt::AlignCenter);
    m_status->setMinimumHeight(26);

    QFont valueFont = m_value->font();
    valueFont.setPixelSize(32);
    valueFont.setBold(true);
    m_value->setFont(valueFont);
    m_value->setAlignment(Qt::AlignCenter);

    m_list->setSelectionMode(QAbstractItemView::NoSelection);
    m_list->setFocusPolicy(Qt::NoFocus);

    auto *layout = new QVBoxLayout(this);
    layout->setContentsMargins(6, 6, 6, 6);
    layout->setSpacing(4);
    layout->addWidget(m_status);
    layout->addWidget(new QLabel("Tank 2 temperature"));
    layout->addWidget(m_value);
    layout->addWidget(new QLabel("History (SQLite, read-only)"));
    layout->addWidget(m_list, 1);

    connect(client, &DaemonClient::stateChanged, this, &MonitorScreen::updateStatus);
    connect(client, &DaemonClient::messageReceived, this, &MonitorScreen::showReading);

    // Đồng hồ đếm ngược trên nhãn trạng thái và lịch sử: cập nhật mỗi giây
    auto *timer = new QTimer(this);
    connect(timer, &QTimer::timeout, this, &MonitorScreen::updateStatus);
    connect(timer, &QTimer::timeout, this, &MonitorScreen::refreshHistory);
    timer->start(1000);

    updateStatus();
    refreshHistory();
}

void MonitorScreen::updateStatus()
{
    QString text, color;
    switch (m_client->state()) {
    case DaemonClient::State::Connected:
        text = "Connected";
        color = "#2e9d4f";
        break;
    case DaemonClient::State::Connecting:
        text = "Connecting...";
        color = "#c08000";
        break;
    case DaemonClient::State::Waiting:
        text = QString("Disconnected, retry in %1 s")
                   .arg((m_client->nextRetryMs() + 999) / 1000);
        color = "#e02020";
        m_value->setText("--.- °C");          // không hiện giá trị cũ như thể còn mới
        break;
    }
    m_status->setText(text);
    m_status->setStyleSheet(QString("background: %1; color: white; font-weight: bold;").arg(color));
}

void MonitorScreen::showReading(const QJsonObject &message)
{
    if (message.value("type").toString() != "reading")
        return;
    m_value->setText(QString("%1 °C").arg(message.value("value").toDouble(), 0, 'f', 2));
}

void MonitorScreen::refreshHistory()
{
    QString error;
    const QVector<Reading> rows = m_history->latest(8, &error);
    m_list->clear();
    if (!error.isEmpty()) {
        m_list->addItem("History unavailable: " + error);
        return;
    }
    for (const Reading &r : rows)
        m_list->addItem(QString("%1  %2  %3")
                            .arg(r.time.toString("HH:mm:ss"), r.sensor)
                            .arg(r.value, 0, 'f', 2));
}
```
::: explain [Giải thích chi tiết]
- `updateStatus()` đổi chữ và màu nền nhãn theo trạng thái; khi `Waiting`, giá trị trực tiếp về `--.- °C`.
- `nextRetryMs()` làm tròn lên giây để nhãn đếm ngược 2, 1 thay vì 1.9, 0.9.
- `showReading()` chỉ xử lý bản tin `type` là `reading`; loại khác (như `welcome`) bỏ qua.
- Timer 1 giây vừa cập nhật đếm ngược vừa đọc lại lịch sử. Truy vấn 8 dòng theo `ts DESC` rất rẻ; với bảng lớn, thêm chỉ mục cho cột `ts`.
:::

```cpp [hmi/main.cpp]
#include <QApplication>

#include "daemonclient.h"
#include "history.h"
#include "monitorscreen.h"

static QString env(const char *name, const QString &fallback)
{
    const QString value = qEnvironmentVariable(name);
    return value.isEmpty() ? fallback : value;
}

int main(int argc, char *argv[])
{
    QApplication app(argc, argv);

    DaemonClient client(env("HMI_SOCKET", "hmi-sensord"));
    History history(env("HMI_DB", "/tmp/hmi-history.db"));
    MonitorScreen screen(&client, &history);

    client.start();                     // sensord chưa chạy cũng không sao: tự thử lại

    if (QGuiApplication::platformName() == "linuxfb") {
        screen.setWindowFlags(Qt::FramelessWindowHint);
        screen.showFullScreen();
    } else {
        screen.setFixedSize(240, 320);
        screen.show();
    }

    return app.exec();
}
```
::: explain [Giải thích chi tiết]
- Tên socket và đường dẫn cơ sở dữ liệu đổi được bằng `HMI_SOCKET` và `HMI_DB`, phải giống bên `sensord`.
- `client.start()` không cần biết `sensord` đã chạy chưa.
:::
::::

### Build và chạy

```bash
cd example
cmake -S . -B build
cmake --build build
```

Chạy ở hai terminal, thứ tự nào cũng được:

```bash
./build/sensord        # terminal 1: "Listening on /tmp/hmi-sensord"
./build/hmi            # terminal 2
```

Thử: dừng `sensord` bằng Ctrl+C, nhãn chuyển đỏ và đếm ngược; chạy lại, nhãn chuyển xanh. Xem dữ liệu thô daemon gửi: `nc -U /tmp/hmi-sensord` (gói `netcat-openbsd`). Xem lịch sử: `sqlite3 /tmp/hmi-history.db "SELECT * FROM readings ORDER BY ts DESC LIMIT 5"`.

### Chạy trên board

Hai chương trình chạy dưới systemd, mỗi cái một unit. Daemon:

```ini
# /etc/systemd/system/hmi-sensord.service
[Unit]
Description=HMI sensor daemon

[Service]
User=debian
ExecStart=/opt/hmi/bin/sensord
Environment=HMI_SOCKET=/run/hmi/sensord.sock HMI_DB=/var/lib/hmi/history.db
RuntimeDirectory=hmi
Restart=always
RestartSec=1

[Install]
WantedBy=multi-user.target
```

- `RuntimeDirectory=hmi`: systemd tạo `/run/hmi/` thuộc user của service lúc khởi động và xoá khi dừng; socket nằm ở đó thay vì `/tmp`.
- `Restart=always`: daemon crash thì một giây sau chạy lại; giao diện tự kết nối lại.
- Unit của giao diện đặt cùng `HMI_SOCKET`, `HMI_DB`, thêm `QT_QPA_PLATFORM=linuxfb:fb=/dev/fb1` và `Restart=always`. Không cần `After=hmi-sensord.service`: giao diện chịu được lúc daemon chưa sẵn sàng.

```bash
sudo mkdir -p /var/lib/hmi && sudo chown debian: /var/lib/hmi
sudo systemctl enable --now hmi-sensord hmi
journalctl -u hmi-sensord -f
```

## Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Daemon không khởi động lại được sau crash: "Address in use" | File socket của lần chạy trước còn lại | `QLocalServer::removeServer()` trước `listen()` |
| Hai daemon chạy cùng lúc, một cái không nhận được client nào | `removeServer()` của cái chạy sau cướp tên của cái trước | Để systemd quản lý, chỉ một bản chạy |
| Thỉnh thoảng mất bản tin hoặc báo JSON hỏng, trên máy tính không bị | Coi mỗi `readyRead()` là một bản tin | Bộ đệm và cắt theo `\n` |
| RAM của giao diện tăng mãi | Bên kia gửi dữ liệu không có `\n`, bộ đệm không giới hạn | Giới hạn độ dài dòng, cắt kết nối khi vượt |
| Giao diện không bao giờ kết nối nếu chạy trước daemon | Chỉ thử kết nối một lần lúc khởi động | Tự kết nối lại với thời gian chờ tăng dần |
| Kết nối lại xong, bản tin đầu tiên bị hỏng | Phần dòng dở của kết nối cũ ghép với dữ liệu mới | Xoá bộ đệm trước mỗi lần kết nối |
| Mất kết nối nhưng màn hình vẫn hiện giá trị cũ | Không xử lý trạng thái mất kết nối trên giao diện | Hiện rõ trạng thái, xoá giá trị trực tiếp |
| Giao diện đọc SQLite báo "database is locked" | Không bật WAL, daemon đang ghi | `PRAGMA journal_mode=WAL` phía daemon, `QSQLITE_BUSY_TIMEOUT` phía đọc |
| "unable to open database file" lúc giao diện khởi động | Daemon chưa tạo file, hoặc thư mục không có quyền đọc | Mở lại ở lần đọc sau; kiểm tra quyền thư mục |
| `removeDatabase` báo "connection is still in use" | Còn biến `QSqlDatabase` hoặc `QSqlQuery` sống khi gỡ kết nối | Chỉ lấy `QSqlDatabase::database(tên)` khi cần, không giữ làm biến thành viên |
| File lịch sử lớn dần tới đầy thẻ nhớ | Không xoá dữ liệu cũ | Daemon xoá định kỳ theo `ts` |
