
Trần Thanh Phương
1150080165
11CNPM1
# LAB 3: MÃ HÓA KHÓA CÔNG KHAI
## 1. Giới thiệu
Bài thực hành số 3 tập trung vào việc tìm hiểu và xây dựng các chức năng mã hóa khóa công khai bằng ngôn ngữ Java. Nội dung chính bao gồm thuật toán RSA, cơ chế trao đổi khóa dựa trên ECC, hệ mã lai RSA kết hợp AES và chữ ký số ECDSA.
Chương trình được xây dựng dưới dạng project Maven trên Apache NetBeans. Ngoài phần chạy bằng Console, chương trình còn có các giao diện Java Swing để người dùng có thể trực tiếp tạo khóa, nhập thông điệp, thực hiện mã hóa, giải mã và kiểm tra kết quả.
Thông qua bài thực hành, em có cơ hội tìm hiểu rõ hơn cách các thuật toán mật mã được ứng dụng trong việc bảo vệ dữ liệu, xác thực thông điệp và phát hiện những thay đổi không hợp lệ trong quá trình truyền tải thông tin.
## 2. Thông tin project
Tên project: `LAB3_MaHoaKhoaCongKhai`
Package chính: `week_03`
Ngôn ngữ lập trình: Java
Công cụ phát triển: Apache NetBeans
Công cụ quản lý project: Maven
Giao diện chương trình: Java Swing
Cơ sở dữ liệu theo yêu cầu: Microsoft SQL Server
Các thuật toán được sử dụng gồm RSA, RSA-OAEP SHA-256, ECDH, HKDF-SHA256, AES-256-GCM và ECDSA.
## 3. Nội dung thực hiện
### 3.1. Mã hóa RSA bằng Console
Ở bài đầu tiên, chương trình sử dụng RSA để tạo cặp khóa công khai và khóa riêng với hai kích thước 2048 bit và 3072 bit.
Thông điệp được sử dụng để kiểm thử là `HELLO RSA`. Sau khi tạo khóa, chương trình thực hiện mã hóa bằng khóa công khai và giải mã bằng khóa riêng tương ứng.
Bên cạnh kết quả mã hóa và giải mã, chương trình còn ghi nhận thời gian tạo khóa, độ dài bản mã và giới hạn kích thước dữ liệu đầu vào. Khi sử dụng RSA-OAEP với SHA-256, giới hạn bản rõ lần lượt là 190 byte đối với khóa 2048 bit và 318 byte đối với khóa 3072 bit.
Nội dung này giúp em nhận thấy RSA phù hợp hơn với việc mã hóa dữ liệu có kích thước nhỏ hoặc bảo vệ khóa bí mật, thay vì trực tiếp mã hóa những văn bản quá dài.
### 3.2. Mã hóa RSA bằng giao diện Swing
Ở bài 3.2, em xây dựng giao diện `frm_RSA` để thực hiện các thao tác tạo khóa, mã hóa và giải mã thông điệp.
Người dùng có thể lựa chọn kích thước khóa, nhập nội dung cần mã hóa và xem bản mã được biểu diễn dưới dạng Base64.
Chương trình sử dụng RSA-OAEP SHA-256. Điểm đáng chú ý của cơ chế này là khi mã hóa cùng một thông điệp nhiều lần bằng cùng khóa công khai, bản mã có thể khác nhau do quá trình mã hóa sử dụng yếu tố ngẫu nhiên.
Dù bản mã khác nhau, việc sử dụng đúng khóa riêng vẫn cho phép khôi phục nội dung ban đầu.
### 3.3. Mã hóa dựa trên ECC
Bài 3.3 sử dụng đường cong elliptic `secp256r1`, còn được gọi là P-256, để tạo cặp khóa.
Thay vì sử dụng ECC để mã hóa trực tiếp dữ liệu, chương trình kết hợp ECDH, HKDF-SHA256 và AES-256-GCM.
ECDH được sử dụng để tạo bí mật chung, HKDF giúp dẫn xuất khóa AES, còn AES-GCM thực hiện mã hóa dữ liệu và kiểm tra tính toàn vẹn.
Giao diện `frm_ECC` hỗ trợ tạo khóa, mã hóa, giải mã và lưu hoặc nạp lại khóa thử nghiệm.
Thông điệp kiểm thử là `HELLO ECC`. Ngoài việc kiểm tra giải mã đúng, bài thực hành còn yêu cầu sử dụng khóa riêng không tương ứng để quan sát trường hợp giải mã thất bại.
Qua phần này, em hiểu rõ hơn vai trò của cơ chế trao đổi khóa và lý do cần kết hợp nhiều thuật toán để xây dựng một quy trình bảo vệ dữ liệu hoàn chỉnh.
### 3.4. Hệ mã lai RSA kết hợp AES
Bài 3.4 sử dụng hệ mã lai để giải quyết hạn chế về kích thước dữ liệu đầu vào của RSA.
Trong cơ chế này, AES-256-GCM đảm nhiệm việc mã hóa nội dung văn bản, còn RSA-OAEP được sử dụng để mã hóa khóa AES.
Chương trình được thiết kế để xử lý văn bản có độ dài trên 1.000 ký tự, sau đó giải mã và khôi phục lại toàn bộ nội dung ban đầu.
Một nội dung kiểm thử quan trọng là thay đổi bản mã trước khi giải mã. Do AES-GCM có khả năng kiểm tra tính toàn vẹn, việc chỉnh sửa dữ liệu mã hóa sẽ khiến quá trình xác thực và giải mã thất bại.
Bài thực hành cho thấy việc kết hợp RSA và AES giúp tận dụng ưu điểm của cả hai phương pháp, vừa hỗ trợ bảo vệ khóa vừa xử lý được dữ liệu có kích thước lớn.
### 3.5. Chữ ký số ECDSA
Bài 3.5 tập trung vào chức năng tạo và xác minh chữ ký số bằng thuật toán ECDSA.
Chương trình sử dụng khóa riêng để ký thông điệp và khóa công khai tương ứng để kiểm tra chữ ký.
Thông điệp ban đầu được sử dụng là `THONG DIEP A`. Khi chữ ký hợp lệ và nội dung không bị thay đổi, kết quả xác minh là `VALID`.
Nếu thay nội dung thành `THONG DIEP B` hoặc sử dụng khóa công khai không tương ứng, kết quả xác minh là `INVALID`.
Thông qua bài thực hành, em hiểu được vai trò của chữ ký số trong việc xác minh nguồn gốc và kiểm tra tính toàn vẹn của thông điệp.
### 3.6. Giao diện quản lý và kết nối cơ sở dữ liệu
Chương trình có giao diện `frm_Menu` để người dùng lựa chọn các chức năng mã hóa và chữ ký số.
Ngoài ra, project còn có phần giao diện kết nối SQL Server và xem lịch sử thao tác. Theo yêu cầu của bài thực hành, cơ sở dữ liệu `LAB3_MaHoaKhoaCongKhai` được sử dụng để lưu các thông tin liên quan đến thao tác Encrypt, Decrypt, Sign và Verify.
Thư mục `03_SQL_SERVER` chứa các tệp SQL phục vụ việc tạo cơ sở dữ liệu, tạo tài khoản và kiểm tra lịch sử.
Tuy nhiên, trong quá trình thực hiện trên máy cá nhân, phần kết nối SQL Server chưa được kiểm thử thành công do chưa có máy chủ SQL Server khả dụng. Vì vậy, phần minh chứng lưu và truy vấn lịch sử trong cơ sở dữ liệu chưa được hoàn thành.
## 4. Cách chạy chương trình
Để chạy chương trình, trước tiên cần có Java JDK và Apache NetBeans hỗ trợ Maven.
Mở NetBeans, chọn chức năng Open Project và tìm đến thư mục `LAB3_MaHoaKhoaCongKhai` có chứa tệp `pom.xml`.
Sau khi mở project, sử dụng chức năng Clean and Build để biên dịch chương trình. Nếu quá trình biên dịch thành công, NetBeans sẽ hiển thị thông báo `BUILD SUCCESS`.
Tiếp theo, chọn Run Project hoặc nhấn phím F6 để khởi chạy giao diện chính.
Tại menu, người dùng có thể mở các chức năng RSA, ECC, RSA kết hợp AES và chữ ký số ECDSA để thực hiện kiểm thử.
Riêng bài RSA Console có thể chạy trực tiếp lớp `RSADemo.java` trong package `week_03`.
## 5. Kết quả thực hiện
Project đã được biên dịch thành công bằng Maven và khởi chạy được giao diện Java Swing trên Apache NetBeans.
Các chức năng được xây dựng phục vụ việc thực hành tạo khóa, mã hóa, giải mã, ký số và xác minh chữ ký. Nội dung kiểm thử tập trung vào khả năng khôi phục thông điệp ban đầu, sự khác nhau giữa các bản mã RSA-OAEP và việc phát hiện dữ liệu hoặc chữ ký không hợp lệ.
Các hình ảnh minh chứng và kết quả kiểm thử chi tiết được trình bày trong báo cáo thực hành.
Đối với phần cơ sở dữ liệu, project đã có các tệp SQL và giao diện liên quan, nhưng chưa có kết quả xác nhận kết nối và ghi lịch sử thành công trên môi trường thực nghiệm.
## 6. Lưu ý về bảo mật
Các cặp khóa được tạo trong quá trình thực hành chỉ nhằm mục đích học tập và kiểm thử thuật toán.
Không sử dụng khóa riêng hoặc mật khẩu của hệ thống thực tế trong chương trình minh họa. Khi chuẩn bị hình ảnh và mã nguồn để nộp bài, cần kiểm tra để tránh công khai thông tin nhạy cảm.
Nếu có sử dụng tệp khóa mẫu, cần ghi rõ đây là khóa thử nghiệm và không sử dụng trong môi trường thực tế
## 7. Kết luận
Qua bài thực hành này, em đã tìm hiểu và xây dựng một chương trình Java kết hợp nhiều thuật toán mật mã khóa công khai.
Điểm quan trọng em rút ra được là mỗi thuật toán có một vai trò khác nhau. RSA hỗ trợ mã hóa và bảo vệ khóa, ECDH giúp thiết lập bí mật chung, AES-GCM phù hợp với việc mã hóa dữ liệu và kiểm tra tính toàn vẹn, còn ECDSA được sử dụng để tạo và xác minh chữ ký số.
việc xây dựng các giao diện Java Swing cũng giúp em hiểu rõ hơn cách đưa những kiến thức mật mã vào một chương trình có thể tương tác và kiểm thử trực tiếp.
Mặc dù phần kết nối SQL Server chưa được hoàn thiện trên môi trường thực nghiệm, bài thực hành đã giúp em củng cố kiến thức về lập trình Java, sử dụng Maven và cách kết hợp các thuật toán mật mã trong một ứng dụng.
