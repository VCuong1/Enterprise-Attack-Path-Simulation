# 02 — Khám phá web và phát hiện lỗi

## Khám phá

Quá trình khảo sát ban đầu phát hiện tên miền ứng dụng. Từ đó tìm thấy một tên miền khác có chức năng đăng ký và đăng nhập. Sau khi đăng nhập và kiểm tra các chức năng, chức năng xử lý ảnh đại diện báo lỗi khi nhận một tệp PNG không hợp lệ.

## Phát hiện

Thông báo lỗi cho thấy ứng dụng gọi công cụ xử lý ảnh trên máy chủ. Dữ liệu tên tệp không được xử lý an toàn, tạo nguy cơ chèn lệnh và thực thi mã trong ngữ cảnh tiến trình ứng dụng.

![Ảnh lỗi xử lý ảnh](images/web-image-error.png)

## Bằng chứng bổ sung

- Ảnh trang đăng ký/đăng nhập (ẩn tên miền nếu cần):
- Ảnh chức năng upload:
- Log lỗi đã làm sạch:
- Ghi chú kiểm thử đã khử nhạy cảm:

> Không đưa payload, cookie, token, thông tin đăng nhập hoặc dữ liệu cá nhân vào repo.
