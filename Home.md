# Hướng dẫn  gọi API api.dauthau.info

Để lấy dữ liệu dauthau.info có thể thực hiện qua API, Bạn cần đăng ký [gói phần mềm API](https://dauthau.asia/about/gioi-thieu-tinh-nang.html#API) của phần mềm [Dauthau.info](https://dauthau.asia/).


# Danh sách các API của gói phần mềm API
|STT|Tên API|Mô tả|Hoàn thành|
|:-------|:-------|:-----|:-----|
|1|[GetDetailKqlcnt](/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-GetDetailKqlcnt)|Lấy các thông tin chi tiết của Kqlcnt|23/02/2023|
|2|[GetDetailTbmt](/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-GetDetailTbmt)|Lấy các thông tin chi tiết của TBMT|23/02/2023|
|3|[ListAllKqlcnt](/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListAllKqlcnt)|Lấy các thông tin danh sách KQLCNT|23/02/2023|
|4|[ListAllTbmt](/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListAllTbmt)|Lấy các thông tin danh sách TBMT|23/02/2023|
|5|[ListBusinessReg](/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListBusinessReg)|Kiểm tra xem MST doanh nghiệp có trên hệ thống dauthau.info chưa|23/02/2023|
|6|[ListCrawsResult](/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListCrawsResult)|Lấy danh sách KQLCNT mới bóc về|23/02/2023|
|7|[ListKQLCNT](/vinades/api.dauthau.info/wiki//Hướng-dẫn-sử-dụng-API-ListKQLCNT)|Lấy các thông tin về KQLCNT của doanh nghiệp có MST nhập vào trúng thầu|23/02/2023|
|8|[ListResultGoods](/vinades/api.dauthau.info/wiki/Hướng-dẫn-sử-dụng-API-ListResultGoods)|Lấy dữ liệu hàng hoá của Kết quả lựa chọn nhà thầu|23/02/2023|



## Có một số lưu ý khi gọi API
1. Số request: 60 request/phút và tự động chặn 1 phút
2. Cần request API từ 1 IP cố định
