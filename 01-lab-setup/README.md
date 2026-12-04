# 01. Setup và sơ đồ mạng

## Mạng

Lab có ba mạng. OPNsense có ba card mạng:

- **WAN:**  bridge
- **LAN:** `192.168.10.0/24`.
- **DMZ:** `192.168.20.0/24`.

![Sơ đồ mạng lab](images/network-topology.png)

## Máy ảo

### Parrot OS (Attacker Machine)

- **Địa chỉ IP:** `192.168.1.13/24`
- **Vai trò:** Máy được sử dụng làm máy tấn công (Attacker Machine), phục vụ quá trình kiểm thử an ninh mạng đối với hệ thống Lab.
- **Cấu hình:**
  - Sử dụng Parrot OS làm môi trường thực hiện các hoạt động trinh sát, quét dịch vụ và đánh giá lỗ hổng bảo mật.
  - Cấu hình bổ sung ánh xạ tên miền trong file `/etc/hosts` để truy cập các ứng dụng web trong môi trường Lab.
  - Các tên miền được cấu hình:
    - `192.168.1.22 englishsoeasy.com`
    - `192.168.1.22 chat.englishsoeasy.com`

![Cấu hình Parrot](images/parrot.png)

### OPNsense Firewall

- **Địa chỉ IP WAN:** `192.168.1.22/24`
- **Vai trò:** Thiết bị tường lửa trung tâm, chịu trách nhiệm quản lý và kiểm soát lưu lượng mạng giữa các vùng WAN, LAN và DMZ.
- **Chức năng:**
  - Phân chia hệ thống thành các vùng mạng riêng biệt WAN, LAN và DMZ.
  - Kiểm soát lưu lượng truy cập giữa các vùng mạng thông qua Firewall Rules.
  - Cấu hình NAT để hỗ trợ chuyển tiếp và xử lý lưu lượng mạng theo yêu cầu.
  - Áp dụng các quy tắc cho phép hoặc từ chối kết nối nhằm hạn chế truy cập trái phép giữa các vùng mạng.

![Cấu hình OPNsense](images/firewall.png)

**Cấu hình Firewall Rules trên WAN:**

![Rule WAN](images/rule-wan.png)

**Cấu hình Firewall Rules trên DMZ (OPT1):**

![Rule OPT1](images/rule-opt.png)

### Ubuntu Server (Web Server)

- **Địa chỉ IP:** `192.168.20.100/24`
- **Vai trò:** Máy chủ Web được triển khai trong vùng DMZ, chịu trách nhiệm vận hành các ứng dụng web phục vụ quá trình kiểm thử.
- **Cấu hình và chức năng:**
  - Sử dụng Ubuntu Server làm hệ điều hành máy chủ.
  - Triển khai Docker để đóng gói và vận hành các ứng dụng web trong môi trường container.
  - Vận hành hai ứng dụng web thông qua hai cổng dịch vụ `5000` và `5001`.
  - Sử dụng Nginx làm Reverse Proxy để tiếp nhận và điều hướng yêu cầu đến các ứng dụng tương ứng.
  - Cấu hình tên miền `englishsoeasy.com` và `chat.englishsoeasy.com` để phục vụ truy cập các ứng dụng web.

![WEB 1](images/web1.png)
![WEB 2](images/web2.png)

### Windows Server (Domain Controller – DC)

- **Địa chỉ IP:** `192.168.10.10/24`
- **Vai trò:** Máy chủ điều khiển miền (Domain Controller), quản lý miền `englishtolearn.local` thông qua dịch vụ Active Directory Domain Services (AD DS).
- **Chức năng:**
  - Quản lý cấu trúc OU, tài khoản người dùng (User) và nhóm bảo mật (Security Group).
  - Cung cấp dịch vụ xác thực tập trung cho các máy tính tham gia Domain.
  - Quản lý danh tính và quyền truy cập của người dùng trong hệ thống.
  - Cung cấp dịch vụ DNS phục vụ phân giải tên miền nội bộ.

![AD 1](images/AD1.png)
![AD 2](images/AD2.png)

### Windows Server (File Server)

- **Địa chỉ IP:** `192.168.10.20/24`
- **Vai trò:** Máy chủ lưu trữ và quản lý dữ liệu tập trung, cung cấp tài nguyên chia sẻ cho các bộ phận thông qua giao thức SMB.
- **Chức năng:**
  - Tạo các thư mục chia sẻ gồm `Accounting`, `Employees`, `IT`, `Management` và `Public`.
  - Phân quyền truy cập dựa trên các nhóm bảo mật trong Active Directory.
  - Kết hợp Share Permissions và NTFS Permissions để kiểm soát quyền truy cập dữ liệu.
  - Quản lý quyền đọc, ghi và chỉnh sửa tài liệu theo từng bộ phận.
  - Tích hợp với Domain Controller để xác thực người dùng thuộc miền `englishtolearn.local`.

![FS 1](images/FS1.png)
![FS 2](images/FS2.png)

### Windows Client (PC1 - Employee)

- **Địa chỉ IP:** `192.168.10.100/24`
- **Default Gateway:** `192.168.10.1` (OPNsense - LAN)
- **DNS Server:** `192.168.10.10` (Domain Controller)
- **Vai trò:** Máy trạm của nhân viên, sử dụng để truy cập tài nguyên nội bộ và các dịch vụ được cấp quyền.
- **Cấu hình:**
  - Tham gia miền `englishtolearn.local`.
  - Sử dụng DNS nội bộ để phân giải tên miền và xác thực thông qua Active Directory.
  - Truy cập File Server theo quyền được cấp cho nhóm `GG_Employees`.

### Windows Client (PC2 - IT)

- **Địa chỉ IP:** `192.168.10.110/24`
- **Default Gateway:** `192.168.10.1` (OPNsense - LAN)
- **DNS Server:** `192.168.10.10` (Domain Controller)
- **Vai trò:** Máy trạm thuộc bộ phận IT, phục vụ các hoạt động quản trị và hỗ trợ kỹ thuật trong hệ thống.
- **Cấu hình:**
  - Tham gia miền `englishtolearn.local`.
  - Sử dụng DNS nội bộ và dịch vụ xác thực Active Directory.
  - Truy cập tài nguyên File Server theo quyền được cấp cho nhóm `GG_IT_Dev`.

### Windows Client (PC3 - Management)

- **Địa chỉ IP:** `192.168.10.120/24`
- **Default Gateway:** `192.168.10.1` (OPNsense - LAN)
- **DNS Server:** `192.168.10.10` (Domain Controller)
- **Vai trò:** Máy trạm thuộc bộ phận quản lý, phục vụ công việc quản lý và truy cập các tài nguyên nội bộ.
- **Cấu hình:**
  - Tham gia miền `englishtolearn.local`.
  - Sử dụng DNS nội bộ và dịch vụ xác thực Active Directory.
  - Truy cập tài nguyên File Server theo quyền được cấp cho nhóm `GG_Management`.




