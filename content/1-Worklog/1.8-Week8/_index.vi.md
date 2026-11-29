---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

* Xây dựng đầy đủ giao diện làm việc cho 4 bộ phận nhân viên trong **SecureTable** gồm Lễ tân `reception.html`, Bếp `kitchen.html`, Kho `inventory.html` cùng hai trang Thu chi `finance.html` và Nhật ký thao tác `audit.html` của Admin.
* Viết bộ hàm dựng DOM dùng chung `ui.js` và thanh điều hướng `shell.js`, bắt buộc gán mọi dữ liệu nhận từ API qua `textContent` và `createTextNode` để chặn lỗi **DOM-based XSS**.
* Cùng nhóm rà soát chi phí các dịch vụ bảo mật và thống nhất dùng mã hóa mặc định miễn phí trên S3 và DynamoDB.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Xây dựng màn hình Lễ tân `reception.html` & `reception.js`:** <br> - Làm sơ đồ bàn hiển thị 3 trạng thái `FREE`, `OCCUPIED`, `CLOSING`, nút sao chép nhanh đường dẫn mã QR của từng bàn và bảng xem chi tiết hóa đơn <br> - Viết hộp thoại mở hóa đơn theo số khách và biểu mẫu đóng hóa đơn chọn `PAID` hoặc `UNPAID` bắt buộc nhập ghi chú lý do, đồng thời cho phép tiếp tục hoàn tất nếu hóa đơn đang kẹt ở `CLOSING` | 02/11/2026 | 02/11/2026 | [FrontEnd/reception.html](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/reception.html) <br> [FrontEnd/reception.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/reception.js) <br> [Lambda/Reception](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/Reception) |
| 3 | **Xây dựng màn hình Bếp `kitchen.html` & `kitchen.js`:** <br> - Thiết kế thẻ từng phần món chờ chế biến hiện số bàn và số phút đã đợi, tự đổi màu cảnh báo khi quá 10 phút và 20 phút <br> - Viết nút bấm hai bước `armButton` khi xác nhận **Xong** để tránh chạm nhầm và hộp thoại cảnh báo 2 bước trước khi từ chối món do `OUT_OF_STOCK` làm khóa món trên thực đơn khách | 03/11/2026 | 03/11/2026 | [FrontEnd/kitchen.html](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/kitchen.html) <br> [FrontEnd/kitchen.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/kitchen.js) <br> [Lambda/Kitchen](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/Kitchen) |
| 4 | **Xây dựng màn hình Kho `inventory.html` & `inventory.js`:** <br> - Chia tab theo dõi nguyên liệu theo 3 mức tồn `OK`, `LOW`, `OUT_OF_STOCK` <br> - Làm biểu mẫu tạo phiếu nhập kho nhiều dòng, chức năng điều chỉnh phiếu nhập gần nhất và luồng chốt kiểm kê cuối ngày có bước xem trước độ lệch tồn kho trước khi xác nhận ghi vào DynamoDB | 04/11/2026 | 04/11/2026 | [FrontEnd/inventory.html](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/inventory.html) <br> [FrontEnd/inventory.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/inventory.js) <br> [Lambda/Inventory](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/Inventory) <br> [AWS Docs - DynamoDB Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |
| 5 | **Xây dựng màn hình Admin `finance.html` & `audit.html`:** <br> - Viết `finance.js` tổng hợp doanh thu thực thu, tiền chưa thu, chi phí nhập nguyên liệu, giá trị hao hụt và dựng biểu đồ cột SVG theo múi giờ `Asia/Ho_Chi_Minh` <br> - Viết trang tra cứu `audit.js` chỉ đọc cho phép lọc từ 1 đến 31 ngày, xem chi tiết bản ghi JSON từng sự kiện và tải tiếp phân trang bằng tham số `cursor` trên `/v1/staff/audit-logs` | 05/11/2026 | 05/11/2026 | [FrontEnd/finance.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/finance.js) <br> [FrontEnd/audit.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/audit.js) <br> [Lambda/AdminDashboard](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/AdminDashboard) <br> [AWS Docs - Detect and Investigate Events](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_detect_investigate_events.html) |
| 6 | **Rà soát chống XSS trong `ui.js`, `shell.js` & Chốt mã hóa dữ liệu tĩnh:** <br> - Kiểm tra toàn bộ hàm `h()` và `append()` trong `ui.js` để mọi chuỗi đầu vào như tên món, ghi chú hóa đơn `UNPAID`, lý do hủy món hay nội dung Audit Log đều đi qua `node.textContent` và `document.createTextNode`, tuyệt đối không gọi `innerHTML` <br> - Họp nhóm thống nhất giữ mã hóa mặc định miễn phí `SSE-S3` trên S3 và khóa do AWS sở hữu trên DynamoDB thay vì bật KMS Customer Managed Key tốn phí theo tháng | 06/11/2026 | 06/11/2026 | [FrontEnd/ui.js#L9-L27](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/ui.js#L9-L27) <br> [FrontEnd/shell.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/shell.js) <br> [OWASP - DOM Based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) <br> [MDN - Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent) <br> [AWS Docs - DynamoDB Encryption at Rest](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/EncryptionAtRest.html) |

### Kết quả đạt được trong tuần 8

* Hoàn thành trọn bộ màn hình nghiệp vụ cho 4 nhóm `RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN` dùng chung thanh đầu trang `shell.js` và biểu đồ SVG tự vẽ không cần thư viện ngoài.
* Loại bỏ nguy cơ **DOM-based XSS** trên toàn bộ giao diện nhờ quy ước dựng phần tử qua `textContent` và `createTextNode` trong `ui.js`.
* Có màn hình **Audit Logs** trực quan để người quản lý đối chiếu lại lịch sử mở/đóng hóa đơn, từ chối món và điều chỉnh kho nguyên liệu.
