### Tác dụng

Lấy các thông tin chi tiết của TBMT

#### Tham số có thể truyền vào:

```
$request = [
    'apikey' => '...', // Khóa được cung cấp
    'timestamp' => '...', // Thời gian resquest sai lệch với giờ máy chủ không quá 5 giây
    'hashsecret' => '...', // Mã bí mật mỗi lần resquest = password_hash($apisecret . '_' . $timestamp, PASSWORD_DEFAULT);
    'action' => 'ListAllKqlcnt', // Tên API được list bên dưới
    'module' => '',
    'language' => 'vi' // Bắt buộc nếu API của module trên site đa ngôn ngữ
    'page' => 1, //Mặc định là 1
    'finish_time_from' => '15/11/2021', //Nếu không điền thì mặc định là thời điểm gọi
    'finish_time_to' => '17/11/2021', //Nếu không điền thì mặc định là trước thời điểm gọi 24h
];
```

* `page`: Lấy dữ liệu của trang số mấy (Mỗi trang 50 KQLCNT)
* `finish_time_from`: Thời điểm kết thúc từ ... Chú ý: viết đúng theo dạng dd/mm/yy
* `finish_time_to`: Thời điểm kết thúc đến ... Chú ý: viết đúng theo dạng dd/mm/yy

### Dữ liệu trả về nếu API truy cập thành công

```json
{
    "status": "success",
    "code": "0000",
    "message": "",
    "content": [
        {
            "id": 1071462,
            "name": "Thi công xây dựng hạng mục di dời điện",
            "notify_no": "20221102454-00",
            "bid_solicitor": "Ban Quản lý dự án Nâng cấp đô thị thành phố Cà Mau",
            "finish_time": "00:00 2022-11-30"
        },
        {
            "id": 1109827,
            "name": "Thi công xây dựng",
            "notify_no": "IB2200020470-00",
            "bid_solicitor": "Ủy ban nhân dân huyện Tân Phú Đông  ",
            "finish_time": "15:58 2022-12-30"
        },
        {
            "id": 1109828,
            "name": "In ấn mẫu biểu nghiệp vụ; sổ tay nghiệp vụ văn thư, bảo mật, lưu trữ",
            "notify_no": "IB2200029092-01",
            "bid_solicitor": "Văn phòng Bộ Quốc phòng",
            "finish_time": "15:51 2022-11-14"
        },
        {
            "id": 1119873,
            "name": "Gói thầu số 01: Thi công xây dựng + lắp đặt thiết bị",
            "notify_no": "IB2300000333-01",
            "bid_solicitor": "Ban Quản lý dự án đầu tư xây dựng huyện Chiêm Hóa, tỉnh Tuyên Quang",
            "finish_time": "14:21 2023-02-02"
        }
    ]
}

```
#### content (mảng dữ liệu cần quan tâm)

* `id`: ID KQLCNT bên DauThau.info
* `name`: Tên gói thầu
* `notify_no`: Mã TBMT
* `bid_solicitor`: Tên bên mời thầu
* `finish_time`: Thời điểm kết thúc gói thầu

#### Các mã lỗi
* `6002`: No data - Không có dữ liệu trả về
* `6009`: Error, Contact Admin - Lỗi hệ thống chưa xác định