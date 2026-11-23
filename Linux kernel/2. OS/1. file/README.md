## 1. Tổng quan

Trên Linux, các thiết bị như chuột, bàn phím, màn hình, âm thanh, ổ đĩa,... đều được đại diện bằng một file nào đó (thường nằm trong `/dev`) và ta có thể thao tác với âm thanh hoặc đọc ghi qua màn hình thông qua các file đại diện cho nó bằng đúng các hàm đọc ghi file thông thường.

Một chương trình đang chạy thì bản thân nó không phải là file. Tuy nhiên kernel tạo ra thư mục `/proc/<pid>` như một cửa sổ để ta xem và thao tác với process đó thông qua file (ví dụ `/proc/<pid>/status`, `/proc/<pid>/fd`).

**=> Linux cố gắng đưa mọi thứ về cùng một giao diện (`open`/`read`/`write`/`close`).**

Nhờ giao diện chung này, cùng một lời gọi `read(fd, buf, n)` có thể:
- Đọc nội dung một file văn bản trên ổ cứng.
- Nhận dữ liệu từ cổng UART (`/dev/ttyS0`).
- Nhận một gói tin từ socket.
- Đọc thông tin CPU do kernel sinh ra ngay lúc đọc (`/proc/cpuinfo`).
- Đọc dữ liệu từ một pipe giữa hai process.

Có những thứ có tên trong cây thư mục như file thường, device, Unix socket, FIFO,...nhưng cũng có những thứ không có tên nào cả như pipe tạo bằng `pipe()`, socket TCP, eventfd, timerfd. Nhưng tất cả đều có fd.

:::warning
Chú ý không phải mọi thứ trong Linux đều có fd. Thread (TID), network interface (`eth0`), System V IPC (`shmget`) hay vùng nhớ sau `mmap()` đều được quản lý theo cách khác.
:::

## 2. Các loại file và phân quyền

### 2.1. Các loại file

Ký tự đầu tiên khi `ls -l` cho biết loại file:

```bash
$ ls -l /
drwxr-xr-x   2 root root  4096 Oct  9  /bin
lrwxrwxrwx   1 root root     7 Oct  9  /lib -> usr/lib
brw-rw----   1 root disk 8,  0 Oct  9  /dev/sda
crw-rw-rw-   1 root tty  5,  0 Oct  9  /dev/tty
-rw-r--r--   1 root root  189 Oct  9  /etc/fstab
```

|     | Loại file     | Mô tả |
|-----|---------------|-------|
| `-` | Regular file  | Là file dữ liệu thông thường, có thể chứa text, binary, code, hình ảnh, log… |
| `d` | Directory     | Cũng là một file, nhưng nó chứa danh sách entry tới các file. |
| `l` | Symbolic link | Là liên kết mềm trỏ đến một file khác theo tên. Nếu file gốc trỏ tới bị xoá thì liên kết này sẽ mất hiệu lực. |
| `c` | Character device | File này đại diện cho các thiết bị đọc/ghi theo byte stream. Ví dụ: uart, chuột, bàn phím,... |
| `b` | Block device  | Đại diện cho thiết bị đọc/ghi theo block, có cache: disk, eMMC, SSD... |
| `p` | FIFO (named pipe) | Tên của một pipe để các process không liên quan tìm thấy nhau. Pipe tạo bằng `pipe()` thì không có file nào. |
| `s` | Socket        | Tên của một Unix domain socket, dùng cho IPC trên cùng một máy. Socket TCP/UDP không bao giờ xuất hiện thành file. |

Với `c`, `b`, `p`, `s`: file trên đĩa không chứa dữ liệu (kích thước 0 hoặc thay bằng cặp số major, minor). Nó chỉ là một cái tên để tìm tới đối tượng thật nằm trong kernel:
- Device: 5, 0 là cặp major, minor. Major cho kernel biết driver nào, minor cho biết thiết bị nào của driver đó.
- FIFO, socket: dữ liệu đi qua bộ nhớ kernel, không bao giờ ghi xuống file.

### 2.2. Phân quyền (File permissions)

#### 2.2.1. Ba nhóm và ba quyền

Ở ví dụ trên, phần còn lại của cột đầu tiên cho biết quyền sử dụng file đó:
- Mỗi ký tự đại diện cho một quyền.
- Mỗi quyền lại được đại diện bởi một bit trong struct `mode_t` của inode.

Các quyền này được gom theo từng nhóm: User, Group và Other.
- User (u): Người sở hữu file, thường là người tạo ra nó.
- Group (g): Nhóm người dùng được gán cho file (ví dụ: team dev, team ops)
- Other (o): Tất cả những người còn lại trên hệ thống

Mỗi nhóm sẽ có 3 loại quyền, nhưng ý nghĩa khác hẳn nhau giữa file và thư mục:
| Quyền | File | Thư mục |
|---|---|---|
| `r` | Đọc nội dung | Liệt kê tên các file trong thư mục |
| `w` | Ghi nội dung | Tạo, xoá, đổi tên file trong thư mục |
| `x` | Thực thi | Đi xuyên qua thư mục: `cd` vào và truy cập file bên trong |

Và ký tự `-` cho biết nó không có quyền tương ứng.

:::warning Hệ quả quan trọng
Quyền xoá một file nằm ở thư mục chứa nó, không nằm ở bản thân file. Xoá file là xoá một dòng trong thư mục nên cần quyền `w + x` trên thư mục.
:::

Ví dụ:

```bash
$ ls -l hello.sh
-rwxr-xr-- 1 user dev 120 Oct 9 hello.sh
```

| Nhóm   | Ký hiệu | Ý nghĩa            |
|--------|---------|--------------------|
| User   | `rwx`   | Đọc, ghi, thực thi |
| Group  | `r-x`   | Đọc và thực thi    |
| Others | `r--`   | Chỉ được đọc       |

Kernel kiểm tra theo thứ tự: nếu ta là owner thì chỉ dùng quyền user, nếu không phải owner mà thuộc group thì chỉ dùng quyền group và còn lại dùng other. Vì vậy file `---rwxrwx` sẽ khoá chính chủ sở hữu.

#### 2.2.2. Ba bit quyền đặc biệt

| Bit | Ký hiệu | File thực thi | Thư mục |
|---|---|---|---|
| setuid | `s` ở cột user | Process chạy với UID của chủ file. Ví dụ: `passwd` chạy với quyền root | - |
| setgid | `s` ở cột group | Process chạy với GID của file | File mới tạo bên trong nhận group của thư mục thay vì group của người tạo |
| sticky | `t` ở cột other | - | Chỉ chủ file, chủ thư mục hoặc root mới được xoá/đổi tên file bên trong |

Ví dụ:

```bash
$ ls -ld /tmp
drwxrwxrwt 10 root root 4096 Oct 9 /tmp
```

$\rightarrow$ `/tmp` cho mọi người ghi (`rwx` ở other) nhưng nhờ sticky bit `t`, ta không xoá được file của người khác trong đó

### 2.3. Các tool phân quyền

Ta cũng có thể phân quyền bằng cách sử dụng:

**`chmod`: Thay đổi quyền**

- Dùng symbolic:

```bash
# Symbolic
chmod u+x file     # thêm quyền execute cho owner
chmod g-w file     # bỏ quyền write cho group
chmod o+r file     # thêm quyền read cho others
chmod a+r file     # thêm quyền read cho tất cả
```

- Dùng mã bát phân: `r = 4`,` w = 2`, `x = 1`, cộng lại cho mỗi nhóm.

| Quyền | Giá trị |
| ----- | ------- |
| r     | 4       |
| w     | 2       |
| x     | 1       |

Ví dụ:

```bash
chmod 755 file   # rwxr-xr-x
chmod 644 file   # rw-r--r--
chmod 700 file   # rwx------
```

Một số giá trị octal phổ biến cần nhớ:

- 755: Thư mục public, script có thể chạy
- 644: File văn bản, config thông thường
- 600: File nhạy cảm (SSH key, env,...)
- 700: Script chỉ owner mới chạy được
- Đệ quy:

```bash
chmod -R u=rwX,go=rX dir   # thư mục -> 755, file thường -> 644
```

`X` hoa nghĩa là chỉ thêm `x` cho thư mục (và cho file vốn đã có `x` ở một nhóm nào đó), file thường thì không.

:::warning Chú ý
Không dùng `chmod -R 644 dir`: lệnh này áp `644` cho cả thư mục con $\rightarrow$ thư mục mất quyền `x`, không ai `cd` hay truy cập file bên trong được nữa.
:::

**`chown`/`chgrp`: Đổi chủ sở hữu và nhóm**

```bash
chown alice script.sh         # Đổi owner thành alice
chown alice:devteam script.sh # đổi cả owner lẫn group
chgrp devteam script.sh       # chỉ đổi group
```

**umask: quyền bị tắt mặc định khi tạo file mới**

Khi một chương trình tạo file, nó truyền một mode vào `open()`/`mkdir()`. Đa số chương trình truyền `0666` cho file và `0777` cho thư mục. Kernel sẽ bỏ các bit có trong `umask`, áp dụng như sau:

```
quyền thực tế = mode & ~umask
```

Ta dùng lệnh `umask` để xem hoặc đặt giá trị này.

```bash
$ umask
0022
```

$\rightarrow$ File mới tạo sẽ có quyền `666 & ~022 = 644` $\rightarrow$ `rw-r--r--`.
$\rightarrow$ Thư mục mới tạo sẽ có quyền `777 & ~022 = 755` $\rightarrow$ `rwxr-xr-x`.

:::warning umask không phải phép trừ
Với umask 022, trừ và AND tình cờ cho cùng kết quả. Nhưng với umask 033:
- Phép trừ: 666 - 033 = 633 $\rightarrow$ sai
- Phép AND: 666 & ~033 = 644 $\rightarrow$ đúng
:::

### 2.4. Tại sao cần phân quyền?

Sai phân quyền là nguyên nhân phổ biến của nhiều sự cố thực tế:
- Web server lỗi 403 Forbidden $\rightarrow$ thường do file thiếu quyền `r` hoặc thư mục thiếu `x`
- Script không chạy được $\rightarrow$ thiếu quyền `x`
- Lỗ hổng bảo mật nghiêm trọng $\rightarrow$ file config bị để 777 (ai cũng có thể ghi được)

## 3. File descriptor & File Table

### 3.1. File Descriptor (fd)

> File descriptor hay fd là một số nguyên không âm, là chỉ số trong bảng file descriptor table riêng của mỗi process, trỏ tới một đối tượng trong kernel. Đối tượng đó có thể là file thật, pipe, socket, eventfd, timerfd,...

`stdin`, `stdout`, `stderr` là 3 file descriptor mặc định được hệ điều hành mở sẵn ngay khi process được khởi tạo.

| FD | Tên    | Mô tả                 |
| -- | ------ | --------------------- |
| 0  | stdin  | Nhập (bàn phím, file) |
| 1  | stdout | Xuất (console)        |
| 2  | stderr | Lỗi (console)         |

Shell có khả năng redirect ba file descriptor mặc định trỏ vào một loại tài nguyên khác. ví dụ:

```bash
./prog < in.txt > out.txt 2>err.txt
```

Lúc này:
- `stdin` trỏ tới `in.txt`
- `stdout` trỏ tới `out.txt`
- `stderr` trỏ tới `err.txt`

Ta có thể kiểm tra các file đang mở của một process bằng lệnh:

```bash
ls /proc/<PID>/fd
```

Nếu một process mở quá nhiều file mà không đóng thì nó có thể gặp lỗi "Too many open files" (xem mục 3.2).

### 3.2. Vòng đời fd

Kernel luôn cấp số fd nhỏ nhất còn trống. Shell dựa vào đó để redirect `> out.txt` trước khi `exec` chương trình:

```c
// Cách 1: đóng fd 1 rồi open, open sẽ nhận đúng fd 1
close(1);
open("out.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);

// Cách 2: dup2 chép fd sang số 1
int fd = open("out.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
dup2(fd, 1);    // fd 1 trỏ cùng struct file với fd
close(fd);
```

Sau đó chương trình chỉ cần `write(1, ...)` như bình thường, dữ liệu sẽ vào `out.txt`.

**`fork()`:** process con nhận một bản copy của fd table $\rightarrow$ fd của cha và con cùng trỏ tới một `struct file` $\rightarrow$ dùng chung offset. Vì vậy cha và con cùng ghi ra một file log thì không ghi đè lên nhau.

**`exec()`:** fd được giữ nguyên qua `exec()` (đó là cách stdin/stdout được truyền sang chương trình mới) trừ các fd mở với `O_CLOEXEC` sẽ tự động bị đóng.

**`close()`:** giải phóng số fd, còn `struct file` chỉ bị giải phóng khi không còn fd nào tham chiếu tới nó.

**Giới hạn:** mỗi process chỉ được mở tối đa `RLIMIT_NOFILE` fd (xem bằng `ulimit -n`, thường là 1024). Vượt quá thì `open()` trả về lỗi `EMFILE` - "Too many open files", nguyên nhân thường gặp là quên `close()` (fd leak).

### 3.3. File Table

File table là bảng chứa các `struct file` của toàn hệ thống (system-wide). Mỗi `struct file` chứa thông tin của một lần mở file:
- con trỏ tới inode (thông qua path $\rightarrow$ dentry $\rightarrow$ inode)
- offset hiện tại
- cờ mở file
- con trỏ `file_operations` (`f_op`)
- reference count: số fd (của bất kỳ process nào) đang tham chiếu tới `struct file` này.

Mỗi lần gọi `open()` luôn tạo một `struct file` mới, kể cả khi cùng process mở cùng một file với cùng flag $\rightarrow$ mỗi lần mở có offset riêng. Hai fd chỉ dùng chung một `struct file` và chung offset khi được tạo bằng:
- `dup()`/`dup2()`
- `fork()`
- truyền fd qua Unix domain socket (`SCM_RIGHTS`)

![File table](img/file-table.png)

Trong hình, Process 1 (fd 3) và Process 2 (fd 4) cùng `open()` File 1 nên có hai entry khác nhau trong file table nhưng cả hai cùng trỏ về một inode.

### 3.4. Sơ đồ tổng thể

```
  Process A (fd table)           Process B (fd table, fork từ A)
  +---+                          +---+
  | 3 |------------+   +---------| 3 |
  | 4 |---+        |   |         +---+
  +---+   |        v   v
          |   +-------------------+
          |   | struct file       |  offset=100, refcount=2
          |   +-------------------+  (dùng chung qua fork/dup)
          v             |
  +-------------------+ |
  | struct file       | |   offset=0, refcount=1
  +-------------------+ |   (open() lần 2 -> struct file mới)
          |             |
          +------+------+   <- 2 struct file trên nằm trong file table (system-wide)
                 v
        +-----------------+
        | struct dentry   |  dcache: tên "file.txt" -> inode
        +-----------------+
                 |
                 v
        +-----------------+
        | struct inode    |  metadata, trỏ tới page cache của file
        +-----------------+
                 |
                 v
        +-----------------+
        | page cache      |  RAM, đơn vị page (4KB)
        +-----------------+
                 |  miss / writeback
                 v
        +-----------------+
        | filesystem      |  ext4: offset trong file -> block trên disk
        +-----------------+
                 |
                 v
        +-----------------+
        | block layer     |  gom, sắp xếp các I/O request
        +-----------------+
                 |
                 v
        +-----------------+
        | driver          |  NVMe, SATA, eMMC,...
        +-----------------+
                 |
                 v
               disk
```

Ví dụ `read(fd, buf, n)` đi qua từng tầng:
1. Tra fd table của process: `fd` $\rightarrow$ `struct file`.
2. Kiểm tra file có được mở để đọc không, lấy offset hiện tại.
3. Gọi `file->f_op->read_iter` của filesystem tương ứng.
4. Tìm page chứa offset đó trong page cache của inode:
   - Hit: copy thẳng từ page cache sang `buf`.
   - Miss: filesystem tính ra block trên disk, gửi request qua block layer $\rightarrow$ driver $\rightarrow$ disk. Dữ liệu được nạp vào page cache rồi mới copy sang `buf`.
5. Tăng offset trong `struct file` thêm số byte đã đọc và trả về số byte đó.

## 4. Inode table & Directory Entry

### 4.1. Inode là gì?

Để kernel biết được thông tin của một file như thời gian, loại, quyền, block chứa dữ liệu của file thì làm kiểu gì? Câu trả lời chính là thông qua inode.

Vậy thì inode là gì?

> Inode hay index node là một cấu trúc dữ liệu dùng để lưu thông tin metadata của một file hoặc directory, không bao gồm tên file.

Inode tồn tại ở hai dạng:

| Dạng | Ví dụ | Nằm ở đâu |
|------|-------|-----------|
| On-disk | `struct ext4_inode`, `struct ext4_dir_entry_2` | Trên disk, format do từng filesystem tự định nghĩa |
| In-memory (VFS) | `struct inode`, `struct dentry` | Chỉ trong RAM, dạng chung cho mọi filesystem |

Khi truy cập file, filesystem đọc inode trên đĩa và dịch nó sang `struct inode` trong RAM.

Có những inode chỉ tồn tại trong RAM, không bao giờ nằm trên đĩa:
- Pipe (thuộc filesystem ảo `pipefs`).
- Socket (thuộc `sockfs`).
- File trong `/proc`, `/sys`.
- Inode của filesystem không có khái niệm inode như FAT32: driver tự tạo inode trong RAM khi cần.

Tuỳ loại file, inode có thể trỏ tới dữ liệu thật trên disk hoặc chỉ là giao diện dẫn tới một đối tượng khác trong kernel:

| Loại file | Inode trỏ tới | `read()`/`write()` đi tới |
|-----------|--------------------|---------------------------|
| Regular file `-` | Danh sách data block trên disk | page cache $\rightarrow$ filesystem $\rightarrow$ disk |
| Directory `d` | Data block chứa các directory entry | Danh sách tên $\rightarrow$ inode |
| Symlink `l` | Đường dẫn đích | Kernel đọc path rồi tra tiếp |
| Device `c`/`b` | Không có dữ liệu, chỉ có cặp số `major:minor` | Driver đã đăng ký cặp số đó |
| FIFO `p` | Không có dữ liệu, gắn với pipe buffer trong kernel | Pipe buffer (RAM) |
| Socket `s` | Không có dữ liệu, gắn với `struct socket` trong kernel | Network stack / Unix socket |
| File trong `/proc`, `/sys` | Không có dữ liệu | Hàm callback của kernel sinh nội dung ngay lúc đọc |

Ví dụ với device file, cột size được thay bằng cặp số `major, minor`:

```bash
$ ls -l /dev/ttyS0
crw-rw---- 1 root dialout 4, 64 Oct  9 /dev/ttyS0
```

$\rightarrow$ Inode của `/dev/ttyS0` không chứa byte dữ liệu nào. Khi `open()`, kernel dùng cặp số `4:64` tìm ra driver UART rồi gán `f_op` của driver vào `struct file`. Từ đó `read(fd)` gọi thẳng hàm read của driver, không đi qua page cache hay disk.

Đây chính là cách Linux đưa mọi thứ về cùng giao diện fd: **cùng một đường fd $\rightarrow$ `struct file` $\rightarrow$ inode, chỉ khác `f_op` được gọi ở cuối**.

Một inode thường chứa các thông tin sau:

| Thông tin  | Mô tả                          |
| ---------- | ------------------------------ |
| Inode number | ID duy nhất trong filesystem |
| File type  | regular, directory, symlink... |
| Permission | Quyền read, write, execute.    |
| UID/GID    | Chủ sở hữu và nhóm.            |
| File size  | Kích thước của file tính theo byte.  |
| Timestamp  | `atime`, `mtime`, `ctime`, `btime` (ext4) |
| Link count | Số hard link trỏ đến inode này.|
| Block list | Danh sách các data block trên disk chứa dữ liệu |

Các timestamp:
- `atime` (access): lần cuối đọc nội dung.
- `mtime` (modify): lần cuối sửa nội dung.
- `ctime` (change): lần cuối metadata thay đổi (quyền, owner, link count, và cả khi sửa nội dung). Đây **không** phải creation time.
- `btime` (birth): thời điểm tạo file. Trên ext4, lệnh `stat` hiển thị ở dòng `Birth:` (lấy qua syscall `statx`).

Với EXT4, mỗi inode có kích thước 256 bytes. Số lượng inode thường được cố định khi format ổ đĩa $\rightarrow$ có thể hết inode dù disk còn trống (khi có quá nhiều file nhỏ).

:::warning Chú ý
Kernel chỉ thực sự xóa file khi link count = 0 và không có process nào mở file.
:::

### 4.2. Directory entry (dentry)

Directory là một file đặc biệt, dữ liệu của nó là các directory entry. Mỗi directory entry là ánh xạ giữa tên file và inode number tương ứng. Thông qua inode ta có thể biết được thông tin của file và dữ liệu của file đó.

Ví dụ:

```bash
$ ls -i
1052 file.txt
1053 note.txt
```

```
+--------------+---------------+
| Tên          | Inode number  |
+--------------┼---------------┤
| .            | 1048          |
| ..           | 2             |
| file.txt     | 1052          |
| note.txt     | 1053          |
+--------------+---------------+
```

Để kiểm tra thông tin của một file, ta sử dụng lệnh sau:

```bash
$ stat file.txt
File: file.txt
Size: 1024          Blocks: 8          IO Block: 4096   regular file
Device: 803h/2051d    Inode: 1052        Links: 1
Access: (0644/-rw-r--r--)  Uid: (1000/nguyenbui)  Gid: (1000/nguyenbui)
Access: 2025-10-09 13:12:03
Modify: 2025-10-09 13:12:03
Change: 2025-10-09 13:12:03
 Birth: 2025-10-09 13:12:03
```

:::warning Chú ý
`struct inode` và `struct dentry` là đối tượng của virtual file system, chỉ tồn tại trong RAM. Mỗi file system có cách lưu inode và directory entry trên disk khác nhau (ví dụ ext4 dùng `ext4_inode`, `ext4_dir_entry_2`), khi đọc lên sẽ được chuyển thành dạng chung của VFS.
:::

Khi mở một file, kernel sẽ thực hiện tra cứu đường dẫn thông qua directory entry cho đến khi tìm thấy file và inode number tương ứng.

### 4.3. Path lookup

Khi gọi `open("/etc/nginx/nginx.conf", O_RDONLY)`, kernel đi từng thành phần của đường dẫn:
 
1. Bắt đầu từ dentry của `/`. Với ext4, root luôn là inode số 2.
2. Kiểm tra quyền `x` trên `/`, tìm tên `etc` trong `/` $\rightarrow$ dentry/inode của `etc`.
3. Kiểm tra quyền `x` trên `etc`, tìm `nginx` $\rightarrow$ inode của `nginx`.
4. Kiểm tra quyền `x` trên `nginx`, tìm `nginx.conf` $\rightarrow$ inode của `nginx.conf`.
5. Kiểm tra quyền `r` trên `nginx.conf` (vì mở `O_RDONLY`).

Dọc đường đi còn có hai trường hợp đặc biệt:
- Nếu một thư mục trên đường đi là mount point (ví dụ `/mnt/data`), kernel không tra tiếp trong thư mục đó mà nhảy sang root của filesystem được mount ở đó rồi tra tiếp (xem mục 8.4).
- Nếu gặp symlink thì đọc path chứa bên trong rồi tiếp tục tra từ đó (giới hạn tối đa 40 lần để tránh vòng lặp, lỗi `ELOOP`).

:::warning Chú ý
Để mở được một file, ta cần quyền `x` trên mọi thư mục dọc đường đi, không chỉ quyền trên file đó.
:::

Ở mỗi bước là một lần tra cứu tên tới inode. Nếu lần nào cũng phải đọc block của thư mục từ đĩa rồi phân tích từng entry thì sẽ rất chậm, nhất là với đường dẫn sâu.

Kernel giải quyết bằng **dentry cache (dcache)**: Mỗi dentry sau khi resolve xong sẽ được cache lại trong một hash table toàn cục, key là (dentry cha, tên). Lần sau cần tra `nginx` trong `etc`, kernel tra thẳng trong RAM, không đụng tới filesystem thật bên dưới. Đây là lý do lần mở file thứ hai luôn nhanh hơn lần đầu rõ rệt.

Quy trình đầy đủ ở mỗi bước:

```
tra dcache ──hit──► có inode, đi tiếp
    │
   miss
    ▼
gọi i_op->lookup() của filesystem (ext4 đọc block thư mục trên đĩa)
    ▼
tạo dentry mới, đưa vào dcache
```

Vài điểm hay của dcache:
- Negative dentry: kernel còn cache cả những lần tra cứu thất bại - file không tồn tại. Nhờ vậy `stat()` liên tục lên một file chưa tạo không phải xuống filesystem, điều này rất phổ biến khi compiler tìm header hay shell tìm binary trong `$PATH`.
- LRU + shrinker: dcache không giữ mọi thứ mãi mãi. Khi RAM sắp tràn, kernel có cơ chế shrink dcache dựa trên LRU, ưu tiên giữ lại những gì đang dùng.
- RCU-walk: từ Linux 2.6.38, path lookup có chế độ đi qua dcache mà gần như không cần lock (dùng RCU), chỉ fallback về "ref-walk" có lock khi gặp trường hợp phức tạp (symlink, mount point...). Đây là một trong những tối ưu quan trọng nhất giúp lookup scale tốt trên máy nhiều core.

### 4.4. Ứng dụng thực tế

Hiểu inode ở mức này giúp ta giải thích nhiều hiện tượng:
- `chmod`/`chown` chạy rất nhanh dù file 10GB: vì chỉ sửa 2-4 bytes trong inode, không đụng data.
- `mv` file trong cùng partition tức thì: chỉ cập nhật directory entry, inode và data không di chuyển.
- `mv` file khác partition chậm như `cp`: phải copy toàn bộ data block sang inode mới ở filesystem đích.
- `touch` tạo file rỗng: cấp phát inode mới, `i_size = 0`, không cấp phát data block nào cả.

Với embedded developer: khi thiết kế rootfs cho thiết bị IoT, hiểu block pointer giúp ta chọn block size phù hợp, block size lớn tăng tốc đọc file lớn nhưng lãng phí space với nhiều file nhỏ (internal fragmentation).

## 5. Hard link và Symbolic link

Đây là một trong những khái niệm dễ nhầm nhất khi học Linux File System. Cả hai đều tạo ra một shortcut trỏ đến file nhưng cơ chế bên dưới hoàn toàn khác nhau và nếu dùng sai, ta có thể mất dữ liệu hoặc gặp lỗi khó debug.

### 5.1. Hard link

Trong linux, mỗi file thực chất là một inode. Hard link đơn giản là tạo thêm một directory entry khác trỏ đến inode đó.

Đặc điểm của hard link:
- Cùng inode number với file gốc
- File chỉ bị xóa khi link count = 0, tức là tất cả hard link đều bị xóa
- Không thể tạo hard link đến directory: mỗi thư mục chỉ có đúng một thư mục cha, lưu trong entry `..`. Nếu một thư mục có hai tên ở hai nơi thì `..` không biết trỏ về đâu, và có thể tạo vòng lặp (circular reference) làm `find`, `du` lặp vô hạn.
- Không thể cross filesystem, phải cùng partition

Ví dụ:

```bash
$ ln file.txt file_link
$ ls -li
1052 -rw-r--r-- 2 user user 1024 Oct 9 file.txt
1052 -rw-r--r-- 2 user user 1024 Oct 9 file_link
```

```
file.txt  ──┐
            ├──► inode 1052 ──► data blocks
file_link ──┘    (link count = 2)
```

Cả hai đều có chung inode 1052, chia sẻ cùng dữ liệu.

Dùng hard link khi nào?
- Chống `rm` nhầm: xoá một tên thì dữ liệu vẫn còn qua tên kia. Nhưng hard link **không phải backup**: hai tên dùng chung một dữ liệu duy nhất, ghi hỏng qua tên này thì tên kia cũng hỏng.
- Dùng trong backup tools như `rsync --link-dest` để tiết kiệm disk space: file không đổi trong snapshot mới được hard link tới snapshot cũ thay vì copy. Cách này an toàn vì snapshot cũ không bao giờ bị sửa (file thay đổi được rsync ghi thành file mới).

:::warning Chú ý
Nhiều editor (vim, IDE,...) lưu file theo kiểu "ghi ra file mới rồi rename đè lên". Tên được sửa sẽ trỏ sang inode mới $\rightarrow$ hard link bị tách, hai tên không còn chung nội dung.
:::

### 5.2. Symbolic link

Soft link là một file đặc biệt, bên trong chứa đường dẫn đến file gốc, không trỏ trực tiếp vào block dữ liệu.

Khi ta mở soft link thì kernel đọc path bên trong rồi redirect sang file gốc. Nếu file gốc bị xóa hoặc đổi tên thì soft link trở thành dangling link.

Đặc điểm của soft link:
- Có inode riêng, khác với file gốc
- Có thể trỏ đến directory
- Có thể cross filesystem, cross partition 
- Bị ảnh hưởng nếu file đích bị xóa hoặc di chuyển 

Ví dụ:

```bash
$ ln -s file.txt sym_link
$ ls -li
1052 -rw-r--r-- 1 user user 1024 Oct 9 file.txt
1053 lrwxrwxrwx 1 user user   8 Oct 9 sym_link -> file.txt
```

```
sym_link ──► inode 1053 (nội dung: "file.txt") ··(path lookup)··► file.txt ──► inode 1052
```

Dùng soft link khi nào?
- Trỏ đến directory (bắt buộc dùng soft link)
- Cross filesystem: `/data` ở partition khác
- Version management: `/usr/bin/python` $\rightarrow$ `/usr/bin/python3.12`

### 5.3. Tại sao phải hiểu rõ điều này?

Trong thực tế, sai lầm phổ biến nhất là dùng soft link cho backup quan trọng khi file gốc bị xóa nhầm, soft link không cứu được gì. Ngược lại, dùng hard link cross partition sẽ báo lỗi ngay lập tức.

Hiểu rõ inode và link count còn giúp ta debug các vấn đề như: tại sao xóa file mà disk không giảm dung lượng?
- Nguyên nhân phổ biến nhất: vẫn còn process đang mở file đó. Ví dụ xoá file log khi service vẫn đang ghi: tên file mất nhưng inode và data vẫn còn cho tới khi process `close()` (hoặc restart). Tìm các file này bằng:

  ```bash
  $ sudo lsof +L1    # file đã bị xoá (link count < 1) nhưng vẫn đang được mở
  ```

  Cách xử lý: restart service. Lần sau muốn dọn log đang ghi thì dùng `truncate -s 0 file.log` thay vì `rm`.
- Nguyên nhân thứ hai: file vẫn còn hard link khác.

## 6. Thao tác với file

### 6.1. Open file

- OS kiểm tra xem việc thao tác với file có hợp lệ không?
  + người dùng hiện tại có quyền thao tác với file hay không?
  + file có tồn tại không?
- Khởi tạo một `struct file` mới trong RAM, chứa trạng thái của lần mở này:
   + Vị trí đọc/ghi hiện tại trong file (offset).
   + Flags lúc mở file.
   + `f_op`: bảng hàm read/write của filesystem hoặc driver tương ứng.
   + Con trỏ tới inode của file (thông qua dentry/path).
   + `struct file` **không** chứa buffer dữ liệu, dữ liệu nằm trong page cache (mục 7).
- Gán `struct file` vào số fd nhỏ nhất còn trống và trả về fd đó.
- Prototype của hàm như sau:
  ```c
  int open(const char *pathname, int flags, mode_t mode);
  ```
  Tham số `mode` (quyền của file, ví dụ `0644`) bắt buộc khi có `O_CREAT`, nếu không file mới tạo sẽ mang quyền rác.
- Một số nhóm flag khi sử dụng hàm `open`.
  + Access mode (chỉ chọn 1):
    + `O_RDONLY`: Chỉ đọc.
    + `O_WRONLY`: Chỉ ghi.
    + `O_RDWR`: Đọc và ghi.
  + Creation control:
    + `O_CREAT`: Tạo file nếu chưa có.
    + `O_EXCL`: Báo lỗi nếu file đã tồn tại.
    + `O_TRUNC`: Xóa toàn bộ nội dung file nếu file đã tồn tại.
  + Write behavior:
    + `O_APPEND`: Ghi vào cuối file.
    + `O_SYNC`: Ghi đồng bộ, vẫn đi qua page cache nhưng `write()` chỉ trả về khi dữ liệu đã xuống storage.
    + `O_DIRECT`: Bỏ qua page cache, đọc/ghi thẳng giữa buffer của user và disk (buffer, offset, size phải align theo block).
  + Khác:
    + `O_CLOEXEC`: Tự động đóng fd khi `exec()` (xem mục 3.2).

### 6.2. Close file

- Giải phóng số fd trong fd table của process.
- Giảm reference count của `struct file`, khi về 0 thì mới giải phóng `struct file` ở trong ram đi.
- `close()` **không** sync dữ liệu xuống disk: dữ liệu vẫn nằm trong page cache và được kernel flush sau. Muốn chắc chắn dữ liệu đã xuống disk thì phải gọi `fsync(fd)` trước `close()`.

### 6.3. Partial read/write

`read(fd, buf, n)`/`write(fd, buf, n)` có thể trả về ít hơn `n` byte, ví dụ khi đọc gần cuối file, pipe/socket chỉ có sẵn một phần dữ liệu, disk đầy hoặc bị signal ngắt giữa chừng. Nếu bị signal ngắt trước khi xử lý được byte nào thì trả về `-1` với `errno = EINTR`. Riêng `read()` trả về `0` nghĩa là đã tới cuối file (EOF).

$\rightarrow$ Cần vòng lặp để đọc/ghi cho đủ:

```c
ssize_t write_all(int fd, const void *buf, size_t n)
{
    const char *p = buf;
    size_t left = n;

    while (left > 0) {
        ssize_t w = write(fd, p, left);
        if (w < 0) {
            if (errno == EINTR) continue;   // bị signal ngắt, thử lại
            return -1;      // lỗi thật
        }
        p += w;
        left -= w;
    }
    return n;
}
```

### 6.4. Lưu ý

- Khi đọc file lớn > GB thì cần giới hạn kích thước cho một lần đọc.
- Luôn luôn phải kiểm tra giá trị trả về của các hàm trước khi thực hiện tiếp công việc.
- Sau khi `write()` trả về, dữ liệu đã nằm trong page cache của kernel. Nếu process bị crash thì dữ liệu không mất, kernel vẫn giữ và flush xuống disk sau. Chỉ khi kernel crash hoặc mất điện trước khi flush thì dữ liệu mới bị mất.
- Riêng stdio (`fwrite`/`printf`): dữ liệu nằm trong buffer user-space của libc cho tới khi `fflush()` hoặc buffer đầy, `fclose()`, `exit()`. Process crash lúc này thì phần dữ liệu đó bị mất.

```
  +--------------+  fflush()   +------------+  fsync()   +------+
  | buffer libc  | ----------> | page cache | ---------> | disk |
  | (user-space) |  (write())  |  (kernel)  |            |      |
  +--------------+             +------------+            +------+
mất khi process crash        mất khi kernel crash         an toàn
                                hoặc mất điện
```

## 7. Page cache

### 7.1. Page cache là gì?

Page cache là vùng nhớ nằm trên RAM dưới dạng các page, nó  dùng để lưu tạm dữ liệu đọc/ghi, giúp giảm số lần truy cập ổ đĩa.

Truy cập ổ đĩa chậm hơn RAM hàng nghìn lần
$\rightarrow$ Nếu mỗi lần write phải ghi ngay trực tiếp xuống disk
$\rightarrow$ Hệ thống rất chậm
$\rightarrow$ Giải pháp:
- Nếu ghi, kernel không ghi ngay lập tức xuống disk mà kernel sẽ lưu dữ liệu vào page cache.
- Nếu đọc, kernel đọc dữ liệu từ disk theo đơn vị page (thường 4KB) và lưu vào page cache. Nếu thấy app đọc tuần tự, kernel còn đọc trước các page tiếp theo (readahead).

Ví dụ như việc đọc 1 byte từ disk, khi đó OS vẫn nạp cả page 4KB chứa byte đó vào page cache, app chỉ lấy 1 byte còn các byte còn lại nằm sẵn trong page cache trên ram. Nếu lần đọc sau dữ liệu vẫn nằm trong page đó (hoặc trong các page đã readahead) thì nó sẽ lấy từ page cache mà không cần đọc xuống disk.

### 7.2. Write back và write through

| Cơ chế         | Mô tả | Ưu điểm | Nhược điểm |
|----------------|-------|---------|------------|
| Write through  | Ghi ngay lập tức xuống disk | Dữ liệu luôn an toàn và đồng bộ | Hiệu năng thấp |
| Write back     | Khi ghi vào cache thì nó không ghi ngay lập tức xuống disk mà chỉ được ghi khi thực sự cần | Hiệu năng cao | Nguy cơ gây mất dữ liệu nếu mất điện trước khi flush |

Trong kernel có các flusher thread sẽ định kỳ tìm các dirty page và flush chúng xuống disk, sau đó, xoá cờ dirty. Để có thể chủ động flush dữ liệu trong cache, ta có thể sử dụng lệnh `sync`/hàm `fsync()`, hoặc setting flag lúc mở file: `O_SYNC` (write through) hay `O_DIRECT` (bỏ qua page cache).

Ví dụ:
- Khi process gọi system call `write`
  - Kernel sẽ thực hiện sao chép dữ liệu vào page cache (RAM).
  - Đánh dấu page đó là dirty page (đã thay đổi so với disk).
  - `write` trả về ngay lập tức, lúc này process sẽ tưởng là đã ghi xong.
- Kernel sẽ flush các dirty page về disk khi:
  - Thiếu RAM, kernel cần thu hồi page.
  - Định kỳ: flusher thức dậy mỗi ~5s (`vm.dirty_writeback_centisecs`) nhưng chỉ ghi các page đã dirty quá ~30s (`vm.dirty_expire_centisecs`).
  - Lượng dirty page vượt ngưỡng: quá `vm.dirty_background_ratio` thì flusher bắt đầu ghi nền, quá `vm.dirty_ratio` thì chính process đang `write()` bị chặn lại để ghi.
  - Force flush khi gọi các api `fsync` hoặc `sync`
- Khi flush:
  - Kernel gọi hàm ghi tương ứng với từng file system.
  - Lúc này, dữ liệu trong page cache được ghi xuống block thật nằm trên disk.
  - Xoá cờ dirty.

### 7.3. Ghi file an toàn khi crash

Nếu ghi đè trực tiếp lên file (`open` với `O_TRUNC` rồi `write`) mà mất điện giữa chừng thì file có thể rỗng hoặc nửa cũ nửa mới. Cách làm chuẩn:

```c
int fd = open("config.tmp", O_WRONLY | O_CREAT | O_TRUNC, 0644);
write_all(fd, data, len);
fsync(fd);                        // 1. dữ liệu file tạm xuống disk
close(fd);

rename("config.tmp", "config");   // 2. thay file cũ bằng file mới

int dfd = open(".", O_RDONLY | O_DIRECTORY);
fsync(dfd);                       // 3. lưu thay đổi của thư mục cha
close(dfd);
```

- `rename()` là atomic trong cùng filesystem: tại mọi thời điểm, `config` hoặc là file cũ, hoặc là file mới hoàn chỉnh, không bao giờ nửa vời. Vì vậy file tạm phải nằm cùng filesystem (thường là cùng thư mục).
- `fsync(tmp)` trước `rename`: nếu không, sau crash `config` có thể đã trỏ sang inode mới trong khi dữ liệu chưa kịp xuống disk $\rightarrow$ file rỗng.
- `fsync(thư mục cha)`: `rename` chỉ sửa directory entry, đây là dữ liệu của thư mục nên phải fsync thư mục thì thay đổi mới bền vững.

`fsync()` và `fdatasync()`:

| Hàm | Ghi xuống disk | Dùng khi |
|-----|----------------|----------|
| `fsync(fd)` | Dữ liệu + toàn bộ metadata (size, mtime,...) | Mặc định, an toàn |
| `fdatasync(fd)` | Dữ liệu + metadata cần để đọc lại dữ liệu (ví dụ size), bỏ qua mtime/atime | Ghi nhiều lần vào file mà kích thước không đổi (database, log cấp phát sẵn) $\rightarrow$ nhanh hơn |

## 8. Virtual file system

### 8.1. Tổng quan

Virtual file system là một lớp trung gian, nó cho phép kernel xử lý các system call về file mà không cần biết file đó là định dạng file system nào, tức là nó cung cấp một lớp interface thống nhất cho phép các chương trình user có thể thực hiện các thao tác trên các loại file system khác nhau mà không cần phải thay đổi mã nguồn.

Hãy tưởng tượng bạn có nhiều loại hệ thống file khác nhau:
- Ổ đĩa cứng dùng ext4
- USB dùng FAT32
- Ổ mạng dùng NFS
- Thiết bị ảo như procfs, sysfs

Nếu kernel không có VFS, mỗi hệ thống file sẽ phải cung cấp hàm riêng biệt cho từng syscall như `open_ext4`, `open_fat`, `open_nfs`,...

$\rightarrow$ Điều này rất phức tạp và không thể mở rộng.

$\rightarrow$ VFS giải quyết điều này bằng cách tạo một lớp interface thống nhất giúp chuyển system call như `open` hoặc `read` thành các hàm tương ứng với mỗi file system. Tức là, mỗi filesystem khi muốn đăng ký vào kernel thì nó phải cung cấp một bảng function table ánh xạ đến những hàm xử lý riêng của nó.

Các loại file system thường gặp:

| **Loại**             | **Ví dụ**              | **Mô tả**                                                           |
| -------------------- | ---------------------- | ------------------------------------------------------------------- |
| **Vật lý (on-disk)** | `ext4`, `vfat`, `ntfs` | Lưu dữ liệu thực trên thiết bị lưu trữ.                             |
| **Ảo (pseudo)**      | `proc`, `sysfs`, `tmpfs`, `sockfs`, `pipefs` | Không lưu dữ liệu thật, cung cấp giao diện cho kernel hoặc tạm RAM. |
| **Mạng (network)**   | `NFS`, `CIFS`, `SSHFS` | Lưu trữ trên máy chủ qua giao thức mạng.                            |

### 8.2. 4 đối tượng cốt lõi

| Đối tượng | Đại diện | Ghi chú |
| --- | --- | --- |
| superblock | Một filesystem đã mount | Metadata toàn cục: kích thước block, số inode, trạng thái |
| inode | Một file hoặc object | Metadata của file, không chứa tên file |
| dentry | Một mục trong thư mục | Ánh xạ tên $\rightarrow$ inode, được cache lại để tra path nhanh hơn |
| file | Một file đang mở của process | Trạng thái mở: offset hiện tại, flags, quyền |

Mỗi đối tượng có một bảng thao tác `inode_operations`, `file_operations`,... mà filesystem cụ thể cài đặt. Đây chính là lý do một filesystem mới chỉ cần hiện thực các hàm này là dùng được ngay với mọi công cụ có sẵn.

### 8.3. Vì sao socket/pipe cũng có fd?

Socket hay pipe không có gì trên disk, nhưng vẫn dùng được `read`/`write`/`close`/`epoll` như file thường. Lý do là kernel có các pseudo filesystem **không mount** ra cây thư mục: `sockfs`, `pipefs`, `anon_inodefs`.

Khi gọi `socket()`, `pipe()` hay `eventfd()`, kernel:
- tạo một inode trong pseudo filesystem tương ứng (chỉ trong RAM),
- tạo một `struct file` với `f_op` riêng của socket/pipe/eventfd,
- gán `struct file` đó vào một fd.

$\rightarrow$ `read(fd)` vẫn đi đúng đường fd $\rightarrow$ `struct file` $\rightarrow$ `f_op->read_iter`, chỉ khác hàm thật sự được gọi.

```bash
$ ls -l /proc/<pid>/fd
lrwx------ 1 user user 64 Oct 9 3 -> 'socket:[48213]'
lr-x------ 1 user user 64 Oct 9 4 -> 'pipe:[48214]'
lrwx------ 1 user user 64 Oct 9 5 -> 'anon_inode:[eventfd]'
```

Số trong ngoặc là inode number trong `sockfs`/`pipefs`.

Ví dụ với Unix domain socket:

```c
int fd = socket(AF_UNIX, SOCK_STREAM, 0);   // tạo socket (inode trong sockfs), chưa có file nào

struct sockaddr_un addr = { .sun_family = AF_UNIX };
strcpy(addr.sun_path, "/tmp/app.sock");
bind(fd, (struct sockaddr *)&addr, sizeof(addr));   // tạo file loại 's' tại /tmp/app.sock
```

- `socket()` mới là thứ tạo ra đối tượng socket. `bind()` chỉ tạo file `/tmp/app.sock` làm tên/địa chỉ để process khác `connect()` tới. File này không chứa dữ liệu, dữ liệu đi qua buffer trong kernel.
- Abstract namespace: nếu đặt `sun_path[0] = '\0'` (ví dụ tên `"\0app"`) thì không có file nào được tạo, tên chỉ tồn tại trong kernel và tự mất khi socket đóng.

### 8.4. Mount

Mount là thao tác gắn cây thư mục của file system vào một thư mục đã có sẵn trong cây hiện tại. Thư mục được chọn làm điểm gắn được gọi là mount point.

Trước khi mount:

```
/
├── etc/
├── home/
└── mnt/
    └── data/   (trống)

/dev/sdb1 (XFS)
  ├── project/
  ├── backup/
  └── notes.txt
```

Sau khi mount:

```
/
├── etc/
├── home/
└── mnt/
    └── data/  <- mount point
        ├── project/
        ├── backup/
        └── notes.txt
        ▲
        └── nội dung của sdb1 hiện ra ở đây
```

Nếu `/mnt/data` vốn đã có file thì trong lúc mount, các file đó chỉ bị che đi chứ không mất, và sẽ hiện lại sau khi `umount`.

Ngoài ra, ta cũng có thể hiểu mount là việc nối superblock của filesystem mới vào một dentry trong cây hiện tại. Dentry đó được đánh dấu `DCACHE_MOUNTED` và path walk khi đi tới nó sẽ nhảy sang root dentry của superblock mới.

**Tại sao cần mount?** Vì file trên Linux được truy cập qua đường dẫn bắt đầu từ `/`, để truy cập file thì nó phải nằm trong cây thư mục.

Một thiết bị ví dụ như USB, ổ cứng khác, file system ảo,...chỉ có thể truy cập được sau khi được mount.

Ví dụ, thư mục `/proc` là một pseudo file system được kernel mount. Mỗi file trong đó như `cpuinfo`, `meminfo`, `uptime`,...được kernel tạo động khi có truy cập. Nó không có dữ liệu trên disk, chỉ có callback function để cung cấp các thông tin từ kernel.
