# Bài Tập 4: Xây dựng hệ thống Reverse Proxy với Nginx

* **Dự án:** StoreX Microservices (`nginx_proxy`, `user_service`, `product_service`)
* **Học viên:** sonledev

---

## 1. Phân tích nguyên nhân gây lỗi `502 Bad Gateway`

Trong cấu hình ban đầu, `nginx.conf` trỏ `proxy_pass` về `localhost`:
```nginx
location /users/ {
    proxy_pass http://localhost:8081/;
}
location /products/ {
    proxy_pass http://localhost:8082/;
}
```

### Nguyên nhân theo cơ chế mạng của Docker Compose:
1. **Cô lập Network Namespace:** Mỗi container (`nginx_proxy`, `user_service`, `product_service`) chạy trong một network namespace độc lập với loopback (`localhost` / `127.0.0.1`) riêng.
2. **Gọi nhầm `localhost` trong container proxy:** Khi Nginx nhận request tới `/users/` hoặc `/products/` và forward tới `http://localhost:8081/` hoặc `http://localhost:8082/`, Nginx đang cố kết nối vào cổng `8081` / `8082` **bên trong chính container `nginx_proxy`**.
3. **Từ chối kết nối upstream -> `502 Bad Gateway`:** Trong container `nginx_proxy` chỉ có tiến trình Nginx chạy ở cổng `80`, không có dịch vụ nào lắng nghe ở cổng `8081` hay `8082`. Kernel từ chối kết nối (`connect() failed (111: Connection refused) while connecting to upstream`), khiến Nginx trả về mã lỗi **`502 Bad Gateway`** cho client.

---

## 2. Giải pháp đã chỉnh sửa

### 2.1. Sửa `nginx.conf`
* Thay `localhost` bằng **tên service (DNS name nội bộ)** đã khai báo trong `docker-compose.yml`:
  * `proxy_pass http://user_service:8081/;` cho `location /users/`
  * `proxy_pass http://product_service:8082/;` cho `location /products/`
* **Xử lý Rewrite Path tự động của Nginx:** Khi `proxy_pass` có dấu gạch chéo `/` ở cuối (ví dụ `http://user_service:8081/`), Nginx tự động cắt tiền tố `/users/` khỏi URI gốc trước khi gửi sang backend (ví dụ: `GET /users/` -> `GET /`, `GET /users/profile` -> `GET /profile`).
* Bổ sung các HTTP header chuẩn (`Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`) để backend nhận diện đúng thông tin request gốc.

### 2.2. Sửa `docker-compose.yml`
* Chuẩn hóa cú pháp YAML (sửa lỗi tab/indentation).
* Cấu hình `depends_on` để `user_service` và `product_service` khởi chạy trước `nginx_proxy`, giúp Nginx phân giải DNS nội bộ thành công ngay lúc khởi động.
* Kết nối cả 3 container vào chung một bridge network (`storex_net`) sử dụng Docker Embedded DNS (`127.0.0.11`).

---

## 3. Kiểm thử

```bash
# Kiểm tra cú pháp cấu hình Docker Compose
docker compose config

# Khởi chạy hệ thống
docker compose up -d

# Kiểm tra định tuyến qua Nginx Reverse Proxy
curl http://localhost/users/
curl http://localhost/products/
```
