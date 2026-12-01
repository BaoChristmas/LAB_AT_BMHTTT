# LAB 4 – TRAO ĐỔI KHÓA DIFFIE–HELLMAN VÀ TCP SOCKET

## 1. Thông tin sinh viên

**Họ và tên:** Ngô Gia Bảo  
**MSSV:** 1150080003  
**Lớp:** 11_THMT  
**Môn học:** An toàn và bảo mật hệ thống thông tin  
**Video thực hành:** *https://youtu.be/vSIIn7e4Bmo*  

## 2. Môi trường và công cụ thực hành

- **Hệ điều hành:** Windows 11
- **Ngôn ngữ & JDK:** Java (JDK 21, `maven.compiler.release = 17`)
- **IDE:** Apache NetBeans IDE 25 (GUI Builder)
- **Quản lý dự án & thư viện:** Maven (`pom.xml`), `com.microsoft.sqlserver:mssql-jdbc:12.8.1.jre11`
- **Cơ sở dữ liệu:** Microsoft SQL Server 2022 Express (instance `SQLEXPRESS`, cổng TCP `14333`, chế độ Mixed Mode) và SQL Server Management Studio (SSMS) 22
- **Cấu trúc project:** `LAB4_DHSocket`, package bắt buộc `week_04`, lớp khởi chạy chính `week_04.frm_Menu`


## 3. Nội dung kỹ thuật và kết quả thực hành

### 3.1. Chuẩn bị dự án, lớp dùng chung và SQL Server

- Khởi tạo dự án Maven `LAB4_DHSocket`, khai báo dependency `mssql-jdbc:12.8.1.jre11` trong `pom.xml`.
- Xây dựng các lớp tiện ích và kết nối: `CryptoUtil` (Diffie–Hellman 2048-bit, dẫn xuất khóa DES 8 byte và AES 16 byte qua SHA-256, mã hóa DES-CBC và AES-GCM), `LocalExchange`, `FileTextIO`, `DbConfig`, `HistoryDao`, cùng hai form `frm_KetNoiSQL` và `frm_LichSu`.
- Khởi tạo cơ sở dữ liệu `LAB4_DHSocket` với bảng `dbo.EventHistory` lưu vết sự kiện (`actor`, `action_name`, `result_status`) mà không lưu bản rõ, khóa riêng hay bí mật chung.

### 3.2. Bài 4.1 – Giao thức Diffie–Hellman (Alice – Bob – DESCS)

- **`frm_Alice` & `frm_Bob`:** Alice tạo cặp khóa DH 2048-bit (`A.pub`), Bob đọc tham số `(p, g)` từ `A.pub` để tạo cặp khóa (`B.pub`). Hai bên tính bí mật chung `sharedSecret`, đối chiếu **vân tay SHA-256** (16 ký tự HEX) trùng khớp hoàn toàn và dẫn xuất khóa DES 8 byte (`A.txt`, `B.txt`).
- **`frm_DESCS`:** Nạp khóa DES của Alice (`Open Alice's Key`) để mã hóa thông điệp `"Thông điệp bí mật của Alice gửi Bob"`, sau đó nạp khóa DES của Bob (`Open Bob's Key`) để giải mã thành công thông điệp ban đầu.

### 3.3. Bài 4.2 – Trao đổi khóa Diffie–Hellman qua TCP Socket (CLI & Swing)

- **`SocketProtocol` & CLI (`socket_Server`, `socket_Client`):** Thiết lập kênh TCP cổng `12345`; hai bên bắt tay DH để tạo khóa phiên AES-GCM riêng cho từng phiên kết nối, gửi nhận thông điệp mã hóa qua dòng lệnh và hiển thị vân tay AES trùng khớp ở cả hai phía.
- **Giao diện Swing (`ServerWorker`, `frm_socket_Server`, `frm_socket_Client`):** Chạy server ở luồng nền tránh treo giao diện; hỗ trợ kết nối, gửi nhận thông điệp tiếng Việt UTF-8 mã hóa AES-GCM, ngắt kết nối và kết nối lại với khóa phiên mới.

### 3.4. Menu chính (`frm_Menu`) và kiểm tra lịch sử SQL Server

- Xây dựng `frm_Menu` (`EXIT_ON_CLOSE`) điều hướng tới toàn bộ 7 form (`frm_Alice`, `frm_Bob`, `frm_DESCS`, `frm_socket_Server`, `frm_socket_Client`, `frm_KetNoiSQL`, `frm_LichSu`).
- Kết nối thành công `127.0.0.1:14333` tới `LAB4_DHSocket`, ghi nhận đầy đủ các sự kiện (`GENERATE_KEY`, `MAKE_SECRET`, `ENCRYPT`, `DECRYPT`, `START`, `CONNECT`, `SEND`, `RECEIVE`...) trên `frm_LichSu` và truy vấn đối chiếu trong SSMS.

## 4. Hướng dẫn chạy chương trình

1. **Khởi tạo cơ sở dữ liệu (chạy 1 lần trên SSMS):** Thực thi tệp `01_Tao_CSDL.sql` trên SQL Server Express (`SQLEXPRESS`, cổng TCP `14333`), tạo tài khoản SQL có quyền `SELECT, INSERT` trên `dbo.EventHistory`.
2. **Chạy chương trình Swing (NetBeans):**
   - Mở project `LAB4_DHSocket` trong Apache NetBeans.
   - Nhấn **`Shift+F11`** (Clean and Build), sau đó nhấn **`F6`** (Run Project) để mở `frm_Menu`.
3. **Chạy chế độ dòng lệnh (CLI):**
   - Nhấp phải `socket_Server.java` → **`Run File`** (`Shift+F6`).
   - Nhấp phải `socket_Client.java` → **`Run File`** (`Shift+F6`), nhập thông điệp ở cửa sổ Output (gõ `exit` để thoát).

## 5. Kết quả đánh giá

**Trạng thái: PASS**

Hoàn thành đầy đủ giao thức trao đổi khóa Diffie–Hellman (Alice – Bob – DESCS), ứng dụng TCP Socket kết hợp Diffie–Hellman và AES-GCM ở cả hai chế độ CLI và Swing, lưu/truy vấn lịch sử sự kiện trên SQL Server, menu chính và báo cáo kiểm thử của **Lab 4**.
