Sự khác biệt CSRF giữa Web truyền thống và REST API:
Ứng dụng web truyền thống (session-based)

Người dùng đăng nhập → server tạo session và lưu trong cookie.

CSRF token được nhúng vào form HTML để ngăn chặn việc kẻ tấn công gửi request giả mạo từ trình duyệt khác.

Cơ chế này dựa vào cookie + session.

Ứng dụng REST API (stateless/token-based)

Client (ví dụ ứng dụng di động) không dùng session, mà gửi token (JWT, OAuth, …) trong header mỗi request.

Không có form HTML, không có cookie session → CSRF truyền thống không phù hợp.

Thay vào đó, bảo mật dựa vào việc xác thực token trong header.

Vì sao không nên vô hiệu hóa CSRF một cách mù quáng:
Nếu ứng dụng vẫn có phần web truyền thống (form login, quản trị web), việc tắt CSRF hoàn toàn sẽ mở ra lỗ hổng: hacker có thể lợi dụng cookie session để gửi request giả mạo.

Do đó, chỉ nên vô hiệu hóa CSRF cho API stateless, hoặc cấu hình CSRF token repository phù hợp (ví dụ CookieCsrfTokenRepository) để bảo vệ những phần cần thiết.