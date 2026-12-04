# Enterprise Attack Path Simulation

> **Phạm vi:** Báo cáo bài thực hành trong môi trường lab do người viết quản lý. Nội dung mô tả kết quả ở mức tổng quan, không chứa payload khai thác, lệnh truy cập, mật khẩu, hash hoặc thông tin xác thực. Chỉ thực hiện kiểm thử trên hệ thống được phép.

## Giới thiệu

Lab mô phỏng đường tấn công từ ứng dụng web trong DMZ, qua máy chủ Ubuntu chạy Docker, rồi đến mạng nội bộ Windows/Active Directory. Báo cáo được chia theo thư mục để bạn dễ bổ sung ảnh setup, sơ đồ mạng, ảnh chụp màn hình và bằng chứng đã khử nhạy cảm.

## Nội dung

1. [Setup và sơ đồ mạng](01-lab-setup/README.md)
2. [Khám phá web và phát hiện lỗi](02-web-discovery/README.md)
3. [Container và máy chủ Ubuntu](03-container-host/README.md)
4. [Mạng nội bộ và Active Directory](04-internal-ad/README.md)
5. [Tác động và khắc phục](05-impact-remediation/README.md)

## Sơ đồ tổng quát

```text
WAN (bridge) -> OPNsense
OPNsense -> LAN (192.168.10.0/24) -> Windows servers and workstations
OPNsense -> DMZ (192.168.20.0/24) -> Ubuntu Server with Docker
```
## Tóm tắt chuỗi khai thác

Phát hiện ứng dụng và lỗi xử lý ảnh → thực thi lên root trong container → thoát khỏi container ra webserver thật → kết nối từ DMZ vào LAN → phát hiện điểm yếu danh tính và quyền trong Active Directory → truy cập máy Windows trong phạm vi lab.
