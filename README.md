# BTL Lập trình Web – Triển khai Đa tên miền & Tích hợp API

* **Trường:** Đại học Kỹ thuật Công nghiệp – Khoa Điện tử
* **Giảng viên hướng dẫn:** ThS. Đỗ Duy Cốp
* **Sinh viên:** Vi Hồng Mai | **MSSV:** K235480106049 | **Lớp:** K59KMT

---

## 1. Tổng quan & Mô hình hệ thống

Dự án triển khai hạ tầng máy chủ container trên **WSL2 (Ubuntu)** bằng **Docker Compose** (5 dịch vụ: `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`), công khai ra Internet qua **Cloudflare Tunnel** với tên miền `vihongmai.id.vn` và tích hợp **RESTful API** từ Node-RED.

![Mô hình hệ thống](images/hinh_1.png)

### Danh sách dịch vụ & tên miền

| Tên miền / Địa chỉ | Dịch vụ | Đích / Cổng | Chức năng |
| :--- | :--- | :--- | :--- |
| `https://web1.vihongmai.id.vn` | Website 1 | `nginx:80` | Trang tĩnh thông tin sinh viên |
| `https://web2.vihongmai.id.vn` | Website 2 | `nginx:80` | Giao diện gọi API Node-RED (`/api/`) |
| `http://localhost:1880` | Node-RED | `1880` | Xây dựng Backend API (nội bộ) |
| `http://localhost:8080` | phpMyAdmin | `8080` | Quản trị MariaDB (nội bộ) |

---

## 2. Cấu trúc thư mục

```text
BTL_Web_ViHongMai/
├── docker-compose.yml       # Khai báo 5 container dịch vụ
├── .env                     # Biến môi trường nhạy cảm (không đẩy lên GitHub)
├── .gitignore               # Loại trừ .env và mariadb/data
├── README.md                # Tài liệu hướng dẫn & minh chứng
├── images/                  # Thư mục chứa ảnh minh chứng (hinh_1.png -> hinh_38.png)
├── nginx/conf.d/default.conf# Cấu hình Virtual Host & Reverse Proxy /api/
├── sites/
│   ├── site1/index.html     # Mã nguồn Website 1
│   └── site2/index.html     # Mã nguồn Website 2 (HTML + JS fetch)
├── nodered/data/            # Flow API Node-RED
└── mariadb/data/            # Dữ liệu MariaDB (không đẩy lên GitHub)
```

---

## 3. Hướng dẫn triển khai nhanh

1. **Tạo tệp `.env`:**
   ```env
   TUNNEL_TOKEN=<TOKEN_CLOUDFLARE_TUNNEL>
   MYSQL_ROOT_PASSWORD=<MAT_KHAU_ROOT>
   ```
2. **Khởi chạy toàn bộ hệ thống:**
   ```bash
   docker compose up -d
   ```
3. **Kiểm tra trạng thái:**
   ```bash
   docker compose ps
   ```

---

## 4. Kết quả chính & Ảnh minh chứng

* **Hạ tầng & Tên miền:**
  * Cấu trúc dự án & Docker Compose: `images/hinh_10.png`, `images/hinh_15.png`
  * Năm container hoạt động: `images/hinh_18.png`, `images/hinh_19.png`
  * Cloudflare Tunnel trạng thái `Healthy`: `images/hinh_23.png`
  * Website 1 (`https://web1.vihongmai.id.vn`): ![Website 1](images/hinh_24.png)
* **Backend API & Frontend:**
  * Flow Node-RED (`GET /api/vihongmai`): `images/hinh_28.png`
  * API trả JSON công khai (`?min=200`): `images/hinh_34.png`
  * Website 2 gọi API & kiểm chứng DevTools (không lỗi CORS/Mixed Content): ![Website 2](images/hinh_38.png)

> **Quy ước lưu ảnh:** Toàn bộ ảnh chụp màn hình được lưu trong thư mục `images/` theo đúng số thứ tự từ `hinh_1.png` đến `hinh_38.png`.