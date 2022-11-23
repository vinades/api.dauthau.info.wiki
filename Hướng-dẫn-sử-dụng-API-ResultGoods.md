### Tác dụng

Lấy dữ liệu hàng hoá của Kết quả lựa chọn nhà thầu

#### Tham số có thể truyền vào:

```
$request = [
    'apikey' => '...', // Khóa được cung cấp
    'timestamp' => '...', // Thời gian resquest sai lệch với giờ máy chủ không quá 5 giây
    'hashsecret' => '...', // Mã bí mật mỗi lần resquest = password_hash($apisecret . '_' . $timestamp, PASSWORD_DEFAULT);
    'action' => 'ResultGoods', // Tên API được list bên dưới
    'module' => '',
    'language' => 'vi' // Bắt buộc nếu API của module trên site đa ngôn ngữ
    'mst' => '0101216710',
    'id' => 3736, //dạng số
];
```

* `mst`: Mã số thuế của nhà thầu
* `id`: ID của KQLCNT trên hệ thống dauthau.info

### Dữ liệu trả về nếu API truy cập thành công
```json
{
    "status": "success",
    "code": "0000",
    "message": "",
    "total_elements": 3,
    "content": [
        {
            "goods_name": "Tờ rơi tuyên truyền quy trình sản xuất rau an toàn",
            "sign_product": "Kích thước: 21cm*29,7cm khổ A4",
            "number_bid": "30000",
            "unit_cal": "Tờ",
            "description": "Chất liệu: Loại giấy: Coucher’s 250gsm/m2; Out kẽm CTP, in 4 màu 2 mặt bằng mực nhật hoặc tương đương, cán bóng 2 mặt, gia công gập 3",
            "origin": "Việt Nam",
            "capacity": null,
            "bid_price": "4.950",
            "note": ""
        },
        {
            "goods_name": "Tờ rơi tuyên truyền quy trình sản xuất rau hữu cơ",
            "sign_product": "Kích thước: 21cm*29,7cm khổ A4",
            "number_bid": "6000",
            "unit_cal": "Tờ",
            "description": "Chất liệu: Loại giấy: Coucher’s 250gsm/m2; Out kẽm CTP, in 4 màu 2 mặt bằng mực nhật hoặc tương đương, cán bóng 2 mặt, gia công gập 3",
            "origin": "Việt Nam",
            "capacity": null,
            "bid_price": "4.950",
            "note": ""
        },
        {
            "goods_name": "Sửa biển tuyên truyền vùng đủ điều kiện sản xuất rau an toàn",
            "sign_product": "Kích thước 1,22 x 2,44 m",
            "number_bid": "195",
            "unit_cal": "Cái",
            "description": "Chất liệu: Thép mạ kẽm, khung sắt, in 4 mầu, cán 1 mặt (vùng sản xuất rau địa bàn thành phố Hà Nội)",
            "origin": "Việt Nam",
            "capacity": null,
            "bid_price": "1.000.000",
            "note": ""
        }
    ]
}
```
#### total_elements (Tổng số dữ liệu sẽ trả về)
#### content (mảng dữ liệu cần quan tâm)
* `goods_name`: Tên hàng hoá
* `sign_product`: Ký hiệu nhãn mác sản phẩm
* `number_bid`: Khối lượng mời thầu
* `unit_cal`: Đơn vị tính
* `description`: Mô tả sản phẩm
* `origin`: Xuất xứ
* `capacity`: Công suất
* `bid_price`:Giá dự thầu
* `note`: Ghi chú

#### Các mã lỗi
* `2001`: No data input - Không có MST hoặc ID KQLCNT
* `2002`: Error mst not regulations: Mã số thuế không đúng định dạng
* `2003`: Error mst not register: chưa đăng ký MST
* `2004`: Error not bidding result: Không có kết quả lựa chọn nhà thầu
* `2005`: No data ResultGoods: Không có dữ liệu trả về
* `2009`: Error, Contact Admin: Lỗi chưa xác định
