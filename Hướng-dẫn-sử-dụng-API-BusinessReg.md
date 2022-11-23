### Tác dụng

Kiểm tra xem MST doanh nghiệp có trên hệ thống dauthau.info chưa

#### Tham số có thể truyền vào:

```
$request = [
    'apikey' => '...', // Khóa được cung cấp
    'timestamp' => '...', // Thời gian resquest sai lệch với giờ máy chủ không quá 5 giây
    'hashsecret' => '...', // Mã bí mật mỗi lần resquest = password_hash($apisecret . '_' . $timestamp, PASSWORD_DEFAULT);
    'action' => 'BusinessReg', // Tên API được list bên dưới
    'module' => '',
    'language' => 'vi' // Bắt buộc nếu API của module trên site đa ngôn ngữ
    'mst' => '0102775207,1702039666,1702103054,0102774258,1023057014,8563247859,0110188266',
];
```

* `mst`: Chuỗi các MST của 1 hoặc nhiều doanh nghiệp, cách nhau bởi dấu phẩy, không quá 100 MST

### Dữ liệu trả về nếu API truy cập thành công

```

Array
(
    [status] => success
    [code] => 0000
    [message] => 
    [content] => Array
        (
            [is_data] => 
            [error_data] => 
            [not_data] => 
        )

)
```

#### content (mảng dữ liệu cần quan tâm)

```
Array
(
    [status] => success
    [code] => 0000
    [message] => 
    [content] => Array
        (
            [is_data] => 0102775207,1702039666,1702103054
            [error_data] => 0102774258
            [not_data] => 1023057014,8563247859
        )

)
```

* `is_data`: danh sách MST có trên hệ thống, cách nhau bởi dấu phảy
* `not_data`: danh sách MST **không** có trên hệ thống, cách nhau bởi dấu phảy
* `error_data`: danh sách MST không đúng chuẩn, cách nhau bởi dấu phảy

#### Các mã lỗi
* `1001`: No data input - Không có dữ liệu đầu vào
* `1002`: Max length data - Quá 100 MST tại dữ liệu đầu vào
* `1003`: ..... - Lỗi SQL, gửi lỗi này cho kỹ thuật để xử lý




