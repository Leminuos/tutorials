Thiết bị bán cho nhiều nơi thì giao diện phải nói được nhiều thứ tiếng: người vận hành ở nhà máy trong nước đọc tiếng Việt, kỹ sư bảo trì của hãng đọc tiếng Anh, và họ muốn đổi ngay trên màn hình mà không phải khởi động lại máy. Đồng thời, mọi thứ giao diện cần (style sheet, font, file bản dịch) phải đi theo file chạy, không phụ thuộc vào việc trên board có sẵn file gì.

Bài này đi qua cách Qt dịch giao diện: đánh dấu chuỗi bằng `tr()`, quy trình `lupdate` → Qt Linguist → `lrelease`, nạp bản dịch bằng `QTranslator` và đổi ngôn ngữ khi đang chạy, định dạng số và ngày giờ bằng `QLocale`. Phần sau là Qt Resource: tổ chức file `.qrc`, trường hợp resource nằm trong static lib phải gọi `Q_INIT_RESOURCE`, và font cho tiếng Việt trên thiết bị nhúng.

## Chuỗi cần dịch: tr()

Mọi chuỗi người dùng nhìn thấy được viết bằng tiếng Anh trong code và bọc trong `tr()`:

```cpp
m_title->setText(tr("Alarms"));
```

`tr()` làm hai việc: đánh dấu cho công cụ `lupdate` biết đây là chuỗi cần dịch, và lúc chạy tìm bản dịch của chuỗi đó trong các bản dịch đang cài; không có bản dịch thì trả về nguyên chuỗi gốc. `tr()` là hàm tĩnh mà moc sinh ra cho mọi lớp có `Q_OBJECT`, nên tên lớp trở thành **context** của chuỗi: cùng chữ "Open" trong `ValvePanel` và `FileMenu` có thể dịch khác nhau.

| Trường hợp | Cách viết |
| --- | --- |
| Trong lớp có `Q_OBJECT` | `tr("Alarms")` |
| Ngoài lớp `QObject`, ví dụ hàm tự do | `QCoreApplication::translate("Context", "Alarms")` |
| Mảng chuỗi tĩnh, khai báo trước khi có translator | `QT_TRANSLATE_NOOP("Context", "Pump 1 overload")`, dịch lúc hiển thị bằng `tr(text)` |
| Có số đếm | `tr("%n active alarm(s)", nullptr, count)` |
| Cùng chữ, nghĩa khác | `tr("Open", "valve state")`: tham số thứ hai là ghi chú phân biệt cho người dịch |

Vài quy tắc tránh lỗi:
- **Không ghép chuỗi.** `tr("Updated: ") + time` buộc người dịch giữ đúng thứ tự "nhãn rồi giá trị"; viết `tr("Updated: %1").arg(time)` để mỗi ngôn ngữ đặt `%1` ở đâu cũng được.
- **Số nhiều dùng `%n`.** Tiếng Anh có "1 alarm" và "2 alarms", tiếng Việt chỉ có một dạng; mỗi file bản dịch khai báo số dạng của ngôn ngữ đó, Qt tự chọn dạng đúng theo số đếm.
- **Không dịch dữ liệu.** Khoá của `QSettings`, giá trị gửi xuống thiết bị, tên file không bọc `tr()`. Code so sánh dữ liệu (`currentData()` của combo box, xem [Bài 8](../08-hmi-widgets/README.md)), không so sánh chữ hiển thị.

## Từ source tới bản dịch

```
 source .cpp/.ui ──lupdate──> app_vi.ts ──Qt Linguist──> app_vi.ts ──lrelease──> app_vi.qm ──> nhúng vào resource
                  (quét tr())   (XML, chưa dịch)  (người dịch điền)  (đã dịch)   (nhị phân, nhỏ)
```

| Công cụ | Đầu vào | Đầu ra | Ai chạy, khi nào |
| --- | --- | --- | --- |
| `lupdate` | Source code | `.ts`: XML, mỗi chuỗi một `<message>` | Lập trình viên, sau khi thêm hoặc sửa chuỗi |
| Qt Linguist | `.ts` | `.ts` đã điền bản dịch | Người dịch |
| `lrelease` | `.ts` | `.qm`: nhị phân, chương trình nạp lúc chạy | Hệ thống build, mỗi lần build |

`lupdate` giữ lại bản dịch cũ khi chạy lại: chuỗi mới được thêm với trạng thái `unfinished`, chuỗi không còn trong code bị đánh dấu `obsolete` thay vì xoá. Trên Ubuntu, cả ba công cụ nằm trong gói `qttools5-dev-tools`.

Trong CMake, `find_package(Qt5 COMPONENTS LinguistTools)` cung cấp hai hàm:

| Hàm | Làm gì lúc build |
| --- | --- |
| `qt5_add_translation(QM_FILES a.ts b.ts)` | Chỉ chạy `lrelease`: `.ts` → `.qm` trong thư mục build |
| `qt5_create_translation(QM_FILES <source> a.ts b.ts)` | Chạy `lupdate` lên các file `.ts` trong source rồi mới `lrelease` |

:::warning qt5_create_translation có thể xoá mất file .ts
`qt5_create_translation` khai báo file `.ts` là **sản phẩm của build**. Hệ quả: mỗi lần build, file `.ts` trong thư mục source bị `lupdate` ghi lại; và lệnh `cmake --build build --target clean` **xoá luôn các file `.ts`**, tức toàn bộ bản dịch, nếu chưa commit. Khi viết bài này, phép thử với ví dụ cuối bài cho đúng kết quả đó: sau `clean`, thư mục `i18n/` trống trơn. Dùng `qt5_add_translation` cho build, và tạo một target riêng để chạy `lupdate` khi cần, như ví dụ.
:::

## Nạp bản dịch: QTranslator

```cpp
auto *translator = new QTranslator(&app);
if (translator->load(":/i18n/app_vi"))          // thử app_vi, rồi app_vi.qm
    QCoreApplication::installTranslator(translator);
```

- Có thể cài nhiều translator cùng lúc; khi tìm bản dịch, Qt hỏi translator cài sau cùng trước.
- `load(QLocale, "app", "_", dir)` tự thử theo locale: `app_vi_VN.qm`, `app_vi.qm`, `app.qm`.
- Chuỗi của chính Qt (nút "Cancel" của `QMessageBox`, menu chuột phải của `QLineEdit`) nằm trong `qtbase_<lang>.qm` ở thư mục `QLibraryInfo::location(QLibraryInfo::TranslationsPath)`.

:::warning Qt 5 không có bản dịch tiếng Việt cho chính nó
Gói bản dịch của Qt 5.15 có `qtbase_*.qm` cho khoảng 30 ngôn ngữ nhưng không có tiếng Việt: các nút chuẩn của `QMessageBox`, `QDialogButtonBox` vẫn hiện "Yes", "No", "Cancel". Trên HMI, cách gọn nhất là không dùng nút chuẩn của Qt cho những chỗ người vận hành thấy, mà tự đặt chữ cho nút (`QPushButton` có `tr()`), như bottom sheet ở [Bài 15](../15-hmi-architecture/README.md). Nếu phải dùng nút chuẩn, có thể tự dịch các chuỗi đó trong file `.ts` của mình với đúng context của Qt (ví dụ `QPlatformTheme` cho chữ trên các nút chuẩn).
:::

## Đổi ngôn ngữ khi đang chạy

Khi một translator được cài hoặc gỡ, Qt gửi sự kiện `QEvent::LanguageChange` tới mọi widget. Chuỗi đã đặt cho nhãn, nút thì không tự đổi: widget phải bắt sự kiện đó và đặt lại chữ.

```cpp
void AlarmPanel::changeEvent(QEvent *event)
{
    if (event->type() == QEvent::LanguageChange)
        retranslateUi();
    QWidget::changeEvent(event);
}
```

Quy tắc để đổi ngôn ngữ chạy đúng: **mọi chuỗi hiển thị chỉ được đặt trong `retranslateUi()`**, constructor gọi `retranslateUi()` một lần ở cuối. Chuỗi nào đặt thẳng trong constructor sẽ kẹt ở ngôn ngữ cũ. Lớp sinh ra từ file `.ui` của Qt Designer ([Bài 9](../09-qt-designer/README.md)) đã có sẵn `ui->retranslateUi(this)` theo đúng mẫu này.

![Cùng một màn hình trước và sau khi đổi sang tiếng Việt](img/language.png)

Những chỗ hay bị bỏ sót:
- Chuỗi nằm trong model ([Bài 10](../10-model-view/README.md)): `data()` gọi `tr()` mỗi lần view hỏi, nhưng view không biết phải hỏi lại. Model bắt `LanguageChange` (qua event filter trên `qApp`) rồi phát `dataChanged()` và `headerDataChanged()`.
- Chuỗi ghép sẵn và lưu vào biến thành viên: lưu dữ liệu gốc (số, mã lỗi), chỉ dựng chuỗi lúc hiển thị.
- Chữ vẽ trong `paintEvent()` của widget tự vẽ thì tự đúng, vì lần vẽ sau gọi `tr()` lại; chỉ cần `update()` khi nhận `LanguageChange`.

## Số và ngày giờ: QLocale

Dịch chữ thôi chưa đủ: người Việt viết `29/11/2026 14:05` và `1.234,5`, người Mỹ viết `11/29/26 2:05 PM` và `1,234.5`. `QLocale` lo phần này:

```cpp
QLocale::setDefault(QLocale("vi"));   // QLocale() từ giờ là tiếng Việt
QLocale().toString(dateTime, QLocale::ShortFormat);
QLocale().toString(1234.5, 'f', 1);
```

| | `QLocale("en")` | `QLocale("vi")` |
| --- | --- | --- |
| Ngày giờ ngắn | 11/29/26 2:05 PM | 29/11/2026 14:05 |
| Số thực | 1,234.5 | 1.234,5 |

(Kết quả chạy thật với Qt 5.15.) Dữ liệu locale được biên dịch sẵn trong Qt Core, không cần cài gói locale của hệ điều hành trên board. `QString::number()` và `QString::arg(double)` thì luôn dùng dấu chấm, không theo locale: dùng chúng cho dữ liệu ghi file hay gửi đi, dùng `QLocale().toString()` cho chữ hiển thị.

## Tổ chức resource

Qt Resource đã gặp ở [Bài 12](../12-style-sheets/README.md) để nhúng file QSS. File `.qrc` liệt kê các file cần nhúng; `CMAKE_AUTORCC` gọi công cụ `rcc` biến chúng thành mã C++ biên dịch cùng chương trình; lúc chạy, đọc bằng đường dẫn bắt đầu bằng `:/`.

```xml
<RCC>
    <qresource prefix="/">
        <file>style.qss</file>
    </qresource>
    <qresource prefix="/fonts">
        <file alias="DejaVuSans.ttf" compression-algorithm="none">fonts/DejaVuSans.ttf</file>
    </qresource>
</RCC>
```

| Phần | Ý nghĩa |
| --- | --- |
| `prefix="/fonts"` | Thư mục ảo: file nằm ở `:/fonts/...` dù trên đĩa ở đâu |
| `alias="..."` | Tên trong resource khác với đường dẫn trên đĩa; đổi chỗ file trên đĩa không phải sửa code |
| `compression-algorithm="none"` | Không nén. Mặc định `rcc` nén file nếu thấy có lợi, lúc đọc phải giải nén ra RAM. Font, PNG, JPEG vốn đã nén nên không nén lại |
| `:/style.qss` | Đường dẫn trong C++ (`QFile`, `QPixmap`, `QIcon`) |
| `qrc:/main.qml` | Cùng file đó, viết dạng URL cho QML và các API nhận `QUrl` |

Nên tách nhiều file `.qrc` theo nhóm (giao diện, font, bản dịch) thay vì một file khổng lồ: sửa một ảnh chỉ phải chạy lại `rcc` cho nhóm đó. Mọi thứ trong resource làm file chạy to lên đúng bằng kích thước file nhúng; với tài nguyên lớn hay cần thay thế mà không build lại, có thể đóng gói riêng thành file `.rcc` bằng `rcc -binary` và nạp lúc chạy bằng `QResource::registerResource()`.

## Resource trong static lib

Khi resource nằm trong một static lib như `hmicore` ở [Bài 15](../15-hmi-architecture/README.md), có một cái bẫy: chương trình build không lỗi, chạy không báo gì, nhưng `:/style.qss` không tồn tại.

Nguyên nhân: `rcc` sinh ra một file `.cpp` chứa dữ liệu và một đối tượng tĩnh tự đăng ký resource lúc chương trình khởi động. Khi link với static lib, linker chỉ lấy những file object có hàm được gọi tới; không ai gọi hàm nào trong file của `rcc`, nên cả file bị bỏ, kèm theo dữ liệu và đối tượng tự đăng ký. Macro `Q_INIT_RESOURCE` gọi thẳng hàm đăng ký của file đó, buộc linker giữ nó lại:

```cpp
int main(int argc, char *argv[])
{
    QApplication app(argc, argv);
    Q_INIT_RESOURCE(resources);      // tên file resources.qrc, không có đuôi
    Q_INIT_RESOURCE(translations);   // mỗi file .qrc một lần
    ...
}
```

- Tham số là tên file `.qrc` không có đuôi.
- Gọi **ngoài mọi namespace**: macro khai báo hàm đăng ký ở phạm vi toàn cục; gọi bên trong `namespace hmi { ... }` thì hàm được khai báo nhầm thành `hmi::qInitResources_...` và báo lỗi link.
- Chỉ cần với static lib. Resource biên dịch thẳng vào file chạy, hoặc trong shared lib, tự đăng ký mà không cần macro.

Cùng một chương trình, chỉ khác có hay không có hai dòng `Q_INIT_RESOURCE`:

![Thiếu Q_INIT_RESOURCE: không QSS, không bản dịch](img/init-resource.png)

Bên trái không tải được QSS (chữ tiêu đề nhỏ, không màu), không có bản dịch nên `setLanguage("vi")` thất bại và giao diện ở lại tiếng Anh. Chuỗi số nhiều còn hiện nguyên văn "3 active alarm(s)", vì cả bản dịch tiếng Anh chứa dạng số ít/số nhiều cũng không có.

## Font trên thiết bị nhúng

Qt trên `linuxfb` tìm font theo một trong hai cách:

| Cách | Khi nào | Font lấy từ đâu |
| --- | --- | --- |
| fontconfig | Qt được build với fontconfig (`libfontconfig1-dev` có trong sysroot, như [Bài 17](../17-cross-compile-setup/README.md)) | Font cài trong hệ thống: `/usr/share/fonts`, xem bằng `fc-list` |
| Cơ sở dữ liệu font riêng của Qt | Qt build không có fontconfig | Thư mục `QT_QPA_FONTDIR`, mặc định `lib/fonts` trong thư mục cài Qt |

Image tối giản thường không có font nào hỗ trợ tiếng Việt đầy đủ. Khi font không có glyph cho một ký tự, Qt tìm font khác có glyph đó; không có font nào thì ký tự hiện thành ô vuông rỗng. Dấu tiếng Việt dựng sẵn như "ộ", "ữ" là những ký tự font Latin cơ bản hay thiếu. Kiểm tra trên board bằng `fc-list :lang=vi`: lệnh này chỉ liệt kê font hỗ trợ đủ tiếng Việt.

Cách chắc chắn nhất là **nhúng font vào resource** và nạp lúc khởi động, không phụ thuộc board có cài gì:

```cpp
const int id = QFontDatabase::addApplicationFont(":/fonts/DejaVuSans.ttf");
if (id < 0)
    qWarning() << "Cannot load font";
// QFontDatabase::applicationFontFamilies(id) -> ("DejaVu Sans")
QFont font("DejaVu Sans");
font.setPixelSize(13);
app.setFont(font);
```

- Mỗi kiểu chữ (thường, đậm, nghiêng) là một file riêng; nhúng đủ các kiểu mà QSS và code dùng (`font-weight: bold` cần file Bold, nếu không Qt tự làm đậm giả, nét xấu hơn).
- DejaVu Sans hỗ trợ đầy đủ tiếng Việt nhưng mỗi file khoảng 700–750 KB; hai kiểu thường và đậm làm file chạy to thêm gần 1.5 MB. Nếu cần nhỏ hơn, cắt font chỉ giữ bảng chữ Latin và tiếng Việt bằng công cụ như `pyftsubset` của fonttools.
- Kiểm tra giấy phép của font trước khi nhúng vào sản phẩm. DejaVu dùng giấy phép tự do cho phép nhúng và phân phối lại.

## Ví dụ

Bảng cảnh báo với ba cảnh báo; nút Acknowledge xác nhận từng cái, hai nút English / Tiếng Việt đổi ngôn ngữ ngay. Số cảnh báo dùng `%n`, giờ cập nhật dùng `QLocale`. QSS, hai file font và bản dịch nằm trong static lib `hmiresources` cùng lớp `LanguageManager`.

```
example/
+-- CMakeLists.txt
+-- resources/                    -> static lib hmiresources
|   +-- resources.qrc
|   +-- style.qss
|   +-- fonts/DejaVuSans.ttf, DejaVuSans-Bold.ttf
|   +-- i18n/app_en.ts, app_vi.ts
|   +-- languagemanager.h, languagemanager.cpp
+-- alarmpanel.h
+-- alarmpanel.cpp
+-- main.cpp
```

Hai file font chép từ hệ thống (Ubuntu: gói `fonts-dejavu-core`):

```bash
mkdir -p resources/fonts
cp /usr/share/fonts/truetype/dejavu/DejaVuSans.ttf \
   /usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf resources/fonts/
```

:::: code-group
```cmake [CMakeLists.txt]
cmake_minimum_required(VERSION 3.16)
project(i18n-demo VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)

find_package(Qt5 REQUIRED COMPONENTS Widgets LinguistTools)

set(TS_FILES
    ${CMAKE_CURRENT_SOURCE_DIR}/resources/i18n/app_en.ts
    ${CMAKE_CURRENT_SOURCE_DIR}/resources/i18n/app_vi.ts
)

# lrelease lúc build: .ts -> .qm trong thư mục build
qt5_add_translation(QM_FILES ${TS_FILES})

# File .qrc liệt kê các .qm, đặt cùng thư mục build với chúng
set(I18N_QRC ${CMAKE_CURRENT_BINARY_DIR}/translations.qrc)
file(WRITE ${I18N_QRC} "<RCC>\n  <qresource prefix=\"/i18n\">\n")
foreach(qm IN LISTS QM_FILES)
    get_filename_component(name ${qm} NAME)
    file(APPEND ${I18N_QRC} "    <file>${name}</file>\n")
endforeach()
file(APPEND ${I18N_QRC} "  </qresource>\n</RCC>\n")

# Thư viện tài nguyên: QSS, font, bản dịch và lớp đổi ngôn ngữ
add_library(hmiresources STATIC
    resources/resources.qrc
    ${I18N_QRC}
    ${QM_FILES}
    resources/languagemanager.h
    resources/languagemanager.cpp
)
target_include_directories(hmiresources PUBLIC resources)
target_link_libraries(hmiresources PUBLIC Qt5::Core)

add_executable(i18n-demo
    alarmpanel.h
    alarmpanel.cpp
    main.cpp
)
target_link_libraries(i18n-demo PRIVATE hmiresources Qt5::Widgets)
install(TARGETS i18n-demo RUNTIME DESTINATION bin)

# Cập nhật .ts từ source: chạy tay bằng "cmake --build build --target lupdate"
add_custom_target(lupdate
    COMMAND Qt5::lupdate ${CMAKE_CURRENT_SOURCE_DIR} -ts ${TS_FILES}
    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
    VERBATIM
)
```
::: explain [Giải thích chi tiết]
- `CMAKE_AUTORCC ON`: các file `.qrc` thêm vào target được `rcc` biên dịch tự động.
- `COMPONENTS ... LinguistTools`: cung cấp `qt5_add_translation()` và target `Qt5::lupdate`.
- `qt5_add_translation(QM_FILES ${TS_FILES})`: mỗi lần build chạy `lrelease`, sinh `app_en.qm`, `app_vi.qm` trong thư mục build; tên file `.qm` trả về trong biến `QM_FILES`.
- Đoạn `file(WRITE ...)` tạo `translations.qrc` ngay trong thư mục build, cạnh các file `.qm`, với prefix `/i18n`. File `.qrc` liệt kê đường dẫn tương đối theo chỗ nó nằm, nên đặt cạnh file `.qm` là đơn giản nhất.
- `add_library(hmiresources STATIC ...)` liệt kê cả `${QM_FILES}`: CMake biết phải chạy `lrelease` trước khi `rcc` đóng gói `translations.qrc`.
- `hmiresources` chỉ link `Qt5::Core`: `QTranslator`, `QLocale`, `QResource` đều thuộc Qt Core.
- Target `lupdate` không chạy khi build. Sau khi thêm chuỗi mới vào code: `cmake --build build --target lupdate`, mở file `.ts` bằng Qt Linguist để dịch, rồi build lại.
:::

```xml [resources/resources.qrc]
<RCC>
    <qresource prefix="/">
        <file>style.qss</file>
    </qresource>
    <qresource prefix="/fonts">
        <file alias="DejaVuSans.ttf" compression-algorithm="none">fonts/DejaVuSans.ttf</file>
        <file alias="DejaVuSans-Bold.ttf" compression-algorithm="none">fonts/DejaVuSans-Bold.ttf</file>
    </qresource>
</RCC>
```
::: explain [Giải thích chi tiết]
- Hai nhóm prefix: `style.qss` ở gốc (`:/style.qss`), font ở `:/fonts/`.
- `alias` bỏ phần `fonts/` của đường dẫn trên đĩa: file nằm ở `:/fonts/DejaVuSans.ttf` chứ không phải `:/fonts/fonts/DejaVuSans.ttf`.
- `compression-algorithm="none"` cho font: file TTF nén được ít, không đáng tốn thời gian giải nén lúc khởi động.
- Bản dịch không có ở đây: file `.qm` chỉ có sau khi build, nên nằm trong `translations.qrc` do CMake tạo.
:::

```css [resources/style.qss]
QLabel#title { font-size: 18px; font-weight: bold; }
QLabel#count { font-size: 15px; color: #c62828; }
QLabel#hint { font-size: 11px; color: #606060; }
QListWidget { font-size: 13px; }
QListWidget::item { min-height: 30px; }
QPushButton { min-height: 40px; font-size: 13px; }
QPushButton:checked { background: #2d6cdf; color: white; border: 1px solid #2d6cdf; border-radius: 3px; }
```
::: explain [Giải thích chi tiết]
- Chọn theo `objectName` (`#title`, `#count`, `#hint`) như [Bài 12](../12-style-sheets/README.md).
- `QPushButton:checked`: nút ngôn ngữ đang chọn nổi bật màu xanh.
:::

```cpp [resources/languagemanager.h]
#ifndef LANGUAGEMANAGER_H
#define LANGUAGEMANAGER_H

#include <QObject>

class QTranslator;

// Nạp bản dịch từ resource và đổi ngôn ngữ cho cả ứng dụng khi đang chạy
class LanguageManager : public QObject
{
    Q_OBJECT

public:
    explicit LanguageManager(QObject *parent = nullptr);

    QString language() const { return m_language; }

public slots:
    bool setLanguage(const QString &code);   // "en", "vi"

signals:
    void languageChanged(const QString &code);

private:
    QTranslator *m_appTranslator = nullptr;   // chuỗi của ứng dụng
    QTranslator *m_qtTranslator = nullptr;    // chuỗi của chính Qt, nếu có
    QString m_language;
};

#endif // LANGUAGEMANAGER_H
```
::: explain [Giải thích chi tiết]
- Hai translator: một cho chuỗi của ứng dụng, một cho chuỗi của chính Qt.
- `setLanguage()` là slot trả về `bool`: nút bấm nối thẳng vào được, code khác vẫn biết đổi thành công hay không.
:::

```cpp [resources/languagemanager.cpp]
#include "languagemanager.h"

#include <QCoreApplication>
#include <QLibraryInfo>
#include <QLocale>
#include <QTranslator>

LanguageManager::LanguageManager(QObject *parent)
    : QObject(parent)
{
}

bool LanguageManager::setLanguage(const QString &code)
{
    if (code == m_language)
        return true;

    // 1. Nạp bản dịch mới trước; lỗi thì giữ nguyên ngôn ngữ cũ
    auto *appTranslator = new QTranslator(this);
    if (!appTranslator->load(":/i18n/app_" + code)) {   // tự thêm đuôi .qm
        delete appTranslator;
        return false;
    }

    // Bản dịch của chính Qt (nút của QMessageBox...): Qt 5 chưa có tiếng Việt
    auto *qtTranslator = new QTranslator(this);
    if (!qtTranslator->load(QLocale(code), "qtbase", "_",
                            QLibraryInfo::location(QLibraryInfo::TranslationsPath))) {
        delete qtTranslator;
        qtTranslator = nullptr;
    }

    // 2. Đổi locale trước khi cài translator: widget đọc QLocale() khi nhận LanguageChange
    QLocale::setDefault(QLocale(code));

    // 3. Gỡ bản dịch cũ, cài bản dịch mới; mỗi lần cài/gỡ Qt gửi QEvent::LanguageChange
    for (QTranslator *old : {m_appTranslator, m_qtTranslator}) {
        if (old) {
            QCoreApplication::removeTranslator(old);
            delete old;
        }
    }
    m_appTranslator = appTranslator;
    m_qtTranslator = qtTranslator;
    QCoreApplication::installTranslator(m_appTranslator);
    if (m_qtTranslator)
        QCoreApplication::installTranslator(m_qtTranslator);

    m_language = code;
    emit languageChanged(code);
    return true;
}
```
::: explain [Giải thích chi tiết]
- **Bước 1**: nạp bản dịch mới vào một translator tạm. Không có file `.qm` cho ngôn ngữ đó thì trả về `false`, giữ nguyên ngôn ngữ đang dùng: giao diện không bao giờ rơi vào trạng thái nửa này nửa kia.
- Bản dịch của Qt nạp bằng `load(QLocale, "qtbase", "_", dir)`; không có (như tiếng Việt) thì bỏ qua, không coi là lỗi.
- **Bước 2**: `QLocale::setDefault()` trước khi cài translator, vì việc cài translator gửi `LanguageChange` và `retranslateUi()` đọc `QLocale()` ngay khi xử lý sự kiện đó.
- **Bước 3**: gỡ và xoá translator cũ, cài translator mới. Translator phải sống chừng nào còn được cài; cho chúng làm con của `LanguageManager` để không rò rỉ.
:::

```xml [resources/i18n/app_vi.ts]
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE TS>
<TS version="2.1" language="vi_VN">
<context>
    <name>AlarmPanel</name>
    <message>
        <location filename="../../alarmpanel.cpp" line="15"/>
        <source>Tank 2 temperature high</source>
        <translation>Nhiệt độ bồn 2 cao</translation>
    </message>
    <message>
        <location filename="../../alarmpanel.cpp" line="16"/>
        <source>Pump 1 overload</source>
        <translation>Bơm 1 quá tải</translation>
    </message>
    <message>
        <location filename="../../alarmpanel.cpp" line="17"/>
        <source>Cabinet door open</source>
        <translation>Cửa tủ điện mở</translation>
    </message>
    <message>
        <location filename="../../alarmpanel.cpp" line="80"/>
        <source>Alarms</source>
        <translation>Cảnh báo</translation>
    </message>
    <message>
        <location filename="../../alarmpanel.cpp" line="83"/>
        <source>No active alarms</source>
        <translation>Không có cảnh báo</translation>
    </message>
    <message numerus="yes">
        <location filename="../../alarmpanel.cpp" line="84"/>
        <source>%n active alarm(s)</source>
        <translation>
            <numerusform>%n cảnh báo đang hoạt động</numerusform>
        </translation>
    </message>
    <message>
        <location filename="../../alarmpanel.cpp" line="91"/>
        <source>Updated: %1</source>
        <translation>Cập nhật: %1</translation>
    </message>
    <message>
        <location filename="../../alarmpanel.cpp" line="94"/>
        <source>Acknowledge</source>
        <translation>Xác nhận</translation>
    </message>
    <message>
        <location filename="../../alarmpanel.cpp" line="96"/>
        <source>Language</source>
        <translation>Ngôn ngữ</translation>
    </message>
</context>
</TS>
```
::: explain [Giải thích chi tiết]
- File do `lupdate` sinh ra, người dịch điền nội dung `<translation>` bằng Qt Linguist (hoặc sửa thẳng XML). `language="vi_VN"` được `lupdate` suy ra từ tên file.
- `<location>` ghi chỗ chuỗi xuất hiện trong code, giúp người dịch xem ngữ cảnh; `lupdate` tự cập nhật khi code đổi.
- `numerus="yes"`: chuỗi có `%n`. Tiếng Việt chỉ có một `<numerusform>`.
- Thiếu thuộc tính `type="unfinished"` nghĩa là người dịch đã duyệt xong. Bản dịch còn `unfinished` vẫn được `lrelease` đưa vào `.qm`, trừ khi chạy `lrelease -nounfinished`; bản dịch rỗng thì Qt dùng chuỗi gốc.
:::

```xml [resources/i18n/app_en.ts]
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE TS>
<TS version="2.1" language="en_US">
<context>
    <name>AlarmPanel</name>
    <message>
        <location filename="../../alarmpanel.cpp" line="15"/>
        <source>Tank 2 temperature high</source>
        <translation type="unfinished"></translation>
    </message>
    <message>
        <location filename="../../alarmpanel.cpp" line="16"/>
        <source>Pump 1 overload</source>
        <translation type="unfinished"></translation>
    </message>
    <message>
        <location filename="../../alarmpanel.cpp" line="17"/>
        <source>Cabinet door open</source>
        <translation type="unfinished"></translation>
    </message>
    <message>
        <location filename="../../alarmpanel.cpp" line="80"/>
        <source>Alarms</source>
        <translation type="unfinished"></translation>
    </message>
    <message>
        <location filename="../../alarmpanel.cpp" line="83"/>
        <source>No active alarms</source>
        <translation type="unfinished"></translation>
    </message>
    <message numerus="yes">
        <location filename="../../alarmpanel.cpp" line="84"/>
        <source>%n active alarm(s)</source>
        <translation>
            <numerusform>%n active alarm</numerusform>
            <numerusform>%n active alarms</numerusform>
        </translation>
    </message>
    <message>
        <location filename="../../alarmpanel.cpp" line="91"/>
        <source>Updated: %1</source>
        <translation type="unfinished"></translation>
    </message>
    <message>
        <location filename="../../alarmpanel.cpp" line="94"/>
        <source>Acknowledge</source>
        <translation type="unfinished"></translation>
    </message>
    <message>
        <location filename="../../alarmpanel.cpp" line="96"/>
        <source>Language</source>
        <translation type="unfinished"></translation>
    </message>
</context>
</TS>
```
::: explain [Giải thích chi tiết]
- Chuỗi gốc đã là tiếng Anh, nên chỉ cần dịch chuỗi số nhiều: hai dạng `%n active alarm` và `%n active alarms`. Các chuỗi khác để trống, Qt dùng nguyên chuỗi gốc.
- Không có file này thì tiếng Anh hiện "3 active alarm(s)" như ảnh thiếu `Q_INIT_RESOURCE` ở trên.
:::

```cpp [alarmpanel.h]
#ifndef ALARMPANEL_H
#define ALARMPANEL_H

#include <QDateTime>
#include <QWidget>

class LanguageManager;
class QButtonGroup;
class QLabel;
class QListWidget;
class QPushButton;

// Bảng cảnh báo: mọi chuỗi hiển thị đặt trong retranslateUi() để đổi ngôn ngữ khi đang chạy
class AlarmPanel : public QWidget
{
    Q_OBJECT

public:
    explicit AlarmPanel(LanguageManager *language, QWidget *parent = nullptr);

protected:
    void changeEvent(QEvent *event) override;

private:
    void retranslateUi();
    void acknowledge();

    QLabel *m_title;
    QLabel *m_count;
    QListWidget *m_list;
    QLabel *m_updated;
    QPushButton *m_acknowledge;
    QLabel *m_languageLabel;
    QButtonGroup *m_languages;

    int m_active = 3;               // số cảnh báo đang hoạt động
    QDateTime m_lastUpdate;
};

#endif // ALARMPANEL_H
```
::: explain [Giải thích chi tiết]
- Lớp chỉ lưu dữ liệu gốc (`m_active`, `m_lastUpdate`); mọi chữ dựng lại trong `retranslateUi()`.
:::

```cpp [alarmpanel.cpp]
#include "alarmpanel.h"
#include "languagemanager.h"

#include <QButtonGroup>
#include <QEvent>
#include <QHBoxLayout>
#include <QLabel>
#include <QListWidget>
#include <QLocale>
#include <QPushButton>
#include <QVBoxLayout>

// Chuỗi trong mảng tĩnh: QT_TRANSLATE_NOOP chỉ đánh dấu cho lupdate, dịch lúc hiển thị bằng tr()
static const char *const AlarmTexts[] = {
    QT_TRANSLATE_NOOP("AlarmPanel", "Tank 2 temperature high"),
    QT_TRANSLATE_NOOP("AlarmPanel", "Pump 1 overload"),
    QT_TRANSLATE_NOOP("AlarmPanel", "Cabinet door open"),
};

AlarmPanel::AlarmPanel(LanguageManager *language, QWidget *parent)
    : QWidget(parent)
    , m_title(new QLabel)
    , m_count(new QLabel)
    , m_list(new QListWidget)
    , m_updated(new QLabel)
    , m_acknowledge(new QPushButton)
    , m_languageLabel(new QLabel)
    , m_languages(new QButtonGroup(this))
    , m_lastUpdate(QDateTime::currentDateTime())
{
    m_title->setObjectName("title");
    m_count->setObjectName("count");
    m_updated->setObjectName("hint");
    m_languageLabel->setObjectName("hint");
    m_list->setSelectionMode(QAbstractItemView::NoSelection);
    m_list->setFocusPolicy(Qt::NoFocus);

    // Tên ngôn ngữ viết bằng chính ngôn ngữ đó, không dịch
    auto *english = new QPushButton("English");
    auto *vietnamese = new QPushButton("Tiếng Việt");
    english->setCheckable(true);
    vietnamese->setCheckable(true);
    m_languages->addButton(english);
    m_languages->addButton(vietnamese);
    english->setChecked(language->language() == "en");
    vietnamese->setChecked(language->language() == "vi");

    connect(english, &QPushButton::clicked, language, [language]() { language->setLanguage("en"); });
    connect(vietnamese, &QPushButton::clicked, language, [language]() { language->setLanguage("vi"); });
    connect(m_acknowledge, &QPushButton::clicked, this, &AlarmPanel::acknowledge);

    auto *languageRow = new QHBoxLayout;
    languageRow->setSpacing(4);
    languageRow->addWidget(english);
    languageRow->addWidget(vietnamese);

    auto *layout = new QVBoxLayout(this);
    layout->setContentsMargins(6, 6, 6, 6);
    layout->setSpacing(4);
    layout->addWidget(m_title);
    layout->addWidget(m_count);
    layout->addWidget(m_list, 1);
    layout->addWidget(m_updated);
    layout->addWidget(m_acknowledge);
    layout->addWidget(m_languageLabel);
    layout->addLayout(languageRow);

    retranslateUi();
}

void AlarmPanel::changeEvent(QEvent *event)
{
    if (event->type() == QEvent::LanguageChange)
        retranslateUi();                 // translator vừa đổi: đặt lại mọi chuỗi
    QWidget::changeEvent(event);
}

void AlarmPanel::retranslateUi()
{
    m_title->setText(tr("Alarms"));

    // %n: số lượng, chọn dạng số ít/số nhiều theo bản dịch
    m_count->setText(m_active == 0 ? tr("No active alarms")
                                   : tr("%n active alarm(s)", nullptr, m_active));

    m_list->clear();
    for (int i = 0; i < m_active; ++i)
        m_list->addItem(tr(AlarmTexts[i]));

    // Ngày giờ theo locale hiện tại: 11/29/26 2:05 PM hay 29/11/2026 14:05
    m_updated->setText(tr("Updated: %1")
                           .arg(QLocale().toString(m_lastUpdate, QLocale::ShortFormat)));

    m_acknowledge->setText(tr("Acknowledge"));
    m_acknowledge->setEnabled(m_active > 0);
    m_languageLabel->setText(tr("Language"));
}

void AlarmPanel::acknowledge()
{
    if (m_active == 0)
        return;
    --m_active;
    m_lastUpdate = QDateTime::currentDateTime();
    retranslateUi();
}
```
::: explain [Giải thích chi tiết]
- `AlarmTexts[]` dùng `QT_TRANSLATE_NOOP("AlarmPanel", ...)`: mảng tĩnh được khởi tạo trước khi có translator nên không thể gọi `tr()` lúc khai báo. Macro chỉ đánh dấu cho `lupdate` (với context `AlarmPanel`), và `tr(AlarmTexts[i])` trong `retranslateUi()` tra bản dịch lúc hiển thị.
- Tên ngôn ngữ "English", "Tiếng Việt" không bọc `tr()`: người không đọc được ngôn ngữ hiện tại vẫn phải tìm được nút chuyển về ngôn ngữ của mình.
- `changeEvent()` bắt `LanguageChange` rồi gọi `retranslateUi()`, sau đó chuyển tiếp cho `QWidget::changeEvent()`.
- `retranslateUi()` dựng lại mọi chữ, kể cả danh sách: `clear()` rồi thêm lại, vì chữ trong `QListWidget` cũng là chuỗi đã dịch.
- `tr("%n active alarm(s)", nullptr, m_active)`: tham số thứ hai là ghi chú cho người dịch (không có), thứ ba là số đếm thay cho `%n`.
- `QLocale().toString(m_lastUpdate, QLocale::ShortFormat)`: định dạng theo locale mặc định mà `LanguageManager` vừa đặt.
:::

```cpp [main.cpp]
#include <QApplication>
#include <QDebug>
#include <QFile>
#include <QFontDatabase>

#include "alarmpanel.h"
#include "languagemanager.h"

int main(int argc, char *argv[])
{
    QApplication app(argc, argv);

    // Resource nằm trong static lib: gọi theo tên từng file .qrc, ngoài mọi namespace
    Q_INIT_RESOURCE(resources);
    Q_INIT_RESOURCE(translations);

    // Font đi kèm ứng dụng, không phụ thuộc font cài trên board
    for (const QString &file : {QStringLiteral(":/fonts/DejaVuSans.ttf"),
                                QStringLiteral(":/fonts/DejaVuSans-Bold.ttf")}) {
        if (QFontDatabase::addApplicationFont(file) < 0)
            qWarning() << "Cannot load font" << file;
    }
    QFont font("DejaVu Sans");
    font.setPixelSize(13);
    app.setFont(font);

    QFile qss(":/style.qss");
    if (qss.open(QIODevice::ReadOnly))
        app.setStyleSheet(QString::fromUtf8(qss.readAll()));

    LanguageManager language;
    if (!language.setLanguage("vi"))
        qWarning() << "Cannot load Vietnamese translation";

    AlarmPanel panel(&language);

    if (QGuiApplication::platformName() == "linuxfb") {
        panel.setWindowFlags(Qt::FramelessWindowHint);
        panel.showFullScreen();
    } else {
        panel.setFixedSize(240, 320);
        panel.show();
    }

    return app.exec();
}
```
::: explain [Giải thích chi tiết]
- `Q_INIT_RESOURCE(resources)` và `Q_INIT_RESOURCE(translations)`: hai file `.qrc` nằm trong static lib `hmiresources`; gọi ngay sau khi tạo `QApplication`, ngoài mọi namespace.
- Nạp font trước khi đặt font cho ứng dụng; lỗi thì in cảnh báo nhưng vẫn chạy tiếp với font của hệ thống.
- `setLanguage("vi")` trước khi tạo `AlarmPanel`: constructor gọi `retranslateUi()` và thấy ngay tiếng Việt. Trong ứng dụng thật, ngôn ngữ đọc từ cấu hình đã lưu.
:::
::::

### Build và chạy

```bash
sudo apt install qttools5-dev-tools qttools5-dev fonts-dejavu-core
cd example
cmake -S . -B build
cmake --build build
./build/i18n-demo
```

Bấm Acknowledge vài lần: số cảnh báo giảm, chuỗi số nhiều đổi dạng ở tiếng Anh ("2 active alarms", "1 active alarm"). Bấm English / Tiếng Việt: mọi chữ, kể cả giờ cập nhật, đổi ngay.

Sau khi thêm chuỗi mới vào code:

```bash
cmake --build build --target lupdate   # cập nhật app_en.ts, app_vi.ts
linguist resources/i18n/app_vi.ts      # dịch
cmake --build build                    # lrelease + nhúng lại
```

### Chạy trên board

Bản dịch và font đã nằm trong file chạy, không cần chép thêm gì:

```bash
./i18n-demo -platform linuxfb:fb=/dev/fb1
```

Nếu chữ tiếng Việt hiện ô vuông, kiểm tra log có dòng `Cannot load font` không, và chạy `fc-list :lang=vi` để biết trên board có font nào khác hỗ trợ tiếng Việt.

## Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
| --- | --- | --- |
| Đã có bản dịch nhưng giao diện vẫn tiếng Anh | File `.qm` không được nhúng, `load()` trả về `false` mà không ai kiểm tra | Kiểm tra giá trị trả về của `load()`, liệt kê `QDir(":/i18n").entryList()` |
| Mọi `:/...` đều không tồn tại, không có lỗi build | Resource nằm trong static lib, thiếu `Q_INIT_RESOURCE` | `Q_INIT_RESOURCE(tên_qrc)` trong `main()`, ngoài namespace |
| Lỗi link `undefined reference to qInitResources_...` | `Q_INIT_RESOURCE` gọi bên trong một namespace, hoặc sai tên file `.qrc` | Gọi ở phạm vi toàn cục, tên đúng bằng tên file không đuôi |
| Đổi ngôn ngữ, một số chữ vẫn giữ ngôn ngữ cũ | Chuỗi đặt trong constructor, không nằm trong `retranslateUi()` | Đặt mọi chuỗi trong `retranslateUi()`, bắt `LanguageChange` |
| Ngày giờ vẫn định dạng kiểu cũ sau khi đổi ngôn ngữ | Chưa `QLocale::setDefault()`, hoặc đặt sau khi cài translator | Đặt locale trước khi cài translator |
| Chuỗi hiện nguyên "%n active alarm(s)" hoặc "1 alarms" | Không có bản dịch cho dạng số nhiều của ngôn ngữ gốc | Thêm file `.ts` cho ngôn ngữ gốc, chỉ dịch các chuỗi `numerus` |
| Mất hết bản dịch sau khi `clean` | Dùng `qt5_create_translation` | `qt5_add_translation` + target `lupdate` riêng |
| Chuỗi trong mảng tĩnh không bao giờ được dịch | Thiếu `QT_TRANSLATE_NOOP`, hoặc context khác với lớp gọi `tr()` | Đánh dấu bằng `QT_TRANSLATE_NOOP` với đúng context |
| Chữ tiếng Việt hiện ô vuông trên board | Không có font nào có glyph tiếng Việt | Nhúng font vào resource, kiểm tra bằng `fc-list :lang=vi` |
| Nút Yes/No/Cancel vẫn tiếng Anh | Qt 5 không có `qtbase_vi.qm` | Tự đặt chữ cho nút, hoặc tự dịch context của Qt trong file `.ts` |
