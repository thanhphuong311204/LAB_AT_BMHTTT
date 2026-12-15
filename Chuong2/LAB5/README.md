
``````````````````````````````````````````````````````````````**LAB 6: AN TOÀN MẠNG VÀ GIÁM SÁT HỆ THỐNG**`````````````````````````````````````````````````````````````````````````````````````````
**Sinh viên:** Trần Thanh Phương
**Mã số sinh viên**: 1150080165
**Lớp:** 11CNPM1
**Giới thiệu**
Bài thực hành Lab 6 giúp em làm quen với một số thao tác cơ bản trong việc quan sát hoạt động mạng và giám sát máy tính bằng Python. Trong quá trình thực hiện, em xây dựng một Web Server đơn giản, kiểm tra thông tin ARP của gateway, theo dõi các gói TCP và ICMP, quét trạng thái cổng mạng và ghi nhận tài nguyên hệ thống. Các chương trình được chạy và kiểm tra trên máy Windows trong môi trường thực hành cá nhân.
Môi trường thực hiện
Em sử dụng Windows 11, Visual Studio Code và Python với môi trường ảo .venv. Những thư viện chính được sử dụng gồm Scapy, Requests, psutil và python-telegram-bot. Npcap được dùng để hỗ trợ việc bắt gói tin trên Windows. Khi chạy các bài có bắt gói mạng, cần chọn đúng giao diện mạng đang hoạt động và bảo đảm Npcap đã được cài đặt.

Môi trường ảo được đặt ở thư mục **Lab06_SV/.venv**, bên ngoài thư mục chứa mã nguồn Lab06. Vì vậy, các lệnh bên dưới được thực hiện từ thư mục Lab06 và sử dụng đường dẫn tương đối đến Python của môi trường ảo.

**Có thể kiểm tra thư viện bằng lệnh:**
& "..\..\.venv\Scripts\python.exe" -m pip show scapy requests psutil python-telegram-bot
Nếu tạo môi trường mới ở máy khác, cần cài các thư viện theo tệp requirements.txt và điều chỉnh đường dẫn Python cho phù hợp.
Nội dung thực hiện
**Bài 01. Xây dựng Web Server**
Em xây dựng Web Server bằng Python theo ba mức độ. Ở mức đầu tiên, máy chủ trả về dòng chữ Hello LAB 6. Ở mức thứ hai, chương trình xử lý đường dẫn trang chủ và /admin, đồng thời trả mã HTTP 404 khi người dùng truy cập đường dẫn không tồn tại. Ở mức thứ ba, nội dung được trình bày bằng hai trang HTML có liên kết điều hướng qua lại. Em cũng thử thay đổi tiêu đề h1 trong trang chủ và tải lại để kiểm tra kết quả.

**Chạy từng phiên bản bằng các lệnh sau:**
& "..\..\.venv\Scripts\python.exe" ".\webserver\webserver_b1.py"
& "..\..\.venv\Scripts\python.exe" ".\webserver\webserver.py"
& "..\..\.venv\Scripts\python.exe" ".\webserver\webserver-html.py"
Chỉ chạy một phiên bản tại một thời điểm vì các chương trình cùng sử dụng cổng 8080. Sau khi khởi động, truy cập http://127.0.0.1:8080/ hoặc http://127.0.0.1:8080/admin để kiểm tra. Có thể nhấn Ctrl+C trong Terminal để dừng máy chủ.
**Bài 02. Kiểm tra ARP Gateway**
Em sử dụng Scapy để gửi yêu cầu ARP đến gateway của mạng Wi-Fi và đọc thông tin phản hồi. Trong lần thực hành được ghi nhận, gateway có địa chỉ IP 192.168.100.1 và địa chỉ MAC 34:26:e6:cf:19:90. Kết quả này trùng với dòng tương ứng trong bảng ARP của Windows khi chạy lệnh arp -a. Địa chỉ gateway có thể thay đổi nếu chuyển sang mạng khác.
& "..\..\.venv\Scripts\python.exe" ".\netscanner\network_scanner.py"
arp -a
**Bài 03. Quan sát gói TCP**
Em chạy Web Server và sử dụng Scapy để bắt các gói TCP liên quan đến cổng 8080. Khi truy cập trang web từ trình duyệt, chương trình ghi nhận được các cờ S, SA và A, tương ứng với quá trình thiết lập kết nối TCP. Sau đó còn có các gói mang dữ liệu và gói đóng kết nối.
& "..\..\.venv\Scripts\python.exe" ".\netcapture\network_capture.py"
Để có lưu lượng quan sát, cần mở Web Server ở một Terminal khác rồi truy cập trang web. Kết quả phụ thuộc vào giao diện mạng và hoạt động kết nối tại thời điểm bắt gói.
**Bài 04. Kiểm tra trạng thái cổng mạng**
Em dùng socket trong Python để kiểm tra các cổng 80, 443 và 8080 trên địa chỉ loopback 127.0.0.1. Khi Web Server đang chạy, cổng 8080 có trạng thái OPEN. Sau khi dừng máy chủ, cổng này chuyển sang CLOSED. Các cổng 80 và 443 cũng được ghi nhận là CLOSED trong lần kiểm tra. Trạng thái UNKNOWN được dùng khi chưa đủ thông tin để kết luận, chẳng hạn kết nối hết thời gian chờ.
& "..\..\.venv\Scripts\python.exe" ".\portscanner\port_scanner.py"
**Bài 05. Bắt và phân tích ICMP**
Ban đầu em kiểm tra lệnh ping đến 127.0.0.1 và nhận đủ bốn phản hồi. Khi bắt gói ICMP bằng Scapy, em chuyển sang giao diện Wi-Fi và ping gateway 192.168.100.1. Chương trình đã ghi nhận bốn cặp Echo Request và Echo Reply, sau đó lưu các gói vào tệp icmp_original.pcap.

Em tiếp tục đọc gói tin đã lưu, tạo một bản sao để thay đổi payload và tính lại checksum. Bản đã chỉnh sửa được lưu vào icmp_modified_offline.pcap. Thao tác chỉnh sửa chỉ thực hiện trên dữ liệu lưu trong tệp, không gửi gói đã sửa ra mạng.
& "..\..\.venv\Scripts\python.exe" ".\icmp\icmp_listen.py"
& "..\..\.venv\Scripts\python.exe" ".\icmp\icmp_change.py"
Trong lúc chương trình bắt gói đang chạy, mở Terminal khác để thực hiện lệnh:
ping -4 192.168.100.1 -n 4
**Bài 06. Giám sát hệ thống**
Em sử dụng thư viện psutil để đọc mức sử dụng CPU, RAM, ổ đĩa, lưu lượng mạng và số lượng tiến trình đang chạy. Chương trình ghi lại các mẫu theo thời gian trong tệp monitor/system_monitor.log, giúp theo dõi sự thay đổi của tài nguyên hệ thống.
Ngoài phần ghi log, em thử tạo nội dung cảnh báo với thông tin CPU, RAM và dung lượng ổ C. Trong lần thực hành này, cảnh báo được tạo ở chế độ Local/Offline và hiển thị trên Terminal. Em chưa thực hiện gửi cảnh báo đến Telegram, vì vậy kết quả không được xem là đã gửi tin nhắn thành công.
& "..\..\.venv\Scripts\python.exe" ".\monitor\monitor.py"
& "..\..\.venv\Scripts\python.exe" ".\monitor\monitor-bot-offline.py"
**Kết quả và nhận xét**
Qua bài thực hành, em đã chạy được các chương trình chính và thu thập minh chứng tương ứng. Web Server xử lý được các đường dẫn hợp lệ và không hợp lệ. Việc đối chiếu ARP cho kết quả thống nhất giữa Scapy và Windows. Phần bắt gói TCP cho thấy quá trình bắt tay ba bước; phần quét cổng phản ánh được sự thay đổi khi bật và tắt Web Server. Với ICMP, em bắt được các cặp yêu cầu và phản hồi, đồng thời thực hiện chỉnh sửa gói tin trên bản sao offline. Phần giám sát hệ thống đã ghi được các mẫu tài nguyên và tạo nội dung cảnh báo cục bộ.

Một số thao tác phụ thuộc vào cấu hình máy và mạng tại thời điểm chạy. Đặc biệt, địa chỉ gateway, tên giao diện mạng và các chỉ số CPU, RAM, ổ đĩa có thể khác với kết quả trong báo cáo. Phần gửi Telegram chưa được kiểm chứng thực tế, nên em trình bày đúng theo nhánh Local/Offline đã thực hiện.
Tệp nộp bài
Mã nguồn Python và các trang HTML được đặt trong các thư mục tương ứng với từng bài thực hành. Các tệp PCAP và log được lưu riêng để phục vụ việc kiểm tra minh chứng. Báo cáo Word trình bày hình ảnh kết quả chạy chương trình và phần nhận xét của từng nội dung. Môi trường ảo .venv, các tệp tạm và thông tin xác thực cá nhân không cần đưa vào gói mã nguồn nộp bài.
