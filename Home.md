# Hướng dẫn  gọi API api.dauthau.info

Để lấy dữ liệu [Dauthau.info](https://dauthau.asia/) có thể thực hiện qua API, Bạn cần đăng ký [gói phần mềm API](https://dauthau.asia/about/gioi-thieu-tinh-nang.html#API) của phần mềm [Dauthau.info](https://dauthau.asia/).

Xem hướng dẫn chi tiết cách sử dụng [tại đây](https://github.com/vinades/api.dauthau.info/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-s%E1%BB%AD-d%E1%BB%A5ng-g%C3%B3i-API-c%E1%BB%A7a-ph%E1%BA%A7n-m%E1%BB%81m-Dauthau.info).


# Hướng dẫn gọi API bằng 1 số cách thông dụng.
1. [Gọi API bằng PHP.](https://github.com/vinades/api.dauthau.info/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-test-API-b%E1%BA%B1ng-PHP)
2. [Gọi API bằng Python.](https://github.com/vinades/api.dauthau.info/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-test-API-b%E1%BA%B1ng-Python)
3. [Gọi API bằng phần mềm Postman.](https://github.com/vinades/api.dauthau.info/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-test-API-v%E1%BB%9Bi-Postman)

## Có một số lưu ý khi gọi API
1. Số request: 60 request/phút và tự động chặn 1 phút
2. Cần request API từ 1 IP cố định
3. Sử dụng Agent Chrome hoặc ```agent = 'NukeViet Remote API Lib'```
4. Nếu truy vấn của bạn đứng sau một Proxy, vui lòng thiết lập proxy không gửi đi xác header `X-Forwarded-Host`, `X-Forwarded-Server`. Một truy vấn chứa các header đó với giá trị không nằm trong danh sách được phép, hệ thống của chúng tôi sẽ xem nó là không an toàn và từ chối truy cập

## Một số mã lỗi được quy định khi gọi API

Chi tiết [tại đây](https://github.com/vinades/api.dauthau.info/wiki/M%C3%A3-l%E1%BB%97i-chung).

# Danh sách các API của gói phần mềm API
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
