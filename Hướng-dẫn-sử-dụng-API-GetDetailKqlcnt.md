### Tác dụng

Lấy các thông tin chi tiết của Kqlcnt

#### Tham số có thể truyền vào:

**Request Parameters**
|Parameter|Type|Description|Required|Default|
|:-------|:-------|:-----|:-----|:-----|
|apikey|string|Khóa truy cập|Required||
|timestamp|int|Thời gian hiện tại dạng 11 số|Required||
|hashsecret|string|Mã bí mật đã được băm|Required||
|language|varchar(02)|Ngôn ngữ trả về (Chấp nhận giá trị 'vi' hoặc 'en')|Required||
|action|string| "GetDetailKqlcnt"|Required||
|id|int|ID của KQLCNT bên DauThau.info|Optional*||
|code|string|Mã KQLCNT|Optional*||

**(*) Lưu ý:** 
  - Cần truyền ít nhất một trong hai tham số `id` hoặc `code`
  - Các tham số (Required) bắt buộc phải có để nhận được kết quả
  - Mã KQLCNT có dạng IBxxxxxxxxxx-YY trong đó YY là số phiên bản
  - Bắt buộc phải có dấu "_" (gạch dưới/underscore) giữa $apisecret và $timestamp

- hashsecret: Mã bí mật mỗi lần resquest, thường có 2 cách băm:
1. password_hash($apisecret . '_' . $timestamp, PASSWORD_DEFAULT) với phương thức xác thực là password_verify
2. md5($apisecret . '_' . $timestamp) với phương thức xác thực là md5_verify

#### Ví dụ sử dụng:

**Cách 1: Truy vấn theo ID**
```php
$request = [
    'apikey' => '...', // Khóa được cung cấp
    'timestamp' => '...', // Thời gian resquest sai lệch với giờ máy chủ không quá 5 giây
    'hashsecret' => '...', // Mã bí mật mỗi lần resquest = password_hash($apisecret . '_' . $timestamp, PASSWORD_DEFAULT);
    'action' => 'GetDetailKqlcnt', // Tên API được list bên dưới
    'id' => 1, // ID của KQLCNT bên DauThau.info
];
```

**Cách 2: Truy vấn theo mã KQLCNT**
```php
$request = [
    'apikey' => '...', // Khóa được cung cấp
    'timestamp' => '...', // Thời gian resquest sai lệch với giờ máy chủ không quá 5 giây
    'hashsecret' => '...', // Mã bí mật mỗi lần resquest = password_hash($apisecret . '_' . $timestamp, PASSWORD_DEFAULT);
    'action' => 'GetDetailKqlcnt', // Tên API được list bên dưới
    'code' => 'IB2200000754-00', // Mã KQLCNT
];
```

#### Mô tả tham số:
* `id`: ID của KQLCNT bên DauThau.info
* `code`: Mã KQLCNT (Mã kết quả lựa chọn nhà thầu)

### Dữ liệu trả về nếu API truy cập thành công

```json
{
    "status": "success",
    "code": "0000",
    "message": "",
    "content": {
        "code": "IB2200000754-00",
        "type_bid": "Chỉ định thầu rút gọn",
        "title": "Sửa chữa Ống nội soi dạ dày của bệnh viện 331",
        "solicitor": "Bệnh viện 331",
        "investor": 0,
        "cat": "Đầu thầu trực tiếp",
        "post_time": "09:36 2022-09-21",
        "open_time": "",
        "bid_price": "99.455.600 VND",
        "price_estimate": null,
        "finish_time": "16:40 2022-09-21",
        "ctype": "Trọn gói",
        "document_approval": "QĐ trúng thầu_0001.pdf",
        "is_domestic": "Trong nước",
        "pt_lcnt": "Một giai đoạn một túi hồ sơ",
        "bidfield": "Hàng hóa",
        "report_filename": "",
        "number_document": "Số 364/QĐ-BV ngày 21/9/2022",
        "decision_agency": "Bệnh viện 331",
        "date_approval": "09:36 2022-09-21",
        "bidder_name": "CÔNG TY TNHH ĐẦU TƯ VÀ PHÁT TRIỂN DỊCH VỤ ĐỨC ANH",
        "plan_code": "PL2500088003",
        "time_todo": "",
        "project_name": "",
        "update_time": "09:40 2025-09-21",
        "hanghoa": [
            {
                "goods_name": "",
                "sign_product": "Model: GIF-Q150, serial: 230666",
                "number_bid": "1",
                "unit_cal": "bộ",
                "description": "Linh kiện thay thế, sửa chữa Ống nội soi  Model: GIF-Q150, serial: 230666 -\tKênh sinh thiết -\tCáp điều khiển bộ phận uốn cong -\tBộ phận uống cong -\tThân ống soi -\tNút xoay điều khiển",
                "origin": "VN",
                "capacity": null,
                "bid_price": "87.176.000",
                "note": "00000",
                "thanhtien": 0
            },
            {
                "goods_name": "",
                "sign_product": "0000",
                "number_bid": "2",
                "unit_cal": "người",
                "description": "kỹ sư",
                "origin": "VN",
                "capacity": null,
                "bid_price": "12.279.600",
                "note": "00000",
                "thanhtien": 0
            }
        ],
        "fail_business": [
            {
                "orgcode": "vn0106324484",
                "bid_title": "CÔNG TY CỔ PHẦN ĐẦU TƯ THƯƠNG MẠI QUỐC TẾ CHÂU ANH PHÁT",
                "reason": "Giá dự thầu cao hơn",
                "joint_venture": null
            }
        ],
        "succ_business": [
            {
                "orgcode": "vn0401340331",
                "no_business_licence": "0401340331",
                "old_business_licence": "",
                "bidder_name": "CÔNG TY TNHH MỘT THÀNH VIÊN THƯƠNG MẠI VÂN THÔNG",
                "partnership": "1",
                "joint_venture": "",
                "bid_price": "318937014000",
                "tender_price_discount": "0",
                "num_goods": "0",
                "type_contract": "Trọn gói",
                "cperiod": "20",
                "cperiod_unit": "D",
                "bidwinningprice": 87960000,
                "win_price_number": 170000000,
                "tender_price": "170000000"
            }
        ]
    }
}

```
#### content (mảng dữ liệu cần quan tâm)

* `code`: Mã TBMT
* `type_bid`: Hình thức LCNT
* `title`: Tên gói thầu
* `solicitor`: Bên mời thầu
* `investor`: Chủ đầu tư
* `cat`: Hình thức dự thầu
* `post_time`: Ngày đăng
* `open_time`: Thời điểm mở thầu| Thời điểm đóng thầu
* `bid_price`: Giá gói thầu
* `price_estimate`: Giá dự toán
* `finish_time`: Ngày phê duyệt
* `ctype`: Loại hợp đồng
* `document_approval`: Hồ sơ
* `is_domestic`: Trong nước/Quốc tế
* `pt_lcnt`: Phương thức LCNT
* `bidfield`: Lĩnh vực
* `report_filename`: Báo cáo đánh giá e-HSDT
* `number_document`: Số quyết định phê duyệt
* `decision_agency`: Cơ quan phê duyệt
* `date_approval`: Ngày phê duyệt
* `bidder_name`: Tên nhà thầu | Nhà thầu trúng thầu	
* `plan_code`: Số KHLCNT
* `time_todo`: Thời gian thực hiện
* `project_name` : Tên dự án
* `update_time`: Thời gian cập nhật
* `hanghoa`: Danh sách hàng hoá, bao gồm:
1. goods_name: Tên hàng hoá
2. sign_product: KÍ HIỆU NHÃN, MÁC CỦA SẢN PHẨM
3. number_bid: Khối lượng
4. unit_cal: Đơn vị tính
5. description: Mô tả
6. origin: Xuất xứ
7. capacity: Công suất
8. bid_price: Đơn giá
9. note: Ghi chú
10. thanhtien: Tổng số tiền
* `fail_business`:
1. orgcode: Mã nhà thầu
2. bid_title: Tên nhà thầu
3. reason: Lý do trượt
4. joint_venture: Tên liên danh
* `succ_business`:
1. orgcode: Mã nhà thầu
2. no_business_licence: mst mới
3. old_business_licence: mst cũ
4. bidder_name: tên nhà thầu
5. joint_venture: tên liên danh
6. partnership: vai trò
7. bid_price: giá dự thầu
8. tender_price_discount: giá dự thầu sau giảm 
9. num_goods: số mặt hàng trúng thầu theo phân lô	
10. type_contract: loại hợp đồng	
11. cperiod: thời gian thực hiện hợp đồng	
12. cperiod_unit: đơn vị thời gian thực hiện hợp đồng	
13. bidwinningprice: giá trúng thầu MSC mới	
14. win_price_number: giá trúng thầu 

#### Lưu ý về tham số truy vấn:
- Có thể truy vấn theo `id` (ID số) hoặc `code` (mã chuỗi)
- Cần truyền ít nhất một trong hai tham số này
- Nếu truyền cả hai, hệ thống sẽ ưu tiên sử dụng `code`

#### Các mã lỗi
* `1002`: No data!!! - Không có dữ liệu trả về
* `1003`: No data input!!! - Không có tham số `id` hoặc `code`
* `1008`: Invalid code format - Định dạng `code` không hợp lệ
* `1009`: Error, Contact Admin - Lỗi hệ thống chưa xác định
