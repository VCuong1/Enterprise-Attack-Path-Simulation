# 04 — Mạng nội bộ và Active Directory

## 4.1. Khảo sát kết nối mạng nội bộ từ Ubuntu Host

Sau khi đạt được quyền quản trị trên Ubuntu Server host, tôi tiếp tục kiểm tra các kết nối mạng hiện có nhằm xác định khả năng giao tiếp giữa máy chủ DMZ và hệ thống mạng nội bộ.

Trong quá trình kiểm tra, tôi tạo một tài khoản phục vụ quá trình quản trị và kiểm thử, được cấp quyền thực thi lệnh cần thiết và quyền sử dụng sudo. Đồng thời, SSH được sử dụng để thiết lập phiên quản trị từ máy kiểm thử đến Ubuntu Server.

Thông qua việc kiểm tra các kết nối mạng đang hoạt động, tôi phát hiện sự tồn tại của các địa chỉ thuộc mạng nội bộ. Điều này cho thấy máy chủ Ubuntu có khả năng giao tiếp với những thành phần nằm ngoài phân đoạn DMZ.

Mạng lan đang có địa chỉ 192.168.10.110, sau đó chúng ta có thể suy luận dò tất cả các máy lan tại 192.168.10.0/24.

![Bằng chứng kiểm tra kết nối mạng](images/internal-network-connections.png)

*Hình 4.1. Kết quả kiểm tra các kết nối mạng trên Ubuntu Server host.*

## 4.2. Thiết lập SOCKS Proxy và khảo sát mạng LAN

Do máy tấn công không kết nối trực tiếp đến mạng LAN, tôi sử dụng SSH Dynamic Port Forwarding để thiết lập SOCKS Proxy thông qua Ubuntu Server.
Cách tiếp cận này cho phép chuyển tiếp lưu lượng từ máy kiểm thử qua máy chủ đã kiểm soát, từ đó thực hiện các hoạt động khảo sát mạng nội bộ mà không cần mở trực tiếp phiên SSH tương tác liên tục.
Sau khi thiết lập proxy, tôi tiến hành khảo sát các máy chủ và dịch vụ đang hoạt động trong mạng LAN.

Kết quả cho thấy một số máy Windows đang cung cấp dịch vụ chia sẻ tệp SMB và các dịch vụ liên quan đến hạ tầng Active Directory.

![Bằng chứng thiết lập SOCKS Proxy](images/socks-proxy.png)

## 4.3. Kiểm tra dịch vụ SMB và phát hiện thông tin tài khoản

Sau khi xác định các máy chủ có dịch vụ SMB, tôi tiếp tục đánh giá cấu hình chia sẻ tệp và quyền truy cập của các tài nguyên được công bố trong mạng nội bộ.
Quá trình kiểm tra cho thấy một số tài nguyên thuộc bộ phận Accounting được cấu hình quyền truy cập chưa phù hợp. Nó được truy cập không cần mật khẩu, có thể đọc được và hiển thị ra dữ liệu, còn nhưng thư mục khác đều bị chặn
Từ dữ liệu thu thập được, tôi xác định được thông tin xác thực của một tài khoản thuộc nhóm IT. Đây là cơ sở để chuyển sang giai đoạn đánh giá quyền và quan hệ phân quyền trong Active Directory.

![Bằng chứng kiểm tra SMB](images/smb-enumeration.png)

## 4.4. Phân tích quyền trong Active Directory

Sau khi có quyền truy cập bằng tài khoản thuộc nhóm IT "TK:anh.tran, Mk:abc1234@it1, domain:englishtolearn.local", tôi tiếp tục kiểm tra Active Directory nhằm xác định phạm vi quyền của tài khoản và những quan hệ phân quyền có thể ảnh hưởng đến bảo mật toàn miền.

- Quyền ghi và thay đổi thuộc tính của các đối tượng trong miền.
- Quan hệ thành viên giữa các nhóm bảo mật và tài khoản người dùng.
- Các tài khoản thuộc nhóm Domain Admins.
- Những tài khoản dịch vụ có Service Principal Name (SPN).
- Mức độ an toàn của thông tin xác thực được sử dụng cho tài khoản dịch vụ.

Kết quả thấy có người tên Quân thuộc management và thuộc nhóm domain admins

![Bằng chứng phân tích quyền Active Directory](images/ad-permission-analysis.png)

![Bằng chứng kiểm tra nhóm Domain Admins](images/domain-admin-membership.png)

## 4.5. Đánh giá rủi ro từ tài khoản dịch vụ

Sau đó, tôi tiếp tục rà soát cấu hình SPN trong Active Directory nhằm xác định những tài khoản đang được gán Service Principal Name. Trong quá trình kiểm tra, tôi phát hiện tài khoản quan.nguyen có đăng ký SPN. Đây là một tài khoản đáng chú ý cần được đánh giá thêm, đặc biệt khi tài khoản này đang sở hữu quyền hạn cao trong miền. Có lẽ ngày trước người này là người chạy web sau khi công ty mở rộng đã không còn chạy nữa nhưng vẫn giữ spn

![Bằng chứng đánh giá tài khoản dịch vụ](images/service-account-analysis.png)

## 4.6. Khai thác SPN
Tôi tiến hành đánh giá độ mạnh mật khẩu của tài khoản này thông qua cơ chế xác thực Kerberos. Kết quả thu được cho thấy nhận định ban đầu là chính xác: mật khẩu của tài khoản có độ phức tạp thấp và có thể bị khôi phục bằng phương pháp dò mật khẩu ngoại tuyến. Mật khẩu chỉ đơn giản là Password123!

![Bằng chứng xác minh quyền quản trị miền](images/domain-admin-access.png)

![Crack Password](images/password.png)

## 4.7. Truy cập tài khoản, đọc thông tin nội bộ

Tôi có thể vào tài khoản quan trị của quân thuộc nhóm quản trị cao nhất và đọc những tài liệu quan trọng lưu trữ trong đó

![Truy cập](images/access.png)

![Tài liệu quan trọng](images/document.png)