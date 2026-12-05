# Enterprise Attack Path Simulation

## ▶ Video demo

[![Xem video demo trên YouTube](https://img.youtube.com/vi/YOUTUBE_VIDEO_ID/maxresdefault.jpg)](https://www.youtube.com/watch?v=vJHFbG8A-Ho)

> **Phạm vi:** Báo cáo mô tả quá trình xây dựng và thực hiện kiểm thử trên môi trường Lab được cô lập, do người viết chủ động thiết lập và quản lý. Hệ thống được thiết kế nhằm mô phỏng kiến trúc và các tình huống tấn công gần với môi trường thực tế, qua đó tái hiện và đánh giá một chuỗi tấn công từ điểm xâm nhập ban đầu đến các hệ thống nội bộ. Toàn bộ hoạt động kiểm thử chỉ diễn ra trong phạm vi Lab, phục vụ mục đích học tập, nghiên cứu và đánh giá an ninh mạng.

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

Toàn bộ quá trình kiểm thử từ DMZ đến Active Directory được tổng hợp như sau:

1. Khai thác RCE trên ứng dụng web.
2. Nâng quyền từ tài khoản ứng dụng lên root trong container.
3. Khai thác cấu hình Docker không an toàn để đạt quyền root trên Ubuntu Server host.
4. Thiết lập tài khoản quản trị và kiểm tra khả năng kết nối mạng nội bộ.
5. Phát hiện các địa chỉ và dịch vụ thuộc mạng LAN.
6. Thiết lập SOCKS Proxy để khảo sát mạng nội bộ từ máy tấn công.
7. Kiểm tra SMB và phát hiện thông tin tài khoản bị lộ trong tài nguyên Accounting.
8. Sử dụng tài khoản IT để phân tích quan hệ quyền trong Active Directory.
9. Phát hiện rủi ro từ tài khoản dịch vụ có SPN và thông tin xác thực yếu.
10. Xác minh khả năng kiểm soát tài khoản đặc quyền và quyền quản trị Domain Controller.

## Tổng kết

Sau khi hoàn thành bài Lab, tôi nhận thấy mô hình vẫn chưa thể tái hiện hoàn toàn môi trường doanh nghiệp thực tế. Tuy nhiên, quá trình xây dựng và kiểm thử đã giúp tôi có cái nhìn rõ hơn về cách các lỗ hổng liên kết với nhau, hình thành một chuỗi tấn công và ảnh hưởng đến toàn bộ hệ thống. Đây cũng là cơ hội để tôi hiểu hơn về tư duy thực tế trong Pentest thay vì chỉ tập trung khai thác từng lỗ hổng riêng lẻ.