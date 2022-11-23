### Tác dụng

Lấy các thông tin về KQLCNT của doanh nghiệp có MST nhập vào trúng thầu

#### Tham số có thể truyền vào:

```
$request = [
    'apikey' => '...', // Khóa được cung cấp
    'timestamp' => '...', // Thời gian resquest sai lệch với giờ máy chủ không quá 5 giây
    'hashsecret' => '...', // Mã bí mật mỗi lần resquest = password_hash($apisecret . '_' . $timestamp, PASSWORD_DEFAULT);
    'action' => 'KQLCNT', // Tên API được list bên dưới
    'module' => '',
    'language' => 'vi' // Bắt buộc nếu API của module trên site đa ngôn ngữ
    'mst' => '0102775207',
    'page' => 1,
];
```

* `mst`: MST của 01 doanh nghiệp
* `page`: Lấy dữ liệu của trang số mấy (Mỗi trang 50 KQLCNT)

### Dữ liệu trả về nếu API truy cập thành công

```
Array
(
    [status] => success
    [code] => 0000
    [message] => 
    [total_pages] => 1
    [page_size] => 50
    [current_page] => 1
    [total_elements] => 3
    [content] => Array
        (
            [0] => Array
                (
                    [id] => 
                    [bid_code] =>
                    [investor] =>
                    [title] =>
                    [bid_price] =>
                    [ctype] =>
                    [type_bid] =>
                    [cat] =
                    [date_approval] =>
                    [number_document] =>
                    [is_domestic] =>
                    [bidfieid] =>
                    [decision_agency] =>
                    [bidder_name] =>
                    [arr_bidder] => Array
                        (
                            [0] => Array
                                (
                                    [no_business_licence] =>
                                    [bidder_name] =>
                                )

                        )

                    [result] =>
                    [total_goods] =>
                )
        )

)

```

* `total_pages`: Tổng số trang
* `page_size`: Số dữ liệu trên 1 trang (hiện tại để 50)
* `current_page`: Trang hiện tại
* `total_elements`: Tổng số dữ liệu

#### content (mảng dữ liệu cần quan tâm)

```
Array
(
    [status] => success
    [code] => 0000
    [message] => 
    [total_pages] => 1
    [page_size] => 50
    [current_page] => 1
    [total_elements] => 3
    [content] => Array
        (
            [803464] => Array
                (
                    [id] => 803464
                    [bid_code] => 20211215197
                    [investor] => Sở Giáo dục và Đào tạo tỉnh Bắc Kạn
                    [title] => Gói thầu số 03: Thuê Hệ thống phần mềm quản lý chất lượng giáo dục tỉnh Bắc Kạn và các dịch vụ liên quan
                    [bid_price] => 3.055.011.000 VND
                    [ctype] => 
                    [type_bid] => Đấu thầu rộng rãi
                    [cat] => Đấu thầu qua mạng
                    [date_approval] => 14:53 17/11/2022
                    [number_document] => 
                    [is_domestic] => Quốc tế
                    [bidfieid] => 
                    [decision_agency] => 
                    [bidder_name] => TỔNG CÔNG TY DỊCH VỤ VIỄN THÔNG (Loại hình: Công ty TNHH)
                    [is_new_msc] => 
                    [arr_bidder] => Array
                        (
                            [0] => Array
                                (
                                    [no_business_licence] => 123456
                                    [bidder_name] => TỔNG CÔNG TY DỊCH VỤ VIỄN THÔNG (Loại hình: Công ty TNHH)
                                )

                        )

                    [result] => Có nhà thầu trúng thầu
                    [total_goods] => 0
                )

            [846292] => Array
                (
                    [id] => 846292
                    [bid_code] => IB2200000754
                    [investor] => Bệnh viện 331
                    [title] => Sửa chữa Ống nội soi dạ dày của bệnh viện 331
                    [bid_price] => 99.455.600 VND
                    [ctype] => Trọn gói
                    [type_bid] => Chỉ định thầu rút gọn
                    [cat] => Một giai đoạn một túi hồ sơ
                    [date_approval] => 09:36 21/09/2022
                    [number_document] => Số 364/QĐ-BV ngày 21/9/2022
                    [is_domestic] => Trong nước
                    [bidfieid] => Hàng hóa
                    [decision_agency] => Bệnh viện 331
                    [bidder_name] => CÔNG TY TNHH MỘT THÀNH VIÊN THƯƠNG MẠI VÂN THÔNG
                    [arr_bidder] => Array
                        (
                            [0] => Array
                                (
                                    [no_business_licence] => vn123456
                                    [bidder_name] => CÔNG TY TNHH MỘT THÀNH VIÊN THƯƠNG MẠI VÂN THÔNG
                                )

                        )

                    [result] => Có nhà thầu trúng thầu
                    [total_goods] => 2
                )
        )

)
```

* `id`: ID của KQLCNT trên hệ thống dauthau.info
* `bid_code`: mã TBMT của gói thầu
* `title`: tên gói thầu
* `bid_price`: giá trúng thầu
* `ctype`: Loại hợp đồng
* `type_bid`: Hình thức đấu thầu
* `cat`: Hình thức dự thầu
* `date_approval`: Thời điểm đăng tải, Theo chuẩn ISO 8601 date, ví dụ: 2004-02-12T15:19:21+00:00
* `number_document`: Số quyết định phê duyệt
* `is_domestic`: Trong nước/Quốc tế
* `bidfieid`: Lĩnh vực
* `decision_agency`: Cơ quan phê duyệt
* `result`: Kết quả lựa chọn nhà thầu dạng chữ
* `total_goods` : Số hàng hoá của gói thầu
* `bidder_name`: Tên doanh nghiệp trúng thầu (Có thể là liên danh)
* `arr_bidder` : Danh sách nhà thầu trúng (có thể nhiều hơn 1):
1. `no_business_licence` : MST của doanh nghiệp
2. `bidder_name` : Tên doanh nghiệp


#### Các mã lỗi
* `2001`: No data input - Không có dữ liệu đầu vào
* `2002`: Error mst not regulations - Mã số thuế không đúng chuẩn
* `2003`: Error mst not register - Người dùng chưa đăng ký mã số thuế
* `2009`: Error, Contact Admin - Lỗi hệ thống chưa xác định