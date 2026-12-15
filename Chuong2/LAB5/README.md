
# LAB 6: AN TOÀN MẠNG VÀ GIÁM SÁT HỆ THỐNG

**Sinh viên:** Trần Thanh Phương  
**Mã số sinh viên:** 1150080165  
**Lớp:** 11CNPM1

## 1. Giới thiệu

Bài thực hành Lab 6 tập trung vào việc tìm hiểu các hoạt động cơ bản của mạng máy tính và giám sát tài nguyên hệ thống bằng ngôn ngữ Python.

Trong quá trình thực hiện, em xây dựng một Web Server đơn giản, kiểm tra địa chỉ IP và MAC của gateway bằng giao thức ARP, quan sát quá trình thiết lập kết nối TCP, kiểm tra trạng thái các cổng mạng và phân tích gói tin ICMP. Bên cạnh đó, em sử dụng Python để theo dõi tài nguyên máy tính và tạo thông báo giám sát hệ thống.

Các bài thực hành được thực hiện và kiểm tra trên máy tính cá nhân sử dụng hệ điều hành Windows 11.

## 2. Môi trường thực hiện

Em sử dụng Visual Studio Code để viết và chạy chương trình Python. Các thư viện được cài đặt trong môi trường ảo `.venv` nhằm quản lý những thành phần cần thiết cho bài thực hành.

Các công cụ và thư viện được sử dụng gồm Python, Scapy, Requests, psutil, python-telegram-bot và Npcap.

Trong đó, Scapy hỗ trợ tạo, bắt và phân tích gói tin mạng. Requests được cài đặt để hỗ trợ các thao tác HTTP. Thư viện psutil được sử dụng để thu thập thông tin tài nguyên hệ thống. Npcap hỗ trợ quá trình bắt gói tin trên Windows.

Môi trường thực hành có giao diện loopback `127.0.0.1` và card mạng Wi-Fi với địa chỉ IPv4 `192.168.100.71`. Trong quá trình kiểm tra ARP và ICMP, gateway của mạng Wi-Fi có địa chỉ `192.168.100.1`.

## 3. Cài đặt và chuẩn bị

Sau khi tải mã nguồn về máy, cần cài đặt Python và các thư viện được khai báo trong tệp `requirements.txt`.

Có thể tạo môi trường ảo mới bằng các lệnh sau:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Các lệnh thực hành bên dưới giả sử Terminal đang được mở tại thư mục `Lab06` và môi trường ảo `.venv` nằm ở thư mục `Lab06_SV` bên ngoài, giống cấu trúc thư mục khi em thực hiện bài lab.

Để kiểm tra các thư viện đã cài đặt, sử dụng:

```powershell
& "..\..\.venv\Scripts\python.exe" -m pip show scapy requests psutil python-telegram-bot
```

Để xem những giao diện mạng được Scapy nhận diện, sử dụng:

```powershell
& "..\..\.venv\Scripts\python.exe" -c "from scapy.all import show_interfaces; show_interfaces()"
```

Khi chạy trên máy tính khác, cần điều chỉnh đường dẫn đến Python và lựa chọn giao diện mạng phù hợp với môi trường thực tế.

## 4. Nội dung thực hiện

### 4.1. Bài 01: Xây dựng Web Server

Ở bài thực hành đầu tiên, em xây dựng Web Server bằng Python và triển khai theo ba mức độ.

Mức đầu tiên là một máy chủ HTTP đơn giản, trả về nội dung văn bản `Hello LAB 6` khi người dùng truy cập.

Chương trình được chạy bằng lệnh:

```powershell
& "..\..\.venv\Scripts\python.exe" ".\webserver\webserver_b1.py"
```

Ở mức thứ hai, em bổ sung xử lý các đường dẫn khác nhau. Khi truy cập trang chủ hoặc trang quản trị, Web Server trả về nội dung tương ứng với mã trạng thái HTTP 200. Đối với đường dẫn không tồn tại, máy chủ trả về HTTP 404.

Chương trình được chạy bằng lệnh:

```powershell
& "..\..\.venv\Scripts\python.exe" ".\webserver\webserver.py"
```

Ở mức thứ ba, em sử dụng các tệp HTML để xây dựng trang chủ và trang quản trị. Người dùng có thể truy cập trang chủ tại `http://127.0.0.1:8080/` và chuyển đến trang quản trị thông qua liên kết trên giao diện.

Chương trình được chạy bằng lệnh:

```powershell
& "..\..\.venv\Scripts\python.exe" ".\webserver\webserver-html.py"
```

Trong quá trình kiểm tra, em thay đổi nội dung thẻ `h1` trong tệp `index.html`, lưu lại và tải lại trang. Kết quả cho thấy nội dung mới được hiển thị và Web Server tiếp tục phản hồi HTTP 200.

### 4.2. Bài 02: Kiểm tra thông tin ARP của Gateway

Ở bài này, em sử dụng Scapy để gửi yêu cầu ARP và nhận phản hồi từ gateway trong mạng nội bộ.

Chương trình được chạy bằng lệnh:

```powershell
& "..\..\.venv\Scripts\python.exe" ".\netscanner\network_scanner.py"
```

Kết quả thực nghiệm ghi nhận gateway có địa chỉ IP `192.168.100.1` và địa chỉ MAC `34:26:e6:cf:19:90`.

Sau đó, em sử dụng lệnh:

```powershell
arp -a
```

Kết quả trong bảng ARP của Windows hiển thị địa chỉ MAC `34-26-e6-cf-19-90` tương ứng với gateway `192.168.100.1`.

Hai kết quả có cùng địa chỉ MAC, chỉ khác cách sử dụng dấu phân cách. Qua đó, em có thể đối chiếu thông tin nhận được từ gói ARP Reply với bảng ARP hiện tại của hệ điều hành.

### 4.3. Bài 03: Quan sát quá trình bắt tay TCP

Bài thực hành này sử dụng Scapy để quan sát các gói TCP khi trình duyệt kết nối đến Web Server đang chạy trên cổng 8080.

Chương trình bắt gói tin được chạy bằng lệnh:

```powershell
& "..\..\.venv\Scripts\python.exe" ".\netcapture\network_capture.py"
```

Trong lúc chương trình đang lắng nghe, em truy cập địa chỉ `http://127.0.0.1:8080/` để tạo kết nối TCP.

Kết quả thu được có các cờ TCP `S`, `SA` và `A`, tương ứng với SYN, SYN-ACK và ACK. Đây là ba bước trong quá trình thiết lập kết nối TCP.

Ngoài ra, chương trình còn ghi nhận các gói có cờ `PA` khi trao đổi dữ liệu và `FA` khi đóng kết nối.

Qua bài thực hành, em hiểu rõ hơn cách một kết nối TCP được thiết lập và trao đổi dữ liệu giữa trình duyệt với Web Server.

### 4.4. Bài 04: Kiểm tra trạng thái cổng mạng

Ở bài này, em viết chương trình sử dụng socket để kiểm tra khả năng kết nối đến các cổng TCP trên máy cục bộ.

Chương trình được chạy bằng lệnh:

```powershell
& "..\..\.venv\Scripts\python.exe" ".\portscanner\port_scanner.py"
```

Khi Web Server đang hoạt động, kết quả kiểm tra cho thấy cổng 8080 ở trạng thái `OPEN`, trong khi các cổng 80 và 443 trả về `CLOSED (refused)`.

Sau khi dừng Web Server bằng tổ hợp phím `Ctrl + C`, em chạy lại chương trình và nhận được trạng thái `CLOSED (refused)` đối với cổng 8080.

Trạng thái OPEN cho biết chương trình có thể thiết lập kết nối TCP đến cổng đích. CLOSED cho biết kết nối bị từ chối, thường do không có dịch vụ đang lắng nghe. UNKNOWN được sử dụng khi chưa thể xác định trạng thái cổng, chẳng hạn kết nối bị timeout hoặc gặp lỗi mạng.

Kết quả cho thấy trạng thái cổng 8080 thay đổi phù hợp với việc bật và tắt Web Server.

### 4.5. Bài 05: Bắt và phân tích gói tin ICMP

Ở bài thực hành này, em sử dụng Scapy để quan sát các gói ICMP Echo Request và Echo Reply khi thực hiện lệnh ping đến gateway.

Chương trình bắt gói tin được chạy bằng lệnh:

```powershell
& "..\..\.venv\Scripts\python.exe" ".\icmp\icmp_listen.py"
```

Trong một Terminal khác, em thực hiện:

```powershell
ping -4 192.168.100.1 -n 4
```

Kết quả cho thấy máy tính có địa chỉ `192.168.100.71` gửi các gói Echo Request với ICMP Type 8 đến gateway `192.168.100.1`. Gateway phản hồi bằng các gói Echo Reply với ICMP Type 0.

Các gói tin được lưu vào tệp `icmp_original.pcap` để phục vụ việc phân tích.

Tiếp theo, em thực hiện chỉnh sửa payload của một gói ICMP trên bản sao offline bằng chương trình:

```powershell
& "..\..\.venv\Scripts\python.exe" ".\icmp\icmp_change.py"
```

Trong kết quả thực nghiệm, gói ICMP Echo Request ban đầu có ID bằng 1, Sequence bằng 9, độ dài IP là 60 byte và checksum ICMP là `0x4d52`.

Sau khi thay đổi payload thành `LAB6_MODIFIED_OFFLINE`, độ dài IP của gói là 49 byte và checksum ICMP thay đổi thành `0xc020`.

Gói tin chỉnh sửa được lưu trong tệp `icmp_modified_offline.pcap`. Việc chỉnh sửa chỉ thực hiện trên bản sao và không gửi gói tin đã thay đổi lên mạng.

Qua bài thực hành, em nhận thấy việc thay đổi dữ liệu bên trong gói tin có thể làm thay đổi độ dài và giá trị checksum.

### 4.6. Bài 06: Giám sát tài nguyên hệ thống

Ở bài cuối cùng, em sử dụng thư viện psutil để thu thập các thông số hoạt động của máy tính.

Các thông số được theo dõi gồm mức sử dụng CPU, RAM, ổ đĩa, số byte dữ liệu gửi và nhận qua mạng, cùng số lượng tiến trình đang hoạt động.

Chương trình được chạy bằng lệnh:

```powershell
& "..\..\.venv\Scripts\python.exe" ".\monitor\monitor.py"
```

Dữ liệu giám sát được ghi vào tệp `monitor/system_monitor.log`. Trong quá trình thực nghiệm, em đã thu thập được nhiều mẫu dữ liệu tại những thời điểm khác nhau.

Ngoài phần ghi log, em thực hiện tạo thông báo giám sát ở chế độ Local/Offline bằng chương trình:

```powershell
& "..\..\.venv\Scripts\python.exe" ".\monitor\monitor-bot-offline.py"
```

Em đã chạy chương trình ba lần và ghi nhận ba thông báo với các giá trị CPU lần lượt là 9.9%, 35.3% và 7.8%. Mức sử dụng RAM tương ứng là 82.3%, 82.3% và 81.9%. Dung lượng sử dụng ổ C trong cả ba lần là 93.9%.

Các thông báo được hiển thị trực tiếp trên Terminal. Trong phạm vi thực nghiệm này, em sử dụng chế độ Local/Offline và chưa thực hiện gửi thông báo Telegram thật.

Qua bài thực hành, em biết cách sử dụng Python để theo dõi tài nguyên máy tính và tạo nội dung cảnh báo dựa trên những thông số thu thập được.

## 5. Kết quả đạt được

Sau khi hoàn thành các bài thực hành, em đã xây dựng và kiểm tra được Web Server Python, quan sát các phản hồi HTTP 200 và 404, truy vấn địa chỉ MAC của gateway bằng ARP và đối chiếu với bảng ARP của Windows.

Em cũng đã bắt được các gói TCP thể hiện quá trình bắt tay ba bước, kiểm tra sự thay đổi trạng thái cổng 8080 khi bật và tắt Web Server, đồng thời thu thập và phân tích các gói ICMP.

Đối với phần giám sát hệ thống, chương trình đã ghi nhận được các thông số CPU, RAM, ổ đĩa, mạng và tiến trình. Phần thông báo được kiểm tra ở chế độ Local/Offline.

Các kết quả thực nghiệm được trình bày trong báo cáo Lab 6 kèm hình ảnh minh chứng.

## 6. Một số vấn đề gặp phải

Trong quá trình thực hiện, em gặp khó khăn khi sử dụng đường dẫn tương đối đến Python trong môi trường ảo. Nguyên nhân là Terminal được mở tại các thư mục khác nhau, khiến chương trình không tìm thấy tệp thực thi. Sau khi xác định lại thư mục làm việc, em đã chạy được các chương trình.

Ở phần bắt gói ICMP, ban đầu chương trình chưa bắt được dữ liệu khi thử nghiệm trên giao diện loopback. Sau đó, em chuyển sang giao diện Wi-Fi đang hoạt động và thực hiện ping đến gateway. Kết quả đã ghi nhận được cả Echo Request và Echo Reply.

Khi kiểm tra Web Server, em cũng nhận thấy cần phân biệt giữa nội dung văn bản thuần và trang HTML. Ở mức xử lý văn bản, việc truy cập trang quản trị cần nhập trực tiếp đường dẫn `/admin`. Khi sử dụng HTML, em có thể tạo liên kết để chuyển giữa các trang.

Những vấn đề này giúp em hiểu rõ hơn vai trò của đường dẫn chương trình, giao diện mạng và cách xử lý yêu cầu HTTP trong quá trình thực hành.

## 7. Kết luận

Thông qua Lab 6, em đã có cơ hội thực hành những kiến thức cơ bản về giao thức HTTP, ARP, TCP và ICMP, đồng thời làm quen với việc sử dụng Python để quan sát hoạt động mạng và giám sát tài nguyên hệ thống.

Điều em rút ra sau bài thực hành là cần kiểm tra kết quả chương trình bằng dữ liệu thực tế, đối chiếu thông tin từ nhiều công cụ và ghi nhận đầy đủ minh chứng trước khi đưa ra nhận xét.

Các chương trình trong bài được xây dựng phục vụ mục đích học tập và thực nghiệm trong môi trường cá nhân.
