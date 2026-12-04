# 04 — Mạng nội bộ và Active Directory

## Từ DMZ đến LAN

Trên host, quy tắc tường lửa cho phép SSH từ vị trí không dự kiến. Kết hợp với quyền quản trị host, cấu hình này tạo điều kiện quan sát các kết nối mạng nội bộ.

Khảo sát trong phạm vi lab phát hiện dịch vụ chia sẻ tệp và các điểm liên quan đến Active Directory. Một tài khoản miền có thông tin xác thực yếu hoặc bị lộ được tìm thấy.

## Phân tích quyền miền

Phân tích quan hệ quyền cho thấy một tài khoản có đặc quyền cao và có dịch vụ gắn với tài khoản đó. Việc kiểm tra thông tin xác thực ngoại tuyến cho thấy bí mật của tài khoản không đủ mạnh. Quyền miền thu được sau đó cho phép truy cập từ xa vào một máy Windows trong lab.

![Bằng chứng phân tích mạng và AD](images/internal-ad-evidence.png)

## Bằng chứng bổ sung

- Ảnh cấu hình firewall đã ẩn thông tin không cần thiết:
- Sơ đồ luồng kết nối DMZ–LAN:
- Ảnh kết quả phân tích quan hệ quyền đã ẩn danh:
- Ảnh xác minh truy cập máy Windows đã che username và dữ liệu xác thực:

> Không đưa mật khẩu, hash, vé xác thực, dữ liệu cá nhân hoặc lệnh khai thác vào repo.
