### Tác dụng

Lấy các thông tin chi tiết của Kqmt

#### Tham số có thể truyền vào:

**Request Parameters**
|Parameter|Type|Description|Required|Default|
|:-------|:-------|:-----|:-----|:-----|
|apikey|string|Khóa truy cập|Required||
|timestamp|int|Thời gian hiện tại dạng 11 số|Required||
|hashsecret|string|Mã bí mật đã được băm|Required||
|language|varchar(02)|Ngôn ngữ trả về (Chấp nhận giá trị 'vi' hoặc 'en')|Required||
|action|string| "GetDetailKqmt"|Required||
|id|varchar(15)|id kqmt của Kqmt bên DauThau.info|Required||

- hashsecret: Mã bí mật mỗi lần resquest, thường có 2 cách băm:
1. password_hash($apisecret . '_' . $timestamp, PASSWORD_DEFAULT) với phương thức xác thực là password_verify
2. md5($apisecret . '_' . $timestamp) với phương thức xác thực là md5_verify

Ví dụ viết bằng PHP:
```
$request = [
    'apikey' => '...', // Khóa được cung cấp
    'timestamp' => '...', // Thời gian resquest sai lệch với giờ máy chủ không quá 5 giây
    'hashsecret' => '...', // 
    'action' => 'GetDetailKqmt', // Tên API được list bên dưới
    'id' => 1, //id kqmt của Kqmt bên DauThau.info
];
```

* `id`: id kqmt của Kqmt bên DauThau.info

### Dữ liệu trả về nếu API truy cập thành công

```json
{
    "status": "success",
    "code": "0000",
    "message": "",
    "content": {
        "goi_thau": "Trang bị thay thế máy lạnh cũ hư hỏng cho các trạm node và trạm lưu lượng cao khu vực Đài VT Tiền Giang, Đài VT Cần Thơ thuộc Trung tâm mạng lưới MobiFone miền Nam
 - năm 2023",
        "so_tbmt": "IB2300069324-00",
        "chu_dau_tu": null,
        "ben_moi_thau": "TRUNG TÂM MẠNG LƯỚI MOBIFONE MIỀN NAM-CHI NHÁNH TỔNG CÔNG TY VIỄN THÔNG MOBIFONE",
        "id_loai": "Hàng hóa",
        "phuongthuc": "Một giai đoạn hai túi hồ sơ",
        "id_khlcnt": "PL2300041453",
        "contract_period": 120,
        "hinh_thuc_lc": "Đấu thầu rộng rãi",
        "hinh_thuc_hd": "Theo đơn giá cố định",
        "thoi_diem_mo_thau": "2023-05-12T09:30:00",
        "thoi_diem_hoan_thanh": "2023-05-12T09:35:49",
        "gia_goi_thau": 14286131640,
        "so_luong_nha_thau": 7,
        "danhgia_gia": "",
        "danhgia_kt": "Chấm điểm",
        "ly_do_huy": "",
        "bid_estimate_price": 0,
        "title_khlcnt": "Bảo dưỡng, sửa chữa trụ sở Ủy ban MTTQ Việt Nam tỉnh Thái Bình",
        "trang_thai_title": null,
        "gia_goi_thau_format": "14.286.131.640 VND",
        "business": {
            "1": {
                "id": 1,
                "ten_nha_thau": "CÔNG TY CỔ PHẦN THƯƠNG MẠI VÀ SẢN XUẤT HỢP PHÁT",
                "so_dkkd": "vn0101373921",
                "gia_du_thau": 5096636000,
                "gia_sau_giam": 5045669640,
                "tyle_giamgia": "1",
                "hieu_luc_hsdxtc": 120,
                "hieu_luc_bao_dam": 150,
                "thoi_gian_thuc_hien": "120 Ngày",
                "bao_dam": 165000000
            },
            "2": {
                "id": 2,
                "ten_nha_thau": "CÔNG TY TNHH XÂY DỰNG - KỸ THUẬT ĐIỆN SÔNG TIỀN",
                "so_dkkd": "vn1500977758",
                "hieu_luc_hsdxtc": 120,
                "hieu_luc_bao_dam": 120,
                "thoi_gian_thuc_hien": "120 Ngày",
                "bao_dam": 165000000
            },
            "3": {
                "id": 3,
                "ten_nha_thau": "CÔNG TY CỔ PHẦN ĐIỆN  MÁY R.E.E",
                "so_dkkd": "vn0304138049",
                "hieu_luc_hsdxtc": 120,
                "hieu_luc_bao_dam": 150,
                "thoi_gian_thuc_hien": "120 Ngày",
                "bao_dam": 165000000
            },
            "4": {
                "id": 4,
                "ten_nha_thau": "CÔNG TY TNHH ELECENTER",
                "so_dkkd": "vn0314094231",
                "hieu_luc_hsdxtc": 120,
                "hieu_luc_bao_dam": 150,
                "thoi_gian_thuc_hien": "120 Ngày",
                "bao_dam": 165000000
            },
            "5": {
                "id": 5,
                "ten_nha_thau": "CÔNG TY TNHH THƯƠNG MẠI VÀ DỊCH VỤ THUẬN THIÊN VƯỢNG",
                "so_dkkd": "vn0401438746",
                "hieu_luc_hsdxtc": 120,
                "hieu_luc_bao_dam": 150,
                "thoi_gian_thuc_hien": "120 Ngày",
                "bao_dam": 165000000
            },
            "6": {
                "id": 6,
                "ten_nha_thau": "TỔNG CÔNG TY CỔ PHẦN CÔNG TRÌNH VIETTEL",
                "so_dkkd": "vn0104753865",
                "hieu_luc_hsdxtc": 120,
                "hieu_luc_bao_dam": 150,
                "thoi_gian_thuc_hien": "120 Ngày",
                "bao_dam": 165000000
            },
            "7": {
                "id": 7,
                "ten_nha_thau": "CÔNG TY CỔ PHẦN QUỐC TẾ VNLIGHT",
                "so_dkkd": "vn0401662610",
                "hieu_luc_hsdxtc": 120,
                "hieu_luc_bao_dam": 151,
                "thoi_gian_thuc_hien": "120 Ngày",
                "bao_dam": 165000000
            }
        }
    },
    "is_pay": 1
}

```
#### content (mảng dữ liệu cần quan tâm)

* `goi_thau`: Tên gói thầu
* `so_tbmt`: Số tbmt
* `chu_dau_tu`: Chủ đầu tư
* `ben_moi_thau`: Bên mời thầu
* `id_loai`: Loại
* `phuongthuc`: Phương thức
* `id_khlcnt`: Mã KHLCNT
* `contract_period`: Thời gian thực hiện hợp đồng
* `hinh_thuc_lc`: Hình thức LCNT
* `hinh_thuc_hd`: Hình thức HĐ
* `thoi_diem_mo_thau`: Thời điểm mở thầu
* `thoi_diem_hoan_thanh`: Thời điểm hoàn thành
* `gia_goi_thau`: Giá gói thầu
* `so_luong_nha_thau`: Số lượng nhà thầu
* `danhgia_gia`: Đánh giá giá
* `danhgia_kt`: Đánh giá kỹ thuật
* `ly_do_huy`: Lý do huỷ
* `bid_estimate_price`: Dự toán gói thầu
* `title_khlcnt`: Tên kế hoạch LCNT
* `gia_goi_thau_format`: giá gói thầu format
* `business`: Mảng chứa danh sách nhà thầu tham dự
1. id: Số thứ tự
2. ten_nha_thau: Tên nhà thầu
3. so_dkkd: Số đăng ký kinh doanh
4. gia_du_thau: Giá dự thầu
5. gia_sau_giam: Giá dự thầu sau khi giảm
6. tyle_giamgia: Tỷ lệ giảm giá dự thầu (%)
7. hieu_luc_hsdxtc: Hiệu lực HSĐXKT
8. hieu_luc_bao_dam: Hiệu lực BĐDT
9. thoi_gian_thuc_hien: Thời gian thực hiện
10. bao_dam: Bảo đảm dự thầu
#### Các mã lỗi
* `1002`: No data!!! - Không có dữ liệu trả về
* `1003`: No data input - Không có số tbmt
* `1009`: Error, Contact Admin - Lỗi hệ thống chưa xác định