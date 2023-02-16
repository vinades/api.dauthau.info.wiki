## Lưu ý: Bài viết hướng dẫn sử dụng phương thức xác thực MD5.

* **Bước 1**: Truy cập [https://identity.getpostman.com/login](https://identity.getpostman.com/login) để đăng ký tài khoản.

* **Bước 2**: Sau khi đăng nhập, bấm vào **Create New** tại ô **Start with something new**

* **Bước 3**: Chọn **HTTP Request** để khởi tạo phương thức

![Untitled](https://user-images.githubusercontent.com/65168430/219310352-697b9201-543e-499f-852a-379c8a04e9fb.png)

* **Bước 4**: Nhập 1 số thông số cần thiết:

![image](https://user-images.githubusercontent.com/65168430/219311183-2bb4324d-362e-48fc-b31c-c885c8229f31.png)

     - Tại ô đầu tiên: Chuyển **GET** -> **POST** và nhập đường dẫn http://tonnc.demo.nukeviet.vn/api.php vào ô bên cạnh
     - Tại ô thứ hai: Chọn tab **Pre-request Script** và nhập đoạn code sau
     
```
const moment = require('moment');
var today = parseInt(moment().toDate().getTime()/1000);
var hashsecret = CryptoJS.MD5("l41XE7wK91yXXCH6Ti6HH3VDu7705Akv_"+today.toString()).toString();
pm.globals.set("today", today)
pm.globals.set("hashsecret", hashsecret)
```

> Lưu ý: `l41XE7wK91yXXCH6Ti6HH3VDu7705Akv` chính là mã bí mật của API

* **Bước 5**: Chuyển sang tab **Body**, chọn ô **x-www-form-urlencoded** và điền các thông tin như bên dưới

![image](https://user-images.githubusercontent.com/65168430/219316480-f2e7bb8a-e474-4735-ae30-89ea604a43c2.png)

     - apikey: Điền khoá truy cập API
     - timestamp: Thời gian hiện tại (Giá trị này giữ nguyên)
     - action: Tên API, ở đây là API có tên là TestAPI
     - language: Ngôn ngữ, mặc định là vi
     - module: Để rỗng
     - hashsecret: Mã hoá Mã bí mật của API (Giá trị này giữ nguyên)

    

* **Bước 6**: Sau khi thiết lập thành công, click vào nút Send để tiến hành chạy thử. Xem kết quả tại ô bên dưới. Kết quả như bên dưới là đã gọi thành công.

![image](https://user-images.githubusercontent.com/65168430/219319737-cce6a658-e8b2-4903-bbae-4580c3cb512a.png)


### Các dữ liệu dùng trong quá trình test:
* Đường dẫn: [http://tonnc.demo.nukeviet.vn/api.php](http://tonnc.demo.nukeviet.vn/api.php)
* Khoá truy cập: i7aD93K1nE3V2yxcwG956z2g9932fWyU
* Mã bí mật: l41XE7wK91yXXCH6Ti6HH3VDu7705Akv
