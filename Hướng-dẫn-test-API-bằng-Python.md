**Lưu ý: Ở bài viết này hướng dẫn test API GetDetailTbmt bằng Python, bạn cần cài đặt Python và các thư viên requests, hashlib, time trước khi test**


Bước 1: Tạo file đặt tên là testapi.py

Bước 2: Trong file testapi.py, điền nội dung mã code như sau (phương thức xác thực để lấy key là md5_verify trên hệ thống DauThau.info):
*Lưu ý : bắt buộc phải có dấu "_" (gạch dưới/underscore) giữa $apisecret và $timestamp*

```py
import requests
import hashlib
from time import time

#Khoá truy cập (Thay đổi theo mã mà quý khách lấy tại https://api.dauthau.asia/api.php)
apikey = 'g9UH6wfD0rX4E1G050IYB93E07gExxx'

#Mã bí mật (Thay đổi theo mã mà quý khách lấy tại https://api.dauthau.asia/api.php)
apisecret = 'p58D8ln262pVT18w9bZEL3RtC6jaxxx'

#Đường dẫn (giá trị này giữ nguyên)
apiurl = 'https://api.dauthau.asia/api.php'

agent = 'NukeViet Remote API Lib'
request_data = {
    # Tham số bắt buộc
    'apikey': apikey,
    'language': 'vi',
    'module': '',
    'action': 'GetDetailTbmt',  # Tên API cần gọi
    'id': 1200626  # id của tbmt bên dauthau.asia
}

timestamp = int(time())
temp = "_"
data_to_hash = (apisecret + temp + str(timestamp)).encode('utf-8')
hashed_secret = hashlib.md5(data_to_hash).hexdigest()
request_data['hashsecret'] = hashed_secret
request_data['timestamp'] = timestamp

headers = {'User-Agent': agent}

response = requests.post(apiurl, data=request_data, headers=headers, verify=True)
responsive = response.json()

print(responsive)
```

Bước 3: Mở cmd chứa file python, gõ `python testapi.py` có dạng như sau và bấm Enter

![image](https://github.com/vinades/api.dauthau.info/assets/65168430/8f6eaa10-2e4c-4cb1-9897-c7caffbe09e4)

Nếu dữ liệu trả về dạng sau là đã kết nối và lấy dữ liệu thành công

![image](https://github.com/vinades/api.dauthau.info/assets/65168430/7754bf70-a167-41ce-8569-6a8c6a20ac10)

- Nếu kết quả trả về là lỗi thì quý khách có thể kiểm tra mã lỗi tại [Mã lỗi chung](https://github.com/vinades/api.dauthau.info/wiki/M%C3%A3-l%E1%BB%97i-chung)