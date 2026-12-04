TRANG THÔNG TIN SINH VIÊN VÀ SẢN PHẨM
Hạng mục	Nội dung
Họ và tên	Lê Ngọc Tú
Mã sinh viên	K225480106069
Lớp	K59KMT
Học phần	Phát triển ứng dụng trên nền web
Thư mục gốc / Project	BTL_LeNgocTu_K225480106069
Website 1	https://k59kmt.ngoctu123.id.vn
Website 2	https://kmt.ngoctu123.id.vn
Endpoint API	https://kmt.ngoctu123.id.vn/api/tacke
Mã nguồn	https://github.com/LNtu2004/BTL-Le-Ngoc-Tu

# BÀI TẬP LỚN Phát triển ứng dụng trên nền web 
# Lê Ngọc Tú - K225480106069
# I. NỘI DUNG YÊU CẦU CHUYÊN MÔN
Bài tập 1: Xây dựng hạ tầng máy chủ và triển khai đa tên miền (Multi-domain Hosting)
Thiết lập môi trường hệ điều hành: Khởi tạo môi trường ảo hóa Linux OS (lựa chọn một trong các nền tảng: Hyper-V, VirtualBox, VMware hoặc WSL).

Cài đặt công cụ điều phối container: Cài đặt và cấu hình hoàn chỉnh Docker cùng Docker Compose trên hệ điều hành vừa thiết lập.

Triển khai hệ thống dịch vụ (Microservices): Sử dụng docker-compose.yml để khởi chạy đồng thời các dịch vụ: nginx, nodered, mariadb, phpmyadmin và cloudflared (yêu cầu sử dụng tên miền thực tế).

Cấu hình Web Server (Reverse Proxy / Virtual Host): Cấu hình Nginx để vận hành độc lập 02 website tĩnh hoặc động tương ứng với 02 tên miền (hoặc tên miền phụ) khác nhau.

Bài tập 2: Xây dựng và tích hợp dịch vụ API (Thực hiện kế thừa trên hạ tầng Bài tập 1)
Phát triển Backend API: Sử dụng Node-RED (kết hợp các node http in, function, http response) để xây dựng một RESTful API đơn giản với thuật toán xử lý dữ liệu do sinh viên tự thiết kế.

Ví dụ minh họa Endpoint: [https://tnut.cuong.id.vn/api/tacke](https://tnut.cuong.id.vn/api/tacke)

Định dạng dữ liệu JSON phản hồi:

JSON
{
  "ok": 1,
  "msg": "thành công",
  "dssv": [
    {"name": "Cốp", "money": 123},
    {"name": "David", "money": 456}
  ]
}
Định tuyến API qua Reverse Proxy: Cấu hình Nginx (sử dụng location và proxy_pass) để định tuyến yêu cầu từ phía Client tới dịch vụ Node-RED, đảm bảo giao diện Web có thể gọi API thông qua JavaScript mà không gặp lỗi bảo mật (như CORS hoặc Mixed Content).

Tích hợp Frontend: Lập trình mã nguồn JavaScript (sử dụng fetch API hoặc AJAX) nhúng vào trang HTML để gửi yêu cầu, nhận dữ liệu JSON từ API trên và hiển thị kết quả trực quan lên giao diện người dùng.

II. QUY CÁCH THỰC HIỆN VÀ TIÊU CHUẨN ĐÁNH GIÁ
1. Tính định danh và xác thực sản phẩm
Cấu trúc dự án: Tên dự án (project name) và toàn bộ thư mục gốc làm việc bắt buộc phải chứa họ tên hoặc mã sinh viên (Ví dụ: BTL_Web_NguyenVanA).

Nội dung hiển thị: Giao diện của cả 02 website phải thể hiện rõ thông tin cá nhân của sinh viên thực hiện (Họ và tên, Mã sinh viên, Lớp, Tên học phần).

Triển khai thực tế: Cả 02 bài tập bắt buộc sử dụng tên miền phụ (sub-domain) thật, được định tuyến công khai ra Internet thông qua Cloudflare Tunnel (cloudflared).

2. Minh chứng quá trình thực hiện
Sinh viên phải ghi chép chi tiết quy trình thực hiện theo từng bước (kèm các đoạn mã cấu hình tiêu biểu như docker-compose.yml, tệp cấu hình nginx.conf, mã nguồn HTML/JS).

Quy chuẩn hình ảnh: Phải có ảnh chụp màn hình minh chứng cho từng giai đoạn cấu hình và kết quả vận hành thực tế trên trình duyệt qua tên miền thật.

Yêu cầu kỹ thuật: Chụp toàn bộ màn hình (Full-screen) để hiển thị rõ thanh địa chỉ trình duyệt (URL), thanh tác vụ (Taskbar) cùng ngày giờ hệ thống. Tuyệt đối nghiêm cấm việc chỉnh sửa, cắt ghép hình ảnh bằng phần mềm đồ họa (Photoshop, v.v.).

Tổng kết học thuật: Kết thúc mỗi bài tập, sinh viên phải viết mục "Tổng kết và bài học kinh nghiệm" nhằm phân tích các lỗi kỹ thuật đã gặp phải, phương pháp khắc phục và kiến thức rút ra.

# II. Bài làm
# Bài 1
1. Mục tiêu

Xây dựng môi trường máy chủ Linux sử dụng Docker và Docker Compose để triển khai đồng thời nhiều dịch vụ:

Nginx
Node-RED
MariaDB
phpMyAdmin
Cloudflared

Đồng thời cấu hình Nginx vận hành độc lập hai website trên hai tên miền:

https://k59kmt.ngoctu123.id.vn
https://kmt.ngoctu123.id.vn

2.  Khởi tạo môi trường ảo hóa Linux OS 
Em sử dụng công cụ WSL để làm bài trên.
# Cài đặt 
Mở PowerShell (Run as Administrator) và chạy lệnh: " wsl --install " Sau khi cài xong bạn cần khơi động lại máy, mở lại máy tính mình thì nó sẽ hiện cửa sổ giao diện sẽ như này : 
<img width="1357" height="828" alt="image" src="https://github.com/user-attachments/assets/e5071894-488b-4f90-932b-0b9776c4a52e" />
3.Chuẩn bị hệ thống  
Bước 1: 
Mở ứng dụng WSL lên nhập lệnh " pwd" và " docker --version " và " lsb_release -a " . Ba lệnh này sẽ hiển thị đường dẫn thư mục hiện tại mà bạn đang đứng trong terminal , kiểm tra phiên bản docker của bạn và ubuntu của WSL bạn là bản nào .

<img width="482" height="210" alt="image" src="https://github.com/user-attachments/assets/168c7942-c5e8-499b-a6a2-d8d2e2e230e3" />

Bước 2 Cài Docker
Nhập tiếp lệnh " sudo apt update " và " sudo apt install -y docker.io " Hai lệnh này sẽ cập nhật danh sách phần mềm, sau đó cài đặt tự động Docker vào môi trường Linux của bạn.

Bước 3 Kiểm tra Docker daemon
Bằng lệnh " sudo service docker start " ( nhớ nhập password lúc bạn thiết lập ubuntu nhé ! ) và " sudo docker ps "
<img width="1596" height="192" alt="image" src="https://github.com/user-attachments/assets/660937aa-5ac3-4d36-8f1b-45a03944ecad" />
Bước 4: Cài Docker Compose

Cài bằng lệnh " sudo apt install docker-compose -y "
<img width="1067" height="351" alt="Ảnh chụp màn hình 2026-12-03 222837" src="https://github.com/user-attachments/assets/c826b6fd-be5d-4d5d-885b-f84ce1845c25" />
4. Tạo project

cd ~

mkdir BTL_LeNgocTu_K225480106069

cd BTL_LeNgocTu_K225480106069

mkdir site1
mkdir site2
mkdir -p nginx/conf.d
mkdir mysql
mkdir cloudflared

Sau khi tạo xong thì ta có sơ đồ như sau:

<img width="478" height="210" alt="Ảnh chụp màn hình 2026-12-03 222737" src="https://github.com/user-attachments/assets/9e08ba23-78cf-4745-8ba0-2491dcfc67fd" />

5.Cấu hình 
Tạo file docker-compose: " nano docker-compose.yml "
Nhập 
services:

  nginx:
    image: nginx:latest
    container_name: nginx

    restart: always

    ports:
      - "80:80"

    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
      - ./nginx/conf.d:/etc/nginx/conf.d

      - ./site1:/var/www/site1
      - ./site2:/var/www/site2

  nodered:
    image: nodered/node-red

    container_name: nodered

    restart: always

    ports:
      - "1880:1880"

  mariadb:
    image: mariadb

    container_name: mariadb

    restart: always

    environment:
      MYSQL_ROOT_PASSWORD: 123456
      MYSQL_DATABASE: btl

  phpmyadmin:

    image: phpmyadmin/phpmyadmin

    container_name: phpmyadmin

    restart: always

    ports:
      - "8080:80"

    environment:
      PMA_HOST: mariadb
 
    cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    restart: unless-stopped
    command: tunnel run --token eyJhIjoiOTBjNjQ5ZjI0YjFlYmFjZGFmNWM1NmM2OGI2MTA0ZWEiLCJ0IjoiNGRjODhmODAtZjMyYi00MDVkLThiZGItMGE4MTMzMjJhZTQ4IiwicyI6Ik9EQXlOV00yTmpNdFpqZ3dNeTAwWm1VMExUa3dPV1F0TTJRNE5UWmtaVFUyTTJNeFkyWTBORGs0TlRndE0yTXlaUzAwWkdVMExXRTFOak10T1RNek5UUm1OMk0wWm1FNSJ9

Sau đó tạo nginx.conf chạy " nano nginx/nginx.conf " và nhập lệnh :

 events {}

http {

    include /etc/nginx/conf.d/*.conf;

} 

Rồi tạo Virtual Host web 1 chạy " nano nginx/nginx.conf " và nhập lệnh :

server {

    listen 80;

    server_name k59kmt.ngoctu123.id.vn;

    root /var/www/site1;

    index index.html;

}

Tạo tiếp ở web 2 chạy " nano nginx/conf.d/kmt.conf " và cũng nhập lệnh :

server {

    listen 80;

    server_name kmt.ngoctu123.id.vn;

    root /var/www/site2;

    index index.html;

}

6 Tạo tiêu đề cho nó in ra màn hình ở web 1 và 2 
# Web 1 
Nhập " nano site1/index.html " nó sẽ mở 1 giao diện rồi ta nhập lệnh dưới vào 
<html>
<head>
<meta charset="UTF-8">
<title>K59KMT</title>
</head>

<body>

<h1>LÊ NGỌC TÚ</h1>

<p>Mã sinh viên: K225480106069</p>

<p>Lớp: K59 KMT</p>

<p>Xin chào các bạn của tôi</p>

<h2>Website số 1</h2>

</body>
</html>

# Web 2 
Nhập " nano site2/index.html " làm nó như trên 
 
<html>
<head>
<meta charset="UTF-8">
<title>KMT</title>
</head>

<body>

<h1>LÊ NGỌC TÚ</h1>

<p>Mã sinh viên: K225480106069</p>

<p>Lớp: K59 KMT</p>

<p>Hoan nghênh hoan nghênh</p>

<h2>Website số 2</h2>

</body>
</html>
Ảnh minh chứng :
<img width="1920" height="402" alt="image" src="https://github.com/user-attachments/assets/e3b5f643-3194-463d-83f8-d2229f272b0d" />
<img width="1920" height="386" alt="image" src="https://github.com/user-attachments/assets/b625153e-beae-4f79-b8a1-1ad625aa97b0" />
<img width="1920" height="974" alt="Ảnh chụp màn hình 2026-12-03 233053" src="https://github.com/user-attachments/assets/060f3511-0ff9-4fdc-802e-bae687287dc8" />
<img width="1920" height="980" alt="Ảnh chụp màn hình 2026-12-03 233150" src="https://github.com/user-attachments/assets/f0285573-7859-45f4-8d32-75b0b335523e" />
<img width="1920" height="915" alt="Ảnh chụp màn hình 2026-12-04 002523" src="https://github.com/user-attachments/assets/ff74a568-a4bf-40da-90b4-9b274dc9e464" />
Sơ đồ cây và các hoạt động chạy được:
<img width="1920" height="564" alt="Ảnh chụp màn hình 2026-12-04 015629" src="https://github.com/user-attachments/assets/4ed73a90-fcdf-4eb3-b62a-cd2c85444f1f" />
<img width="686" height="345" alt="image" src="https://github.com/user-attachments/assets/5f828fe9-91e1-48b6-9458-cf097e3634c2" />

# III Kết luận 
Trong bài tập này, em đã xây dựng thành công môi trường máy chủ trên Linux (WSL Ubuntu), cài đặt và cấu hình Docker, Docker Compose để triển khai đồng thời nhiều dịch vụ bao gồm Nginx, Node-RED, MariaDB, phpMyAdmin và Cloudflare Tunnel. Hệ thống được triển khai theo mô hình container hóa giúp việc quản lý, cấu hình và mở rộng dịch vụ trở nên thuận tiện hơn.

Em đã cấu hình thành công Nginx với cơ chế Virtual Host để vận hành độc lập hai website trên hai tên miền thực tế:

k59kmt.ngoctu123.id.vn
kmt.ngoctu123.id.vn

Thông qua Cloudflare Tunnel, các website đã được công khai ra Internet mà không cần cấu hình NAT hoặc mở cổng trên modem.

# Bài 2
Bước 1: Mở Node-RED
Thông qua web " http://localhost:1880 "

Bước 2: Tạo API
Kéo 3 node ra ngoài gồm : http in , function , http response.
Với node 1 thì chỗ url ta thêm " /tacke " , 
node 2 ta thêm 
"{
  "ok": 1,
  "msg": "Thành công",
  "dssv": [
    {
      "name": "Lê Ngọc Tú",
      "msv": "K225480106069",
      "money": 1000
    },
    {
      "name": "Nguyễn Văn A",
      "msv": "123456",
      "money": 2000
    }
  ]
}"
Còn node 3 ta để mặc định .
<img width="1920" height="967" alt="image" src="https://github.com/user-attachments/assets/a636f42d-71ff-49f6-9c57-7d374d07d3b2" />
<img width="1916" height="963" alt="image" src="https://github.com/user-attachments/assets/befd5c3f-6e5a-4cc1-be51-1252e2a4e71e" />
Bước 3 Sau đó nối nó với nhau từ trái qua phải rồi nhấn deloy là được
<img width="1920" height="967" alt="image" src="https://github.com/user-attachments/assets/e4540737-93e4-4651-ac9e-d72c74d89aab" />
Kiểm tra api tacke xem nó có trả về đúng dữ liệu mà ta nhập vô function hay không qua web " http://localhost:1880/tacke "
<img width="1920" height="450" alt="Ảnh chụp màn hình 2026-12-04 032834" src="https://github.com/user-attachments/assets/00850c81-a1df-40d6-8034-dcf4a43da145" />

Bước 4: Reverse Proxy qua Nginx
Mở WSL nhập " nano nginx/conf.d/kmt.conf " và nhập lệnh :
server {

    listen 80;

    server_name kmt.ngoctu123.id.vn;

    root /var/www/site2;

    index index.html;

    location /api/ {

        proxy_pass http://nodered:1880/;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

    }
}

Bước 5: Test API qua Domain 
Ta sẽ kiểm tra nó qua domain của chính chúng ta nhưng thêm đuôi /api/tacke xem nó hoạt động không hay lỗi gì không 
<img width="1920" height="486" alt="Ảnh chụp màn hình 2026-12-04 032846" src="https://github.com/user-attachments/assets/bfa7d3db-d559-4b91-a537-acb101e687e3" />
Vậy là nó không có lỗi gì hết hoạt động được 
Bước 6: Frontend Javascript
Vẫn ở WSL ta nhập " nano site2/index.html " để vố test xem nó có frontend được không ta nhập lệnh này rồi kiểm tra 
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Bài tập lớn Node-RED API</title>
</head>

<body>

<h1>LÊ NGỌC TÚ</h1>

<p>MSSV: K225480106069</p>

<h2>Danh sách sinh viên</h2>

<button onclick="loadData()">
Tải dữ liệu
</button>

<div id="result"></div>

<script>

async function loadData(){

    const response =
        await fetch('/api/tacke');

    const data =
        await response.json();

    let html = '';

    data.dssv.forEach(item => {

        html += `
        <div>
            <b>${item.name}</b>
            -
            ${item.msv}
            -
            ${item.money}
        </div>
        `;
    });

    document
    .getElementById('result')
    .innerHTML = html;
}

</script>

</body>
</html>

Lưu ý : 2 lệnh trên ta nhớ restart nó nhé!
Ta kiểm tra nó qua chính web chúng ta lun " https://kmt.ngoctu123.id.vn "
<img width="1920" height="602" alt="image" src="https://github.com/user-attachments/assets/bc90cf0f-2f0b-4c23-8a79-a6053fef4900" />

Đã hoạt động được nhưng ta thử xem nút tải dữ liệu có hoạt động hay không

<img width="1920" height="653" alt="Ảnh chụp màn hình 2026-12-04 040004" src="https://github.com/user-attachments/assets/0ddc60fe-7791-4a84-8152-f911584cb9d1" />

# Kết luận 
Trong bài tập này, em đã phát triển thành công một dịch vụ RESTful API bằng Node-RED. API được xây dựng thông qua các node HTTP In, Function và HTTP Response, cho phép xử lý dữ liệu và trả về kết quả dưới định dạng JSON. Hệ thống API được tích hợp với Nginx Reverse Proxy và sử dụng JavaScript Fetch API để giao tiếp giữa Frontend và Backend.
Thông qua việc tích hợp API vào website, người dùng có thể gửi yêu cầu từ trình duyệt, nhận dữ liệu JSON từ Node-RED và hiển thị trực quan trên giao diện web.
