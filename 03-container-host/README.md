# 03 — Container Escape và nâng quyền trên Ubuntu Server

## 3.1. Thực thi mã bên trong container

Sau khi khai thác thành công lỗ hổng Remote Code Execution (RCE) tại ứng dụng web, tôi có khả năng thực thi lệnh dưới tài khoản đang vận hành ứng dụng bên trong container Docker.

Trong quá trình kiểm tra, tôi phát hiện chương trình `find` được cấu hình cho phép thực thi thông qua `sudo` mà không cần xác thực. Cấu hình này tạo điều kiện nâng quyền lên root trong phạm vi container.

![Bằng chứng thực thi lệnh bên trong container](images/container-rce.png)

## 3.2. Kiểm tra quyền và môi trường thực thi

Sau khi đạt được quyền root, tôi tiếp tục xác định phạm vi kiểm soát thực tế. Kết quả cho thấy quyền root hiện tại chỉ thuộc môi trường container, chưa đồng nghĩa với quyền root trên Ubuntu Server host.

![Bằng chứng kiểm tra quyền trong container](images/container-privilege-check.png)

## 3.3. Phát hiện cấu hình Docker không an toàn

Tiếp tục kiểm tra môi trường thực thi, tôi xác định ứng dụng đang hoạt động bên trong Docker.

Từ phát hiện này, tôi chuyển sang đánh giá cấu hình bảo mật của container, tập trung vào quyền được cấp khi khởi chạy và những tài nguyên của máy chủ host được chia sẻ với container.

Kết quả kiểm tra cho thấy:

- Container khả năng được chạy với chế độ `--privileged`, cấp quyền truy cập thiết bị và tài nguyên hệ thống rộng hơn container thông thường.
- Thiết bị lưu trữ của Ubuntu Server host được ánh xạ vào container thông qua cơ chế mount.
- Sự kết hợp giữa quyền đặc biệt và tài nguyên host được chia sẻ làm suy yếu ranh giới cô lập giữa container và máy chủ.

![Bằng chứng cấu hình Docker](images/docker-configuration.png)

## 3.4. Thoát khỏi docker và xác minh quyền trên host

Cấu hình container thiếu an toàn đã cho phép vượt khỏi phạm vi cô lập thông thường và đạt được quyền root trên Ubuntu Server host.
Như vậy, phạm vi ảnh hưởng của lỗ hổng ban đầu không còn giới hạn ở ứng dụng web hoặc container mà đã mở rộng đến máy chủ vật lý/ảo bên dưới.
Sau đó cùng đi vào khai thác 

### Bước 1: Vì là máy ảo server nên phải Cài đặt công cụ quản lý ổ đĩa, chạy \`\`\`apt update && apt install -y lvm2\`\`\` để cài đặt công cụ đọc định dạng phân vùng LVM của máy chủ

### Bước 2: Kích hoạt và tạo liên kết thiết bị ảo: Chạy vgchange -ay để mở khóa các phân vùng LVM, sau đó dùng \`\`\`dmsetup mknodes\`\`\` để tạo các tệp thiết bị tương ứng trong thư mục /dev/mapper/.

![Bước 2](images/b2.png)

### Bước 3: Gắn kết (Mount) ổ đĩa máy chủ vào container, tạo thư mục điểm gắn bằng \`\`\`mkdir -p /mnt/host_disk\`\`\`, sau đó ánh xạ phân vùng hệ điều hành máy thật vào đó qua lệnh \`\`\`mount /dev/mapper/ubuntu--vg-ubuntu--lv /mnt/host_disk\`\`\`.

### Bước 4: Chiếm quyền Root máy chủ, thực thi chroot /mnt/host_disk /bin/bash để chuyển thư mục gốc sang ổ đĩa máy thật.

![Bước 3,4](images/b34.png)