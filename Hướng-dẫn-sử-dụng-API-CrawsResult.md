### Tác dụng

Lấy danh sách KQLCNT mới bóc về

#### Tham số có thể truyền vào:

```
$request = [
    'apikey' => '...', // Khóa được cung cấp
    'timestamp' => '...', // Thời gian resquest sai lệch với giờ máy chủ không quá 5 giây
    'hashsecret' => '...', // Mã bí mật mỗi lần resquest = password_hash($apisecret . '_' . $timestamp, PASSWORD_DEFAULT);
    'action' => 'BusinessReg', // Tên API được list bên dưới
    'module' => '',
    'language' => 'vi' // Bắt buộc nếu API của module trên site đa ngôn ngữ
    'last_id' => , //dạng số, nhỏ nhất là 1
];
```

* `last_id`: ID cuối cùng mã đã lấy, Chỉ hiển thị 50 cái theo id_craws nhỏ nhất

### Dữ liệu trả về nếu API truy cập thành công

```

Array
(
    [status] => success
    [code] => 0000
    [message] => 
    [last_id] => 8
    [content] => Array
        (
            [0] => Array
                (
                    [id_craws] => 
                    [mst] => 
                    [id_result] => 
                    [bid_code] => 
                    [title] => 
                )
        )

)
```

* `last_id`: ID cuối cùng trong danh sách, cần ghi nhớ để tái sử dụng

#### content (mảng dữ liệu cần quan tâm)

```
Array
(
    [status] => success
    [code] => 0000
    [message] => 
    [content] => Array
        (
            [0] => Array
                (
                    [id_craws] => 3
                    [mst] => 0401340331
                    [id_result] => 846292
                    [bid_code] => IB2200000754
                    [title] => Sửa chữa Ống nội soi dạ dày của bệnh viện 331
                )

            [1] => Array
                (
                    [id_craws] => 8
                    [mst] => 2700225027
                    [id_result] => 846255
                    [bid_code] => IB2200000151
                    [title] => In tài liệu bồi dưỡng nghiệp vụ hòa giải ở cơ sở cho đội ngũ hòa giải viên
                )
        )

)
```

* `id_craws`: id trong csdl, tương ứng với id đầu vào
* `mst`: MST của doanh nghiệp trúng thầu
* `id_result`: ID KQLCNT trên hệ thống dauthau.info
* `bid_code`: mã TBMT của gói thầu
* `title`: Tên gói thầu

#### Các mã lỗi

* `1001`: No data input - Không có dữ liệu đầu vào hoặc dữ liệu không hợp lệ
* `1003`: ..... - Lỗi SQL, gửi lỗi này cho kỹ thuật để xử lý
* `1004`: Không tìm thấy dữ liệu hoặc không có dữ liệu mới