# 02 — Khám phá Web và phát hiện lỗ hổng

## 2.1. Đăng ký tài khoản và đăng nhập

Trong quá trình khảo sát ứng dụng Web, tôi truy cập chức năng đăng ký để tạo một tài khoản người dùng thử nghiệm. Sau khi đăng ký thành công, tôi sử dụng tài khoản vừa tạo để đăng nhập vào hệ thống.

![Đăng ký tài khoản](images/web-register.png)

## 2.2. Khám phá thông tin tài khoản qua chức năng Chat

Sau khi đăng nhập, tôi tiếp tục kiểm tra các chức năng bên trong ứng dụng, trong đó có chức năng Chat. Qua giao diện Chat, tôi nhận thấy thông tin tài khoản người dùng được hiển thị trong ứng dụng.

Từ những thông tin hiển thị này, tôi nhận diện được tên tài khoản quản trị (Admin) đang tồn tại trong hệ thống. 

![Thông tin tài khoản hiển thị trong Chat](images/chat-user-info.png)

## 2.3. Kiểm thử cơ chế xác thực tài khoản quản trị

Sau khi xác định được tên tài khoản quản trị từ thông tin hiển thị trong chức năng Chat, tôi tiến hành đánh giá mức độ an toàn của cơ chế xác thực.

Kết quả kiểm thử trong môi trường Lab cho thấy tài khoản có chính sách mật khẩu chưa đủ mạnh, và bruteforce được bằng cách sử dụng công cụ hydra

![Bằng chứng kiểm thử xác thực](images/admin-auth-test.png)

## 2.4. Khám phá chức năng Upload Avatar

Sau khi đăng nhập thành công, tôi tiếp tục kiểm tra các chức năng của ứng dụng. Trong đó, chức năng cập nhật ảnh đại diện (Upload Avatar) được lựa chọn để đánh giá cách ứng dụng tiếp nhận và xử lý tệp tải lên.

Tôi thử tải lên một tệp PNG không hợp lệ. Ứng dụng trả về thông báo lỗi liên quan đến quá trình xử lý hình ảnh:

\`\`\`text
filename='fake.png'
stderr="convert: improper image header
'/app/frontend/static/uploads/avatars/fake.png'
@ error/png.c/ReadPNGImage/3943.

convert: no images defined
'/app/frontend/static/uploads/avatars/1_avatar_335fb8fa.png'
@ error/deprecate.c/ConvertImageCommand/3371."
\`\`\`

![Lỗi xử lý ảnh đại diện](images/web-image-error.png)

## 2.5. Phân tích dấu hiệu bất thường

Từ thông báo lỗi, tôi nhận thấy:

- Ứng dụng sử dụng công cụ `convert` thuộc ImageMagick để xử lý hình ảnh.
- Thông báo chứa đường dẫn tệp đầu vào và tệp đầu ra trên máy chủ.
- Quá trình xử lý ảnh được thực hiện ở phía máy chủ.
- Tên tệp do người dùng cung cấp xuất hiện trong thông tin liên quan đến quá trình xử lý.

Các dấu hiệu trên cho thấy chức năng Upload Avatar gọi một tiến trình xử lý ảnh ở phía máy chủ. Tôi đặt giả thuyết rằng dữ liệu đầu vào, đặc biệt là tên tệp, có thể chưa được kiểm soát an toàn trước khi được sử dụng trong quá trình gọi lệnh.

## 2.6. Kiểm thử Command Injection

Sau khi thử nghiệm nhiều phương án khác nhau liên quan đến chức năng tải lên và xử lý ảnh nhưng chưa tìm được hướng khai thác phù hợp, tôi bắt đầu chú ý đến cách ứng dụng truyền tên tệp đầu vào cho công cụ ImageMagick. Từ đó, tôi đặt ra giả thuyết rằng nếu dữ liệu tên tệp không được kiểm soát chặt chẽ, nó có thể ảnh hưởng đến câu lệnh được thực thi trên máy chủ. Tôi quyết định kiểm tra khả năng tồn tại lỗ hổng Command Injection, xây dựng một script thử nghiệm và kết quả có RCE.
 
![Bằng chứng kiểm thử Command Injection](images/avatar-cmdi.png)
