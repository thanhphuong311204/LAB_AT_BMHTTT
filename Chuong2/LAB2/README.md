
# LAB 2 – MÃ HÓA ĐỐI XỨNG HIỆN ĐẠI
## 1. Thông tin sinh viên

- **Họ và tên:** Trần Thanh Phương
- **Mã số sinh viên:** 11500801065

- **Bài thực hành:** LAB 2 – Mã hóa đối xứng hiện đại
## 3. Các chức năng chính
Chương trình bao gồm:
- **2.1 DES:** Mã hóa và giải mã bằng thuật toán DES.
- **2.2 TripleDES:** Mã hóa và giải mã bằng thuật toán TripleDES.
- **2.3 AES + Login:** Thực hiện mã hóa AES và giao diện liên quan đến đăng nhập.
- **2.4 RC4:** Mã hóa và giải mã bằng thuật toán RC4.
- **2.5 Twofish:** Mã hóa và giải mã bằng thuật toán Twofish.
- **2.6 AES-CTR:** Mã hóa và giải mã bằng chế độ AES-CTR.
- **Save File / Open File:** Chức năng lưu và mở tệp dữ liệu.
- **Kết nối SQL Server:** Giao diện thiết lập kết nối cơ sở dữ liệu.
- **Xem lịch sử:** Chức năng xem lịch sử thao tác.
- **Python AES-CBC:** Chương trình mở rộng thực hiện mã hóa AES-CBC bằng Python.
## 4. Công nghệ sử dụng
- Ngôn ngữ: Java, Python.
- Giao diện: Java Swing.
- IDE: Apache NetBeans.
- JDK: Java 25 (biên dịch với Java 17).
- Công cụ quản lý dự án: Maven.
- Thư viện mã hóa: Bouncy Castle.
- Cơ sở dữ liệu dự kiến: Microsoft SQL Server.
- Thư viện kết nối: Microsoft JDBC Driver for SQL Server.
## 5. Cấu trúc thư mục
LAB2_MaHoaHienDai/
│
├── src/             # Mã nguồn Java
├── python/          # Chương trình Python
├── sql/             # Tệp SQL
├── minh_chung/      # Hình ảnh kết quả thực hành
├── pom.xml          # Cấu hình Maven
└── README.md        # Hướng dẫn chạy chương trình
```

## 6. Hướng dẫn chạy chương trình
### Bước 1: Chuẩn bị môi trường
Cài đặt Java JDK, Apache NetBeans và Maven.
### Bước 2: Mở project
1. Khởi động Apache NetBeans.
2. Chọn File → Open Project.
3. Chọn thư mục `LAB2_MaHoaHienDai`.
4. Chờ Maven tải các thư viện cần thiết.
### Bước 3: Biên dịch chương trình
Mở Command Prompt tại thư mục project và chạy:
```cmd
mvn compile
```
Nếu biên dịch thành công, Maven hiển thị:
```text
BUILD SUCCESS
```
### Bước 4: Chạy giao diện
Trong NetBeans, mở project và chạy lớp chính:
```text
week_02.frm_Menu
```
Hoặc sử dụng lệnh Maven:
```cmd
mvn exec:java -Dexec.mainClass=week_02.frm_Menu
```
### Bước 5: Kiểm thử mã hóa và giải mã
1. Chọn thuật toán trên menu chính.
2. Nhập dữ liệu vào ô Plaintext.
3. Nhập khóa vào ô Key.
4. Nhấn Encrypt để mã hóa.
5. Nhấn Decrypt để giải mã.
6. Đối chiếu dữ liệu sau giải mã với bản rõ ban đầu.
Lưu ý: Khóa phải đáp ứng yêu cầu độ dài của từng thuật toán.
## 7. Kiểm thử chương trình
Chạy lớp kiểm thử:
```cmd
mvn exec:java -Dexec.mainClass=week_02.Lab2SelfTest
```
Kết quả kiểm thử đã ghi nhận:
```text
PASS DES
PASS TripleDES
PASS AES
PASS RC4
PASS AES-CTR
PASS Twofish
PASS RC4 known vector
```
Các thuật toán đã vượt qua bộ kiểm thử tự động được thực hiện.
## 8. Chức năng SQL Server
Chương trình có giao diện nhập thông tin kết nối:
- Server
- Port
- Database
- User
- Password
Chức năng kết nối SQL Server và lưu lịch sử chưa được kiểm thử thành công do môi trường máy thực hành chưa cấu hình SQL Server Database Engine.
## 9. Hình ảnh minh chứng
Các hình ảnh kết quả thực hành được lưu trong thư mục `minh_chung/`, bao gồm:
- Giao diện menu chính.
- Giao diện các thuật toán mã hóa.
- Kết quả mã hóa và giải mã.
- Kết quả kiểm thử tự động.
- Giao diện cấu hình SQL Server.
## 10. Kết luận
Bài thực hành đã xây dựng được ứng dụng Java Swing với giao diện thực hiện các thuật toán mã hóa đối xứng DES, TripleDES, AES, RC4, Twofish và AES-CTR.
Các thuật toán đã vượt qua kiểm thử tự động. Chức năng kết nối SQL Server đã có giao diện nhưng cần hoàn thiện cấu hình môi trường để kiểm thử thực tế.
---
**Sinh viên thực hiện:** Trần Thanh Phương
