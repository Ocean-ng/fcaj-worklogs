---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

* Xây dựng hoàn chỉnh giao diện gọi món bằng mã QR cho khách hàng (`table.html` & `table.js`): kiểm tra định dạng mã bàn (`^T[A-Z0-9_-]{1,30}$`), khởi tạo **Guest Session**, hiển thị thực đơn theo số phần tối đa (`max_portions`) và theo dõi **Món đã đặt**.
* Nghiên cứu và triển khai luồng xác thực nhân viên với **Amazon Cognito User Pool** theo chuẩn **OAuth 2.0 Authorization Code + PKCE (`S256`)** thông qua trang đăng nhập Cognito (**Managed Login / Hosted UI**).
* Xây dựng các tệp `login.html`, `callback.html`, `callback.js` và `auth.js` để đổi mã ủy quyền lấy ID Token, kiểm tra tính hợp lệ và điều hướng nhân viên theo nhóm quyền `cognito:groups`.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Xây dựng giao diện Gọi món tại bàn (`table.html`):** <br> - Thiết kế bố cục trang khách hàng gồm nhãn số bàn, danh sách thực đơn, thanh giỏ hàng cố định ở đáy màn hình di động (`cart-bar`), hộp thoại chi tiết đơn (`<dialog>`) và khu vực xem **Món đã đặt** <br> - Hiển thị màn hình hướng dẫn quét mã QR nếu URL thiếu hoặc sai định dạng mã bàn (`T01`, `T02`...) | 26/10/2026 | 26/10/2026 | https://aws.amazon.com/serverless/ |
| 3 | **Xử lý logic Guest Session, Thực đơn & Lịch sử đơn trong `table.js`:** <br> - Kết nối `POST /v1/guest/sessions` để lấy `guest_session_token` khi bàn có hóa đơn `OPEN` (hiển thị thông báo rõ ràng khi trả về `409` bàn chưa mở) <br> - Tải thực đơn qua `GET /v1/guest/menu` (khóa nút chọn khi món `UNAVAILABLE` hoặc `max_portions = 0`) và gom nhóm trạng thái từng phần món (`ORDERED`, `COMPLETED`, `REJECTED`, không cộng tiền món bị từ chối) qua `GET /v1/guest/orders` | 27/10/2026 | 27/10/2026 | https://000078.awsfcaj.com/ |
| 4 | **Tìm hiểu Amazon Cognito OAuth 2.0 Authorization Code + PKCE:** <br> - Nghiên cứu cấu hình Cognito App Client loại **Single-page application (SPA)** không dùng Client Secret, tắt Self-registration và sử dụng **Authorization code grant kèm PKCE (`S256`)** trên trang đăng nhập Hosted UI / Managed Login | 28/10/2026 | 28/10/2026 | https://000081.awsfcaj.com/ <br> https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html |
| 5 | **Phát triển `auth.js`, `login.html` & `callback.html`:** <br> - Sinh ngẫu nhiên `code_verifier`, băm SHA-256 tạo `code_challenge`, xóa ngay tham số `?code=` khỏi thanh địa chỉ bằng `history.replaceState` tại `/callback.html` và kiểm tra `state` chống CSRF (hiệu lực 10 phút) <br> - Xác minh các claim của ID Token (`iss`, `aud`, `token_use === 'id'`, `exp`) và đọc `cognito:groups` để chuyển hướng (`ADMIN -> /finance.html`, `RECEPTION -> /reception.html`, `KITCHEN -> /kitchen.html`, `INVENTORY -> /inventory.html`) | 29/10/2026 | 29/10/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html |
| 6 | **Kiểm thử lưu trữ phiên theo tab & Đăng xuất an toàn:** <br> - Chỉ lưu `id_token` trong `sessionStorage` của tab hiện tại (không lưu giữ Refresh Token dài hạn) và tách biệt hoàn toàn với biến `guestToken` trên trang khách hàng <br> - Kiểm thử hàm `logout()` xóa sạch khóa phiên cục bộ rồi chuyển về Cognito `/logout` (`logout_uri: /login.html`) | 30/10/2026 | 30/10/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/security-creds.html |

### Kết quả đạt được trong tuần 7

* Hoàn thiện trang gọi món QR (`table.html` / `table.js`) mượt mà trên di động, hiển thị minh bạch trạng thái từng phần món và tạm tính chính xác.
* Triển khai an toàn luồng xác thực **OAuth 2.0 Authorization Code + PKCE** với **Amazon Cognito** (ẩn mã `code` trên thanh địa chỉ, không lưu Refresh Token, không lộ Client Secret).
* Đảm bảo nguyên tắc phân tách trách nhiệm: chuyển hướng giao diện theo `cognito:groups` chỉ chọn màn hình làm việc, còn quyền thực thi luôn được kiểm tra ở **Cognito Authorizer** và **AWS Lambda**.
