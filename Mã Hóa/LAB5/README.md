# LAB 5 – HÀM BĂM – CHỨNG CHỈ SỐ – BCRYPT

## 1. Thông tin sinh viên

**Họ và tên:** Ngô Gia Bảo  
**MSSV:** 1150080003  
**Lớp:** 11_THMT  
**Môn học:** An toàn và bảo mật hệ thống thông tin  
**Video thực hành:** *https://youtu.be/C0SySFC0gw4*  

## 2. Môi trường và công cụ thực hành

- **Hệ điều hành:** Windows 11
- **Ngôn ngữ & JDK:** Java (JDK 21, `maven.compiler.release = 17`)
- **IDE:** Apache NetBeans IDE 25 (GUI Builder)
- **Quản lý dự án & thư viện:** Maven (`pom.xml`), `com.microsoft.sqlserver:mssql-jdbc:12.8.1.jre11`, `org.bouncycastle:bcprov-jdk18on:1.78.1`, `org.bouncycastle:bcpkix-jdk18on:1.78.1`, `org.mindrot:jbcrypt:0.4`
- **Cơ sở dữ liệu:** Microsoft SQL Server 2022 Express (instance `SQLEXPRESS`, cổng TCP `14333`, chế độ Mixed Mode) và SQL Server Management Studio (SSMS) 22
- **Cấu trúc project:** `LAB5_HamBam`, package bắt buộc `week_05`, lớp khởi chạy chính `week_05.frm_Menu`


## 3. Nội dung kỹ thuật và kết quả thực hành

### 3.1. Chuẩn bị dự án, lớp dùng chung và SQL Server

- Khởi tạo dự án Maven `LAB5_HamBam`, khai báo 4 dependency (`mssql-jdbc`, `bcprov-jdk18on`, `bcpkix-jdk18on`, `jbcrypt`) trong `pom.xml`.
- Xây dựng các lớp tiện ích và kết nối: `HashUtil` (băm chuỗi UTF-8 và băm tệp theo khối 8 KB), `FileTextIO`, `DbConfig`, `HistoryDao`, cùng hai form `frm_KetNoiSQL` và `frm_LichSu`.
- Khởi tạo cơ sở dữ liệu `LAB5_HamBam` với 3 bảng: `dbo.HashHistory` (lịch sử băm), `dbo.PasswordUsers` (tài khoản mật khẩu BCrypt) và `dbo.CertificateHistory` (lịch sử chứng chỉ X.509), cấp quyền `SELECT, INSERT` cho tài khoản `lab5_user`.

### 3.2. Bài 5.1 & 5.2 – Hàm băm MD5 và họ hàm băm SHA

- **`MD5Util` & `frm_MD5`:** Cài đặt băm MD5 (128-bit = 32 ký tự HEX). Kiểm thử khớp chuẩn: `MD5("abc") = 900150983cd24fb0d6963f7d28e17f72` và `MD5("") = d41d8cd98f00b204e9800998ecf8427e`.
- **`SHAUtil` & `frm_SHA`:** Tính đồng thời SHA-1 (40 ký tự), SHA-256 (64 ký tự) và SHA-512 (128 ký tự). Kiểm thử `"abc"` khớp bảng giá trị chuẩn (`SHA-1: a9993e36...`, `SHA-256: ba7816bf...`, `SHA-512: ddaf35a1...`), kiểm chứng hiệu ứng tuyết lở khi đổi `"abc"` thành `"abd"` và băm chuẩn chuỗi tiếng Việt UTF-8.

### 3.3. Bài 5.3 – Kiểm tra tính toàn vẹn tệp tin (SHA-256)

- **`FileHashUtil` & `frm_FileHash`:** Tính SHA-256 theo luồng byte cho tệp `hopdong.txt`, xuất tệp kiểm chứng `hopdong.txt.sha256` theo định dạng `sha256sum` và đối chiếu toàn vẹn.
- Khi giữ nguyên tệp hệ thống xác nhận **`MATCH`** (xanh); khi chỉnh sửa số tiền từ `10.000.000` thành `90.000.000` hệ thống phát hiện sai lệch và cảnh báo **`MISMATCH`** (đỏ).

### 3.4. Bài 5.4 – Tạo chứng chỉ số X.509 tự ký (RSA 2048 + SHA256withRSA)

- **`SSLUtil` & `frm_SSL`:** Sử dụng BouncyCastle (`bcpkix`) tạo cặp khóa RSA 2048-bit và chứng chỉ X.509 tự ký bằng thuật toán `SHA256withRSA`, thời hạn 365 ngày.
- Hiển thị đầy đủ Subject, Issuer, Serial, thời hạn hiệu lực, SHA-256 fingerprint, xuất chứng chỉ dạng PEM (`lab5_certificate.pem.txt`), kiểm tra ràng buộc `CN` không được để trống và ghi lịch sử vào bảng `dbo.CertificateHistory`.

### 3.5. Bài 5.5 – Băm và xác thực mật khẩu bằng BCrypt

- **`BCryptUtil`, `UserDao` & `frm_BCrypt`:** Cài đặt băm mật khẩu bằng jBCrypt (`cost = 12`, salt ngẫu nhiên 128-bit, chuỗi kết quả 60 ký tự `$2a$12$...`), kiểm tra tối thiểu 8 ký tự.
- Kiểm thử băm `MatKhau@123` nhiều lần cho ra chuỗi khác nhau (khác salt) nhưng đều xác thực đúng (`ĐÚNG mật khẩu`), phân biệt chính xác mật khẩu sai (`SAI mật khẩu`). Đăng ký (`Register SQL`) và đăng nhập (`Login SQL`) lưu trên bảng `dbo.PasswordUsers` chỉ lưu chuỗi BCrypt, không lưu mật khẩu gốc.

### 3.6. Menu chính (`frm_Menu`) và kiểm tra lịch sử SQL Server

- Xây dựng `frm_Menu` (`EXIT_ON_CLOSE`) điều hướng tới toàn bộ 7 form (`frm_MD5`, `frm_SHA`, `frm_FileHash`, `frm_SSL`, `frm_BCrypt`, `frm_KetNoiSQL`, `frm_LichSu`).
- Kết nối thành công `127.0.0.1:14333` tới `LAB5_HamBam`, xem lịch sử trên `frm_LichSu` và chạy `03_KIEM_TRA.sql` trên SSMS xác nhận đầy đủ dữ liệu ở cả 3 bảng `dbo.HashHistory`, `dbo.PasswordUsers` và `dbo.CertificateHistory`.

## 4. Hướng dẫn chạy chương trình

1. **Khởi tạo cơ sở dữ liệu (chạy 1 lần trên SSMS):** Thực thi tệp `03_SQL_SERVER/01_TAO_CSDL.sql` trên SQL Server Express (`SQLEXPRESS`, cổng TCP `14333`), tạo tài khoản SQL `lab5_user` có quyền `SELECT, INSERT` trên 3 bảng `dbo.HashHistory`, `dbo.PasswordUsers` và `dbo.CertificateHistory`.
2. **Chạy chương trình Swing (NetBeans):**
   - Mở project `LAB5_HamBam` trong Apache NetBeans.
   - Nhấn **`Shift+F11`** (Clean and Build), sau đó nhấn **`F6`** (Run Project) để mở `frm_Menu`.
   - Mở **Kết nối SQL Server**, nhập mật khẩu tài khoản SQL cục bộ rồi bấm **Test Connection** trước khi chạy các bài 5.1 – 5.5 và **Xem lịch sử băm**.
3. **Kiểm tra dữ liệu SQL Server:** Thực thi `03_SQL_SERVER/03_KIEM_TRA.sql` trong SSMS để kiểm tra kết quả lưu trên 3 bảng.

## 5. Kết quả đánh giá

**Trạng thái: PASS**

Hoàn thành đầy đủ các bài thực hành hàm băm MD5, họ hàm băm SHA (SHA-1/256/512), kiểm tra tính toàn vẹn tệp tin (SHA-256), tạo chứng chỉ số X.509 tự ký (RSA 2048 + SHA256withRSA), băm và xác thực mật khẩu bằng BCrypt, lưu/truy vấn dữ liệu trên 3 bảng SQL Server, menu chính và báo cáo kiểm thử của **Lab 5**.
