---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Hoàn thiện hai trang quản trị của Admin gồm báo cáo Thu chi `finance.html` và Nhật ký thao tác `audit.html` kèm biểu đồ cột SVG tự dựng.
* Hoàn tất cơ chế gọi API cùng nguồn qua CloudFront vào **Amazon API Gateway**, gắn khóa chống gửi trùng **`Idempotency-Key`**, bộ tự tải lại `autoRefresh` nhận biết ẩn tab và chuẩn hóa thông báo lỗi `401 / 403 / 409 / 429`.
* Tìm hiểu luồng tự động gửi báo cáo định kỳ và sao lưu 13 bảng DynamoDB sang S3 của nhóm, hoàn thiện điều hướng bàn phím WAI-ARIA và tham dự **AWS Cloud Mastery** ngày `14/11/2026`.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Xây dựng màn hình Admin Thu chi `finance.js` & Nhật ký `audit.js`:** <br> - Viết `finance.js` tổng hợp doanh thu thực thu, hóa đơn chưa thu, chi phí nhập nguyên liệu, hao hụt và tự vẽ biểu đồ cột SVG theo ngày chuẩn múi giờ `Asia/Ho_Chi_Minh` <br> - Viết trang tra cứu chỉ đọc `audit.js` lọc lịch sử từ 1 đến 31 ngày, xem chi tiết bản ghi JSON từng thao tác và tải phân trang theo `cursor` trên `/v1/staff/audit-logs` | 09/11/2026 | 09/11/2026 | [FrontEnd/finance.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/finance.js) <br> [FrontEnd/audit.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/audit.js) <br> [Lambda/AdminDashboard](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/AdminDashboard) <br> [AWS Docs - Detect and Investigate Events](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_detect_investigate_events.html) |
| 3 | **Đấu nối `STAuth.api`, gắn `Idempotency-Key` & `autoRefresh` theo tab:** <br> - Viết `STAuth.api()` bắt buộc đường dẫn `/v1/staff/`, đính kèm `Authorization: Bearer` và `cache: 'no-store'` đi qua behavior `/v1/*` trên CloudFront dùng `Origin path: /dev`, `CachingDisabled`, `AllViewerExceptHostHeader` <br> - Giữ nguyên UUID `Idempotency-Key` khi gửi lại đơn hoặc hóa đơn và viết `autoRefresh()` chu kỳ 15 giây cho Bếp, 30 giây cho Lễ tân tự dừng khi `document.hidden` hoặc đang mở hộp thoại | 10/11/2026 | 10/11/2026 | [FrontEnd/auth.js#L117-L132](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/auth.js#L117-L132) <br> [FrontEnd/ui.js#L185-L207](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/ui.js#L185-L207) <br> [MDN - Document visibilitychange Event](https://developer.mozilla.org/en-US/docs/Web/API/Document/visibilitychange_event) <br> [AWS Docs - CloudFront Managed Cache Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html) |
| 4 | **Kiểm tra `requireRole()`, `errText()` & Trạng thái chờ `aria-busy`:** <br> - Kiểm tra `STAuth.requireRole()` tự chuyển nhân viên về đúng màn hình bộ phận khi vào nhầm URL vai trò khác <br> - Viết `errText()` dịch các mã `401`, `403`, `409 Conflict`, `429` sang thông báo tiếng Việt rõ ràng và kiểm tra khóa nút `busy()` chống bấm đúp cùng màn hình rỗng `empty()` trên cả 9 trang HTML | 11/11/2026 | 11/11/2026 | [FrontEnd/auth.js#L108-L116](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/auth.js#L108-L116) <br> [FrontEnd/ui.js#L160-L173](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/ui.js#L160-L173) <br> [FrontEnd/ui.js#L240-L249](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/ui.js#L240-L249) |
| 5 | **Tìm hiểu luồng Báo cáo định kỳ & Sao lưu 13 bảng DynamoDB của nhóm:** <br> - Đọc mã nguồn và tài liệu hai hàm `SecureTable-Report` và `SecureTable-Backup` chạy theo lịch **Amazon EventBridge Scheduler**, gửi email qua **Amazon SNS** và xuất 13 bảng DynamoDB sang bucket S3 backup | 12/11/2026 | 12/11/2026 | [Lambda/Report](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/Report) <br> [Lambda/Backup](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/Backup) <br> [AWS Docs - EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) <br> [AWS Docs - DynamoDB Data Export to S3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html) |
| 6 | **Hoàn thiện điều hướng WAI-ARIA `tabs()` & Giữ focus tăng giảm món:** <br> - Viết hàm `tabs()` trong `ui.js` hỗ trợ phím mũi tên `ArrowLeft`, `ArrowRight`, `Home`, `End` đồng bộ với `location.hash` <br> - Chỉnh ngăn giỏ hàng trượt trên điện thoại và giữ đúng focus nút cộng/trừ món trong `table.js` khi cập nhật DOM | 13/11/2026 | 13/11/2026 | [FrontEnd/ui.js#L210-L237](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/ui.js#L210-L237) <br> [FrontEnd/table.js#L71-L86](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/table.js#L71-L86) <br> [WAI-ARIA - Tabs Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) |
| 7 | **Tham dự sự kiện AWS Cloud Mastery tại Bitexco:** <br> - Sáng Thứ Bảy từ `08:30 - 12:00` lên tầng 26 Bitexco tham dự *AWS Cloud Mastery*, lắng nghe các anh chị Mentor lưu ý những lỗi sinh viên hay gặp về quyền IAM, sơ đồ kiến trúc và cách chuẩn bị báo cáo dự án | 14/11/2026 | 14/11/2026 | [Event 3 - Bài tổng kết trên AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2340764136688545/) <br> [AWS Docs - IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |

### Kết quả đạt được trong tuần 9

* Hoàn thành đầy đủ cả 4 phân hệ nhân viên trong **SecureTable** gồm Lễ tân, Bếp, Kho và Admin Thu chi - Nhật ký thao tác.
* Nối hoàn chỉnh luồng gọi API `/v1/*`, chống gửi trùng bằng `Idempotency-Key`, tiết kiệm lượt gọi Lambda nhờ `autoRefresh` theo trạng thái tab và hỗ trợ bàn phím WAI-ARIA.
* Thu hoạch nhiều lưu ý quan trọng từ buổi **AWS Cloud Mastery** để chuẩn hóa dự án trước giai đoạn tích hợp.
