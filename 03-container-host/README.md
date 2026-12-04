# 03 — Container và máy chủ Ubuntu

## Kết quả

Lỗi ứng dụng dẫn đến thực thi mã dưới tài khoản của ứng dụng bên trong container Docker. Cấu hình quyền trong container cho thấy chương trình `find` được phép chạy qua `sudo` mà không cần xác thực, dẫn đến nâng quyền lên root **bên trong container**.

Quyền root trong container không đồng nghĩa với quyền root trên host. Trong lab, thiết bị lưu trữ của host bị phơi bày qua ranh giới container. Cấu hình này cho phép vượt ranh giới cô lập và giành quyền root trên Ubuntu Server host.

![Bằng chứng container và host](images/container-host-evidence.png)

## Bằng chứng bổ sung

- Ảnh xác nhận ngữ cảnh container:
- Ảnh cấu hình quyền đã khử nhạy cảm:
- Ảnh minh họa thiết bị host bị phơi bày (không kèm hướng dẫn khai thác):
- Bằng chứng xác minh quyền trên host:

> Chỉ đăng ảnh/log thuộc lab; che thông tin nhạy cảm và không đưa lệnh khai thác vào repo công khai.
