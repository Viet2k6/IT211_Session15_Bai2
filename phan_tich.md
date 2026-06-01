
Trong ứng dụng web truyền thống, CSRF được sử dụng để ngăn chặn các yêu cầu giả mạo khi người dùng đã đăng nhập bằng Session và Cookie. Trình duyệt sẽ tự động gửi Cookie trong mỗi request nên kẻ tấn công có thể lợi dụng điều này để thực hiện các hành động trái phép.

Đối với REST API, việc xác thực thường sử dụng token (ví dụ JWT) được gửi trong Header của request. Trình duyệt không tự động đính kèm token như Cookie nên nguy cơ tấn công CSRF giảm đáng kể.

Vì vậy, nhiều hệ thống REST API lựa chọn vô hiệu hóa CSRF để tránh các lỗi 403 không cần thiết khi client gửi request.

Tuy nhiên, không nên tắt CSRF cho mọi ứng dụng một cách tùy tiện. Nếu ứng dụng web vẫn sử dụng Session và Cookie để xác thực, việc vô hiệu hóa CSRF có thể tạo ra lỗ hổng cho phép kẻ tấn công gửi các yêu cầu giả mạo thay mặt người dùng đã đăng nhập.
