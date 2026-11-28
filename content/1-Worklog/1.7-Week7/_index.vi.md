---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

* Xây dựng hoàn chỉnh giao diện gọi món bằng mã QR cho khách hàng (`table.html` & `table.js`): kiểm tra định dạng mã bàn, khởi tạo **Guest Session**, hiển thị thực đơn theo tình trạng nguyên liệu và theo dõi **Món đã đặt**.
* Nghiên cứu và triển khai luồng xác thực nhân viên với **Amazon Cognito User Pool** theo chuẩn **OAuth 2.0 Authorization Code + PKCE (`S256`)** thông qua trang đăng nhập Cognito (**Managed Login / Hosted UI**).
* Xây dựng các tệp `login.html`, `callback.html` và `auth.js` để xác minh thông tin trong ID Token và điều hướng nhân viên về đúng giao diện theo nhóm quyền `cognito:groups`.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Xây dựng giao diện Gọi món tại bàn (`table.html`):** <br> - Thiết kế bố cục trang khách hàng gồm nhãn số bàn, danh sách thực đơn, thanh giỏ hàng cố định ở đáy màn hình di động (`cart-bar`), hộp thoại chi tiết đơn (`dialog`) và mục xem lại **Món đã đặt** <br> - Hiển thị màn hình hướng dẫn quét mã QR nếu URL thiếu hoặc sai định dạng mã bàn (`T01`, `T02`...) | 26/10/2026 | 26/10/2026 | https://aws.amazon.com/serverless/ |
| 3 | **Xử lý logic Guest Session & Thực đơn trong `table.js`:** <br> - Kết nối luồng `POST /v1/guest/sessions` để nhận Guest Session Token khi bàn đang có hóa đơn mở (`OPEN`), chặn gọi món nếu bàn chưa mở bill hoặc bill đã đóng <br> - Tải danh sách món qua `GET /v1/guest/menu`, tự động khóa nút chọn khi món rơi vào trạng thái hết nguyên liệu (`UNAVAILABLE` hoặc `max_portions = 0`) | 27/10/2026 | 27/10/2026 | https://000078.awsfcaj.com/ |
| 4 | **Tìm hiểu Amazon Cognito OAuth 2.0 Authorization Code + PKCE:** <br> - Nghiên cứu cách cấu hình Cognito App Client loại **Single-page application (SPA)** không dùng Client Secret, tắt Self-registration và sử dụng **Authorization code grant kèm PKCE (`S256`)** trên trang đăng nhập Hosted UI / Managed Login | 28/10/2026 | 28/10/2026 | https://000081.awsfcaj.com/ <br> https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html |
| 5 | **Phát triển `auth.js`, `login.html` & `callback.html`:** <br> - Viết hàm sinh ngẫu nhiên `code_verifier`, băm SHA-256 tạo `code_challenge` và kiểm tra `state` chống CSRF khi nhận mã trả về tại `/callback.html` <br> - Kiểm tra tính hợp lệ của ID Token (`iss`, `aud`, `token_use === 'id'`, thời hạn `exp`) và đọc `cognito:groups` để chuyển hướng tự động (`ADMIN -> /finance.html`, `RECEPTION -> /reception.html`, `KITCHEN -> /kitchen.html`, `INVENTORY -> /inventory.html`) | 29/10/2026 | 29/10/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html |
| 6 | **Kiểm thử phân tách phiên đăng nhập & Đăng xuất an toàn:** <br> - Lưu phiên nhân viên trong `sessionStorage` tách biệt hoàn toàn với biến `guestToken` trên trang khách hàng <br> - Kiểm thử luồng đăng xuất xóa sạch phiên cục bộ và điều hướng về `Sign-out URL` (`/login.html`) | 30/10/2026 | 30/10/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/security-creds.html |

### Kết quả đạt được trong tuần 7

* Hoàn thiện trang gọi món QR (`table.html` / `table.js`) gọn nhẹ trên điện thoại, phản ánh tức thời số phần tối đa có thể đặt theo tồn kho nguyên liệu.
* Triển khai chuẩn mực luồng xác thực **OAuth 2.0 Authorization Code + PKCE** với **Amazon Cognito** mà không cần nhúng bất kỳ Client Secret nào vào JavaScript.
* Hiểu rõ nguyên tắc bảo mật quan trọng: chuyển hướng giao diện theo `cognito:groups` chỉ phục vụ trải nghiệm người dùng, còn kiểm tra quyền thực sự luôn do **Cognito Authorizer** và **AWS Lambda** đảm nhiệm.
