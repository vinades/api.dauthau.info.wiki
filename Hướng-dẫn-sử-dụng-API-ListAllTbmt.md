### Tác dụng

Lấy danh sách TBMT

#### Tham số có thể truyền vào:

```
$request = [
    'apikey' => '...', // Khóa được cung cấp
    'timestamp' => '...', // Thời gian resquest sai lệch với giờ máy chủ không quá 5 giây
    'hashsecret' => '...', // Mã bí mật mỗi lần resquest = password_hash($apisecret . '_' . $timestamp, PASSWORD_DEFAULT);
    'action' => 'ListAllTbmt', // Tên API được list bên dưới
    'module' => '',
    'language' => 'vi' // Bắt buộc nếu API của module trên site đa ngôn ngữ
    'page' => 1, //Mặc định là 1
    'public_time_from' => 1642390088, //dạng số (11 số)
    'public_time_to' => 1673926088, //dạng số
    'close_time_from' => 1642390088, //dạng số
    'close_time_to' => 1673926088, //dạng số
];
```
* `page`: Lấy dữ liệu của trang số mấy (Mỗi trang 50 TBMT)
* `public_time_from`: Ngày đăng tải từ ... Chú ý: viết đúng theo dạng dd/mm/yy
* `public_time_to`: Ngày đăng tải đến ... Chú ý: viết đúng theo dạng dd/mm/yy
* `close_time_from`: Ngày đóng thầu từ ... Chú ý: viết đúng theo dạng dd/mm/yy
* `close_time_to`: Ngày đóng thầu đến ... Chú ý: viết đúng theo dạng dd/mm/yy

### Dữ liệu trả về nếu API truy cập thành công
```json
{
    "status": "success",
    "code": "0000",
    "message": "",
    "content": [
        {
            "id": 659123,
            "name": "Gói thầu số 3: Lập kế hoạch sử dụng đất năm 2023 huyện Tri Tôn, tỉnh An Giang",
            "notify_no": "IB2200009312-00",
            "bid_solicitor": "CÔNG TY TNHH ĐẦU TƯ GSL BÌNH AN",
            "public_time": "16:41 2022-10-06",
            "close_time": "17:00 2022-10-26"
        },
        {
            "id": 980675,
            "name": "Cung cấp văn phòng phẩm năm 2021-2022",
            "notify_no": "20220142604-00",
            "bid_solicitor": "Bệnh viện Phạm Ngọc Thạch",
            "public_time": "16:14 2022-01-19",
            "close_time": "09:00 2022-01-27"
        }
    ]
}
```
#### content (mảng dữ liệu cần quan tâm)
* `id`: ID TBMT tại DauThau.info
* `name`: Tên TBMT
* `bid_solicitor`: Bên mời thầu
* `public_time`: Thời gian công bố
* `close_time`: Thời gian đóng thầu

#### Các mã lỗi
* `4001`: No data!! - Không có dữ liệu trả về
* `4009`: Error, Contact Admin: Lỗi chưa xác định
