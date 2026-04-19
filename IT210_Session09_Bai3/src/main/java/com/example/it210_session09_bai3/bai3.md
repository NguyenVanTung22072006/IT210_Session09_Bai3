# Phần 1 - Phân tích

* Chọn **Cookie**
  → Vì cần lưu dữ liệu lâu trên trình duyệt (30 ngày), kể cả khi tắt máy

* Không dùng **Session**
  → Session sẽ mất khi đóng trình duyệt

* Chống XSS
  → Dùng `HttpOnly` để chặn JavaScript truy cập cookie
  → Có thể thêm `Secure` nếu dùng HTTPS

## Kết luận

→ Dùng Cookie + HttpOnly để vừa lưu lâu vừa an toàn
