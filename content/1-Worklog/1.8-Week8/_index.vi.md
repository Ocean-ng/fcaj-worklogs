---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

* Xây dựng đủ 4 trang làm việc của nhân viên trong **SecureTable** gồm Lễ tân `reception.html`, Bếp `kitchen.html`, Kho `inventory.html` cùng hai trang Thu chi `finance.html` và Nhật ký `audit.html` của Admin.
* Viết bộ hàm dựng giao diện chung `ui.js` và thanh đầu trang `shell.js`, gán toàn bộ dữ liệu từ API bằng `textContent` để chống lỗi XSS thay vì dùng `innerHTML`.
* Cùng nhóm chốt phương án dùng mã hóa mặc định trên S3 và DynamoDB để không phát sinh thêm chi phí.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Xây dựng trang Lễ tân `reception.html` & `reception.js`:** <br> - Làm sơ đồ bàn thể hiện 3 trạng thái `FREE`, `OCCUPIED`, `CLOSING`, kèm nút chép nhanh link QR của bàn và khung xem chi tiết hóa đơn <br> - Làm hộp thoại mở bàn theo số lượng khách và biểu mẫu đóng hóa đơn cho phép chọn `PAID` hoặc `UNPAID` bắt buộc kèm ghi chú, hỗ trợ bấm tiếp tục khi hóa đơn đang ở trạng thái `CLOSING` | 02/11/2026 | 02/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html |
| 3 | **Xây dựng màn hình Bếp `kitchen.html` & `kitchen.js`:** <br> - Thiết kế thẻ từng phần món chờ nấu hiển thị số bàn và thời gian đã chờ, tự đổi màu nhắc nhở khi món chờ quá 10 và 20 phút <br> - Làm nút bấm 2 lần xác nhận `armButton` khi báo **Xong** để tránh bấm nhầm và hộp thoại cảnh báo 2 bước khi báo hết nguyên liệu `OUT_OF_STOCK` hoặc từ chối vì lý do khác | 03/11/2026 | 03/11/2026 | https://docs.aws.amazon.com/lambda/latest/dg/welcome.html |
| 4 | **Xây dựng màn hình Kho `inventory.html` & `inventory.js`:** <br> - Làm các tab theo dõi nguyên liệu theo mức `OK`, `LOW`, `OUT_OF_STOCK`, tạo phiếu nhập kho nhiều dòng, sửa phiếu nhập gần nhất và chốt kiểm kê cuối ngày có bước xem trước chênh lệch rồi mới xác nhận | 04/11/2026 | 04/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| 5 | **Xây dựng trang Admin `finance.html` & `audit.html`:** <br> - Làm trang Thu chi `finance.js` tính tiền đã thu, giá vốn, thất thoát nguyên liệu và tự vẽ biểu đồ cột SVG theo ngày chuẩn giờ Việt Nam <br> - Làm trang Nhật ký thao tác `audit.js` chỉ đọc cho phép lọc từ 1 đến 31 ngày, vẽ biểu đồ SVG, xem chi tiết JSON từng dòng và phân trang bằng `cursor` qua `/v1/staff/audit-logs` | 05/11/2026 | 05/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_detect_investigate_events.html |
| 6 | **Hoàn thiện `ui.js` chống XSS & Chốt cấu hình mã hóa:** <br> - Kiểm tra toàn bộ hàm `h()` trong `ui.js` để mọi chuỗi văn bản như tên món, ghi chú hóa đơn chưa thu, lý do từ chối món hay bản ghi audit đều đi qua `textContent` và `createTextNode`, không dùng `innerHTML` ở bất kỳ đâu <br> - Thống nhất với nhóm giữ mã hóa mặc định miễn phí `SSE-S3` trên S3 và khóa do AWS quản lý trên DynamoDB để không vượt dự toán | 06/11/2026 | 06/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/EncryptionAtRest.html |

### Kết quả đạt được trong tuần 8

* Hoàn thiện giao diện làm việc cho cả 4 nhóm `RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN` dùng chung thanh điều hướng `shell.js` và biểu đồ SVG tự dựng gọn nhẹ.
* Chặn triệt để nguy cơ chèn mã độc **DOM-based XSS** trên trình duyệt nhờ chỉ dùng `textContent`.
* Có đầy đủ màn hình **Thu chi** và **Nhật ký thao tác** để chủ quán kiểm tra lại mọi thay đổi về hóa đơn và kho nguyên liệu.
