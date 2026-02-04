### Tác dụng

Lấy các thông tin danh sách KQMT

#### Tham số có thể truyền vào:

**Request Parameters**
|Parameter|Type|Description|Required|Default|
|:-------|:-------|:-----|:-----|:-----|
|apikey|string|Khóa truy cập|Required||
|timestamp|int|Thời gian hiện tại dạng 11 số|Required||
|hashsecret|string|Mã bí mật đã được băm|Required||
|language|varchar(02)|Ngôn ngữ trả về (Chấp nhận giá trị 'vi' hoặc 'en')|Required||
|action|string| "ListAllKqmt"|Required||
|is_change|int| Đánh dấu lấy toàn bộ dữ liệu hay chỉ lấy những dữ liệu có sự thay đổi|Optional|0|
|change_time_from|string|Thời điểm cập nhật từ ... Chú ý: viết đúng theo dạng iso 8601 |Optional|00:00:00 Ngày hiện tại|
|change_time_to|string| Thời điểm cập nhật đến ... Chú ý: viết đúng theo dạng iso 8601|Optional|23:59:59 ngày hiện tại|
|page|string| Lấy dữ liệu của trang số mấy (Mỗi trang 20 KQMT) - Tối đa là 2000 |Optional|1|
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
    'action' => 'ListAllKqmt', // Tên API được list bên dưới
    'page' => 1, //Mặc định là 1
    'is_change' => 0, //Mặc định là 0
    'change_time_from' => '2021-03-31T09:32:00', // Mặc định là 00:00:00 Ngày hiện tại
    'change_time_to' => '2021-04-23T15:25:28', //Mặc định là 23:59:59 Ngày hiện tại
    'public_time_from' => '2021-03-31T09:32:00', // Mặc định là 00:00:00 Ngày hiện tại
    'public_time_to' => '2021-04-23T15:25:28' //Mặc định là 23:59:59 Ngày hiện tại
];
```

* `page`: Lấy dữ liệu của trang số mấy (Mỗi trang 20 KQMT) - Tối đa là 2000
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
  "total_pages": 12,
  "page_size": 20,
  "is_change": 0,
  "current_page": 1,
  "total_elements": 237,
  "content": [
    {
      "id": 176,
      "name": "Thuê, triển khai và vận hành giải pháp Digital Marketing",
      "notify_no": "IB2500339661-00",
      "bid_solicitor": "",
      "bid_investor": "NGÂN HÀNG NÔNG NGHIỆP VÀ PHÁT TRIỂN NÔNG THÔN VIỆT NAM",
      "public_time": "2025-10-08T09:00:00",
      "trang_thai": "Hoàn thành mở thầu",
      "so_luong_nha_thau": 2,
      "update_time": ""
    },
    {
      "id": 78,
      "name": "Gói thầu số 3: Mua sắm thiết bị bay không người lái (UAV)",
      "notify_no": "IB2500339826-00",
      "bid_solicitor": "",
      "bid_investor": "CÔNG TY CÔNG NGHỆ THÔNG TIN ĐIỆN LỰC MIỀN BẮC - CHI NHÁNH TỔNG CÔNG TY ĐIỆN LỰC MIỀN BẮC",
      "public_time": "2025-10-07T09:00:00",
      "trang_thai": "Hoàn thành mở thầu",
      "so_luong_nha_thau": 2,
      "update_time": ""
    },
    {
      "id": 150,
      "name": "Gói thầu số 11: Cung cấp và, vận chuyển dây dẫn và dây chống sét (đoạn 4 mạch)",
      "notify_no": "IB2500341850-00",
      "bid_solicitor": "",
      "bid_investor": "TỔNG CÔNG TY TRUYỀN TẢI ĐIỆN QUỐC GIA",
      "public_time": "2025-10-08T13:00:00",
      "trang_thai": "Hoàn thành mở thầu",
      "so_luong_nha_thau": 5,
      "update_time": ""
    },
    {
      "id": 233,
      "name": "Cung cấp dịch vụ thu gom, vận chuyển và xử lý chất thải y tế nguy hại tại Bệnh viện Nhi Trung ương năm 2025 -2028 (36 tháng)",
      "notify_no": "IB2500346402-00",
      "bid_solicitor": "",
      "bid_investor": "BỆNH VIỆN NHI TRUNG ƯƠNG",
      "public_time": "2025-10-08T09:00:00",
      "trang_thai": "Hoàn thành mở thầu",
      "so_luong_nha_thau": 3,
      "update_time": ""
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

* `id`: ID kqmt bên DauThau.info
* `name`: Tên gói thầu
* `notify_no`: Số TBMT
* `bid_solicitor`: Tên bên mời thầu
* `bid_investor`: Tên chủ đầu tư
* `public_time`: Thời điểm công bố
* `trang_thai`: Trạng thái mở thầu
* `so_luong_nha_thau`: Số lượng nhà thầu
* `update_time`: Thời gian cập nhật KQMT gần nhất

#### Các mã lỗi
* `1001`: Maximum number of pages is 2000 - Giá trị page truyền vào tối đa là 2000
* `1002`: No data!!! - Không có dữ liệu trả về
* `1009`: Error, Contact Admin - Lỗi hệ thống chưa xác định