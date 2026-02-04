### Tác dụng

Lấy các thông tin chi tiết của Bên mời thầu

#### Tham số có thể truyền vào:

**Request Parameters**
|Parameter|Type|Description|Required|Default|
|:-------|:-------|:-----|:-----|:-----|
|apikey|string|Khóa truy cập|Required||
|timestamp|int|Thời gian hiện tại dạng 11 số|Required||
|hashsecret|string|Mã bí mật đã được băm|Required||
|language|varchar(02)|Ngôn ngữ trả về (Chấp nhận giá trị 'vi' hoặc 'en')|Required||
|action|string| "GetDetailSolicitor"|Required||
|id|int|ID của Bên mời thầu bên DauThau.info|Required||

**(*) Lưu ý:** 
  - Các tham số (Required) bắt buộc phải có để nhận được kết quả
  - Bắt buộc phải có dấu "_" (gạch dưới/underscore) giữa $apisecret và $timestamp

- hashsecret: Mã bí mật mỗi lần resquest, thường có 2 cách băm:
1. password_hash($apisecret . '_' . $timestamp, PASSWORD_DEFAULT) với phương thức xác thực là password_verify
2. md5($apisecret . '_' . $timestamp) với phương thức xác thực là md5_verify

Ví dụ viết bằng PHP:
```
$request = [
    'apikey' => '...', // Khóa được cung cấp
    'timestamp' => '...', // Thời gian resquest sai lệch với giờ máy chủ không quá 5 giây
    'hashsecret' => '...', // 
    'action' => 'GetDetailSolicitor', // Tên API được list bên dưới
    'id' => 1, //ID của Bên mời thầu bên DauThau.info
];
```

* `id`: ID của Bên mời thầu bên DauThau.info

### Dữ liệu trả về nếu API truy cập thành công

```json
{
    "status": "success",
    "code": "0000",
    "message": "",
    "content": {
        "id": 39,
        "solicitor_code": "Z011614",
        "org_code": "vn0800296583",
        "title": "Công ty cổ phần Nhiệt điện Phả Lại",
        "short_name": "PPC",
        "english_name": "PhaLai Thermal Power Joint Stock Company",
        "no_business_licence": "0800296583",
        "directly_under": "Doanh nghiệp Nhà nước",
        "type_org": "Lớn",
        "province": "Hải Dương",
        "address": "Phường Phả Lại, Thành phố Chí Linh, tỉnh Hải Dương",
        "phone": "(0320) 3881126",
        "fax": "(0320) 3881338",
        "website": "www.ppc.evn.vn",
        "tax": "0800296583",
        "date_registration": "",
        "nation": "Việt Nam",
        "solicitor_type": "Công ty Cổ phần",
        "management_agency": "Tập đoàn Điện lực Việt Nam",
        "budget_code": "",
        "rep_name": "Nguyễn Hoàng Hải",
        "rep_position": null,
        "aproval_time": "2022-05-13T00:00:00",
        "update_time": "09:40 2025-09-21",
        "status": "Đang hoạt động"
    },
    "is_pay": 1
}

```
#### content (mảng dữ liệu cần quan tâm)

* `id`: ID Bên mời thầu
* `solicitor_code`: Mã cơ quan
* `org_code`: Mã định danh (theo MSC mới)
* `title`: Tên cơ quan (đầy đủ)
* `short_name`: Tên viết tắt
* `english_name`: Tên tiếng Anh
* `no_business_licence`: Số ĐKKD
* `directly_under`: Phân loại trực thuộc
* `type_org`: Loại hình cơ quan
* `province`: Tỉnh/TP
* `address`: Địa chỉ
* `phone`: Số điện thoại
* `fax`: Số fax
* `website`: Trang web
* `tax`: Mã số thuế
* `date_registration`: Ngày cấp MST
* `nation`: Quốc Gia
* `solicitor_type`: Loại hình pháp lý
* `management_agency`: Cơ quan chủ quản
* `budget_code`: Mã quan hệ ngân sách
* `rep_name`: Người đại diện
* `rep_position`: Chức vụ
* `aproval_time`: Thời gian phê duyệt
* `update_time` : Thời gian cập nhật
* `status`: Trạng thái


#### Các mã lỗi
* `1002`: No data!!! - Không có dữ liệu trả về
* `1003`: No data input - Không có ID Bên mời thầu
* `1009`: Error, Contact Admin - Lỗi hệ thống chưa xác định