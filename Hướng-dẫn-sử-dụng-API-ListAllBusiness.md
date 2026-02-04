### Tác dụng

Lấy các thông tin danh sách Nhà thầu

#### Tham số có thể truyền vào:

**Request Parameters**
|Parameter|Type|Description|Required|Default|
|:-------|:-------|:-----|:-----|:-----|
|apikey|string|Khóa truy cập|Required||
|timestamp|int|Thời gian hiện tại dạng 11 số|Required||
|hashsecret|string|Mã bí mật đã được băm|Required||
|language|varchar(02)|Ngôn ngữ trả về (Chấp nhận giá trị 'vi' hoặc 'en')|Required||
|action|string| "ListAllBusiness"|Required||
|is_change|int| Đánh dấu lấy toàn bộ dữ liệu hay chỉ lấy những dữ liệu có sự thay đổi|Optional|0|
|change_time_from|string|Thời điểm cập nhật từ ... Chú ý: viết đúng theo dạng iso 8601 |Optional|00:00:00 Ngày hiện tại|
|change_time_to|string| Thời điểm cập nhật đến ... Chú ý: viết đúng theo dạng iso 8601|Optional|23:59:59 ngày hiện tại|
|page|string| Lấy dữ liệu của trang số mấy (Mỗi trang 20 Nhà thầu) - Tối đa là 2000 |Optional|1|
|public_time_from|string|Thời điểm công bố từ ... Chú ý: viết đúng theo dạng iso 8601 |Required|00:00:00 Ngày hiện tại|
|public_time_to|string| Thời điểm công bố đến ... Chú ý: viết đúng theo dạng iso 8601|Required|23:59:59 ngày hiện tại|

**(*) Lưu ý:** 
  - Các tham số (Required) bắt buộc phải có để nhận được kết quả
  - Bắt buộc phải có dấu "_" (gạch dưới/underscore) giữa $apisecret và $timestamp

- hashsecret: Mã bí mật mỗi lần resquest, thường có 2 cách băm:
1. password_hash($apisecret . '_' . $timestamp, PASSWORD_DEFAULT) với phương thức xác thực là password_verify
2. md5($apisecret . '_' . $timestamp) với phương thức xác thực là md5_verify

- Tìm hiểu về dạng iso 8601 tại đây: [ISO_8601](https://vi.wikipedia.org/wiki/ISO_8601)
- Hệ thống chấp nhận 1 số kiểu viết ngày giờ như sau:
   - 2023-02-16T06:05:40+07:00
   - 2023-02-16T06:05:40
   - 2023-02-16

Ví dụ viết bằng PHP:
```
$request = [
    'apikey' => '...', // Khóa được cung cấp
    'timestamp' => '...', // Thời gian resquest sai lệch với giờ máy chủ không quá 5 giây
    'hashsecret' => '...', // Mã bí mật mỗi lần resquest = password_hash($apisecret . '_' . $timestamp, PASSWORD_DEFAULT);
    'action' => 'ListAllBusiness', // Tên API được list bên dưới
    'page' => 1, //Mặc định là 1
    'is_change' => 0, //Mặc định là 0
    'change_time_from' => '2021-03-31T09:32:00', // Mặc định là 00:00:00 Ngày hiện tại
    'change_time_to' => '2021-04-23T15:25:28', //Mặc định là 23:59:59 Ngày hiện tại
    'public_time_from' => '2021-03-31T09:32:00', // Mặc định là 00:00:00 Ngày hiện tại
    'public_time_to' => '2021-04-23T15:25:28' //Mặc định là 23:59:59 Ngày hiện tại
];
```

* `page`: Lấy dữ liệu của trang số mấy (Mỗi trang 20 Nhà thầu) - Tối đa là 2000
* `is_change`:  0: Lấy toàn bộ dữ liệu; 1: lấy các dữ liệu có sự thay đổi
* `change_time_from`: Thời điểm cập nhật từ ... Chú ý: viết đúng theo dạng iso 8601
* `change_time_to`: Thời điểm cập nhật đến ... Chú ý: viết đúng theo dạng iso 8601
* `public_time_from`: Thời điểm công bố từ ... Chú ý: viết đúng theo dạng iso 8601
* `public_time_to`: Thời điểm công bố đến ... Chú ý: viết đúng theo dạng iso 8601

### Dữ liệu trả về nếu API truy cập thành công

```json
{
    "status": "success",
    "code": "0000",
    "message": "",
    "total_pages": 5,
    "page_size": 20,
    "current_page": 1,
    "total_elements": 99,
    "content": [
        {
            "id": 158414,
            "companyname": "CÔNG TY TNHH ĐẦU TƯ THƯƠNG MẠI VÀ KỸ THUẬT CÔNG NGHIỆP THÀNH ĐÔ",
            "address": "Số nhà 208 L2 – Khu Đô thị Louis City Đại Mỗ, Phường Đại Mỗ, Quận Nam Từ Liêm, Hà Nội",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T16:01:00"
        },
        {
            "id": 158415,
            "companyname": "CÔNG TY TNHH THƯƠNG MẠI VÀ DỊCH VỤ NHẤT TRƯỜNG QUANG",
            "address": "151 đường Huỳnh Tấn Phát, Phường Hòa Cường Nam, Quận Hải Châu, Đà Nẵng",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T16:01:41"
        },
        {
            "id": 158416,
            "companyname": "CÔNG TY TNHH THƯƠNG MẠI - DỊCH VỤ AN PHÚ",
            "address": "31 Lê Hồng Phong, Phường Phước Tân, Thành phố Nha Trang, Khánh Hòa",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T16:01:41"
        },
        {
            "id": 158417,
            "companyname": "CÔNG TY CP ĐẦU TƯ, XÂY DỰNG VÀ SẢN XUẤT VẬT LIỆU THÀNH CÔNG",
            "address": "Số 08, Khu đô thị Vinaconex 9, đường Lê Nin, Xã Nghi Phú, Thành phố Vinh, Nghệ An",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T16:02:44"
        },
        {
            "id": 158418,
            "companyname": "CÔNG TY TNHH CÔNG NGHỆ NAM NGỌC PHÁT ",
            "address": "Xóm 2, Thôn Xuân Hòa, Xã Thái Thọ, Huyện Thái Thụy, Thái Bình",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T15:21:28"
        },
        {
            "id": 158419,
            "companyname": "CÔNG TY TNHH TRÂM HỮU LONG",
            "address": "Tổ 1, Thôn Hòa Mỹ, Xã Quế Xuân 2, Huyện Quế Sơn, Quảng Nam",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T15:24:24"
        },
        {
            "id": 158420,
            "companyname": "CÔNG TY TNHH KỸ THUẬT CÔNG NGHỆ MAI HOÀNG",
            "address": "121/19 Đường Hồng Hà, Phường 2, Quận Tân Bình, TP.Hồ Chí Minh",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T15:24:55"
        },
        {
            "id": 158421,
            "companyname": "Công ty cổ phần đào tạo và chuyển giao công nghệ Asia",
            "address": "Số 16, Ngách 422/14, đường Ngô Gia Tự, Phường Đức Giang, Quận Long Biên, Hà Nội",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T15:34:38"
        },
        {
            "id": 158422,
            "companyname": "CÔNG TY TNHH THIÊN ĐẠT PHÚ YÊN",
            "address": "Khu phố Bàn Nham Nam, Xã Hòa Xuân Tây, Huyện Đông Hòa, Phú Yên",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T15:36:34"
        },
        {
            "id": 158423,
            "companyname": "CÔNG TY CỔ PHẦN PHÁT TRIỂN VÀ XÂY DỰNG TDT",
            "address": "Số 14/660 Nguyễn Văn Linh, Phường Nghĩa Xá, Quận Lê Chân, Hải Phòng",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T14:51:54"
        },
        {
            "id": 158424,
            "companyname": "CÔNG TY CỔ PHẦN XÂY LẮP HẠ TẦNG KỸ THUẬT SÀI GÒN",
            "address": "439/9 Nguyễn Văn Khối, Phường 8, Quận Gò Vấp, TP.Hồ Chí Minh",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T14:54:48"
        },
        {
            "id": 158425,
            "companyname": "CÔNG TY CỔ PHẦN DƯỢC LIỆU GIA ĐỊNH",
            "address": "Tầng trệt, Khu 1, 36 Nguyễn Huy Lượng, Phường 14, Quận Bình Thạnh, TP.Hồ Chí Minh",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T15:05:10"
        },
        {
            "id": 158426,
            "companyname": "CÔNG TY TNHH ĐẦU TƯ PT NAM TRUNG",
            "address": "Lô 08 Võ Văn Kiệt, Phường An Hải Đông, Quận Sơn Trà, Đà Nẵng",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T15:08:26"
        },
        {
            "id": 158427,
            "companyname": "CÔNG TY TNHH THƯƠNG MẠI SẢN XUẤT VÀ ĐẦU TƯ AN PHÁT",
            "address": "Xóm 4, thôn Tình Lam, Xã Đại Thành, Huyện Quốc Oai, Hà Nội",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T15:18:08"
        },
        {
            "id": 158428,
            "companyname": "CÔNG TY TNHH KỸ THUẬT DỊCH VỤ THƯƠNG MẠI HOZENTECH",
            "address": "135/7 Ấp 5, Xã Xuân Thới Thượng, Huyện Hóc Môn, TP.Hồ Chí Minh",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T14:47:19"
        },
        {
            "id": 158429,
            "companyname": "CÔNG TY TRÁCH NHIỆM HỮU HẠN PHÚC TƯỜNG LONG",
            "address": "Số nhà 152, đường Quang Trung, tổ 17, Phường Tân Quang, Thành Phố Tuyên Quang, Tuyên Quang",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T14:47:35"
        },
        {
            "id": 158430,
            "companyname": "CÔNG TY CỔ PHẦN PHÁT TRIỂN VÀ ỨNG DỤNG PHẦN MỀM BÁCH KHOA ",
            "address": "Số 561 Nguyễn Bỉnh Khiêm, Phường Đằng Hải, Quận Hải An, Hải Phòng",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T14:48:36"
        },
        {
            "id": 158431,
            "companyname": "CÔNG TY TNHH THI CÔNG XÂY DỰNG TÂM PHÁT",
            "address": "Số 119 Ngô Đức Tốn, Xã Phong Nẫm, Thành phố Phan Thiết, Bình Thuận",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T14:50:14"
        },
        {
            "id": 158432,
            "companyname": "CÔNG TY TNHH THƯƠNG MẠI VÀ DỊCH VỤ HÙNG HÀ",
            "address": "Tổ dân phố 1 Phương Xuân, Phường Bắc Nghĩa, Thành phố Đồng Hới, Quảng Bình",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T14:50:29"
        },
        {
            "id": 158433,
            "companyname": "CÔNG TY TNHH MỘT THÀNH VIÊN KHÁCH SẠN BẢO NAM TAM KỲ",
            "address": "81 - Nguyễn Dục, Phường An Mỹ, Thành phố Tam Kỳ, Quảng Nam",
            "phone": "",
            "fax": "",
            "represent_phone": "",
            "ngay_phe_duyet": "2023-06-19T14:26:42"
        }
    ],
    "is_pay": true
}

```

* `total_pages`: Tổng số trang
* `page_size`: Số dữ liệu trên 1 trang (hiện tại để 20)
* `current_page`: Trang hiện tại
* `total_elements`: Tổng số dữ liệu
* `is_pay`: Request có tính phí không

#### content (mảng dữ liệu cần quan tâm)

* `id`: ID KHCLNT bên DauThau.info
* `companyname`: Tên nhà thầu
* `address`: Địa chỉ nhà thầu
* `phone`: Số điện thoại
* `fax`: Số fax
* `represent_phone`: Số điện thoại liên hệ (MSC mới)
* `ngay_phe_duyet`: Ngày phê duyệt



#### Các mã lỗi
* `1001`: Maximum number of pages is 2000 - Giá trị page truyền vào tối đa là 2000
* `1002`: No data!!! - Không có dữ liệu trả về
* `1009`: Error, Contact Admin - Lỗi hệ thống chưa xác định