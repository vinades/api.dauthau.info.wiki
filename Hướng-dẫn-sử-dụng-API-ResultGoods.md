### Tác dụng

Lấy dữ liệu hàng hoá của KQLCNT

#### Tham số có thể truyền vào:

```
$request = [
    'id' => , //dạng số
];
```

* `id`: ID của KQLCNT trên hệ thống dauthau.info

### Dữ liệu trả về nếu API truy cập thành công

```

Array
(
    [status] => success
    [code] => 0000
    [message] => 
    [content] => Array
        (
            [2631736] => Array
                (
                    [id] => 
                    [goods_name] => 
                    [sign_product] => 
                    [number_bid] => 
                    [unit_cal] => 
                    [description] => 
                    [origin] =>
                    [capacity] => 
                    [bid_price] =>
                    [note] =>
                )
        )

)
```

#### content (mảng dữ liệu cần quan tâm)

```
Array
(
    [status] => success
    [code] => 0000
    [message] => 
    [content] => Array
        (
            [0] => Array
                (
                    [goods_name] => Trueline COVID-19 Ag Rapid Test (Test phát hiện các kháng nguyên đặc hiệu đối với SARS-CoV-2)
                    [sign_product] => 
                    [number_bid] => 5000
                    [unit_cal] => 
                    [description] => Định tính phát hiện kháng nguyên SARS-CoV-2 trong mẫu ngoáy dịch tỵ hầu của người Độ nhạy tương quan >96% Độ đặc hiệu tương quan > 99%Thành phần (1 hộp) : gồm khay thử + 1 lọ đệm chiết mẫu + 25 tăm bông lấy mẫu + 25 ống chiết mẫu có nắp nhỏ giọt + 1 giá đỡ ống chiết mẫu + 1 Hướng dẫn sử dụng
                    [origin] => Công ty TNHH Medicon, Việt Nam
                    [capacity] => ĐVT: TestQuy cách đóng gói: 25 test/hộpSLH hoặc số GPNK: 1635/QĐ-BYTNăm sản xuất: 2021
                    [bid_price] => 99.750
                    [note] => Phân nhóm: 5Nhà thầu: Công ty TNHH Thương mại & Dịch vụ thiết bị y tế khoa học kỹ thuật M.E.D.I.C
                )

            [1] => Array
                (
                    [goods_name] => Humasis COVID-19 Ag test (Test phát hiện các kháng nguyên đặc hiệu đối với SARS-CoV-2 )
                    [sign_product] => 
                    [number_bid] => 10000
                    [unit_cal] => 
                    [description] => Chẩn đoán nhanh phát hiện định tính kháng nguyên SARS-CoV2 (Ag) qua mẫu ngoáy dịch tỵ hầu ở người nhiễm COVID-19Hiệu năng của sản phẩm:* Độ nhạy: 92,2% , * Độ đặc hiệu: 99,6 %. Thành phần bao gồm : Dụng cụ xét nghiệm đựng riêng trong túi nhôm,  Dung dịch đệm chiết mẫu sử dụng 1 lần,  ống có nắp, Tăm bông tiệt trùng để lấy mẫu xét nghiệm,  Hướng dẫn sử dụng
                    [origin] => Humasis CO.,LTD, Hàn Quốc
                    [capacity] => ĐVT: TestQuy cách đóng gói: 25 test/hộpSLH hoặc số GPNK: 5044/BYT-Tb-CT20212021Năm sản xuất: 2021
                    [bid_price] => 126.000
                    [note] => Phân nhóm: 4Nhà thầu: Công ty TNHH Thương Mại Trang thiết bị y tế Trung Lập.
                )
        )

)
```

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
* `1001`: No data input - Không có dữ liệu đầu vào hoặc dữ liệu không hợp lệ
* `1003`: ..... - Lỗi SQL, gửi lỗi này cho kỹ thuật để xử lý
* `1004`: Không tìm thấy danh sách hàng hoá của ID KQLCNT này