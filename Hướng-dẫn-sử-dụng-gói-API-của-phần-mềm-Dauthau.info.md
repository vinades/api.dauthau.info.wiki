## ​Bắt đầu với hệ thống.
Sau khi đọc tài liệu này, bạn có khả năng:
1. Truy cập vào hệ thống.
1. Cập nhật, theo dõi các role api mà mình đăng ký

Đường dẫn chính thức: [https://api.dauthau.asia/](https://api.dauthau.asia/)

![image](https://user-images.githubusercontent.com/65168430/220839953-fa9aa495-b6f9-4fd3-a81d-cd2c240742fb.png)
 
## Đăng nhập vào hệ thống
* Khi bạn thấy màn hình đăng nhập của hệ thống, bạn hãy nhập **Tên đăng nhập (username)** vào ô **Bí danh**, nhập **Mật khẩu (password)** và ô **Mật khẩu** và bấm **Đăng nhập**.
> _Lưu ý: Tài khoản để đăng nhập là tài khoản mà bạn đã đăng ký gói API PRO tại DauThau.asia._
 

## Quản lý API
* Sau khi đăng nhập thành công, bạn sẽ được chuyển đến trang Quản lý tài khoản. Hãy bấm vào nút 
![11](https://user-images.githubusercontent.com/65168430/219321998-1388983e-8b70-40ae-8fc6-cc4375f54e28.png) để vào trang quản lý API.
 
* Sau khi được chuyển trang, quý khách sẽ thấy 2 nút 
![12](https://user-images.githubusercontent.com/65168430/219322208-a818f22c-6380-4efb-927e-b3b75ac44fa6.png)
 và ![13](https://user-images.githubusercontent.com/65168430/219322229-a2a585e9-303a-45f2-bb3c-bba06440bac0.png), trong đó:
   - **Các API-role công cộng**: Là các API-role mà nhà phát triển mở miễn phí cho mọi người cùng sử dụng.
   - **Các API-role được chỉ định**: Là API-role mà bạn đã được cấp sau khi đăng ký gói API-PRO.
* Tiếp theo, khi bấm vào Các API-role được chỉ định, hệ thống sẽ hiển thị danh sách API-role như hình bên dưới.
![image](https://user-images.githubusercontent.com/65168430/220840103-285abd55-de05-4696-8a9a-f1d67c638180.png)

* Trong đó:
   - **Danh sách các API-role**: Tên API-role
   - **Các API**: Số API được phép truy cập tại role này, khi click vào ta có 1 bảng hiển thị danh sách với tên các API
![5](https://user-images.githubusercontent.com/65168430/219323046-4370adb4-2694-436f-9a32-3c2036402829.png)
   - **Trạng thái API-role**: Có thể là Hoạt động hoặc Đình chỉ
   - **Trạng thái người sử dụng**: Thường là Đã kích hoạt
   - **Bắt đầu**: Thời gian bắt đầu được phép gọi API
   - **Kết thúc**: Thời gian kết thúc được phép gọi API
   - **Hạn ngạch**: Chỗ này chỉ số lần được gọi API (thường là Không giới hạn)
   - **Số lần gọi API-role**: Tổng số lần đã gọi API của role này
   - **Gọi API-role gần đây**: Thời điểm gọi API-role gần đây nhất
 
## Sử dụng API-role
* Bước 1: Khi bấm vào nút ![6](https://user-images.githubusercontent.com/65168430/219323112-28141a0c-59d2-448d-8cda-292f1182550b.png), hệ thống sẽ hiển thị 2 phương thức xác thực, khách hàng có thể tuỳ ý chọn
![7](https://user-images.githubusercontent.com/65168430/219323164-66e185a5-e487-4a9d-85b5-bc17ea11c475.png)

* Bước 2.1: Khách hàng click vào ![8](https://user-images.githubusercontent.com/65168430/219323242-ab39c6d6-bdd5-46df-a531-3984a828f4cb.png) để hệ thống sinh ra mã xác thực, bao gồm **Khoá truy cập (API_KEY)** và **Mã bí mật (API_SECRET)**
> _Lưu ý: Hai mã này quý khách cần giữ bảo mật, tránh để lộ._
* Bước 2.2: Trong trường hợp muốn xoá bỏ mã xác thực, quý khách bấm vào ![9](https://user-images.githubusercontent.com/65168430/219323300-6ea29d9c-689b-40a6-b7e2-93d1675e543a.png) để hệ thống xoá mã.
* Bước 2.3: Để bảo mật hơn, hệ thống có cấu hình chỉ cho phép gọi API-role ở một số địa chỉ IP nhất định, để kích hoạt tính năng này cần khai báo các địa chỉ IP được cách nhau bởi dấu phẩy
![10](https://user-images.githubusercontent.com/65168430/219323528-749b91d4-bf72-41df-8a94-3e2999c8cfaf.png)

Như vậy, quý khách hàng đã nắm được cách sử dụng các tính năng cơ bản của hệ thống.​

# Hướng dẫn test API
Quý khách có thể tham khảo 2 cách sau:
* [Hướng dẫn test API với Postman](/vinades/api.dauthau.info/wiki/Hướng-dẫn-test-API-với-Postman) 
* [Hướng dẫn test API bằng PHP](/vinades/api.dauthau.info/wiki/Hướng-dẫn-test-API-bằng-PHP)
* [Hướng dẫn test API bằng Python](/vinades/api.dauthau.info/wiki/Hướng-dẫn-test-API-bằng-Python)
> _Lưu ý: Nếu dùng PHP thì nên sử dụng phương thức xác thực password_verify, còn lại nên dùng md5_verify._

# Danh sách các API của gói API-PRO
|STT|Tên API|Mô tả|Hoàn thành|
|:-------|:-------|:-----|:-----|
|1|[GetDetailKqlcnt](/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-GetDetailKqlcnt)|Lấy các thông tin chi tiết của Kqlcnt|23/02/2023|
|2|[GetDetailTbmt](/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-GetDetailTbmt)|Lấy các thông tin chi tiết của TBMT|23/02/2023|
|3|[GetDetailLots](/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-GetDetailLots)|Lấy các thông tin chi tiết của bảng phân lô TBMT|21/04/2025|
|4|[ListAllKqlcnt](/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListAllKqlcnt)|Lấy các thông tin danh sách KQLCNT|23/02/2023|
|5|[ListAllTbmt](/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListAllTbmt)|Lấy các thông tin danh sách TBMT|23/02/2023|
|6|[ListBusinessReg](/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListBusinessReg)|Kiểm tra xem MST doanh nghiệp có trên hệ thống dauthau.info chưa|23/02/2023|
|7|[ListCrawsResult](/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListCrawsResult)|Lấy danh sách KQLCNT mới bóc về|23/02/2023|
|8|[ListKQLCNT](/vinades/api.dauthau.info/wiki//Hướng-dẫn-sử-dụng-API-ListKQLCNT)|Lấy các thông tin về KQLCNT của doanh nghiệp có MST nhập vào trúng thầu|23/02/2023|
|9|[ListResultGoods](/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListResultGoods)|Lấy dữ liệu hàng hoá của Kết quả lựa chọn nhà thầu|23/02/2023|
|10|[ListAllKhlcnt](https://github.com/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListAllKhlcnt)|Lấy các thông tin danh sách KHLCNT|20/09/2023|
|11|[GetDetailKhlcnt](https://github.com/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-GetDetailKhlcnt)|Lấy các thông tin chi tiết của Khlcnt|20/09/2023|
|12|[ListAllDadtpt](https://github.com/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListAllDadtpt)|Lấy các thông tin danh sách Dự án đầu tư phát triển|20/09/2023|
|13|[GetDetailDadtpt](https://github.com/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-GetDetailDadtpt)|Lấy các thông tin chi tiết của Dự án|20/09/2023|
|14|[ListAllKqmt](https://github.com/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListAllKqmt)|Lấy các thông tin danh sách KQMT|20/09/2023|
|15|[GetDetailKqmt](https://github.com/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-GetDetailKqmt)|Lấy các thông tin chi tiết của Kqmt|20/09/2023|
|16|[ListAllSolicitor](https://github.com/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListAllSolicitor)|Lấy các thông tin danh sách Bên mời thầu|20/09/2023|
|17|[GetDetailSolicitor](https://github.com/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-GetDetailSolicitor)|Lấy các thông tin chi tiết của Bên mời thầu|20/09/2023|
|18|[ListAllBusiness](https://github.com/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListAllBusiness)|Lấy các thông tin danh sách Nhà thầu|20/09/2023|
|19|[GetDetailBusiness](https://github.com/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-GetDetailBusiness)|Lấy các thông tin chi tiết của Nhà thầu|20/09/2023|
|20|[GetRelatedInfoByTbmt](https://github.com/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-GetRelatedInfoByTbmt)|Lấy các ID thông tin liên quan đến gói thầu theo Số TBMT|02/06/2025|
|21|[ListPlanSubdivision](https://github.com/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListPlanSubdivision)|Lấy danh sách phần/lô của các gói thầu theo KHLCNT|21/11/2025|