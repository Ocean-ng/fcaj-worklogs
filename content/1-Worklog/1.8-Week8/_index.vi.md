---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

* Phát triển đầy đủ 4 phân hệ giao diện nhân viên của **SecureTable**: Lễ tân (`reception.html`), Bếp (`kitchen.html`), Kho nguyên liệu (`inventory.html`) và Quản trị viên (`finance.html` & `audit.html`).
* Xây dựng bộ tiện ích giao diện dùng chung (`ui.js` & `shell.js`) đảm bảo **chống tấn công XSS tuyệt đối** bằng cách gán toàn bộ dữ liệu từ API qua `textContent` (không dùng `innerHTML`).
* Cùng nhóm thống nhất phương án mã hóa dữ liệu mặc định tối ưu chi phí trên S3 và DynamoDB.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Xây dựng giao diện Lễ tân (`reception.html` & `reception.js`):** <br> - Thiết kế sơ đồ bàn hiển thị trạng thái thực tế (`FREE`, `OCCUPIED`, `CLOSING`), tiện ích chép nhanh link QR của bàn (`/?table=T01`) và chi tiết hóa đơn đang mở <br> - Xây dựng hộp thoại mở bàn mới (chọn số khách) và biểu mẫu đóng hóa đơn (`PAID` đã thu / `UNPAID` chưa thu bắt buộc nhập ghi chú, hỗ trợ tiếp tục hoàn tất hóa đơn đang ở trạng thái `CLOSING`) | 02/11/2026 | 02/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html |
| 3 | **Xây dựng màn hình Bếp (`kitchen.html` & `kitchen.js`):** <br> - Thiết kế thẻ từng phần món chờ chế biến hiển thị số bàn và đồng hồ đếm thời gian chờ (đổi màu cảnh báo khi chờ từ 10 và 20 phút) <br> - Áp dụng nút xác nhận 2 lần bấm (`armButton`) khi báo **Xong** và quy trình cảnh báo 2 bước khi **Từ chối món do hết nguyên liệu** (`OUT_OF_STOCK`: tồn kho về `0`, tự động từ chối các món chờ có liên quan) hoặc lý do khác (`OTHER`) | 03/11/2026 | 03/11/2026 | https://docs.aws.amazon.com/lambda/latest/dg/welcome.html |
| 4 | **Xây dựng màn hình Kho (`inventory.html` & `inventory.js`):** <br> - Phát triển các tab quản lý nguyên liệu (`OK`, `LOW`, `OUT_OF_STOCK`): lập phiếu nhập kho nhiều dòng, điều chỉnh phiếu nhập mới nhất và kiểm kê cuối ngày có bước **Xem trước (`preview`) rồi mới Xác nhận** | 04/11/2026 | 04/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| 5 | **Xây dựng màn hình Admin (`finance.html` & `audit.html`):** <br> - Phát triển trang Thu chi (`finance.js`: bảng kê doanh thu - giá vốn - thất thoát, biểu đồ cột SVG theo ngày theo múi giờ `Asia/Ho_Chi_Minh`) <br> - Phát triển trang Nhật ký thao tác chỉ đọc (`audit.js`: lọc khoảng 1–31 ngày, biểu đồ SVG, xem chi tiết JSON từng bản ghi và phân trang `cursor` trên `/v1/staff/audit-logs`) | 05/11/2026 | 05/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_detect_investigate_events.html |
| 6 | **Chuẩn hóa `ui.js` chống XSS & Thống nhất cấu hình mã hóa:** <br> - Hoàn thiện hàm dựng phần tử DOM `h()` trong `ui.js`: mọi chuỗi dữ liệu từ API và người dùng (tên món, ghi chú đóng hóa đơn chưa thu, lý do từ chối món, dữ liệu kiểm kê, lịch sử audit) đều gán bằng `textContent` và `createTextNode`, **tuyệt đối không dùng `innerHTML`** <br> - Thống nhất cùng nhóm tận dụng mã hóa mặc định miễn phí (`SSE-S3` và khóa AWS-owned của DynamoDB) để giữ đúng dự toán ngân sách | 06/11/2026 | 06/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/EncryptionAtRest.html |

### Kết quả đạt được trong tuần 8

* Hoàn thành trọn bộ màn hình vận hành nội bộ cho cả 4 nhóm quyền (`RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN`) cùng thanh điều hướng chung (`shell.js`) và biểu đồ SVG tự vẽ không cần thư viện ngoài.
* Loại bỏ hoàn toàn nguy cơ **DOM-based XSS** nhờ cơ chế gán dữ liệu qua `textContent` xuyên suốt toàn bộ giao diện.
* Xây dựng trực quan trang **Thu chi** và **Nhật ký thao tác (`Audit Logs`)** giúp chủ quán đối soát minh bạch mọi biến động hóa đơn và nguyên liệu.
