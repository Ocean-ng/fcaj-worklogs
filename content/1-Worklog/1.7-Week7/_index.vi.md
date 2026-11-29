---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

* Xây dựng trang gọi món bằng mã QR cho khách hàng trong `table.html` và `table.js`, bao gồm kiểm tra định dạng mã bàn, khởi tạo **Guest Session**, hiển thị thực đơn theo số phần tối đa và xem lại **Món đã đặt**.
* Tìm hiểu và tích hợp xác thực nhân viên với **Amazon Cognito User Pool** theo chuẩn **OAuth 2.0 Authorization Code + PKCE** qua trang đăng nhập Hosted UI / Managed Login.
* Hoàn thiện `login.html`, `callback.html`, `callback.js` và `auth.js` để đổi mã ủy quyền lấy ID Token, kiểm tra tính hợp lệ và chuyển hướng nhân viên theo nhóm quyền `cognito:groups`.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Xây dựng giao diện Gọi món tại bàn `table.html`:** <br> - Thiết kế trang khách hàng gồm nhãn số bàn, danh sách món ăn, thanh giỏ hàng cố định ở cuối màn hình điện thoại, hộp thoại xác nhận đơn và mục **Món đã đặt** <br> - Hiện thông báo nhắc quét mã QR trên bàn nếu đường dẫn thiếu hoặc sai mã bàn như `T01`, `T02` | 26/10/2026 | 26/10/2026 | https://aws.amazon.com/serverless/ |
| 3 | **Xử lý Guest Session, Thực đơn & Lịch sử đơn trong `table.js`:** <br> - Gọi `POST /v1/guest/sessions` lấy `guest_session_token` khi bàn đang có hóa đơn `OPEN`, báo rõ cho khách nếu bàn chưa được Lễ tân mở <br> - Tải thực đơn qua `GET /v1/guest/menu`, tự khóa nút thêm món khi hết nguyên liệu hoặc `max_portions = 0`, đồng thời gom nhóm trạng thái `ORDERED`, `COMPLETED`, `REJECTED` qua `GET /v1/guest/orders` mà không cộng tiền các món bị từ chối | 27/10/2026 | 27/10/2026 | https://000078.awsfcaj.com/ |
| 4 | **Tìm hiểu Amazon Cognito OAuth 2.0 Authorization Code + PKCE:** <br> - Đọc tài liệu cấu hình Cognito App Client dạng Single-page application không dùng Client Secret, tắt tự đăng ký tài khoản và bật Authorization code grant kèm PKCE `S256` trên trang đăng nhập Hosted UI | 28/10/2026 | 28/10/2026 | https://000081.awsfcaj.com/ <br> https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html |
| 5 | **Viết `auth.js`, `login.html` & `callback.html`:** <br> - Sinh `code_verifier`, băm SHA-256 tạo `code_challenge`, xóa ngay tham số `?code=` trên thanh địa chỉ bằng `history.replaceState` tại `/callback.html` và kiểm tra `state` trong hạn 10 phút <br> - Kiểm tra các trường `iss`, `aud`, `token_use`, `exp` của ID Token rồi dựa vào `cognito:groups` để chuyển nhân viên vào đúng trang `/finance.html`, `/reception.html`, `/kitchen.html` hoặc `/inventory.html` | 29/10/2026 | 29/10/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html |
| 6 | **Kiểm thử lưu trữ phiên theo tab & Đăng xuất:** <br> - Chỉ giữ `id_token` trong `sessionStorage` của tab đang mở, không lưu Refresh Token dài hạn và tách hẳn với biến `guestToken` bên trang khách <br> - Kiểm thử nút Đăng xuất xóa sạch phiên trong trình duyệt rồi chuyển qua Cognito `/logout` về lại `/login.html` | 30/10/2026 | 30/10/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/security-creds.html |

### Kết quả đạt được trong tuần 7

* Hoàn thành trang gọi món QR `table.html` và `table.js` dễ dùng trên điện thoại, giới hạn đúng số phần còn đặt được và tính tiền tạm tính chính xác.
* Tích hợp xong đăng nhập **OAuth 2.0 Authorization Code + PKCE** với **Amazon Cognito**, ẩn mã `code` khỏi thanh địa chỉ và không để lộ bất kỳ Client Secret nào trong JavaScript.
* Giữ đúng nguyên tắc phân quyền: điều hướng giao diện theo `cognito:groups` chỉ để mở đúng màn hình làm việc, còn kiểm tra quyền thật sự nằm ở **Cognito Authorizer** và **AWS Lambda**.
