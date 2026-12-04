# 05 — Tác động và khắc phục

## Chuỗi sự kiện tổng quan

1. Khám phá tên miền và ứng dụng liên quan.
2. Phát hiện vấn đề trong luồng xử lý ảnh đại diện.
3. Thực thi mã trong container.
4. Cấu hình quyền trong container cho phép nâng quyền bên trong container.
5. Thiết bị lưu trữ host bị phơi bày, dẫn đến ảnh hưởng trên Ubuntu host.
6. Quy tắc SSH/firewall tạo đường từ DMZ đến LAN.
7. Điểm yếu về thông tin xác thực và quyền Active Directory dẫn đến mở rộng quyền.
8. Truy cập máy Windows trong phạm vi lab.

## Tác động

- Thực thi mã từ xa trong ngữ cảnh ứng dụng web.
- Chiếm quyền root trên máy chủ Ubuntu host do ranh giới container không được bảo vệ đúng cách.
- Tạo đường truy cập từ DMZ vào mạng LAN.
- Lộ hoặc suy đoán được thông tin xác thực miền yếu.
- Mở rộng quyền trong Active Directory và truy cập các máy Windows.

## Nguyên nhân chính

- Đầu vào tên tệp không được truyền an toàn đến tiến trình xử lý ảnh.
- Container có quyền hoặc khả năng nhìn thấy thiết bị lưu trữ host không cần thiết.
- Quyền `sudo` trong container được cấp quá rộng.
- Quy tắc firewall cho phép luồng SSH ngoài dự kiến giữa các phân đoạn.
- Thông tin xác thực miền yếu hoặc bị tái sử dụng.
- Tài khoản dịch vụ và quyền Active Directory chưa theo nguyên tắc đặc quyền tối thiểu.
- Giám sát và phân đoạn mạng chưa đủ để ngăn máy DMZ tiếp cận tài nguyên nội bộ.

## Khuyến nghị

### Ứng dụng web

- Không ghép dữ liệu người dùng vào chuỗi lệnh shell; dùng API/thư viện hoặc truyền đối số an toàn.
- Tạo tên tệp phía máy chủ, kiểm tra nội dung tệp thay vì tin phần mở rộng.
- Giới hạn định dạng/kích thước; không trả lỗi nội bộ chi tiết cho người dùng.
- Chạy ứng dụng bằng tài khoản không đặc quyền; cập nhật thư viện và công cụ xử lý ảnh.

### Docker và Ubuntu host

- Không đưa thiết bị block, socket quản trị hoặc thư mục nhạy cảm của host vào container nếu không cần thiết.
- Chạy container không phải root; giới hạn capability và quyền truy cập thiết bị.
- Loại bỏ quyền `sudo` không cần thiết; rà soát cấu hình `sudoers`.
- Dùng filesystem chỉ đọc khi phù hợp; bật các cơ chế cô lập như seccomp/AppArmor.
- Cập nhật Docker/Kernel và theo dõi truy cập thiết bị bất thường.

### Mạng và Active Directory

- Mặc định từ chối luồng giữa WAN, DMZ và LAN; chỉ mở đúng luồng cần thiết.
- Không cho phép SSH quản trị từ DMZ; dùng jump host hoặc mạng quản trị riêng.
- Rà soát định kỳ quy tắc firewall và đường đi giữa các subnet.
- Dùng mật khẩu dài, duy nhất; bật MFA cho truy cập quản trị.
- Rà soát nhóm đặc quyền, ACL, tài khoản dịch vụ và SPN; gỡ quyền không cần thiết.
- Ưu tiên managed service account/gMSA; giám sát đăng nhập và truy cập bất thường.

## Xác minh sau khắc phục

- [ ] Lỗi xử lý đầu vào đã được sửa và kiểm thử lại.
- [ ] Container không còn nhìn thấy thiết bị/tài nguyên host không cần thiết.
- [ ] Quyền trong container và host đã được rà soát.
- [ ] Firewall chặn các luồng không được phép giữa DMZ và LAN.
- [ ] Tài khoản, quyền và cấu hình dịch vụ miền đã được rà soát.
- [ ] Ảnh/log chứng minh khắc phục đã được làm sạch trước khi công bố.

![Bằng chứng xác minh khắc phục](images/remediation-verification.png)
