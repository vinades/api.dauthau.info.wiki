1. Truy cập https://api.dauthau.asia/api/?type=private bằng tài khoản vừa đăng ký quyền sử dụng API
2. Chọn role API cần lấy lại mã xác thực và bấm vào nút Tạo xác thực.
![image](https://user-images.githubusercontent.com/65168430/218692703-b3589e5b-a2db-4440-901c-53c191a9e793.png)


====== Hướng dẫn test API Nukeviet với Postman ======
  * B1 Truy cập https://web.postman.co/ đăng ký tài khoản
  * B2 Chọn **Create New** tại **Get started with Postman** để khởi tạo dự án mới
  * B3 Chọn **HTTP Request**
![1](https://user-images.githubusercontent.com/65168430/218692466-8ab97707-d424-4e4d-b17d-8121ffdbd82d.png)
  * B4 Chọn tab **Pre-request Script**
![2](https://user-images.githubusercontent.com/65168430/218692541-2540347c-c929-4004-a273-b7b78976eee4.png)
  - Tại mục 1 chọn **POST**
  - Mục 2 điền link web tương ứng (Lưu ý: Postman không chạy được link local)
  - Mục 3 giữ nguyên (Lưu ý: Phần tô vàng thay bằng Mã bí mật)
  - Code mục 3:
<code mysql>
const moment = require('moment');
var timestamp = parseInt(moment().toDate().getTime()/1000);
var hashsecret = CryptoJS.MD5("l41XE7wK91yXXCH6Ti6HH3VDu7705Akv_"+timestamp.toString()).toString();
pm.globals.set("timestamp", timestamp)
pm.globals.set("hashsecret", hashsecret)
</code>

  * B5 Chọn tab **Body** để điền các dữ liệu đầu vào: 
  - Nhập các dữ liệu như mô tả
  - Sau đó bấm **Send** để tiến hành gửi request
![3](https://user-images.githubusercontent.com/65168430/218692572-889073ca-e426-4804-b6e0-6550bd9ac6dc.png)

*, Kết quả trả về tương ứng như khi gọi bằng Nukeviet bình thường

![4](https://user-images.githubusercontent.com/65168430/218692613-7050e724-ee8f-4957-bdbe-af0dc7d78ef3.png)

