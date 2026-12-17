# LAB 6 – AN TOÀN MẠNG VÀ GIÁM SÁT HỆ THỐNG

## 1. Thông tin sinh viên
- **Họ và tên:** Ngô Gia Bảo
- **MSSV:** 1150080003
- **Lớp:** 11_THMT
- **Học phần:** Thực hành Bảo mật thông tin nâng cao (An toàn và bảo mật hệ thống thông tin)
- **Repository:** [https://github.com/BaoChristmas/LAB_AT_BMHTTT](https://github.com/BaoChristmas/LAB_AT_BMHTTT)
- **Video thực hành:** *https://youtu.be/xGJdVqxNJfA*

## 2. Môi trường và công cụ thực hành
- **Hệ điều hành:** Windows 11
- **IDE:** Visual Studio Code
- **Ngôn ngữ & Môi trường ảo:** Python 3.14.7 (`.venv`)
- **Driver bắt gói tin:** Npcap 1.90
- **Thư viện Python (`requirements.txt`):**
  - `scapy 2.8.0`
  - `requests 2.34.2`
  - `psutil 7.2.2`
  - `python-telegram-bot 22.8`

## 3. Nội dung kỹ thuật và kết quả thực hành

### 3.1. Thiết lập và kiểm tra môi trường
- Tạo môi trường ảo `.venv`, cài đặt đầy đủ thư viện theo `requirements.txt` và cấu hình Python Interpreter trong VS Code.
- Chạy thành công `hello.py`, `python_co_ban.py` và `kiem_tra_moi_truong.py` — tất cả các mục kiểm tra đạt `[OK]`.

### 3.2. Bài 01 – Xây dựng Web Server (3 bậc)
- **`webserver/webserver_b1.py`:** Khởi chạy máy chủ socket cơ bản trên cổng `8080`, kiểm thử lỗi cú pháp `IndentationError` và khắc phục.
- **`webserver/webserver.py`:** Phân tích HTTP request, trả mã trạng thái `200 OK` cho đường dẫn hợp lệ và `404 Not Found` cho đường dẫn không tồn tại (kiểm chứng trên Chrome DevTools – tab Network).
- **`webserver/webserver-html.py`:** Phục vụ nội dung HTML tĩnh (`index.html`, `admin.html`) và xác nhận cập nhật nội dung trực tiếp khi chỉnh sửa thẻ `<h1>`.

### 3.3. Bài 02 – Đối chiếu IP và MAC của Gateway bằng ARP
- **`netscanner/network_scanner.py`:** Xác định địa chỉ IP máy cục bộ (`192.168.1.42`) và Default Gateway (`192.168.1.1`) trên mạng nội bộ được phép quản lý.
- Gửi gói ARP Request bằng Scapy, thu nhận địa chỉ MAC của Gateway và đối chiếu trùng khớp với bảng `arp -a` của Windows.

### 3.4. Bài 03 – Bắt gói TCP trên giao diện Loopback
- **`netcapture/network_capture.py`:** Bắt gói tin trên `Loopback Pseudo-Interface 1` khi truy cập Web Server cục bộ (`127.0.0.1:52118 <-> 127.0.0.1:8080`).
- Quan sát đầy đủ quá trình bắt tay 3 bước (`S`, `SA`, `A`), trao đổi dữ liệu (`PA`) và đóng kết nối (`FA`).

### 3.5. Bài 04 – Kiểm tra trạng thái cổng (Port Scanner)
- **`portscanner/port_scanner.py`:** Quét trạng thái cổng `8080` trên `127.0.0.1` và so sánh kết quả trước khi tắt Web Server (`OPEN`) với sau khi dừng Web Server (`CLOSED`), phân biệt với trạng thái `UNKNOWN`.

### 3.6. Bài 05 – Quan sát ICMP Ping và chỉnh sửa bản sao ngoại tuyến
- **`icmp/icmp_listen.py`:** Bắt gói tin ICMP Echo Request và Echo Reply trong quá trình `ping`, lưu thành tệp `.pcap` cục bộ.
- **`icmp/icmp_change.py`:** Đọc gói ICMP từ tệp `.pcap`, tạo bản sao, thay đổi payload thành `LAB6_MODIFIED` (`len=41`), tính lại checksum IP/ICMP và lưu ngoại tuyến (không phát lại lên mạng).

### 3.7. Bài 06 – Giám sát tài nguyên hệ thống và cảnh báo Telegram
- **`monitor/monitor_b1.py` & `monitor/monitor.py`:** Thu thập chỉ số CPU, RAM, ổ đĩa, bộ đếm mạng (bytes sent/recv) và danh sách tiến trình; ghi 3 mẫu liên tiếp vào `system_monitor.log`.
- **`monitor/get_chat_id.py`, `monitor/send_test.py`, `monitor/monitor-bot.py`:** Triển khai nhánh Telegram thật với bot `@Lab6_1150080003_bot`, xác nhận gửi/nhận tin nhắn kiểm thử và bản tin giám sát CPU/RAM thành công. Bot Token và Chat ID được nhập qua terminal/biến môi trường và không lưu trong mã nguồn.

### 3.8. Phần mở rộng
- **`mo_rong/port_gui.py`:** Xây dựng giao diện đồ họa Tkinter cho phép nhập địa chỉ đích, cổng kiểm tra và hiển thị trực quan trạng thái cổng (`OPEN` / `CLOSED` / `UNKNOWN`).
- **`monitor/monitor-bot-disk.py`:** Bổ sung thông số phần trăm sử dụng ổ đĩa (`Disk`) vào bản tin giám sát gửi qua Telegram Bot.

## 4. Hướng dẫn chạy chương trình
1. Mở thư mục `LAB6` trong Visual Studio Code và thiết lập môi trường ảo `.venv`:
```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```
2. Kiểm tra môi trường:
```powershell
.\.venv\Scripts\python.exe .\kiem_tra_moi_truong.py
```
3. Chạy từng bài thực hành tương ứng bằng Python của `.venv` (các bài dùng Scapy cần chạy trên máy đã cài Npcap và có quyền Administrator):
```powershell
# Bài 01 - Web Server HTML
.\.venv\Scripts\python.exe .\webserver\webserver-html.py

# Bài 02 - Quét ARP Gateway
.\.venv\Scripts\python.exe .\netscanner\network_scanner.py

# Bài 03 - Bắt gói TCP Loopback
.\.venv\Scripts\python.exe .\netcapture\network_capture.py

# Bài 04 - Kiểm tra cổng
.\.venv\Scripts\python.exe .\portscanner\port_scanner.py

# Bài 05 - Quan sát & chỉnh sửa bản sao ICMP
.\.venv\Scripts\python.exe .\icmp\icmp_listen.py
.\.venv\Scripts\python.exe .\icmp\icmp_change.py

# Bài 06 - Giám sát hệ thống & Bot Telegram
.\.venv\Scripts\python.exe .\monitor\monitor.py
.\.venv\Scripts\python.exe .\monitor\monitor-bot.py

# Phần mở rộng
.\.venv\Scripts\python.exe .\mo_rong\port_gui.py
.\.venv\Scripts\python.exe .\monitor\monitor-bot-disk.py
```

## 5. Kết quả đánh giá
- Hoàn thành đầy đủ 100% yêu cầu cài đặt môi trường, Bài 01–06 và 2 bài tập mở rộng (`port_gui.py`, `monitor-bot-disk.py`).
- Mã nguồn sạch, tuân thủ cấu trúc thư mục và quy tắc bảo mật (không chứa `.venv`, `__pycache__`, `.pcap`, `.log`, Bot Token hoặc Chat ID).
- **Trạng thái: Hoàn thành**

