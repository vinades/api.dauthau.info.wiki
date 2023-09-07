### Tác dụng

Lấy các thông tin chi tiết của Dự án

#### Tham số có thể truyền vào:

**Request Parameters**
|Parameter|Type|Description|Required|Default|
|:-------|:-------|:-----|:-----|:-----|
|apikey|string|Khóa truy cập|Required||
|timestamp|int|Thời gian hiện tại dạng 11 số|Required||
|hashsecret|string|Mã bí mật đã được băm|Required||
|language|varchar(02)|Ngôn ngữ trả về (Chấp nhận giá trị 'vi' hoặc 'en')|Required||
|action|string| "GetDetailDadtpt"|Required||
|id|int|ID của Dự án bên DauThau.info|Required||

- hashsecret: Mã bí mật mỗi lần resquest, thường có 2 cách băm:
1. password_hash($apisecret . '_' . $timestamp, PASSWORD_DEFAULT) với phương thức xác thực là password_verify
2. md5($apisecret . '_' . $timestamp) với phương thức xác thực là md5_verify

Ví dụ viết bằng PHP:
```
$request = [
    'apikey' => '...', // Khóa được cung cấp
    'timestamp' => '...', // Thời gian resquest sai lệch với giờ máy chủ không quá 5 giây
    'hashsecret' => '...', // 
    'action' => 'GetDetailDadtpt', // Tên API được list bên dưới
    'id' => 1, //ID của Dự án bên DauThau.info
];
```

* `id`: ID của Dự án bên DauThau.info

### Dữ liệu trả về nếu API truy cập thành công

```json
{                       
    "status": "success",
    "code": "0000",     
    "message": "",      
    "content": {        
        "id": 2473807,
        "code": "PR2300024013-00",
        "type": "Thông báo thực",
        "name": "Xây dựng đường giao thông từ xã Hương Sơn nối tỉnh lộ 534B đi xã Tiên Kỳ, huyện Tân Kỳ",
        "invest_target": "",
        "invest_scale": "",
        "investor": "Ban Quản lý dự án đầu tư xây dựng huyện Tân Kỳ",
        "investor_code": "vnz000006558",
        "competent_persons": "Chủ tịch UBND huyện Phan Văn Giáp",
        "pperiod": "3 năm",
        "project_type": "Nhóm C",
        "pform": "",
        "oda": "Không",
        "total_investment": "7.835.749.000 VNĐ",
        "book_number": "6308/QĐ-UBND",
        "accept_date": "2022-12-15T23:23:23",
        "decision_agency": "UBND huyện Tân Kỳ",
        "location": "",
        "total_investment_text": "Bảy tỷ tám trăm ba mươi lăm triệu bảy trăm bốn mươi chín nghìn đồng chẵn",
        "other_plans": {
            "1": {
                "code": "PL2300086224",
                "title": "Xây dựng đường giao thông từ xã Hương Sơn nối tỉnh lộ 534B đi xã Tiên Kỳ, huyện Tân Kỳ",
                "price": "7.835.749.000 VNĐ"
            },
            "total_plan_price": "7.835.749.000 VNĐ"
        }
    },
    "is_pay": 1
}

```
#### content (mảng dữ liệu cần quan tâm)

* `id`: ID Dự án
* `code`: Số Dự án
* `type`: Loại thông báo
* ``:
* ``:

* ``:


* `arr_contract`: Danh sách gói thầu, bao gồm:
1. code: Số TBMT/TBMST

#### Các mã lỗi
* `1002`: No data!!! - Không có dữ liệu trả về
* `1003`: No data input - Không có ID Dự án
* `1009`: Error, Contact Admin - Lỗi hệ thống chưa xác định