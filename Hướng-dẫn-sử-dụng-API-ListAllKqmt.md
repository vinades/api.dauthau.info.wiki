### Tác dụng

Lấy các thông tin danh sách Kqmt

#### Tham số có thể truyền vào:

**Request Parameters**
|Parameter|Type|Description|Required|Default|
|:-------|:-------|:-----|:-----|:-----|
|apikey|string|Khóa truy cập|Required||
|timestamp|int|Thời gian hiện tại dạng 11 số|Required||
|hashsecret|string|Mã bí mật đã được băm|Required||
|language|varchar(02)|Ngôn ngữ trả về (Chấp nhận giá trị 'vi' hoặc 'en')|Required||
|action|string| "ListAllKqmt"|Required||
|page|string| Lấy dữ liệu của trang số mấy (Mỗi trang 20 Kqmt) - Tối đa là 2000 |Optional|1|
|public_time_from|string|Thời điểm công bố từ ... Chú ý: viết đúng theo dạng iso 8601 |Required|00:00:00 Ngày hiện tại|
|public_time_to|string| Thời điểm công bố đến ... Chú ý: viết đúng theo dạng iso 8601|Required|23:59:59 ngày hiện tại|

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
    'public_time_from' => '2021-03-31T09:32:00', // Mặc định là 00:00:00 Ngày hiện tại
    'public_time_to' => '2021-04-23T15:25:28' //Mặc định là 23:59:59 Ngày hiện tại
];
```

* `page`: Lấy dữ liệu của trang số mấy (Mỗi trang 20 Kqmt) - Tối đa là 2000
* `public_time_from`: Thời điểm công bố từ ... Chú ý: viết đúng theo dạng iso 8601
* `public_time_to`: Thời điểm công bố đến ... Chú ý: viết đúng theo dạng iso 8601

### Dữ liệu trả về nếu API truy cập thành công

```json
{
    "status": "success",
    "code": "0000",
    "message": "",
    "total_pages": 1,
    "page_size": 20,
    "current_page": 1,
    "total_elements": 4,
    "content": [
        {
            "name": "Gói thầu số 26 (BH03-QT1): Bảo hiểm thi công xây dựng công trình và bảo hiểm trách nhiệm dân sự đối với bên thứ ba trong quá trình xây dựng nhà máy chính",        
            "notify_no": "IB2200088130-01",
            "bid_solicitor": "BAN QUẢN LÝ DỰ ÁN ĐIỆN 2 - CHI NHÁNH TẬP ĐOÀN ĐIỆN LỰC VIỆT NAM",
            "public_time": "2023-07-28T10:00:00",
            "trang_thai": "Hoàn thành mở HSKT",
            "so_luong_nha_thau": 1
        },
        {
            "name": "Gói thầu số 12: Thi công xây lắp công trình",
            "notify_no": "IB2300021671-00",
            "bid_solicitor": "Ban quản lý dự án đầu tư xây dựng khu vực huyện Châu Phú",
            "public_time": "2023-03-20T08:00:00",
            "trang_thai": "Hoàn thành mở HSTC",
            "so_luong_nha_thau": 7
        },
        {
            "name": "Mua sắm vật tư van của các hệ thống thiết bị khu vực lot 1 phục vụ đại tu năm 2023",
            "notify_no": "IB2300034382-00",
            "bid_solicitor": "CÔNG TY CỔ PHẦN ĐIỆN LỰC DẦU KHÍ NHƠN TRẠCH 2",
            "public_time": "2023-03-28T14:00:00",
            "trang_thai": "Hoàn thành ĐG HSDT",
            "so_luong_nha_thau": 3
        },
        {
            "name": "Trang bị thay thế máy lạnh cũ hư hỏng cho các trạm node và trạm lưu lượng cao khu vực Đài VT Đồng Nai, Đài VT Bình Dương thuộc Trung tâm Mạng lưới MobiFone Miền Na
m - năm 2023",
            "notify_no": "IB2300065271-01",
            "bid_solicitor": "TRUNG TÂM MẠNG LƯỚI MOBIFONE MIỀN NAM-CHI NHÁNH TỔNG CÔNG TY VIỄN THÔNG MOBIFONE",
            "public_time": "2023-05-05T09:00:00",
            "trang_thai": "Hoàn thành ĐG HSDT",
            "so_luong_nha_thau": 7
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

* `name`: Tên tbmt
* `notify_no`: Số tbmt
* `bid_solicitor`: Tên bên mời thầu
* `public_time`: Thời điểm công bố
* `trang_thai`: Trạng thái mở thầu
* `so_luong_nha_thau`: Số lượng nhà thầu

#### Các mã lỗi
* `1001`: Maximum number of pages is 2000 - Giá trị page truyền vào tối đa là 2000
* `1002`: No data!!! - Không có dữ liệu trả về
* `1009`: Error, Contact Admin - Lỗi hệ thống chưa xác định