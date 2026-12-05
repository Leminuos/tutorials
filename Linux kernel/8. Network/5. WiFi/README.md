## 1. Tổng quan

### 1.1. WiFi trên Linux gồm những thành phần nào?

Khi cắm một USB WiFi hoặc bật một board có chip WiFi, ta thấy xuất hiện interface `wlan0`. Nhưng chỉ có interface thôi thì chưa vào mạng được: phải có ai đó quét tìm mạng, chọn mạng, gửi mật khẩu, thực hiện bắt tay với router,... Công việc này được chia cho nhiều tầng:

```
+-------------------------------------------------------------+
|  NetworkManager / connman / app tự viết / wpa_cli           |  <-- người dùng, quản lý mạng
+-------------------------------------------------------------+
            |  control interface hoặc D-Bus
            v
+-------------------------------------------------------------+
|  wpa_supplicant                                             |  <-- scan, chọn mạng,...
+-------------------------------------------------------------+
            |  nl80211 (Netlink socket)                          userspace
============|================================================================
            v                                                    kernel space
+-------------------------------------------------------------+
|  cfg80211   : API cấu hình WiFi chung cho mọi driver        |
+-------------------------------------------------------------+
|  mac80211   : hiện thực tầng MAC 802.11 bằng phần mềm       |
|               (chỉ dùng cho driver SoftMAC)                 |
+-------------------------------------------------------------+
|  Driver     : ath9k, iwlwifi, brcmfmac, rtl8xxxu, mt76,...  |
+-------------------------------------------------------------+
            |  SDIO / USB / PCIe
            v
+-------------------------------------------------------------+
|  Chip WiFi + firmware (/lib/firmware/...)                   |
+-------------------------------------------------------------+
```

Vai trò từng tầng:
- **Chip + firmware**: phần cứng thu phát sóng.
- **Driver**: giao tiếp với chip qua bus (SDIO, USB, PCIe). Có hai kiểu:
  + FullMAC: chip tự làm phần lớn tầng MAC. Driver gọi thẳng cfg80211.
  + SoftMAC: chip chỉ thu phát frame, tầng MAC do kernel làm qua `mac80211`.
- **cfg80211**: lớp cấu hình chung, mọi driver WiFi hiện đại đều đăng ký với nó. cfg80211 cung cấp giao diện nl80211 cho userspace.
- **nl80211**: giao thức dựa trên Netlink socket. Các công cụ `iw`, `wpa_supplicant`, `hostapd` đều nói chuyện với kernel qua nl80211.
- **wpa_supplicant**: daemon userspace, quyết định kết nối vào mạng nào và thực hiện toàn bộ phần xác thực.

:::tip Lưu ý
Kernel chỉ cung cấp cơ chế scan, gửi frame... còn chính sách như vào mạng nào, mật khẩu gì, khi nào đổi AP thì nằm ở userspace. Vì thế dù driver đã load đầy đủ, nếu không có wpa_supplicant hoặc iwd thì vẫn không kết nối được vào mạng WPA2/WPA3.
:::

### 1.2. wpa_supplicant là gì?

Trong chuẩn IEEE 802.1X, thiết bị muốn vào mạng được gọi là **supplicant**, thiết bị kiểm soát cổng là **authenticator** (Access Point) và máy chủ xác thực là **authentication server** (thường là RADIUS). wpa_supplicant là phần mềm đóng vai trò supplicant cho WPA nên có tên như vậy.

wpa_supplicant là một daemon mã nguồn mở, chạy trên Linux, Android, BSD, Windows. Đây là supplicant mặc định trên hầu hết các bản phân phối Linux và Android.

Những việc wpa_supplicant làm:
- Ra lệnh cho driver scan và đọc kết quả scan.
- Chọn mạng phù hợp nhất dựa trên danh sách mạng đã cấu hình, độ ưu tiên và cường độ sóng.
- Xác thực và kết nối (authentication, association) với Access Point.
- Thực hiện bắt tay: 4-way handshake của WPA/WPA2, SAE của WPA3, EAP của WPA-Enterprise.
- Cài khóa mã hóa xuống driver để driver mã hóa/giải mã dữ liệu.
- Tự động kết nối lại khi mất sóng, chuyển sang AP khác mạnh hơn (roaming).
- Cung cấp control interface để chương trình khác điều khiển (`wpa_cli`, NetworkManager, app tự viết).

Những việc wpa_supplicant không làm:
- Không cấp địa chỉ IP. Sau khi kết nối WiFi thành công, ta mới chỉ có đường truyền tầng 2. Cần chạy DHCP client hoặc đặt IP tĩnh.
- Không phát WiFi cho thiết bị khác. Việc này là của `hostapd`. wpa_supplicant có chế độ AP đơn giản nhưng ít khi dùng trong sản phẩm.
- Không cấu hình route, DNS.

### 1.3. Các lựa chọn khác

| Công cụ | Mô tả | Dùng khi nào |
| --- | --- | --- |
| wpa_supplicant | Daemon xác thực WiFi, điều khiển qua `wpa_cli` hoặc D-Bus | Hệ thống nhúng, server không giao diện, cần kiểm soát chi tiết |
| NetworkManager | Quản lý mạng toàn diện, bên dưới vẫn dùng wpa_supplicant qua D-Bus | Desktop, thiết bị có tài nguyên dư dả |
| connman | Quản lý mạng nhẹ, bên dưới dùng wpa_supplicant hoặc iwd | Thiết bị nhúng có giao diện (IVI, kiosk) |
| iwd | Daemon WiFi mới của Intel, thay thế wpa_supplicant, nhẹ hơn, tự làm DHCP được | Hệ thống mới, muốn ít phụ thuộc |
| hostapd | Biến thiết bị thành Access Point | Làm router, hotspot, chế độ cấu hình ban đầu cho thiết bị IoT |

Tài liệu này tập trung vào việc dùng wpa_supplicant trực tiếp, cách phổ biến nhất trên Linux nhúng.

:::warning Lưu ý
Không chạy song song hai chương trình cùng điều khiển một interface WiFi. Nếu máy đang có NetworkManager quản lý `wlan0` thì việc chạy thêm một wpa_supplicant bằng tay sẽ gây tranh chấp, kết nối chập chờn. Hãy dừng NetworkManager hoặc cho nó bỏ qua interface đó trước khi thử nghiệm.
:::

## 2. Kiến thức WiFi cần biết

### 2.1. Các khái niệm cơ bản

- **SSID** (Service Set Identifier): tên mạng WiFi mà ta nhìn thấy, ví dụ `MyHome`. Dài tối đa 32 byte.
- **BSSID**: địa chỉ MAC của Access Point. Một mạng (cùng SSID) có thể có nhiều AP, mỗi AP có BSSID riêng.
- **Band và channel**: WiFi hoạt động ở dải 2.4 GHz, 5 GHz và 6 GHz (WiFi 6E). Channel được phép dùng phụ thuộc vào quốc gia, gọi là regulatory domain, cấu hình bằng `country=` trong wpa_supplicant.
- **RSSI / signal level**: cường độ sóng, đơn vị dBm, giá trị âm. Càng gần 0 càng mạnh: -30 dBm rất tốt, -67 dBm đủ dùng, dưới -80 dBm thì chập chờn.
- **Station (STA)**: thiết bị kết nối vào AP (điện thoại, laptop, board nhúng). wpa_supplicant biến thiết bị thành station.

### 2.2. Các kiểu bảo mật

| Kiểu | `key_mgmt` trong wpa_supplicant | Ghi chú |
| --- | --- | --- |
| Open | `NONE` | Không mật khẩu, không mã hóa |
| WEP | `NONE` + `wep_key0` | Deprecated, không dùng |
| WPA-Personal (WPA/WPA2-PSK) | `WPA-PSK` | Dùng mật khẩu chung (8-63 ký tự). Phổ biến nhất ở nhà, văn phòng nhỏ |
| WPA3-Personal | `SAE` | Thay PSK bằng SAE, chống dò mật khẩu offline. Bắt buộc bật PMF |
| WPA2/WPA3 Transition | `WPA-PSK SAE` | Router cho cả thiết bị WPA2 và WPA3 vào cùng mạng |
| WPA-Enterprise | `WPA-EAP` | Mỗi người một tài khoản/chứng chỉ, xác thực qua RADIUS server. Dùng ở công ty, trường học |

Về thuật toán mã hóa dữ liệu (cipher):
- **CCMP** (AES): chuẩn của WPA2/WPA3.
- **TKIP**: của WPA đời đầu, đã lỗi thời. Nhiều driver mới từ chối kết nối nếu AP chỉ hỗ trợ TKIP.

**PMF** (Protected Management Frames, chuẩn 802.11w): bảo vệ các frame quản lý như deauthentication, tránh việc kẻ tấn công giả mạo frame để đá thiết bị ra khỏi mạng. Tùy chọn trong WPA2, bắt buộc trong WPA3. Cấu hình bằng `ieee80211w=` (0: tắt, 1: tùy chọn, 2: bắt buộc).

### 2.3. Quá trình kết nối vào mạng WPA2-PSK

Hiểu quá trình này giúp ta đọc log của wpa_supplicant và biết lỗi đang nằm ở bước nào.

```
  Station (wpa_supplicant)                      Access Point
          |                                          |
          |  (1) Scan: Probe Request ------------->  |
          |  <------------------- Probe Response     |
          |                                          |
          |  (2) Authentication Request ---------->  |
          |  <------------- Authentication Response  |
          |                                          |
          |  (3) Association Request ------------->  |
          |  <---------------- Association Response  |
          |                                          |
          |  (4) 4-way handshake (EAPOL)             |
          |  <----------- Msg 1: ANonce              |
          |  Msg 2: SNonce + MIC ----------------->  |
          |  <----------- Msg 3: GTK + MIC           |
          |  Msg 4: ACK + MIC -------------------->  |
          |                                          |
          |  (5) Cài key xuống driver                |
          |                                          |
          |  (6) DHCP                                |
          |  DHCP Discover/Request --------------->  |
          |  <------------------- DHCP Offer/ACK     |
```

Giải thích bước 4:
- Từ mật khẩu và SSID, cả hai phía tính ra cùng một khóa gốc PMK (Pairwise Master Key) bằng hàm `PBKDF2-HMAC-SHA1()`. PMK không bao giờ được gửi qua sóng.
- AP gửi số ngẫu nhiên `ANonce`, station gửi `SNonce`. Từ PMK + `ANonce` + `SNonce` + MAC hai bên, mỗi bên tự tính ra khóa phiên PTK dùng để mã hóa dữ liệu unicast.
- Station gửi kèm MIC (mã kiểm tra tính toàn vẹn) tính bằng PTK. Nếu mật khẩu sai thì PMK sai, PTK sai, MIC sai và AP sẽ không gửi Msg 3. Đây là lý do sai mật khẩu thì log báo lỗi ở 4-way handshake.
- AP gửi GTK (Group Temporal Key) để mã hóa dữ liệu broadcast/multicast.

Với WPA3-SAE, bước 2 không còn là thủ tục: hai bên thực hiện trao đổi SAE để tạo PMK mà không lộ thông tin giúp dò mật khẩu. Sau đó vẫn là 4-way handshake như trên.

Các bước này tương ứng với giá trị `wpa_state` mà wpa_supplicant báo cáo:

| `wpa_state` | Ý nghĩa |
| --- | --- |
| `INTERFACE_DISABLED` | Interface đang down hoặc bị rfkill chặn |
| `INACTIVE` | Không có mạng nào được bật để kết nối |
| `DISCONNECTED` | Đang không kết nối, sẽ thử lại |
| `SCANNING` | Đang quét tìm mạng |
| `AUTHENTICATING` | Bước 2 |
| `ASSOCIATING` / `ASSOCIATED` | Bước 3 |
| `4WAY_HANDSHAKE` | Bước 4 |
| `GROUP_HANDSHAKE` | Đang nhận GTK mới |
| `COMPLETED` | Kết nối thành công, sẵn sàng truyền dữ liệu |

## 3. Kiến trúc của wpa_supplicant

```
            wpa_cli        NetworkManager       app tự viết
               |                 |                   |
               | Unix socket     | D-Bus             | Unix socket
               v                 v                   v
+--------------------------------------------------------------------+
|                          wpa_supplicant                            |
|                                                                    |
|  +--------------------+  +------------------+  +----------------+  |
|  | Control interface  |  | Config           |  | Event loop     |  |
|  +--------------------+  +------------------+  +----------------+  |
|  +--------------------------------------------------------------+  |
|  | Scan, chọn BSS, roaming, state machine kết nối               |  |
|  +--------------------------------------------------------------+  |
|  | WPA/RSN (4-way handshake), SAE, EAP (PEAP, TLS, TTLS,...)    |  |
|  +--------------------------------------------------------------+  |
|  | Driver wrapper: nl80211 | wext | wired | none                |  |
|  +--------------------------------------------------------------+  |
+--------------------------------------------------------------------+
                                |  nl80211
                                v
                    kernel (cfg80211 + driver)
```

Ba điểm cần nắm:
- **Một tiến trình, nhiều interface**: một tiến trình wpa_supplicant có thể quản lý nhiều interface (`wlan0`, `wlan1`). Mỗi interface có một file cấu hình và một control socket riêng.
- **Driver wrapper**: chọn bằng tham số `-D`. Ngày nay luôn dùng `nl80211`. `wext` (Wireless Extensions) là API cũ, chỉ dùng cho driver rất cũ hoặc driver vendor không chuẩn.
- **Control interface**: là một Unix Domain Socket kiểu datagram, mặc định ở `/var/run/wpa_supplicant/<interface>`. Mọi lệnh của `wpa_cli` thực chất là gửi chuỗi text qua socket này. Ngoài ra wpa_supplicant còn có giao diện D-Bus (`fi.w1.wpa_supplicant1`) mà NetworkManager và connman sử dụng.

## 4. Chuẩn bị

### 4.1. Kiểm tra phần cứng và driver

Trước khi đụng tới wpa_supplicant, cần chắc chắn kernel đã nhận chip WiFi:

- Interface WiFi có xuất hiện không?

```bash
ip link
iw dev
```

- Driver đã load chưa, firmware có lỗi không

```bash
dmesg | grep -iE "wlan|wifi|firmware|brcmf|ath|iwl|rtl|mt7"
lsmod | grep -E "cfg80211|mac80211"
```

- Có bị khóa bởi `rfkill` (công tắc WiFi, chế độ máy bay) không

```bash
rfkill list
```

Ví dụ output của `rfkill list`:

```
0: phy0: Wireless LAN
	Soft blocked: yes
	Hard blocked: no
```

- `Soft blocked: yes`: bị khóa bằng phần mềm, mở bằng `rfkill unblock wifi`.
- `Hard blocked: yes`: bị khóa bằng công tắc phần cứng hoặc chân GPIO, phần mềm không mở được.

- Xem chip hỗ trợ những gì (band, chế độ AP, WPA3-SAE,...):

```bash
iw list | less
# Các mục đáng chú ý:
#   Supported interface modes: managed (station), AP, monitor,...
#   Supported Ciphers: CCMP-128, GCMP-128,...
#   Frequencies: các channel được phép
#   Supported extended features: SAE_OFFLOAD,...  (WPA3 trên FullMAC)
```

### 4.2. Cài đặt

**Trên Ubuntu/Debian:**

```bash
sudo apt install wpasupplicant iw
wpa_supplicant -v
```

Package này cài ba chương trình: `wpa_supplicant` (daemon), `wpa_cli` (công cụ điều khiển), `wpa_passphrase` (tạo PSK từ mật khẩu).

**Trên Yocto:**

Kernel cần bật:

```
CONFIG_CFG80211=y
CONFIG_MAC80211=y          # nếu driver là SoftMAC
CONFIG_RFKILL=y
CONFIG_BRCMFMAC=m          # driver tương ứng với chip, ví dụ brcmfmac
```

Trong `local.conf` hoặc image recipe:

```bash
DISTRO_FEATURES:append = " wifi"

IMAGE_INSTALL:append = " \
    wpa-supplicant \
    wpa-supplicant-cli \
    wpa-supplicant-passphrase \
    linux-firmware-bcm43455 \
"
```

**Trên Buildroot:**

Bật `BR2_PACKAGE_WPA_SUPPLICANT`, `BR2_PACKAGE_WPA_SUPPLICANT_CLI`, `BR2_PACKAGE_WPA_SUPPLICANT_PASSPHRASE`, `BR2_PACKAGE_WPA_SUPPLICANT_NL80211` và gói firmware trong `BR2_PACKAGE_LINUX_FIRMWARE`.

:::tip Lưu ý
wpa_supplicant được build với một file `.config` quyết định tính năng nào có mặt (`CONFIG_SAE` cho WPA3, `CONFIG_CTRL_IFACE_DBUS_NEW` cho D-Bus, `CONFIG_EAP_PEAP`,...). Nếu kết nối WPA3 hoặc Enterprise không được trên image tự build, hãy kiểm tra lại cấu hình build của recipe trước khi nghi ngờ driver.
:::

## 5. File cấu hình

File cấu hình thường đặt ở `/etc/wpa_supplicant/wpa_supplicant.conf` hoặc `/etc/wpa_supplicant.conf` trên Yocto. Nội dung gồm hai phần: tham số toàn cục ở đầu file và các khối `network={...}` mô tả từng mạng.

### 5.1. Tham số toàn cục

```bash
# Nơi tạo control socket. GROUP cho phép user thuộc nhóm netdev dùng wpa_cli mà không cần root
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev

# Cho phép lệnh save_config ghi đè file này
update_config=1

# Mã quốc gia: quyết định channel và công suất phát được phép
country=VN

# wpa_supplicant tự scan và chọn AP
ap_scan=1

# Scan định kỳ ở daemon khi đã kết nối để tìm AP tốt hơn (roaming)
# simple:<giây khi sóng yếu>:<ngưỡng dBm>:<giây khi sóng mạnh>
bgscan="simple:30:-70:3600"
```

:::warning Chú ý
Thiếu `country=` thì kernel dùng regulatory domain chung (`world`, mã `00`) rất hạn chế: có thể không thấy AP ở channel 12, 13 hoặc một số channel 5 GHz. Trên Raspberry Pi, thiếu `country=` còn có thể khiến WiFi bị rfkill khóa luôn. Kiểm tra bằng `iw reg get`.
:::

### 5.2. Khối network

Mỗi mạng được mô tả bằng một khối `network={...}`. Các tham số thường dùng:

| Tham số | Ý nghĩa |
| --- | --- |
| `ssid` | Tên mạng. Có ngoặc kép là chuỗi text (`"MyHome"`), không có ngoặc kép là dạng hex |
| `psk` | Mật khẩu. Có ngoặc kép là mật khẩu gốc (8-63 ký tự), không có ngoặc kép là PSK 64 ký tự hex đã tính sẵn |
| `key_mgmt` | Kiểu bảo mật: `NONE`, `WPA-PSK`, `SAE`, `WPA-EAP`,... Mặc định `WPA-PSK WPA-EAP` |
| `priority` | Độ ưu tiên khi nhiều mạng cùng có mặt, số lớn được ưu tiên. Mặc định 0 |
| `scan_ssid` | `1` để quét chủ động mạng hidden (không phát SSID) |
| `bssid` | Chỉ kết nối đến AP có MAC này |
| `disabled` | `1` để lưu mạng nhưng không tự kết nối |
| `ieee80211w` | PMF: 0 tắt, 1 tùy chọn, 2 bắt buộc |
| `id_str` | Nhãn tùy ý, được truyền cho script khi có sự kiện, giúp phân biệt mạng |

Thứ tự khối `network` trong file cũng là ID của mạng (0, 1, 2,...), dùng trong các lệnh `wpa_cli` ở phần sau.

### 5.3. Các ví dụ cấu hình

**WPA2-PSK (phổ biến nhất):**

```bash
network={
    ssid="MyHome"
    psk="matkhau123"
    key_mgmt=WPA-PSK
}
```

**Không lưu mật khẩu gốc trong file:**

Dùng `wpa_passphrase` tính sẵn PSK:

```bash
$ wpa_passphrase MyHome matkhau123
network={
	ssid="MyHome"
	psk=5d1b7f9a8c3e2f...   (64 ký tự hex)
}
```

:::warning Lưu ý
PSK phụ thuộc vào cả SSID, đổi tên mạng thì phải tính lại. Cách này chỉ tránh lộ mật khẩu gốc, còn ai có PSK hex thì vẫn vào được mạng nên file cấu hình vẫn cần quyền `600`.
:::

**Mạng mở (không mật khẩu):**

```bash
network={
    ssid="CafeFree"
    key_mgmt=NONE
}
```

**Mạng hidden:**

```bash
network={
    ssid="HiddenNet"
    psk="matkhau123"
    scan_ssid=1
}
```

**WPA3-Personal (SAE):**

```bash
network={
    ssid="MyHome-WPA3"
    sae_password="matkhau123"
    key_mgmt=SAE
    ieee80211w=2                 # WPA3 bắt buộc PMF
}
```

**WPA2/WPA3 Transition** (router bật cả hai chế độ):

```bash
network={
    ssid="MyHome"
    psk="matkhau123"
    key_mgmt=WPA-PSK SAE
    ieee80211w=1
}
```

**WPA2-Enterprise, PEAP + MSCHAPv2** (tài khoản user/password):

```bash
network={
    ssid="CompanyWiFi"
    key_mgmt=WPA-EAP
    eap=PEAP
    identity="nguyenvana"
    password="matkhau"
    phase2="auth=MSCHAPV2"
    ca_cert="/etc/ssl/certs/company-ca.pem"
}
```

**WPA2-Enterprise, EAP-TLS** (xác thực bằng chứng chỉ, hay được dùng cho thiết bị IoT trong nhà máy):

```bash
network={
    ssid="FactoryWiFi"
    key_mgmt=WPA-EAP
    eap=TLS
    identity="device-0001"
    ca_cert="/etc/wifi/ca.pem"
    client_cert="/etc/wifi/device.pem"
    private_key="/etc/wifi/device.key"
}
```

:::warning Chú ý
Với Enterprise, luôn cấu hình `ca_cert`. Thiếu nó thì wpa_supplicant không kiểm tra chứng chỉ của RADIUS server, attacker có thể dựng AP giả cùng tên để lấy tài khoản của người dùng.
:::

**Nhiều mạng có độ ưu tiên:**

```bash
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=VN

network={
    ssid="Office"
    psk="office-pass"
    priority=10
    id_str="office"
}

network={
    ssid="PhoneHotspot"
    psk="hotspot-pass"
    priority=1
    id_str="backup"
}
```

Khi cả hai mạng cùng có mặt, wpa_supplicant chọn `Office`. Khi `Office` mất sóng, nó tự chuyển sang `PhoneHotspot`.

## 6. Chạy wpa_supplicant

### 6.1. Các tham số dòng lệnh

```bash
wpa_supplicant -B -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf -D nl80211
```

| Tham số | Ý nghĩa |
| --- | --- |
| `-i <ifname>` | Tên interface |
| `-c <file>` | File cấu hình |
| `-D <driver>` | Driver wrapper, thường là `nl80211`. Có thể ghi `nl80211,wext` để thử lần lượt |
| `-B` | Chạy daemon |
| `-d`, `-dd` | Bật log debug, `-dd` chi tiết hơn |
| `-t` | Thêm timestamp vào log |
| `-f <file>` | Ghi log ra file thay vì stdout |
| `-s` | Ghi log ra syslog |
| `-P <file>` | Ghi PID ra file |
| `-u` | Bật giao diện D-Bus (dùng khi NetworkManager điều khiển) |
| `-N` | Bắt đầu khai báo interface tiếp theo trong cùng tiến trình |

Ví dụ một tiến trình quản lý hai interface:

```bash
wpa_supplicant -B \
    -i wlan0 -c /etc/wpa_supplicant/wlan0.conf -D nl80211 \
    -N \
    -i wlan1 -c /etc/wpa_supplicant/wlan1.conf -D nl80211
```

### 6.2. Kết nối thủ công từ đầu đến cuối

Đây là chuỗi lệnh đầy đủ để kết nối WiFi trên một board chưa có công cụ quản lý mạng nào, nên thử tay một lần để hiểu từng bước:

```bash
# 1. Mở khóa và bật interface
rfkill unblock wifi
ip link set wlan0 up

# 2. (Tùy chọn) xem xung quanh có mạng nào, dùng iw để kiểm tra driver quét được
iw dev wlan0 scan | grep -E "SSID|signal"

# 3. Tạo file cấu hình
cat > /etc/wpa_supplicant/wpa_supplicant.conf << EOF
ctrl_interface=DIR=/var/run/wpa_supplicant
update_config=1
country=VN

network={
    ssid="MyHome"
    psk="matkhau123"
}
EOF
chmod 600 /etc/wpa_supplicant/wpa_supplicant.conf

# 4. Chạy wpa_supplicant
wpa_supplicant -B -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf -D nl80211

# 5. Chờ trạng thái COMPLETED
wpa_cli -i wlan0 status | grep wpa_state

# 6. Xin địa chỉ IP
udhcpc -i wlan0

# 7. Kiểm tra
ip addr show wlan0
iw dev wlan0 link
ping -c 3 8.8.8.8
```

Nếu muốn dùng IP tĩnh thì bước 6 thay bằng:

```bash
ip addr add 192.168.1.50/24 dev wlan0
ip route add default via 192.168.1.1
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

:::tip Lưu ý
Khi debug thì nên chạy wpa_supplicant ở foreground với log chi tiết (bỏ `-B`, thêm `-dd -t`) trong một terminal riêng. Log sẽ cho thấy từng bước scan, auth, assoc, 4-way handshake ở phần 2.3 diễn ra như thế nào.
:::

### 6.3. Chạy tự động khi boot với systemd

Trên Debian/Ubuntu, gói wpasupplicant cung cấp hai kiểu service:

| Service | Cách chạy | Dùng khi |
| --- | --- | --- |
| `wpa_supplicant.service` | Chạy với `-u`, chỉ mở D-Bus, không đọc file `.conf` | Có NetworkManager điều khiển |
| `wpa_supplicant@wlan0.service` | Đọc `/etc/wpa_supplicant/wpa_supplicant-wlan0.conf` | Tự quản lý WiFi bằng file cấu hình |

Cách dùng kiểu thứ hai:

```bash
# Đặt file cấu hình đúng tên mà service mong đợi
cp wpa_supplicant.conf /etc/wpa_supplicant/wpa_supplicant-wlan0.conf

# Tắt service D-Bus và NetworkManager để tránh tranh chấp
systemctl disable --now NetworkManager wpa_supplicant

systemctl enable --now wpa_supplicant@wlan0
```

Phần IP giao cho `systemd-networkd`, tạo file `/etc/systemd/network/25-wlan.network`:

```ini
[Match]
Name=wlan0

[Network]
DHCP=yes
```

```bash
systemctl enable --now systemd-networkd systemd-resolved
```

`systemd-networkd` tự phát hiện khi WiFi kết nối xong để chạy DHCP và xin lại IP khi chuyển mạng.

## 7. Điều khiển bằng wpa_cli

`wpa_cli` là công cụ dòng lệnh gửi lệnh tới wpa_supplicant qua control socket. Nhờ nó ta có thể quét, thêm mạng, đổi mạng, xem trạng thái khi wpa_supplicant đang chạy, không phải sửa file rồi khởi động lại.

### 7.1. Hai chế độ sử dụng

**Chế độ tương tác:**

Gõ lệnh trong shell của wpa_cli và thấy sự kiện realtime:

```bash
$ wpa_cli -i wlan0
wpa_cli v2.10
Interactive mode

> status
wpa_state=COMPLETED
...
> scan
OK
<3>CTRL-EVENT-SCAN-STARTED
<3>CTRL-EVENT-SCAN-RESULTS
> quit
```

**Chế độ một lệnh:**

```bash
wpa_cli -i wlan0 status
wpa_cli -i wlan0 scan
```

Nếu `ctrl_interface` không phải đường dẫn mặc định thì chỉ định thêm `-p /duong/dan/thu/muc`.

### 7.2. Các lệnh thường dùng

**Xem trạng thái:**

| Lệnh | Tác dụng |
| --- | --- |
| `status` | Trạng thái kết nối hiện tại |
| `signal_poll` | Cường độ sóng (RSSI), tốc độ link, tần số |
| `list_networks` | Danh sách mạng đã cấu hình kèm ID |
| `scan` | Yêu cầu scan (kết quả trả về bất đồng bộ) |
| `scan_results` | Kết quả lần quét gần nhất |
| `bss <bssid>` | Thông tin chi tiết của một AP |
| `ping` | Kiểm tra wpa_supplicant còn sống, trả về `PONG` |

**Quản lý mạng:**

| Lệnh | Tác dụng |
| --- | --- |
| `add_network` | Tạo mạng mới, trả về ID |
| `set_network <id> <tham số> <giá trị>` | Đặt tham số cho mạng (giống trong file cấu hình) |
| `get_network <id> <tham số>` | Đọc tham số (không đọc được `psk`) |
| `enable_network <id>` | Cho phép tự kết nối mạng này |
| `disable_network <id>` | Không tự kết nối mạng này nữa |
| `select_network <id>` | Chỉ kết nối mạng này, tắt tất cả mạng khác |
| `remove_network <id>` | Xóa mạng (`all` để xóa hết) |
| `save_config` | Ghi cấu hình hiện tại ra file (cần `update_config=1`) |

**Điều khiển kết nối:**

| Lệnh | Tác dụng |
| --- | --- |
| `disconnect` | Ngắt kết nối và không tự kết nối lại |
| `reconnect` | Kết nối lại sau `disconnect` |
| `reassociate` | Ép kết nối lại ngay |
| `reconfigure` | Đọc lại file cấu hình (sau khi sửa file bằng tay) |
| `log_level <level>` | Đổi mức log khi đang chạy (`DEBUG`, `INFO`,...) |
| `terminate` | Dừng wpa_supplicant |

### 7.3. Ví dụ thực tế

**Đọc trạng thái:**

```bash
$ wpa_cli -i wlan0 status
bssid=a4:2b:b0:12:34:56
freq=2437
ssid=MyHome
id=0
id_str=office
mode=station
pairwise_cipher=CCMP
group_cipher=CCMP
key_mgmt=WPA2-PSK
wpa_state=COMPLETED
ip_address=192.168.1.50
address=b8:27:eb:aa:bb:cc
```

- `bssid`, `freq`: đang nối với AP nào, ở tần số nào (2437 MHz là channel 6).
- `key_mgmt`, `pairwise_cipher`: kiểu bảo mật thực tế đang dùng.
- `ip_address`: chỉ có khi đã có IP. wpa_supplicant đọc IP từ kernel để hiển thị chứ không tự cấp.

**Quét mạng:**

```bash
$ wpa_cli -i wlan0 scan
OK
$ wpa_cli -i wlan0 scan_results
bssid / frequency / signal level / flags / ssid
a4:2b:b0:12:34:56   2437    -45     [WPA2-PSK-CCMP][ESS]                MyHome
c8:3a:35:11:22:33   5180    -62     [WPA2-PSK+SAE-CCMP][ESS]            Office
00:1a:2b:3c:4d:5e   2412    -80     [ESS]                               CafeFree
```

Cột `flags` cho biết kiểu bảo mật của mạng: `[WPA2-PSK-CCMP]` là WPA2-Personal, `[SAE]` là WPA3, `[WPA2-EAP-CCMP]` là Enterprise, chỉ có `[ESS]` là mạng mở. `scan` chỉ khởi động quá trình scan, cần chờ 2-5 giây hoặc chờ sự kiện `CTRL-EVENT-SCAN-RESULTS` rồi mới gọi `scan_results`.

**Thêm và kết nối một mạng mới khi đang chạy:**

```bash
$ wpa_cli -i wlan0 add_network
1
$ wpa_cli -i wlan0 set_network 1 ssid '"Office"'
OK
$ wpa_cli -i wlan0 set_network 1 psk '"office-pass"'
OK
$ wpa_cli -i wlan0 set_network 1 key_mgmt WPA-PSK
OK
$ wpa_cli -i wlan0 select_network 1
OK
$ wpa_cli -i wlan0 status | grep wpa_state
wpa_state=COMPLETED
$ wpa_cli -i wlan0 save_config
OK
```

:::warning Chú ý về dấu ngoặc kép
Giá trị `ssid` và `psk` phải chứa dấu ngoặc kép bên trong, giống như trong file cấu hình để wpa_supplicant hiểu đó là chuỗi text. Trong shell thì phải bọc thêm một lớp ngoặc đơn `'"Office"'`, nếu không shell sẽ ăn mất dấu ngoặc kép và wpa_supplicant hiểu `Office` là chuỗi hex, trả về `FAIL`. Trong chế độ tương tác của wpa_cli thì chỉ cần gõ `set_network 1 ssid "Office"`.
:::

Sau khi `select_network`, các mạng khác bị đặt `disabled=1`. Muốn wpa_supplicant tự chọn lại giữa các mạng thì chạy `enable_network all`.

`save_config` ghi lại toàn bộ file cấu hình từ trạng thái trong RAM: các dòng comment do ta viết tay trong file sẽ bị mất. Không có `save_config` thì mạng vừa thêm sẽ mất khi wpa_supplicant khởi động lại.

**Kiểm tra cường độ sóng:**

```bash
$ wpa_cli -i wlan0 signal_poll
RSSI=-52
LINKSPEED=72
NOISE=9999
FREQUENCY=2437
```

### 7.4. Chạy script khi kết nối hoặc mất kết nối

`wpa_cli` có chế độ daemon để gọi một script mỗi khi trạng thái kết nối thay đổi. Đây là cách đơn giản để tự động xin IP trên hệ thống không có `systemd-networkd` hay NetworkManager.

Script nhận hai tham số: `$1` là tên interface, `$2` là sự kiện (`CONNECTED` hoặc `DISCONNECTED`). Biến môi trường `WPA_ID_STR` chứa `id_str` của mạng vừa kết nối.

```bash
#!/bin/sh
# /usr/local/bin/wifi-action.sh

IFACE="$1"
EVENT="$2"

case "$EVENT" in
    CONNECTED)
        logger "wifi: connected to network '$WPA_ID_STR' on $IFACE"
        # Dừng DHCP client cũ (nếu có) rồi xin IP mới
        kill "$(cat /var/run/udhcpc.$IFACE.pid 2>/dev/null)" 2>/dev/null
        udhcpc -i "$IFACE" -b -p /var/run/udhcpc.$IFACE.pid
        ;;
    DISCONNECTED)
        logger "wifi: disconnected on $IFACE"
        kill "$(cat /var/run/udhcpc.$IFACE.pid 2>/dev/null)" 2>/dev/null
        ip addr flush dev "$IFACE"
        ;;
esac
```

```bash
chmod +x /usr/local/bin/wifi-action.sh
wpa_cli -i wlan0 -a /usr/local/bin/wifi-action.sh -B
```

## 8. Lập trình với control interface

Khi viết ứng dụng trên thiết bị, ta không nên gọi `system("wpa_cli ...")` rồi parse output. Cách đúng là nói chuyện trực tiếp với control socket, giống hệt cách wpa_cli làm.

### 8.1. Tổng quan về control interface

Control interface là một Unix Domain Socket kiểu `SOCK_DGRAM`. Với mỗi interface mà nó quản lý, wpa_supplicant tạo một socket file ở `<ctrl_interface>/<ifname>`, ví dụ `/var/run/wpa_supplicant/wlan0`, rồi chờ client gửi bản tin tới.

```
                          /var/run/wpa_supplicant/wlan0
   Client A (wpa_cli)                  |
   /tmp/wpa_ctrl_100_0  <------------->|
                                       |      +----------------------+
   Client B (app)                      +----->|   wpa_supplicant     |
   /tmp/wpa_ctrl_200_0  <------------->|      +----------------------+
   /tmp/wpa_ctrl_200_1  <------------->|
                                       |
   Client C (NetworkManager) -- D-Bus, không đi qua socket này
```

Ba điểm quan trọng:
- **Kiểu datagram, không phải stream**: mỗi lệnh là một datagram, mỗi trả lời cũng là một datagram. Không cần tự đánh dấu ranh giới bản tin như với TCP, một lần `recv()` nhận đúng một bản tin trọn vẹn. Cũng không có kết nối thật sự: `connect()` trên socket datagram chỉ ghi nhớ địa chỉ đích mặc định để dùng `send()` thay cho `sendto()`.
- **Client phải `bind()` vào một đường dẫn riêng**: wpa_supplicant nhận lệnh bằng `recvfrom()`, biết được địa chỉ của người gửi rồi `sendto()` trả lời về đúng địa chỉ đó. Socket không bind thì không có địa chỉ, wpa_supplicant không biết gửi trả lời về đâu. Mỗi client cần một đường dẫn khác nhau, thường ghép PID và một số đếm như `/tmp/wpa_ctrl_<pid>_<n>`.
- **Quyền truy cập dựa trên file**: muốn gửi tới socket thì cần quyền ghi trên socket file. Đó là ý nghĩa của `GROUP=netdev` trong `ctrl_interface=`: user thuộc nhóm `netdev` dùng được mà không cần root.

Qua socket này có hai kiểu tương tác khác nhau hoàn toàn về bản chất:
- **Request/Response:** client gửi lệnh rồi nhận kết quả qua socket.
- **Unsolicited event:** sau khi client gửi `ATTACH`, wpa_supplicant tự đẩy thông báo tới mỗi khi có thay đổi.

Để thử nghiệm giao thức bằng tay mà không cần viết C, có thể dùng Python trên thiết bị:

```python
import socket, os

s = socket.socket(socket.AF_UNIX, socket.SOCK_DGRAM)
s.bind("/tmp/test_ctrl")                       # địa chỉ của client
s.connect("/var/run/wpa_supplicant/wlan0")     # địa chỉ của wpa_supplicant

s.send(b"PING")
print(s.recv(4096))

s.send(b"STATUS")
print(s.recv(4096).decode())

s.close()
os.unlink("/tmp/test_ctrl")
```

### 8.2. Request/Response

Client gửi một lệnh, wpa_supplicant xử lý và gửi lại kết quả.

```
   Client                                             wpa_supplicant
     |                                                      |
     |  sendto("SET_NETWORK 0 ssid \"MyHome\"")             |
     | ---------------------------------------------------> |  recvfrom(): biết địa chỉ client xử lý lệnh
     |                                                      |
     |  <--------------------------------------------- "OK" |  sendto() về địa chỉ client
     |                                                      |
     |  sendto("GET_NETWORK 0 foo")                         |
     | ---------------------------------------------------> |
     |  <------------------------------------------- "FAIL" |
```

**Định dạng lệnh:** chuỗi văn bản ASCII, tên lệnh viết hoa, tham số cách nhau bởi khoảng trắng. Không cần ký tự kết thúc chuỗi hay xuống dòng. Lệnh trong wpa_cli chỉ là bản viết thường của các lệnh này: `wpa_cli status` gửi đi chuỗi `STATUS`.

**Các dạng trả lời:**

| Dạng | Ví dụ lệnh | Trả lời |
| --- | --- | --- |
| Thành công / thất bại | `SET_NETWORK`, `SELECT_NETWORK`, `SAVE_CONFIG`, `SCAN` | `OK` hoặc `FAIL` |
| Thất bại có lý do | `SCAN` khi đang quét | `FAIL-BUSY` |
| Lệnh không tồn tại | `ABCXYZ` | `UNKNOWN COMMAND` |
| Một giá trị | `ADD_NETWORK` | `1` (ID mạng mới) |
| Danh sách `key=value` | `STATUS`, `SIGNAL_POLL`, `BSS <bssid>` | Mỗi dòng một cặp `key=value` |
| Bảng | `LIST_NETWORKS`, `SCAN_RESULTS` | Dòng tiêu đề, các cột cách nhau bởi tab |
| Kiểm tra sống | `PING` | `PONG` |

Khi parse trả lời, luôn kiểm tra `FAIL` trước rồi mới đọc dữ liệu, vì một lệnh trả về dữ liệu (ví dụ `GET_NETWORK`) vẫn có thể trả `FAIL`.

**Xử lý tuần tự:** wpa_supplicant chạy một luồng duy nhất với event loop (`eloop`). Nó đọc và xử lý từng lệnh một, nên không có chuyện hai lệnh chạy song song làm hỏng trạng thái. Đổi lại, client nên chờ có trả lời rồi mới gửi lệnh tiếp theo trên cùng socket, để biết trả lời nào thuộc về lệnh nào (giao thức không có ID gắn kèm để ghép cặp lệnh và trả lời).

**Timeout:** thư viện `wpa_ctrl` chờ trả lời tối đa 10 giây. Hầu hết lệnh trả lời ngay trong vài mili giây, nếu không có trả lời thì nhiều khả năng wpa_supplicant đã thoát hoặc bị treo.

**Giới hạn kích thước:** buffer trả lời của wpa_supplicant khoảng 4 KB. Ở nơi có hàng chục AP, `SCAN_RESULTS` có thể bị cắt mất phần cuối. Khi cần đọc đầy đủ, duyệt từng AP bằng lệnh `BSS`:

```
BSS FIRST            ->  thông tin AP đầu tiên, có dòng id=<n>
BSS NEXT-<n>         ->  AP tiếp theo sau id <n>
...                  ->  lặp cho đến khi trả lời rỗng
```

#### "OK" không có nghĩa là "đã xong"

Đây là điểm dễ hiểu nhầm nhất. Nhiều lệnh chỉ **khởi động** một việc tốn thời gian, trả lời `OK` nghĩa là "đã nhận lệnh", còn kết quả thật đến sau dưới dạng sự kiện:

| Lệnh | Trả lời ngay | Kết quả thật đến qua sự kiện |
| --- | --- | --- |
| `SCAN` | `OK` | `CTRL-EVENT-SCAN-RESULTS` sau 2-5 giây (hoặc `CTRL-EVENT-SCAN-FAILED`) |
| `SELECT_NETWORK`, `RECONNECT`, `REASSOCIATE` | `OK` | `CTRL-EVENT-CONNECTED`, hoặc `CTRL-EVENT-SSID-TEMP-DISABLED`, `CTRL-EVENT-ASSOC-REJECT`,... |
| `DISCONNECT` | `OK` | `CTRL-EVENT-DISCONNECTED` |
| `WPS_PBC` | `OK` | `WPS-SUCCESS` hoặc `WPS-TIMEOUT`, `WPS-FAIL` |

Ví dụ với `SELECT_NETWORK` sai mật khẩu: lệnh vẫn trả `OK` vì cú pháp đúng và mạng tồn tại. Phải chờ vài giây sau mới có sự kiện `reason=WRONG_KEY`. Vì vậy một hàm `connect()` trong ứng dụng thật luôn gồm hai nửa: gửi lệnh (request/response) rồi chờ sự kiện kết quả có timeout.

```
   App                                                wpa_supplicant              AP
     |                                                      |                      |
     |  "SCAN" ------------------------------------------> |                      |
     |  <------------------------------------------- "OK"  |  Probe Request ----> |
     |                                                      |  <-- Probe Response  |
     |   (2-5 giây sau)                                     |                      |
     |  <------------------- "<3>CTRL-EVENT-SCAN-RESULTS"   |                      |
     |                                                      |                      |
     |  "SCAN_RESULTS" ----------------------------------> |                      |
     |  <---------------- "bssid / frequency / ...\n..."   |                      |
```

### 8.3. Unsolicited events

Sự kiện là bản tin wpa_supplicant tự gửi mỗi khi trạng thái thay đổi. Nhờ có sự kiện, ứng dụng không phải liên tục gửi `STATUS` để dò xem đã kết nối chưa mà chỉ cần ngồi chờ thông báo.

#### Đăng ký nhận sự kiện

Mặc định client không nhận được sự kiện nào. Client phải đăng ký:

```
   App (socket /tmp/wpa_ctrl_200_1)                   wpa_supplicant
     |                                                      |
     |  "ATTACH" -----------------------------------------> |  thêm /tmp/wpa_ctrl_200_1 vào danh sách monitor
     |  <------------------------------------------- "OK"   |
     |                                                      |
     |              ... chờ, không cần gửi gì ...           |
     |                                                      |
     |  <---- "<3>CTRL-EVENT-DISCONNECTED bssid=... "       |
     |                                                      |
     |  <---- "<3>CTRL-EVENT-CONNECTED - Connection to ..." |
     |                                                      |
     |  "DETACH" -----------------------------------------> |  xóa khỏi danh sách
     |  <------------------------------------------- "OK"   |
```

Bên trong, wpa_supplicant giữ một danh sách địa chỉ các client đã `ATTACH`. Mỗi khi có sự kiện, nó lặp qua danh sách và `sendto()` một bản sao tới từng địa chỉ. Nhiều client có thể cùng nghe: wpa_cli ở terminal này và app của ta ở terminal khác đều nhận được cùng một sự kiện.

#### Định dạng sự kiện

```
<3>CTRL-EVENT-DISCONNECTED bssid=a4:2b:b0:12:34:56 reason=15 locally_generated=1
 |  |                      |
 |  tên sự kiện            các tham số dạng key=value
 |
 mức của bản tin
```

- **Tiền tố `<N>`**: mức của bản tin theo thang log nội bộ của wpa_supplicant: `1` MSGDUMP, `2` DEBUG, `3` INFO, `4` WARNING, `5` ERROR. Hầu hết sự kiện có mức `3`. Đây cũng là dấu hiệu để phân biệt sự kiện với trả lời lệnh: trả lời lệnh không bao giờ bắt đầu bằng `<`.
- **Tên sự kiện**: có tiền tố theo nhóm: `CTRL-EVENT-*` (kết nối, scan, trạng thái chung), `WPS-*`, `P2P-*` (WiFi Direct), `AP-*` (chế độ AP), `CTRL-EVENT-EAP-*` (Enterprise).
- **Tham số**: dạng `key=value` cách nhau bởi khoảng trắng. Riêng `CTRL-EVENT-CONNECTED` có dạng câu `- Connection to <bssid> completed [id=0 id_str=office]`.

Lệnh `LEVEL <N>` gửi trên socket monitor để chỉ nhận sự kiện từ mức `N` trở lên. Mặc định là mức INFO. Hạ xuống `LEVEL 2` sẽ nhận thêm cả log debug, tiện khi debug nhưng rất nhiều bản tin.

:::warning Chỉ parse sự kiện có tên chuẩn
Socket monitor cũng nhận những dòng log dạng câu như `Trying to associate with ...`, `Associated with ...`, `WPA: Key negotiation completed ...`. Chúng hữu ích để hiển thị cho người xem nhưng không phải API ổn định, nội dung có thể đổi giữa các phiên bản. Logic chương trình chỉ nên dựa vào các sự kiện có tên dạng `CTRL-EVENT-*`, `WPS-*`,...
:::

#### Sự kiện có thể bị mất

Sự kiện là kiểu gửi rồi quên:
- wpa_supplicant gửi non-blocking. Nếu client không đọc kịp, buffer nhận của socket client đầy và sự kiện mới bị bỏ. wpa_supplicant không gửi lại.
- Nếu client chết mà không `DETACH`, địa chỉ của nó vẫn nằm trong danh sách. Khi gửi tới địa chỉ đó liên tục thất bại, wpa_supplicant sẽ tự gỡ nó ra.
- Nếu wpa_supplicant khởi động lại, danh sách monitor mất sạch. Client phải mở lại socket và `ATTACH` lại.

Hệ quả là ứng dụng không được chỉ dựa vào sự kiện để biết trạng thái. Cách làm đúng là kết hợp cả hai kiểu tương tác theo mẫu đăng ký trước, đọc trạng thái sau:

```
1. Mở socket monitor, gửi ATTACH       <-- bắt đầu nhận sự kiện từ thời điểm này
2. Gửi STATUS trên socket lệnh         <-- lấy trạng thái hiện tại làm điểm xuất phát
3. Từ đó cập nhật trạng thái theo sự kiện
4. Khi nghi ngờ lệch (vừa ATTACH lại, timeout, nhận CTRL-EVENT-TERMINATING rồi wpa_supplicant chạy lại) thì quay lại bước 1
```

Thứ tự `ATTACH` trước `STATUS` là có lý do: nếu làm ngược lại, một sự kiện xảy ra giữa lúc đọc `STATUS` và lúc `ATTACH` sẽ bị lọt mất, ứng dụng giữ trạng thái cũ mà không biết.

Ngoài ra nên gửi `PING` định kỳ trên socket monitor. Không nhận được `PONG` nghĩa là wpa_supplicant đã chết hoặc khởi động lại, cần kết nối lại từ đầu.

### 8.4. Một socket hay hai socket?

Điều gì xảy ra nếu chỉ dùng một socket vừa gửi lệnh vừa `ATTACH`? Sự kiện có thể đến xen đúng lúc đang chờ trả lời:

```
   App                                                wpa_supplicant
     |                                                      |
     |  "STATUS" ---------------------------------------->  |
     |                                                      |
     |  <------------------- "<3>CTRL-EVENT-SCAN-RESULTS"   |
     |  <------------------ "wpa_state=COMPLETED\n..."      |
     |                                                      |
   recv() đầu tiên nhận được sự kiện, nếu coi đó là trả lời của STATUS thì sai
```

Hai cách giải quyết:

**Cách 1: Hai socket (khuyến nghị)**

Một socket chỉ để gửi lệnh và không bao giờ `ATTACH`, một socket chỉ để `ATTACH` và nhận sự kiện. Mỗi socket có địa chỉ riêng nên trả lời và sự kiện đi hai đường tách biệt, không bao giờ lẫn. wpa_cli và thư viện `wpa_ctrl` đều làm như vậy: trong wpa_cli có hai biến `ctrl_conn` (gửi lệnh) và `mon_conn` (nhận sự kiện).

```
   App                                              wpa_supplicant
   +-----------------------+ request / response +-------------------+
   | cmd socket            | <----------------> |                   |
   | /tmp/wpa_ctrl_200_0   |                    |                   |
   +-----------------------+                    |                   |
   +-----------------------+   ATTACH, sự kiện  |                   |
   | monitor socket        | <----------------- |                   |
   | /tmp/wpa_ctrl_200_1   |                    |                   |
   +-----------------------+                    +-------------------+
```

**Cách 2: Một socket và lọc theo tiền tố `<`:**

Sau khi gửi lệnh, đọc liên tục; bản tin nào bắt đầu bằng `<` thì đưa sang hàm xử lý sự kiện rồi đọc tiếp, cho đến khi nhận được bản tin không có `<` thì đó là trả lời. Hàm `wpa_ctrl_request()` hỗ trợ cách này qua tham số callback `msg_cb`. Cách này ít socket hơn nhưng logic phức tạp hơn, dễ lỗi khi mở rộng.

### 8.5. Các sự kiện quan trọng

| Sự kiện | Ý nghĩa |
| --- | --- |
| `CTRL-EVENT-SCAN-STARTED` | Bắt đầu scan |
| `CTRL-EVENT-SCAN-RESULTS` | Scan xong, có thể đọc `SCAN_RESULTS` |
| `CTRL-EVENT-SCAN-FAILED` | Scan thất bại (driver bận, interface down) |
| `CTRL-EVENT-CONNECTED` | Kết nối thành công (đã qua 4-way handshake) |
| `CTRL-EVENT-DISCONNECTED bssid=... reason=N` | Mất kết nối, kèm mã lý do |
| `CTRL-EVENT-SSID-TEMP-DISABLED ... reason=WRONG_KEY` | Sai mật khẩu, mạng bị tạm khóa trong `duration` giây |
| `CTRL-EVENT-SSID-REENABLED` | Mạng hết bị tạm khóa, sẽ thử lại |
| `CTRL-EVENT-ASSOC-REJECT bssid=... status_code=N` | AP từ chối association |
| `CTRL-EVENT-NETWORK-NOT-FOUND` | Không tìm thấy mạng nào đã cấu hình |
| `CTRL-EVENT-EAP-FAILURE` | Enterprise: xác thực EAP thất bại |
| `CTRL-EVENT-TERMINATING` | wpa_supplicant đang thoát |
| `WPS-SUCCESS` / `WPS-TIMEOUT` / `WPS-FAIL` | Kết quả WPS |

### 8.6. Ví dụ bằng C

Chương trình `wifictl` dưới đây chỉ dùng socket API chuẩn, không cần thư viện ngoài:
- `wifictl status`: in trạng thái.
- `wifictl connect <ssid> <password>`: thêm mạng, kết nối và lưu cấu hình.
- `wifictl monitor`: lắng nghe và in sự kiện.

Hai kiểu tương tác ở trên tương ứng với hai phần trong code:
- `status` và `connect` dùng request/response: `ctrl_request()` gửi một lệnh rồi chờ đúng một trả lời. Lưu ý `connect` chỉ in ra đã thêm mạng chứ không khẳng định đã kết nối vì `SELECT_NETWORK` trả `OK` ngay .
- `monitor` dùng một socket riêng, gửi `ATTACH` rồi chỉ `recv()` sự kiện.

```c
// wifictl.c
#include <errno.h>
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/time.h>
#include <sys/un.h>
#include <unistd.h>

#define CTRL_DIR   "/var/run/wpa_supplicant"
#define IFACE      "wlan0"
#define BUF_SIZE   4096

struct wpa_ctrl {
    int fd;
    char local_path[108];
};

static volatile sig_atomic_t g_running = 1;

static void on_sigint(int sig)
{
    (void)sig;
    g_running = 0;
}

/* Mở một kết nối tới control socket của wpa_supplicant */
static int ctrl_open(struct wpa_ctrl *c, int index)
{
    struct sockaddr_un local = { .sun_family = AF_UNIX };
    struct sockaddr_un dest  = { .sun_family = AF_UNIX };
    struct timeval tv = { .tv_sec = 1, .tv_usec = 0 };

    c->fd = socket(AF_UNIX, SOCK_DGRAM, 0);
    if (c->fd < 0) {
        perror("socket");
        return -1;
    }

    /* Client phải bind vào đường dẫn riêng để nhận được trả lời */
    snprintf(c->local_path, sizeof(c->local_path), "/tmp/wpa_ctrl_%d_%d", (int)getpid(), index);
    unlink(c->local_path);
    strncpy(local.sun_path, c->local_path, sizeof(local.sun_path) - 1);
    if (bind(c->fd, (struct sockaddr *)&local, sizeof(local)) < 0) {
        perror("bind");
        goto err;
    }

    snprintf(dest.sun_path, sizeof(dest.sun_path), "%s/%s", CTRL_DIR, IFACE);
    if (connect(c->fd, (struct sockaddr *)&dest, sizeof(dest)) < 0) {
        perror("connect (wpa_supplicant chưa chạy hoặc thiếu quyền?)");
        goto err;
    }

    /* Timeout nhận 1 giây để không bị treo nếu wpa_supplicant không trả lời */
    setsockopt(c->fd, SOL_SOCKET, SO_RCVTIMEO, &tv, sizeof(tv));
    return 0;

err:
    close(c->fd);
    unlink(c->local_path);
    return -1;
}

static void ctrl_close(struct wpa_ctrl *c)
{
    close(c->fd);
    unlink(c->local_path);
}

/* Gửi một lệnh và chờ trả lời */
static int ctrl_request(struct wpa_ctrl *c, const char *cmd, char *reply, size_t reply_len)
{
    ssize_t n;

    if (send(c->fd, cmd, strlen(cmd), 0) < 0) {
        perror("send");
        return -1;
    }

    n = recv(c->fd, reply, reply_len - 1, 0);
    if (n < 0) {
        fprintf(stderr, "'%s': không có trả lời (%s)\n", cmd, strerror(errno));
        return -1;
    }
    reply[n] = '\0';
    return (int)n;
}

/* Gửi lệnh và kiểm tra trả lời bắt đầu bằng "OK" */
static int ctrl_cmd_ok(struct wpa_ctrl *c, const char *cmd)
{
    char reply[BUF_SIZE];

    if (ctrl_request(c, cmd, reply, sizeof(reply)) < 0)
        return -1;
    if (strncmp(reply, "OK", 2) != 0) {
        fprintf(stderr, "'%s' -> %s\n", cmd, reply);
        return -1;
    }
    return 0;
}

static int do_status(struct wpa_ctrl *c)
{
    char reply[BUF_SIZE];

    if (ctrl_request(c, "STATUS", reply, sizeof(reply)) < 0)
        return -1;
    printf("%s", reply);
    return 0;
}

static int do_connect(struct wpa_ctrl *c, const char *ssid, const char *pass)
{
    char reply[BUF_SIZE];
    char cmd[256];
    int id;

    /* ADD_NETWORK trả về ID của mạng mới */
    if (ctrl_request(c, "ADD_NETWORK", reply, sizeof(reply)) < 0) return -1;
    id = atoi(reply);

    /* Dấu ngoặc kép là một phần của giá trị: báo đây là chuỗi text, không phải hex */
    snprintf(cmd, sizeof(cmd), "SET_NETWORK %d ssid \"%s\"", id, ssid);
    if (ctrl_cmd_ok(c, cmd) < 0) goto fail;

    snprintf(cmd, sizeof(cmd), "SET_NETWORK %d psk \"%s\"", id, pass);
    if (ctrl_cmd_ok(c, cmd) < 0) goto fail;

    snprintf(cmd, sizeof(cmd), "SELECT_NETWORK %d", id);
    if (ctrl_cmd_ok(c, cmd) < 0) goto fail;

    /* Lưu xuống file để giữ lại sau khi khởi động lại (cần update_config=1) */
    if (ctrl_cmd_ok(c, "SAVE_CONFIG") < 0)
        fprintf(stderr, "Cảnh báo: không lưu được cấu hình\n");

    printf("Đã thêm mạng id=%d, dùng 'wifictl monitor' để theo dõi kết quả\n", id);
    return 0;

fail:
    snprintf(cmd, sizeof(cmd), "REMOVE_NETWORK %d", id);
    ctrl_cmd_ok(c, cmd);
    return -1;
}

static int do_monitor(struct wpa_ctrl *c)
{
    char buf[BUF_SIZE];
    ssize_t n;

    if (ctrl_cmd_ok(c, "ATTACH") < 0)
        return -1;

    signal(SIGINT, on_sigint);
    signal(SIGTERM, on_sigint);
    printf("Đang lắng nghe sự kiện, Ctrl+C để thoát\n");

    while (g_running) {
        n = recv(c->fd, buf, sizeof(buf) - 1, 0);
        if (n < 0) {
            if (errno == EAGAIN || errno == EWOULDBLOCK || errno == EINTR) continue;
            perror("recv");
            break;
        }
        buf[n] = '\0';

        /* Bỏ tiền tố "<N>" chỉ mức log */
        char *msg = buf;
        if (msg[0] == '<') {
            char *end = strchr(msg, '>');
            if (end)
                msg = end + 1;
        }

        if (strncmp(msg, "CTRL-EVENT-CONNECTED", 20) == 0)
            printf("[CONNECTED] %s\n", msg);
        else if (strncmp(msg, "CTRL-EVENT-DISCONNECTED", 23) == 0)
            printf("[DISCONNECTED] %s\n", msg);
        else if (strstr(msg, "reason=WRONG_KEY"))
            printf("[SAI MẬT KHẨU] %s\n", msg);
        else
            printf("%s\n", msg);
    }

    ctrl_cmd_ok(c, "DETACH");
    return 0;
}

int main(int argc, char *argv[])
{
    struct wpa_ctrl cmd_conn, evt_conn;
    int ret = 1;

    if (argc < 2) {
        fprintf(stderr, "Usage: %s status | connect <ssid> <pass> | monitor\n", argv[0]);
        return 1;
    }

    if (strcmp(argv[1], "monitor") == 0) {
        /* Socket riêng cho sự kiện, tách khỏi socket gửi lệnh */
        if (ctrl_open(&evt_conn, 1) < 0) return 1;
        ret = do_monitor(&evt_conn) < 0;
        ctrl_close(&evt_conn);
        return ret;
    }

    if (ctrl_open(&cmd_conn, 0) < 0) return 1;

    if (strcmp(argv[1], "status") == 0)
        ret = do_status(&cmd_conn) < 0;
    else if (strcmp(argv[1], "connect") == 0 && argc == 4)
        ret = do_connect(&cmd_conn, argv[2], argv[3]) < 0;
    else
        fprintf(stderr, "Lệnh không hợp lệ\n");

    ctrl_close(&cmd_conn);
    return ret;
}
```

Biên dịch và chạy:

```bash
gcc -Wall -o wifictl wifictl.c

# Terminal 1
sudo ./wifictl monitor

# Terminal 2
sudo ./wifictl connect Office office-pass
sudo ./wifictl status
```

Output ở terminal 1 khi kết nối thành công:

```
Đang lắng nghe sự kiện, Ctrl+C để thoát
CTRL-EVENT-SCAN-STARTED
CTRL-EVENT-SCAN-RESULTS
Trying to associate with c8:3a:35:11:22:33 (SSID='Office' freq=5180 MHz)
Associated with c8:3a:35:11:22:33
WPA: Key negotiation completed with c8:3a:35:11:22:33 [PTK=CCMP GTK=CCMP]
[CONNECTED] CTRL-EVENT-CONNECTED - Connection to c8:3a:35:11:22:33 completed [id=1 id_str=]
```

:::warning Chú ý
Ví dụ trên ghép trực tiếp SSID và mật khẩu vào lệnh. Nếu dữ liệu đến từ người dùng, cần kiểm tra không chứa ký tự `"` hoặc xuống dòng hoặc an toàn hơn là gửi dạng hex: `SET_NETWORK 1 ssid 4f6666696365` (không có ngoặc kép). wpa_supplicant cũng chấp nhận PSK 64 ký tự hex tính bằng PBKDF2 như `wpa_passphrase`.
:::

Ngoài cách tự viết như trên, có thể dùng:
- Thư viện `wpa_ctrl` chính thức
- D-Bus API (`fi.w1.wpa_supplicant1`) nếu hệ thống đã có D-Bus, cần chạy wpa_supplicant với `-u`.

## 9. Một số tính năng khác

### 9.1. WPS

WPS cho phép kết nối mà không cần gõ mật khẩu: bấm nút WPS trên router rồi trong vòng 2 phút ra lệnh cho thiết bị:

```bash
wpa_cli -i wlan0 wps_pbc
```

Nếu kết nối thành công và có `update_config=1`, wpa_supplicant tự thêm khối `network` vào file cấu hình. Tính năng này tiện cho thiết bị không có màn hình nhưng nhiều router hiện nay tắt WPS vì lý do bảo mật.

### 9.2. Chế độ Access Point

wpa_supplicant có thể phát WiFi đơn giản bằng `mode=2`:

```bash
network={
    ssid="Device-Setup"
    mode=2
    frequency=2437
    key_mgmt=WPA-PSK
    proto=RSN
    pairwise=CCMP
    psk="setup1234"
}
```

Cách này hay dùng cho chế độ cài đặt ban đầu của thiết bị IoT: thiết bị phát WiFi riêng, người dùng kết nối vào để nhập SSID/mật khẩu nhà mình, sau đó thiết bị chuyển về chế độ station. Cần tự chạy DHCP server (ví dụ `udhcpd`, `dnsmasq`) cho thiết bị kết nối vào. Với AP chạy lâu dài, nhiều client, nên dùng `hostapd`.

## 10. Debug và xử lý lỗi

### 10.1. Công cụ debug

```bash
# Chạy foreground với log chi tiết và timestamp
wpa_supplicant -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf -D nl80211 -dd -t

# Hoặc đổi mức log khi đang chạy
wpa_cli -i wlan0 log_level DEBUG

# Xem log khi chạy bằng systemd
journalctl -u wpa_supplicant@wlan0 -f

# Thông tin link ở tầng kernel: AP nào, tín hiệu, tốc độ
iw dev wlan0 link

# Theo dõi sự kiện nl80211 từ kernel (scan, auth, assoc, disconnect)
iw event -t

# Bắt gói 4-way handshake (EAPOL, ethertype 0x888e)
tcpdump -i wlan0 -e ether proto 0x888e
```

Một đoạn log `-dd` khi sai mật khẩu, nhìn vào là biết dừng ở bước 4 của phần 2.3:

```
wlan0: SME: Trying to authenticate with a4:2b:b0:12:34:56 (SSID='MyHome' freq=2437 MHz)
wlan0: Trying to associate with a4:2b:b0:12:34:56 (SSID='MyHome' freq=2437 MHz)
wlan0: Associated with a4:2b:b0:12:34:56
wlan0: WPA: RX message 1 of 4-Way Handshake from a4:2b:b0:12:34:56 (ver=2)
wlan0: WPA: Sending EAPOL-Key 2/4
wlan0: CTRL-EVENT-DISCONNECTED bssid=a4:2b:b0:12:34:56 reason=15
wlan0: WPA: 4-Way Handshake failed - pre-shared key may be incorrect
wlan0: CTRL-EVENT-SSID-TEMP-DISABLED id=0 ssid="MyHome" auth_failures=1 duration=10 reason=WRONG_KEY
```

Gửi Msg 2/4 xong nhưng không bao giờ nhận được Msg 3/4: AP đã kiểm tra MIC và thấy sai, nghĩa là PMK sai, tức mật khẩu sai.

### 10.2. Mã lý do ngắt kết nối thường gặp

Trong sự kiện `CTRL-EVENT-DISCONNECTED ... reason=N`, `N` là reason code theo chuẩn 802.11:

| Reason | Ý nghĩa | Nguyên nhân thường gặp |
| --- | --- | --- |
| 2 | Previous authentication no longer valid | AP khởi động lại hoặc AP đã quên station |
| 3 | Deauthenticated because sending station is leaving | Chính phía station chủ động ngắt |
| 4 | Disassociated due to inactivity | Không hoạt động lâu, AP kick ra |
| 6, 7 | Class 2/3 frame received from nonauthenticated station | Hai bên lệch trạng thái, thường do driver/firmware |
| 8 | Disassociated because station is leaving | Station rời mạng (roaming sang AP khác) |
| 15 | 4-Way Handshake timeout | Sai mật khẩu hoặc sóng quá yếu |
| 23 | IEEE 802.1X authentication failed | Enterprise: sai tài khoản hoặc chứng chỉ |

`locally_generated=1` ở cuối sự kiện nghĩa là chính thiết bị của ta quyết định ngắt, không phải AP.
