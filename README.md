# MD05_SS12_Ex02 — Tối ưu Timeout cho Proxy (Khắc phục `504 Gateway Time-out`)

## 1. Phân tích nguyên nhân
- Mặc định của Nginx là **`60s`** cho các bộ đếm timeout kết nối tới Upstream (`proxy_connect_timeout`, `proxy_send_timeout`, `proxy_read_timeout`).
- Khi ứng dụng Spring Boot xử lý API export báo cáo tốn ~`90 giây`, Nginx chờ quá `60 giây` không thấy Backend gửi dữ liệu phản hồi nên chủ động ngắt kết nối và trả lỗi **`504 Gateway Time-out`** về trình duyệt.

## 2. Cấu hình Nginx sau khi cập nhật (`120s`)
Xem chi tiết tại [`api.example.com.conf`](./api.example.com.conf).

```nginx
server {
    listen 80;
    server_name api.example.com;

    location /api/export/ {
        proxy_pass http://localhost:8080;

        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 120s;
        proxy_send_timeout    120s;
        proxy_read_timeout    120s;
        send_timeout          120s;
    }
}
```

## 3. Giải thích ý nghĩa các thông số Timeout
- **`proxy_read_timeout 120s;`** *(quan trọng nhất cho lỗi 504)*: Thời gian tối đa Nginx chờ giữa 2 lần đọc dữ liệu liên tiếp từ Backend Spring Boot (tức thời gian Backend được phép xử lý trước khi bắt đầu trả response). Tăng lên `120s` giúp API export `90s` không bị cắt ngang.
- **`proxy_send_timeout 120s;`**: Thời gian tối đa giữa 2 lần ghi liên tiếp khi Nginx truyền dữ liệu request lên Backend.
- **`proxy_connect_timeout 120s;`**: Thời gian tối đa để Nginx thiết lập kết nối TCP ban đầu tới Upstream (`localhost:8080`). *(Lưu ý: trên thực tế thường giữ khoảng `10s–30s`, hoặc đặt `120s` theo yêu cầu đồng bộ ngưỡng chờ tối đa 120 giây).*
- **`send_timeout 120s;`**: Thời gian tối đa giữa 2 lần ghi liên tiếp khi Nginx trả dữ liệu response về cho Client.

## 4. Lệnh áp dụng & Kiểm chứng
```bash
sudo nginx -t
sudo systemctl reload nginx
```
File `api.example.com.conf` đã được kiểm tra bằng `nginx -t` trong container `nginx:alpine` cho kết quả `syntax is ok` và `test is successful`.
