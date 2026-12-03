# BÀI TẬP LỚN – HỌC PHẦN: LẬP TRÌNH WEB

**TRƯỜNG ĐẠI HỌC KỸ THUẬT CÔNG NGHIỆP**

**KHOA ĐIỆN TỬ**

**ĐỀ TÀI:** XÂY DỰNG HẠ TẦNG MÁY CHỦ, TRIỂN KHAI ĐA TÊN MIỀN (MULTI-DOMAIN HOSTING) VÀ TÍCH HỢP DỊCH VỤ API

| Thông tin | Chi tiết | 
| ----- | ----- | 
| **Giảng viên hướng dẫn** | ThS. Đỗ Duy Cốp | 
| **Họ và tên sinh viên** | Vi Hồng Mai | 
| **Lớp** | K59KMT | 
| **MSSV** | K235480106049 | 
| **Địa điểm – Năm** | Thái Nguyên - 2026 | 

## CHƯƠNG 1. TỔNG QUAN VÀ MÔ HÌNH HỆ THỐNG

### 1.1. MỤC TIÊU

Bài tập lớn gồm hai phần nối tiếp nhau:

* **Bài tập 1:** Dựng môi trường Linux bằng WSL2 (Ubuntu) trên Windows, cài Docker và Docker Compose, chạy đồng thời 5 dịch vụ (`nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`), cấu hình Nginx chạy độc lập 02 website cho 02 tên miền phụ (`web1`, `web2`) và công khai ra Internet bằng Cloudflare Tunnel với tên miền thật `vihongmai.id.vn`.

* **Bài tập 2:** Kế thừa hạ tầng Bài 1, dùng Node-RED xây dựng RESTful API trả về JSON, dùng Nginx `proxy_pass` định tuyến API, dùng JavaScript `fetch` trên trang HTML để gọi API và hiển thị kết quả.

### 1.2. MÔ HÌNH HỆ THỐNG

Người dùng truy cập hệ thống qua HTTPS. Yêu cầu đi qua Cloudflare, theo đường hầm (Tunnel) về container `cloudflared` chạy trong Ubuntu (WSL2), sau đó được chuyển tới Nginx. Nginx dựa vào tên miền (header `Host`) để phân phối yêu cầu tới đúng website hoặc dịch vụ phía sau.





![Mô hình hệ thống tổng quan](images/hinh_1.png)

*Hình 1: Mô hình hệ thống tổng quan*

* **Cloudflare** quản lý DNS, cung cấp HTTPS và nhận yêu cầu từ Internet.

* **cloudflared** tạo kết nối đi ra từ máy chủ tới Cloudflare nên không cần mở cổng trên router.

* **Nginx** đóng vai trò Virtual Host và Reverse Proxy; đường dẫn `/api/` của `web2.vihongmai.id.vn` được chuyển tới Node-RED.

* **Node-RED** cung cấp API; `mariadb` và `phpmyadmin` phục vụ quản trị cơ sở dữ liệu.

### 1.3. BẢNG TÊN MIỀN VÀ DỊCH VỤ

| Tên miền / địa chỉ | Chức năng | Đích của Tunnel / cách truy cập | Bài tập | 
| ----- | ----- | ----- | ----- | 
| `web1.vihongmai.id.vn` | Website 1 (tĩnh) | `http://nginx:80` | Bài 1 | 
| `web2.vihongmai.id.vn` | Website 2 và gọi API (đường dẫn `/api/`) | `http://nginx:80` | Bài 1, 2 | 
| `localhost:1880` | Giao diện lập trình Node-RED (không công khai) | Truy cập nội bộ trên máy | Bài 1, 2 | 
| `localhost:8080` | Quản trị CSDL phpMyAdmin (không công khai) | Truy cập nội bộ trên máy | Bài 1 | 

## CHƯƠNG 2. XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN

### 2.1. THIẾT LẬP MÔI TRƯỜNG HỆ ĐIỀU HÀNH (WSL2 + UBUNTU)

#### Bước 1. Chuẩn bị môi trường Linux bằng WSL2

* **Mục đích:** Tạo môi trường Linux chạy trực tiếp trên Windows bằng WSL2 (Windows Subsystem for Linux 2) với bản phân phối Ubuntu, làm nền để cài Docker và chạy toàn bộ dịch vụ. WSL2 dùng nhân Linux thật chạy trên công nghệ ảo hóa của Windows nên nhẹ và khởi động nhanh hơn máy ảo truyền thống (VMware, VirtualBox).

**Kiểm tra máy đã bật ảo hóa:**

1. Nhấn tổ hợp phím `Ctrl + Shift + Esc` để mở Task Manager.

2. Chọn thẻ **Performance** $\rightarrow$ **CPU**, xem dòng **Virtualization** phải là **Enabled**.

3. Nếu là *Disabled*: khởi động lại máy, vào BIOS/UEFI và bật Intel VT-x hoặc AMD SVM (Virtualization Technology).





![Task Manager hiển thị Virtualization: Enabled](images/hinh_2.png)

*Hình 2: Task Manager hiển thị Virtualization: Enabled*

**Cài đặt WSL2 và Ubuntu:**

1. Bấm Start, gõ `PowerShell`, chuột phải **Windows PowerShell** $\rightarrow$ **Run as administrator**.

2. Chạy lệnh cài đặt:

   ```
   wsl --install -d Ubuntu
   
   ```

3. Lệnh trên tự động bật các tính năng cần thiết, tải nhân WSL2 và cài Ubuntu. Khởi động lại máy nếu được yêu cầu.

4. Khi cửa sổ Ubuntu xuất hiện, nhập username (`vihongmai`) và mật khẩu (nhập hai lần). Khi gõ mật khẩu trong Linux, màn hình không hiển thị ký tự nào, đó là bình thường.





![Cài đặt WSL2 và tạo tài khoản Ubuntu](images/hinh_3.png)

*Hình 3: Cài đặt WSL2 và tạo tài khoản Ubuntu*

> *Lưu ý:* Ở lần nhập đầu hai mật khẩu bị gõ lệch nên hệ thống báo `"Sorry, passwords do not match"`. Chọn `Try again?` $\rightarrow$ `y` rồi nhập lại (xem mục 2.6).

**Kiểm tra Ubuntu đang chạy trên WSL2:**

Mở PowerShell và chạy lệnh dưới đây. Cột `VERSION` phải là `2` (nếu là `1`, chạy `wsl --set-version Ubuntu 2`).

```
wsl -l -v

```





![Ubuntu chạy trên WSL phiên bản 2](images/hinh_4.png)

*Hình 4: Ubuntu chạy trên WSL phiên bản 2*

**Bật systemd:**

Docker cần `systemd` để chạy dịch vụ ổn định. Trong cửa sổ Ubuntu, kiểm tra tệp cấu hình WSL:

```
cat /etc/wsl.conf

```

Kết quả phải có dòng `systemd=true` (phần `[user]` ghi tên người dùng mặc định). Nếu chưa có, mở tệp bằng `sudo nano /etc/wsl.conf`, thêm nội dung dưới đây, rồi chạy `wsl --shutdown` trong PowerShell và mở lại Ubuntu:

```
[boot]
systemd=true

```



![Tệp `/etc/wsl.conf` đã bật systemd](images/hinh_5.png)

*Hình 5: Tệp `/etc/wsl.conf` đã bật systemd*

**Cập nhật hệ thống và cài công cụ cần thiết:**

1. Cập nhật danh sách gói và nâng cấp hệ thống:

   ```
   sudo apt update && sudo apt upgrade -y
   
   ```

2. Cài các công cụ cần thiết:

   ```
   sudo apt install -y curl git nano ca-certificates gnupg
   
   ```



![Cập nhật hệ thống và cài công cụ bằng apt](images/hinh_6.png)

*Hình 6: Cập nhật hệ thống và cài công cụ bằng apt*

**Đặt múi giờ Việt Nam (để log và ảnh khớp thời gian):**

```
sudo timedatectl set-timezone Asia/Ho_Chi_Minh
timedatectl

```



![Cấu hình múi giờ](images/hinh_7.png)

*Hình 7: Cấu hình múi giờ*

**Soạn thảo tệp bằng Visual Studio Code (tùy chọn):**

Cài Visual Studio Code trên Windows và tiện ích mở rộng **WSL**. Sau khi tạo thư mục dự án (Bước 3), chạy lệnh `code .` trong thư mục đó để mở và chỉnh sửa tệp trực tiếp trong Ubuntu, thay cho việc kết nối SSH vào máy ảo.

### 2.2. CÀI ĐẶT DOCKER VÀ DOCKER COMPOSE

#### Bước 2. Cài đặt Docker và Docker Compose

* **Mục đích:** Cài Docker Engine và Docker Compose plugin trong Ubuntu để chạy toàn bộ dịch vụ dưới dạng container.

**Cài đặt Docker Engine bằng script chính thức:**

```
curl -fsSL https://get.docker.com | sudo sh

```

Script tự thêm kho lưu trữ của Docker, cài `docker-ce` và `docker-compose-plugin`. Vì đang chạy trong WSL, script hiển thị cảnh báo `"WSL DETECTED: We recommend using Docker Desktop for Windows"` và dừng 20 giây (`sleep 20`). Đây chỉ là khuyến nghị, không phải lỗi. Chờ script tự chạy tiếp để cài Docker Engine trực tiếp vào Ubuntu (khoảng 1 đến 3 phút).



![Script cài Docker Engine trong Ubuntu](images/hinh_8.png)

*Hình 8: Script cài Docker Engine trong Ubuntu*

**Cho phép user hiện tại dùng Docker không cần sudo:**

```
sudo usermod -aG docker $USER

```

Đóng cửa sổ Ubuntu và mở lại (hoặc chạy `newgrp docker`) để quyền nhóm `docker` có hiệu lực.

**Kiểm tra cài đặt:**

```
docker --version
docker compose version
docker run --rm hello-world

```



![Docker và Docker Compose cài đặt thành công](images/hinh_9.png)

*Hình 9: Docker và Docker Compose cài đặt thành công*

### 2.3. TẠO CẤU TRÚC DỰ ÁN, ĐĂNG KÝ TÊN MIỀN VÀ TẠO CLOUDFLARE TUNNEL

#### Bước 3. Tạo cấu trúc thư mục dự án

* **Mục đích:** Tổ chức mã nguồn, cấu hình và dữ liệu của dự án trong một thư mục thống nhất. Tên thư mục gốc bắt buộc chứa họ tên sinh viên: `BTL_Web_ViHongMai`.

**Thực hiện:**

```
mkdir -p ~/BTL_Web_ViHongMai
cd ~/BTL_Web_ViHongMai
mkdir -p nginx/conf.d sites/site1 sites/site2 nodered/data mariadb/data images
touch docker-compose.yml .env .gitignore README.md

```

Cấp quyền cho thư mục dữ liệu Node-RED (container Node-RED chạy bằng user 1000):

```
sudo chown -R 1000:1000 nodered/data

```

Kiểm tra cấu trúc thư mục:

```
pwd
ls -la

```



![Cấu trúc thư mục dự án](images/hinh_10.png)

*Hình 10: Cấu trúc thư mục dự án*

**Cấu trúc dự án sau khi hoàn thành:**

```
BTL_Web_ViHongMai/
├── docker-compose.yml
├── .env                      (KHÔNG đẩy lên GitHub)
├── .gitignore
├── README.md
├── images/                   (toàn bộ ảnh minh chứng)
├── nginx/
│   └── conf.d/
│       └── default.conf
├── sites/
│   ├── site1/index.html      (Website 1)
│   └── site2/index.html      (Website 2)
├── nodered/
│   └── data/                 (dữ liệu Node-RED)
└── mariadb/
    └── data/                 (KHÔNG đẩy lên GitHub)

```

#### Bước 4. Chuẩn bị tên miền `vihongmai.id.vn` trên Cloudflare

* **Mục đích:** Đưa tên miền về Cloudflare quản lý DNS để sử dụng Cloudflare Tunnel.

**Thêm tên miền vào Cloudflare:**

1. Đăng nhập `https://dash.cloudflare.com` (đăng ký tài khoản miễn phí nếu chưa có).

2. Chọn **Add a domain**, nhập `vihongmai.id.vn`, chọn gói **Free**.

3. Cloudflare cung cấp 2 name server (dạng `xxx.ns.cloudflare.com`). Ghi lại 2 giá trị này.



![Name server Cloudflare cấp](images/hinh_11.png)

*Hình 11: Name server Cloudflare cấp*

**Đổi Name Server tại nhà đăng ký tên miền:**

1. Đăng nhập trang quản trị của nhà cung cấp tên miền `.id.vn` (nơi đã đăng ký `vihongmai.id.vn`).

2. Tìm mục **Quản lý DNS / Name Server** $\rightarrow$ chọn name server tùy chỉnh $\rightarrow$ dán 2 name server của Cloudflare $\rightarrow$ lưu.



![Đổi name server tại nhà đăng ký](images/hinh_12.png)

*Hình 12: Đổi name server tại nhà đăng ký*

**Chờ kích hoạt:**

Quay lại Cloudflare, bấm **Check nameservers now**. Quá trình có thể mất từ vài phút đến vài giờ. Khi trạng thái chuyển sang **Active** là hoàn tất.



![Tên miền Active trên Cloudflare](images/hinh_13.png)

*Hình 13: Tên miền Active trên Cloudflare*

#### Bước 5. Tạo Cloudflare Tunnel và lấy Token

* **Mục đích:** Tạo đường hầm đưa dịch vụ trong Ubuntu (WSL2) ra Internet mà không cần mở cổng.

**Thực hiện:**

1. Vào **Cloudflare Dashboard** $\rightarrow$ **Zero Trust** $\rightarrow$ **Networks** $\rightarrow$ **Tunnels** $\rightarrow$ **Create a tunnel**.

2. Chọn loại **Cloudflared** $\rightarrow$ **Next**.

3. Đặt tên tunnel (ví dụ `btl-web-vihongmai`) $\rightarrow$ **Save tunnel**.

4. Ở bước chọn môi trường, chọn **Docker**, sao chép Token trong câu lệnh hiển thị (đoạn chuỗi dài sau `--token`). Không chạy câu lệnh đó vì tunnel sẽ chạy bằng container trong `docker-compose.yml`.



![Tạo Cloudflare Tunnel](images/hinh_14.png)

*Hình 14: Tạo Cloudflare Tunnel*

> *Lưu ý:* Token là "chìa khóa" của tunnel nên chỉ lưu trong tệp `.env`, không gửi cho người khác và không đưa lên GitHub. Chưa thêm Public Hostname ở bước này, sẽ thêm sau khi các container đã chạy (Bước 10).

### 2.4. VIẾT TỆP CẤU HÌNH VÀ MÃ NGUỒN

#### Bước 6. Viết tệp `.env` và `docker-compose.yml`

* **Mục đích:** Khai báo biến môi trường nhạy cảm và chạy đồng thời 5 dịch vụ: `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`.

**Tệp `.env` (lưu token và mật khẩu, không đưa lên GitHub):**

```
nano .env

```

```
TUNNEL_TOKEN=<TOKEN_CUA_TUNNEL>
MYSQL_ROOT_PASSWORD=<MAT_KHAU_ROOT_MANH>

```

**Tệp `docker-compose.yml`:**

```
nano docker-compose.yml

```

```
services:
  nginx:
    image: nginx:alpine
    container_name: nginx_ViHongMai
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./sites/site1:/usr/share/nginx/site1:ro
      - ./sites/site2:/usr/share/nginx/site2:ro
    depends_on:
      - nodered

  nodered:
    image: nodered/node-red:latest
    container_name: nodered_ViHongMai
    restart: unless-stopped
    ports:
      - "1880:1880"
    volumes:
      - ./nodered/data:/data
    environment:
      - TZ=Asia/Ho_Chi_Minh

  mariadb:
    image: mariadb:11
    container_name: mariadb_ViHongMai
    restart: unless-stopped
    environment:
      - MARIADB_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
    volumes:
      - ./mariadb/data:/var/lib/mysql

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin_ViHongMai
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      - PMA_HOST=mariadb
    depends_on:
      - mariadb

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared_ViHongMai
    restart: unless-stopped
    command: tunnel --no-autoupdate run
    environment:
      - TUNNEL_TOKEN=${TUNNEL_TOKEN}
    depends_on:
      - nginx

```

**Giải thích nhanh:**

* **nginx:** gắn thư mục cấu hình `conf.d` và hai thư mục website vào container ở chế độ chỉ đọc (`:ro`).

* **nodered:** lưu flow vào `./nodered/data` để không mất khi khởi động lại container.

* **mariadb:** mật khẩu root lấy từ biến `MYSQL_ROOT_PASSWORD` trong `.env`; dữ liệu lưu ở `./mariadb/data`.

* **phpmyadmin:** kết nối tới dịch vụ `mariadb` qua biến `PMA_HOST`.

* **cloudflared:** chạy tunnel bằng token lấy từ `.env`, gọi các dịch vụ khác bằng tên service trong mạng Docker (`nginx`).




![Tệp `docker-compose.yml` (1)](images/hinh_15.png)
![Tệp `docker-compose.yml` (2)](images/hinh_16.png)

*Hình 15 & 16: Tệp `docker-compose.yml`*

#### Bước 7. Viết cấu hình Nginx (Virtual Host cho nhiều tên miền)

* **Mục đích:** Nginx đọc tên miền trong header `Host` của yêu cầu để quyết định phục vụ website nào. Đây là cơ chế Virtual Host (server block) cho phép chạy nhiều website trên cùng một cổng 80.

```
nano nginx/conf.d/default.conf

```

```
# ===== Website 1 =====
server {
    listen 80;
    server_name web1.vihongmai.id.vn;

    root /usr/share/nginx/site1;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

# ===== Website 2 (có gọi API - Bài tập 2) =====
server {
    listen 80;
    server_name web2.vihongmai.id.vn;

    root /usr/share/nginx/site2;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Chuyển tiếp yêu cầu /api/ sang Node-RED
    location /api/ {
        proxy_pass http://nodered:1880/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

```

* Hai khối `server` độc lập, phân biệt bằng `server_name`; mỗi khối có thư mục gốc (`root`) riêng.

* Khối `location /api/` ở Website 2 phục vụ Bài tập 2 (xem mục 3.3).

#### Bước 8. Viết mã nguồn 02 website

* **Mục đích:** Tạo hai trang web hiển thị thông tin sinh viên (Họ và tên, Mã sinh viên, Lớp, Học phần), phục vụ độc lập bởi hai server block.

**Website 1 (`sites/site1/index.html`):**

```
nano sites/site1/index.html

```

```
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Website 1 - BTL Lập trình Web</title>
  <style>
    body { font-family: Arial, sans-serif; background:#f0f4f8; display:flex; justify-content:center; padding:40px; }
    .card { background:#fff; padding:30px 40px; border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,.15); }
    h1 { color:#1e40af; }
  </style>
</head>
<body>
  <div class="card">
    <h1>WEBSITE 1</h1>
    <p><b>Họ và tên:</b> Vi Hồng Mai</p>
    <p><b>Mã sinh viên:</b> K235480106049</p>
    <p><b>Lớp:</b> K59KMT</p>
    <p><b>Học phần:</b> Lập trình Web</p>
  </div>
</body>
</html>

```

**Website 2 (`sites/site2/index.html`) – bản khởi đầu:**

Website 2 có cấu trúc tương tự Website 1 (tiêu đề `WEBSITE 2`, nền màu khác). Ở Chương 3, tệp này được nâng cấp thêm JavaScript gọi API (mục 3.4).



![Mã nguồn hai website trong VS Code](images/hinh_17.png)

*Hình 17: Mã nguồn hai website trong VS Code*

### 2.5. KHỞI CHẠY HỆ THỐNG VÀ KIỂM TRA

#### Bước 9. Khởi chạy toàn bộ hệ thống

* **Mục đích:** Nạp image, chạy các container và kiểm tra hệ thống hoạt động đúng trước khi công khai.

**Kiểm tra cú pháp tệp compose:**

```
docker compose config -q

```

*(Lệnh không in ra gì nghĩa là tệp hợp lệ).*

**Kéo image và chạy nền:**

```
docker compose up -d

```



![Kéo image và chạy nền các container](images/hinh_18.png)

*Hình 18: Kéo image và chạy nền các container*

**Kiểm tra trạng thái các container:**

```
docker compose ps

```



![Năm container đang chạy](images/hinh_19.png)

*Hình 19: Năm container đang chạy*

**Kiểm tra Nginx hợp lệ và log của cloudflared:**

```
docker compose exec nginx nginx -t
docker compose restart nginx
docker compose logs cloudflared --tail 20

```



![Nội dung `default.conf` và kết quả `nginx -t` báo "syntax is ok", "test is successful"](images/hinh_20.png)

*Hình 20: Nội dung `default.conf` và kết quả `nginx -t` báo "syntax is ok", "test is successful"*



![Log `cloudflared` báo tunnel đã kết nối](images/hinh_21.png)

*Hình 21: Log `cloudflared` báo tunnel đã kết nối*

**Kiểm tra nội bộ trước khi công khai:**

```
curl -I -H "Host: web1.vihongmai.id.vn" http://localhost
curl -I -H "Host: web2.vihongmai.id.vn" http://localhost

```

Cả hai lệnh phải trả về `HTTP/1.1 200 OK`, chứng tỏ Nginx phân biệt đúng hai website theo tên miền.



![Kiểm tra nội bộ bằng `curl`](images/hinh_22.png)

*Hình 22: Kiểm tra nội bộ bằng `curl`*

#### Bước 10. Cấu hình Public Hostname cho Tunnel (công khai ra Internet)

* **Mục đích:** Gắn các tên miền phụ vào Tunnel để truy cập được từ Internet.

**Thực hiện:**

1. Vào **Cloudflare Zero Trust** $\rightarrow$ **Networks** $\rightarrow$ **Tunnels** $\rightarrow$ chọn tunnel đã tạo $\rightarrow$ **Configure** $\rightarrow$ thẻ **Public Hostname** $\rightarrow$ **Add a public hostname**.

2. Nhập Subdomain: `web1`, Domain: `vihongmai.id.vn`, Type: `HTTP`, URL: `nginx:80` $\rightarrow$ **Save**.

3. Lặp lại với Subdomain: `web2` (cùng URL `nginx:80`).

4. Quay lại danh sách Tunnels, trạng thái tunnel phải là **Healthy**.

> *Lưu ý:* Trong ô URL phải nhập `nginx:80` (tên service trong Docker), không dùng `localhost`.



![Tunnel ở trạng thái Healthy cùng danh sách 2 Public Hostname đã kết nối thành công](images/hinh_23.png)

*Hình 23: Tunnel ở trạng thái Healthy cùng danh sách 2 Public Hostname đã kết nối thành công*

#### Bước 11. Kiểm chứng kết quả trên trình duyệt qua tên miền thật

* **Mục đích:** Xác nhận hai website truy cập được qua tên miền thật với HTTPS.

**Website 1 qua tên miền thật:**

Mở trình duyệt, gõ trực tiếp địa chỉ `https://web1.vihongmai.id.vn` (không dán link dạng Markdown, nếu không trình duyệt sẽ chuyển sang tìm kiếm).



![Website 1 qua tên miền thật](images/hinh_24.png)

*Hình 24: Website 1 qua tên miền thật*

**Website 2 qua tên miền thật:**

Website 2 tại `https://web2.vihongmai.id.vn` được kiểm chứng đầy đủ cùng với phần gọi API ở mục 3.5.

**Giao diện phpMyAdmin (truy cập nội bộ):**

Mở `http://localhost:8080`, đăng nhập bằng tài khoản `root` và mật khẩu đặt trong tệp `.env`.



![Trang đăng nhập phpMyAdmin](images/hinh_25.png)

*Hình 25: Trang đăng nhập phpMyAdmin*



![phpMyAdmin kết nối thành công tới máy chủ MariaDB](images/hinh_26.png)

*Hình 26: phpMyAdmin kết nối thành công tới máy chủ MariaDB*

> *Lưu ý:* Giao diện Node-RED (cổng `1880`) và phpMyAdmin (cổng `8080`) chỉ truy cập qua `localhost`, không công khai ra Internet để tránh người lạ chỉnh sửa hệ thống.

### 2.6. TỔNG KẾT VÀ BÀI HỌC KINH NGHIỆM

#### 1. Kết quả đạt được

* Dựng thành công môi trường Linux (Ubuntu) bằng WSL2 trên Windows.

* Cài đặt Docker và Docker Compose, chạy đồng thời 5 dịch vụ: `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`.

* Cấu hình Nginx Virtual Host vận hành độc lập 02 website tương ứng `web1.vihongmai.id.vn` và `web2.vihongmai.id.vn`.

* Công khai hệ thống ra Internet thông qua Cloudflare Tunnel bằng tên miền thật `vihongmai.id.vn` mà không cần mở cổng (port forwarding) trên router.

#### 2. Các lỗi kỹ thuật đã gặp và cách khắc phục

| STT | Lỗi gặp phải | Nguyên nhân | Cách khắc phục | 
| ----- | ----- | ----- | ----- | 
| 1 | Tạo tài khoản Ubuntu báo `Sorry, passwords do not match` và `passwd: Authentication token manipulation error` | Mật khẩu gõ trong terminal Linux không hiển thị ký tự nên dễ gõ lệch giữa hai lần nhập | Chọn `Try again? [y/N]` $\rightarrow$ `y` rồi nhập lại mật khẩu cẩn thận; lần sau báo `password updated successfully` | 
| 2 | Chạy lại `wsl --install -d Ubuntu` báo `ERROR_ALREADY_EXISTS` | Bản phân phối Ubuntu đã được cài trước đó | Dùng lại bản đã có, hoặc cài thêm bản khác bằng `wsl --install -d Ubuntu --name <tên_khác>` | 
| 3 | Script cài Docker cảnh báo `WSL DETECTED … Docker Desktop` và dừng 20 giây | Script khuyến nghị dùng Docker Desktop khi phát hiện môi trường WSL | Không ngắt script, chờ hết 20 giây để script tự cài Docker Engine vào Ubuntu | 
| 4 | Mở web1/web2 nhưng trình duyệt hiện kết quả tìm kiếm Bing | Dán nguyên liên kết dạng Markdown `[url](url)` vào thanh địa chỉ nên bị hiểu là từ khóa tìm kiếm | Gõ hoặc dán đúng một URL `https://web1.vihongmai.id.vn` | 

#### 3. Kiến thức rút ra

* Hiểu vai trò của WSL2 trong việc tạo môi trường Linux độc lập, nhẹ, chạy ngay trên Windows để phát triển và thử nghiệm.

* Hiểu cách Docker Compose quản lý nhiều dịch vụ trong cùng một mạng nội bộ; các container gọi nhau bằng tên dịch vụ (ví dụ `nodered`, `mariadb`) thay vì địa chỉ IP hay `localhost`.

* Hiểu cơ chế Virtual Host của Nginx: phân biệt website dựa vào header `Host` (`server_name`).

* Hiểu Cloudflare Tunnel hoạt động theo chiều kết nối đi ra (outbound) từ máy chủ tới Cloudflare nên không cần IP công cộng, không cần mở cổng, đồng thời được hưởng HTTPS miễn phí.

* Hiểu rủi ro khi để thông tin bí mật (token, mật khẩu) lọt vào ảnh chụp hoặc kho mã nguồn công khai; token và mật khẩu phải để trong tệp `.env`, đưa `.env` vào `.gitignore` và xoay (đổi) token sau khi nộp bài.

## CHƯƠNG 3. XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

### 3.1. MỞ NODE-RED VÀ THIẾT KẾ API

#### Bước 1. Mở giao diện Node-RED

* **Mục đích:** Truy cập trình soạn thảo flow để xây dựng Backend API.

1. Mở trình duyệt trên Windows, truy cập `http://localhost:1880` (cổng 1880 đã được ánh xạ từ container `nodered`).

2. Giao diện Node-RED mở ra với trang làm việc (Flow) để kéo thả các node.



![Giao diện Node-RED ban đầu](images/hinh_27.png)

*Hình 27: Giao diện Node-RED ban đầu*

#### Bước 2. Thiết kế thuật toán xử lý dữ liệu

* **Mục đích:** Xác định endpoint, tham số, các bước xử lý và định dạng JSON trả về trước khi lập trình.

**Mô tả bài toán:**

| Mục | Nội dung | 
| ----- | ----- | 
| **Endpoint** | `GET https://web2.vihongmai.id.vn/api/vihongmai` | 
| **Tham số (tùy chọn)** | `min` – chỉ lấy những người có `money` lớn hơn hoặc bằng `min` (mặc định `0`) | 
| **Định dạng phản hồi** | `JSON (UTF-8)` | 

API `GET /api/vihongmai` trả về danh sách sinh viên cùng số tiền (`money`) theo đúng định dạng đề bài. Thuật toán do sinh viên tự thiết kế gồm các bước:

1. Có sẵn một mảng dữ liệu gốc gồm 5 sinh viên (`name`, `money`).

2. Nhận tham số tùy chọn `min` trên URL (nếu không có thì bằng `0`).

3. Lọc danh sách, giữ những người có `money` lớn hơn hoặc bằng `min`.

4. Sắp xếp theo `money` giảm dần.

5. Xếp loại từng người: `money` từ 400 trở lên là `Tốt`, từ 300 đến dưới 400 là `Khá`, còn lại là `Trung bình`.

6. Thống kê: tổng tiền (`tong`) và người có số tiền cao nhất (`cao_nhat`).

7. Trả về JSON có cấu trúc `ok`, `msg`, `dssv` đúng đề bài, kèm các trường bổ sung `tong`, `cao_nhat`, `xep_loai`.

**Định dạng JSON phản hồi (ví dụ khi `min = 0`):**

```
{
  "ok": 1,
  "msg": "thành công",
  "tong": 1740,
  "cao_nhat": { "name": "Vi Hồng Mai", "money": 550, "xep_loai": "Tốt" },
  "dssv": [
    { "name": "Vi Hồng Mai",   "money": 550, "xep_loai": "Tốt" },
    { "name": "Trần Thị Bình", "money": 480, "xep_loai": "Tốt" },
    { "name": "Nguyễn Văn An", "money": 320, "xep_loai": "Khá" },
    { "name": "Phạm Thu Hà",   "money": 240, "xep_loai": "Trung bình" },
    { "name": "Lê Hoàng Nam",  "money": 150, "xep_loai": "Trung bình" }
  ]
}

```

### 3.2. XÂY DỰNG BACKEND API BẰNG NODE-RED

#### Bước 3. Xây dựng API bằng Node-RED (`http in` $\rightarrow$ `function` $\rightarrow$ `http response`)

* **Mục đích:** Tạo flow gồm 3 node nhận yêu cầu HTTP, xử lý dữ liệu và trả về JSON.

**Kéo thả 3 node:**

Từ ngăn `common`/`network` kéo 3 node vào trang làm việc và nối theo thứ tự: `http in` $\rightarrow$ `function` $\rightarrow$ `http response`.



![Flow 3 node: `GET /api/vihongmai`* $\rightarrow$ *`Xử lý lọc, sắp xếp & tính tổng`* $\rightarrow$ *`Trả về JSON`](images/hinh_28.png)

*Hình 28: Flow 3 node: `GET /api/vihongmai`* $\rightarrow$ *`Xử lý lọc, sắp xếp & tính tổng`* $\rightarrow$ *`Trả về JSON`*

**Cấu hình node `http in`:**

1. Bấm đúp vào node `http in`.

2. Chọn Method: `GET`, nhập URL: `/api/vihongmai`, đặt Name: `GET /api/vihongmai`. Bấm **Done**.

> *Lưu ý:* URL trong Node-RED giữ nguyên tiền tố `/api` vì Nginx dùng `proxy_pass http://nodered:1880/api/` (xem Bước 5).



![Cấu hình node `http in`](images/hinh_29.png)

*Hình 29: Cấu hình node `http in`*

**Cấu hình node `function`:**

Bấm đúp vào node `function`, đặt tên `"Xử lý lọc, sắp xếp & tính tổng"`, mở thẻ **On Message** và nhập mã sau:

```
const data = [
  { name: "Vi Hồng Mai",   money: 550 },
  { name: "Nguyễn Văn An", money: 320 },
  { name: "Trần Thị Bình", money: 480 },
  { name: "Lê Hoàng Nam",  money: 150 },
  { name: "Phạm Thu Hà",   money: 240 }
];

// Đọc tham số ?min=... (mặc định 0)
const min = Number(msg.req.query.min) || 0;

// 1. Lọc theo min, 2. sắp xếp giảm dần theo money, 3. gán xếp loại
const dssv = data
  .filter(sv => sv.money >= min)
  .sort((a, b) => b.money - a.money)
  .map(sv => ({
    ...sv,
    xep_loai: sv.money >= 400 ? "Tốt" : sv.money >= 300 ? "Khá" : "Trung bình"
  }));

// 4. Tính tổng tiền và tìm người có số tiền cao nhất sau khi lọc
const tong = dssv.reduce((s, sv) => s + sv.money, 0);
const cao_nhat = dssv.length > 0 ? dssv[0] : null;

msg.payload = {
  ok: 1,
  msg: "thành công",
  tong: tong,
  cao_nhat: cao_nhat,
  dssv: dssv
};

msg.headers = { "Content-Type": "application/json; charset=utf-8" };
return msg;

```



![Mã thuật toán trong node `function`](images/hinh_30.png)

*Hình 30: Mã thuật toán trong node `function`*

**Cấu hình node `http response`:**

Giữ cấu hình mặc định (Status code để trống nghĩa là `200`), đặt tên `"Trả về JSON"`. Header `Content-Type` đã được đặt trong node `function` nên tiếng Việt hiển thị đúng.

**Triển khai (Deploy):**

Bấm nút **Deploy** ở góc trên bên phải để kích hoạt flow. Mỗi lần chỉnh sửa flow đều phải bấm Deploy lại.

#### Bước 4. Kiểm thử API trực tiếp trong mạng nội bộ

* **Mục đích:** Kiểm tra API hoạt động đúng trước khi gắn Nginx.

```
curl http://localhost:1880/api/vihongmai
curl "http://localhost:1880/api/vihongmai?min=200"

```



![Kiểm thử API bằng `curl`](images/hinh_31.png)

*Hình 31: Kiểm thử API bằng `curl`*

### 3.3. ĐỊNH TUYẾN API QUA REVERSE PROXY NGINX

#### Bước 5. Cấu hình Nginx Reverse Proxy cho API

* **Mục đích:** Chuyển tiếp các yêu cầu `/api/...` từ Website 2 tới Node-RED, để trình duyệt chỉ làm việc với một tên miền duy nhất.

Trong khối `server` của Website 2 (tệp `nginx/conf.d/default.conf`) có đoạn:

```
location /api/ {
    proxy_pass http://nodered:1880/api/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
}

```

* `location /api/`: mọi yêu cầu có đường dẫn bắt đầu bằng `/api/` đều do khối này xử lý.

* `proxy_pass http://nodered:1880/api/;`: chuyển tiếp tới container `nodered` cổng `1880` (gọi bằng tên service trong mạng Docker, không dùng `localhost`).

* `proxy_set_header`: giữ lại thông tin tên miền, IP gốc của client và giao thức (HTTP/HTTPS).

* Trang web và API cùng nằm trên một tên miền (`web2.vihongmai.id.vn`) nên trình duyệt coi là cùng origin, không phát sinh lỗi CORS; cả hai đều qua HTTPS của Cloudflare nên không bị Mixed Content.

**Áp dụng cấu hình:**

```
docker compose exec nginx nginx -t
docker compose restart nginx

```



![Khối `location /api/` với `proxy_pass` trong `default.conf`](images/hinh_32.png)

*Hình 32: Khối `location /api/` với `proxy_pass` trong `default.conf`*

#### Bước 6. Kiểm thử API công khai trên trình duyệt

* **Mục đích:** Xác nhận API truy cập được qua tên miền thật.

Mở trình duyệt, truy cập `https://web2.vihongmai.id.vn/api/vihongmai`. Trình duyệt hiển thị JSON do Node-RED trả về.



![API trả JSON qua tên miền thật](images/hinh_33.png)

*Hình 33: API trả JSON qua tên miền thật*



![API với tham số lọc `min=200`](images/hinh_34.png)

*Hình 34: API với tham số lọc `min=200`*

### 3.4. TÍCH HỢP FRONTEND (JAVASCRIPT FETCH)

#### Bước 7. Tích hợp Frontend (HTML + JavaScript `fetch`)

* **Mục đích:** Viết trang HTML dùng `fetch` để gọi API, nhận JSON và hiển thị dưới dạng bảng kèm thống kê tổng tiền, người cao nhất.

```
nano sites/site2/index.html

```

```
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Website 2 - Gọi API</title>
  <style>
    body { font-family: Arial, sans-serif; background:#f0f4f8; padding:30px; }
    .card { background:#fff; max-width:600px; margin:auto; padding:25px 35px; border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,.15); }
    table { width:100%; border-collapse:collapse; margin-top:15px; }
    th, td { border:1px solid #ccc; padding:8px; text-align:left; }
    th { background:#1e40af; color:#fff; }
    button { padding:8px 16px; background:#1e40af; color:#fff; border:0; border-radius:6px; cursor:pointer; }
  </style>
</head>
<body>
  <div class="card">
    <h1>WEBSITE 2 - API Node-RED</h1>
    <p><b>Họ và tên:</b> Vi Hồng Mai | <b>Mã sinh viên:</b> K235480106049</p>
    <p><b>Lớp:</b> K59KMT | <b>Học phần:</b> Lập trình Web</p>
    <hr>
    <label>Tiền tối thiểu: <input type="number" id="min" value="0"></label>
    <button onclick="taiDuLieu()">Tải dữ liệu</button>
    <p id="thongbao"></p>
    <table id="bang" style="display:none">
      <thead><tr><th>#</th><th>Tên</th><th>Money</th><th>Xếp loại</th></tr></thead>
      <tbody></tbody>
    </table>
    <p id="tong"></p>
  </div>

<script>
async function taiDuLieu() {
  const min = document.getElementById('min').value;
  const tb = document.getElementById('thongbao');
  try {
    // Đường dẫn tương đối: cùng origin với trang -> không bị CORS / Mixed Content
    const res = await fetch('/api/vihongmai?min=' + encodeURIComponent(min));
    if (!res.ok) throw new Error('HTTP ' + res.status);
    const data = await res.json();

    tb.textContent = data.ok === 1 ? '✔ ' + data.msg : '✘ Có lỗi';
    const tbody = document.querySelector('#bang tbody');
    tbody.innerHTML = '';
    data.dssv.forEach((sv, i) => {
      tbody.innerHTML += `<tr><td>${i + 1}</td><td>${sv.name}</td><td>${sv.money}</td><td>${sv.xep_loai}</td></tr>`;
    });
    document.getElementById('bang').style.display = 'table';
    const top = data.cao_nhat ? ` | Cao nhất: ${data.cao_nhat.name} (${data.cao_nhat.money})` : '';
    document.getElementById('tong').textContent = 'Tổng money: ' + data.tong + top;
  } catch (e) {
    tb.textContent = 'Lỗi: ' + e.message;
  }
}
taiDuLieu();
</script>
</body>
</html>

```

**Các điểm kỹ thuật quan trọng:**

* Dùng `fetch` với đường dẫn tương đối `/api/vihongmai`, không gọi thẳng `http://localhost:1880` (sẽ gây lỗi CORS, Mixed Content và không hoạt động với người dùng bên ngoài).

* Dùng `async/await` và `try/catch` để xử lý lỗi mạng; kiểm tra `res.ok` trước khi đọc JSON.

* Dữ liệu JSON được hiển thị thành bảng kèm tổng tiền và người có số tiền cao nhất; người dùng nhập `min` để lọc.



![Mã nguồn JavaScript `fetch` trong VS Code và terminal](images/hinh_35.png)

*Hình 35: Mã nguồn JavaScript `fetch` trong VS Code và terminal*

### 3.5. KIỂM THỬ TOÀN BỘ HỆ THỐNG

#### Bước 8. Kiểm chứng Frontend gọi API trên tên miền thật

* **Mục đích:** Kiểm tra toàn bộ chuỗi Client – Nginx – Node-RED hoạt động và không có lỗi CORS / Mixed Content.

Mở `https://web2.vihongmai.id.vn` (nhấn `Ctrl + F5` để tải lại bản mới nhất). Trang hiển thị thông tin sinh viên và bảng dữ liệu lấy từ API với `min = 0` (tổng `1740`).



![Frontend hiển thị dữ liệu từ API](images/hinh_36.png)

*Hình 36: Frontend hiển thị dữ liệu từ API*

Nhập `min = 200` rồi bấm **Tải dữ liệu**, danh sách được lọc còn 4 người (tổng `1590`).



![Frontend lọc dữ liệu theo tham số `min`](images/hinh_37.png)

*Hình 37: Frontend lọc dữ liệu theo tham số `min`*

**Chứng minh không có lỗi CORS / Mixed Content:**

Mở DevTools (phím `F12`): thẻ **Network** cho thấy yêu cầu `/api/vihongmai` trả mã `200`; thẻ **Console** không có thông báo lỗi CORS hay Mixed Content.



![DevTools Network và Console](images/hinh_38.png)

*Hình 38: DevTools Network và Console*

### 3.6. TỔNG KẾT VÀ BÀI HỌC KINH NGHIỆM

#### 1. Kết quả đạt được

* Xây dựng được RESTful API `GET /api/vihongmai` bằng Node-RED với 3 node `http in`, `function`, `http response`.

* Thuật toán tự thiết kế gồm lọc, sắp xếp, xếp loại và thống kê, hỗ trợ tham số `min`.

* Cấu hình Nginx Reverse Proxy (`location /api/` + `proxy_pass`) để định tuyến yêu cầu từ Client tới Node-RED.

* Lập trình Frontend dùng `fetch` để gửi yêu cầu, nhận JSON và hiển thị trực quan dưới dạng bảng trên tên miền thật.

#### 2. Các lỗi kỹ thuật đã gặp và cách khắc phục

| STT | Lỗi gặp phải | Nguyên nhân | Cách khắc phục | 
| ----- | ----- | ----- | ----- | 
| 1 | API trả 404 `"Cannot GET /api/vihongmai"` | URL trong node `http in` không khớp với đường dẫn Nginx chuyển tới, hoặc chưa Deploy | Đặt URL là `/api/vihongmai`, bấm **Deploy**, kiểm tra `proxy_pass http://nodered:1880/api/` | 
| 2 | Trình duyệt báo lỗi CORS | Frontend gọi API sang tên miền/cổng khác (`http://localhost:1880`) | Gọi bằng đường dẫn tương đối `/api/vihongmai` để cùng origin, đi qua Nginx | 
| 3 | Trình duyệt báo Mixed Content | Trang HTTPS nhưng gọi API bằng `http://…` | Dùng đường dẫn tương đối (hoặc `https://`), không viết cứng `http://` | 
| 4 | Tiếng Việt trong JSON bị lỗi font | Thiếu charset trong header phản hồi | Đặt `Content-Type: application/json; charset=utf-8` trong node `function` | 
| 5 | Sửa Flow nhưng API vẫn trả kết quả cũ | Chưa bấm Deploy | Bấm **Deploy** sau mỗi lần chỉnh sửa | 
| 6 | Sửa `index.html` nhưng giao diện không đổi | Trình duyệt hoặc Cloudflare lưu cache | Nhấn `Ctrl + F5`, hoặc **Cloudflare** $\rightarrow$ **Caching** $\rightarrow$ **Purge Cache** | 

#### 3. Kiến thức rút ra

* Hiểu mô hình Client – Reverse Proxy – Backend: trình duyệt chỉ làm việc với một origin duy nhất, Nginx lo việc chuyển tiếp tới dịch vụ phía sau.

* Hiểu bản chất lỗi CORS (khác origin) và Mixed Content (HTTPS gọi HTTP), cách tránh bằng đường dẫn tương đối và reverse proxy.

* Hiểu cách thiết kế một API REST đơn giản: định nghĩa endpoint, nhận tham số truy vấn (query string), xử lý dữ liệu và trả JSON chuẩn.

* Hiểu cách dùng `fetch` bất đồng bộ (`async/await`), xử lý lỗi bằng `try/catch` và cập nhật giao diện từ dữ liệu JSON.

* Hiểu cách đưa mã nguồn lên GitHub ở chế độ công khai nhưng vẫn giữ bí mật token và mật khẩu bằng `.gitignore`.