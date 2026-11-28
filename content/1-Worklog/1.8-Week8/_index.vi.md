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
| 2 | **Xây dựng giao diện Lễ tân (`reception.html` & `reception.js`):** <br> - Thiết kế sơ đồ bàn trực quan hiển thị trạng thái từng bàn (`AVAILABLE`, `OCCUPIED`, `CLOSING`), bộ tạo đường dẫn/mã QR cho bàn và chi tiết hóa đơn đang mở <br> - Xây dựng luồng mở bill mới và hộp thoại xác nhận đóng bill (đã thanh toán / chưa thu / đóng bill trống) | 02/11/2026 | 02/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html |
| 3 | **Xây dựng màn hình Bếp (`kitchen.html` & `kitchen.js`):** <br> - Thiết kế thẻ món chờ chế biến hiển thị số bàn, ghi chú món và đồng hồ đếm thời gian chờ (cảnh báo màu khi món chờ trên 10–20 phút) <br> - Áp dụng nút bấm xác nhận 2 bước (`armButton`: bấm lần 2 mới gửi) cho thao tác **Xong** và hộp thoại chọn lý do khi **Từ chối món** (hết nguyên liệu hoặc lý do khác) để tránh bấm nhầm | 03/11/2026 | 03/11/2026 | https://docs.aws.amazon.com/lambda/latest/dg/welcome.html |
| 4 | **Xây dựng màn hình Kho (`inventory.html` & `inventory.js`):** <br> - Phát triển các tab quản lý tồn kho nguyên liệu: lập phiếu nhập kho mới, chốt kiểm kê thực tế và điều chỉnh phiếu nhập kèm lý do minh bạch | 04/11/2026 | 04/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| 5 | **Xây dựng màn hình Admin (`finance.html` & `audit.html`):** <br> - Phát triển bảng theo dõi doanh thu - chi phí nguyên liệu (`finance.js`) và trang tra cứu **Audit Dashboard** (`audit.js`) có bộ lọc theo khoảng ngày (tối đa 31 ngày), người thực hiện, loại hành động và phân trang bằng `cursor` | 05/11/2026 | 05/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_detect_investigate_events.html |
| 6 | **Chuẩn hóa `ui.js` chống XSS & Thống nhất cấu hình mã hóa:** <br> - Hoàn thiện hàm tạo phần tử DOM `h()` trong `ui.js`: mọi chuỗi dữ liệu trả về từ API (tên món, ghi chú của khách, lý do hủy, lịch sử audit) đều gán qua `textContent` và `createTextNode`, **tuyệt đối không dùng `innerHTML`** <br> - Thống nhất cùng nhóm tận dụng mã hóa mặc định miễn phí (`SSE-S3` và khóa AWS-owned của DynamoDB) để giữ đúng dự toán ngân sách | 06/11/2026 | 06/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/EncryptionAtRest.html |

### Kết quả đạt được trong tuần 8

* Hoàn thành trọn bộ màn hình vận hành nội bộ cho cả 4 nhóm quyền (`RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN`) với thanh điều hướng dùng chung (`shell.js`).
* Loại bỏ rủi ro **DOM-based XSS** từ ghi chú đặt món của khách hoặc dữ liệu nhập liệu nhờ cơ chế dựng DOM an toàn trong `ui.js`.
* Xây dựng giao diện **Audit Dashboard** rõ ràng, hỗ trợ đối chiếu đầy đủ các sự kiện đóng bill, từ chối món, báo hết nguyên liệu và điều chỉnh kho.
