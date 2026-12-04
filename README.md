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

## Thêm ảnh và bằng chứng

- Mỗi phần có thư mục `images/` riêng; đặt ảnh đúng thư mục rồi sửa đường dẫn ảnh trong file `README.md` tương ứng.
- Có thể thêm sơ đồ, ảnh cấu hình VM, ảnh log đã làm sạch và ảnh xác minh khắc phục.
- Trước khi đưa lên GitHub, che token, cookie, mật khẩu, hash, dữ liệu cá nhân và thông tin hạ tầng không muốn công khai.
- Không đưa payload, bí mật hoặc thông tin cho phép truy cập vào hệ thống.

## Đưa dự án lên GitHub

### Cách dùng PowerShell

1. Tạo một repository mới trên GitHub. Vì thư mục này đã có `README.md`, hãy tạo repository trống, không chọn tạo README, license hoặc `.gitignore` trên GitHub.
2. Mở PowerShell và chạy các lệnh sau:

```powershell
cd "C:\Writeup\Enterprise Attack Path Simulation"
git init
git add .
git commit -m "Add lab write-up"
git branch -M main
git remote add origin https://github.com/TEN-GITHUB/TEN-REPOSITORY.git
git push -u origin main
```

3. Thay `TEN-GITHUB` và `TEN-REPOSITORY` bằng tên tài khoản và repository GitHub của bạn.
4. Nếu Git yêu cầu đăng nhập, hoàn tất xác thực qua cửa sổ trình duyệt hoặc Git Credential Manager. Không dán mật khẩu, token, hash hoặc thông tin xác thực vào file dự án.
5. Mở trang repository trên GitHub và kiểm tra `README.md`, các thư mục con và ảnh.

Nếu lệnh `git` chưa được nhận diện, hãy cài Git for Windows rồi mở lại PowerShell. Nếu bạn đã tạo repository GitHub kèm README hoặc đã cấu hình `origin`, đừng chạy nguyên các lệnh khởi tạo ở trên; hãy đồng bộ repository trước để tránh xung đột.

## Tóm tắt chuỗi sự kiện

Phát hiện ứng dụng và lỗi xử lý ảnh → thực thi mã trong container → cấu hình container/storage làm ảnh hưởng đến host → kết nối từ DMZ vào LAN → phát hiện điểm yếu danh tính và quyền trong Active Directory → truy cập máy Windows trong phạm vi lab.
