---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Hoàn thiện cơ chế gọi API cùng nguồn qua CloudFront tới **Amazon API Gateway REST API**: tách bạch hàm gọi `/v1/guest/*` của khách và `STAuth.api('/v1/staff/*')` của nhân viên.
* Tích hợp khóa chống gửi trùng **`Idempotency-Key`** cho các thao tác ghi quan trọng (gửi đơn món, mở hóa đơn, đóng hóa đơn, nhập/kiểm kho) và cơ chế tự làm mới thông minh (`autoRefresh`).
* Tìm hiểu luồng tự động hóa báo cáo và sao lưu (`EventBridge Scheduler + SNS + DynamoDB Export to S3`) của nhóm và tham dự sự kiện **AWS Cloud Mastery**.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Đấu nối luồng gọi API `/v1/guest/*` & `/v1/staff/*` qua CloudFront:** <br> - Chuẩn hóa `STAuth.api()` trong `auth.js` bắt buộc đường dẫn bắt đầu bằng `/v1/staff/` và đính kèm `Authorization: Bearer <id_token>` (`cache: 'no-store'`), tách biệt với hàm gọi `/v1/guest/*` trong `table.js` <br> - Phối hợp với bạn làm Backend thiết kế CloudFront behavior `/v1/*` (`Origin path: /dev`, `CachingDisabled`, `AllViewerExceptHostHeader`) để không vướng lỗi CORS chéo nguồn | 09/11/2026 | 09/11/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html |
| 3 | **Xử lý `Idempotency-Key` & Làm mới tự động tiết kiệm chi phí:** <br> - Sinh và giữ khóa `Idempotency-Key` khi khách gửi lại đơn (`table.js`), khi Lễ tân mở hoặc đóng hóa đơn (`st_reception_close_<bill_id>` trong `reception.js`) và khi Kho ghi phiếu để chống tạo bản ghi trùng lúc mạng yếu <br> - Hoàn thiện `autoRefresh` (15 giây cho Bếp, 30 giây cho Lễ tân) tự động tạm dừng khi `document.hidden === true` hoặc khi nhân viên đang mở hộp thoại nhập liệu | 10/11/2026 | 10/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| 4 | **Đồng bộ kiểm tra nhóm quyền `requireRole` & Xử lý lỗi `401 / 403 / 409`:** <br> - Hoàn thiện `STAuth.requireRole()` chặn truy cập nhầm trang giữa 4 nhóm `ADMIN`, `RECEPTION`, `KITCHEN`, `INVENTORY` <br> - Hiển thị thông báo tiếng Việt dễ hiểu khi gặp mã `401 / 403` (hết phiên/sai quyền) hoặc `409 Conflict` (xung đột trạng thái bàn/nguyên liệu) | 11/11/2026 | 11/11/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html |
| 5 | **Tìm hiểu luồng Automation Báo cáo & Backup của dự án:** <br> - Đọc tài liệu về **Amazon EventBridge Scheduler**, **Amazon SNS** và **DynamoDB PITR / Export to S3** (13 bảng nghiệp vụ) để hiểu rõ cơ chế gửi báo cáo email và sao lưu hàng tuần của hệ thống | 12/11/2026 | 12/11/2026 | https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html <br> https://000059.awsfcaj.com/ |
| 6 | **Kiểm thử các trạng thái giao diện & Tham dự AWS Cloud Mastery (14/11):** <br> - Kiểm thử đầy đủ các trạng thái đang tải (`aria-busy`), danh sách trống (`empty`) và thử lại khi mất mạng trên toàn bộ trang <br> - Tham dự buổi chia sẻ trực tiếp **AWS Cloud Mastery** (Sáng Thứ Bảy 14/11/2026 tại Tầng 26 Bitexco) cùng nhóm | 13/11/2026 | 14/11/2026 | https://000085.awsfcaj.com/ |

### Kết quả đạt được trong tuần 9

* Đấu nối chặt chẽ tầng giao tiếp `/v1/guest/*` và `/v1/staff/*` qua CloudFront -> API Gateway REST API, bảo vệ an toàn các thao tác ghi bằng `Idempotency-Key` và giảm lượt gọi Lambda dư thừa nhờ `autoRefresh` thông minh.
* Nắm vững toàn bộ kiến trúc của **SecureTable** từ luồng giao dịch trực tuyến đến luồng lập lịch tự động ngầm.
* Đúc kết thêm nhiều lưu ý thực tế về rà soát IAM Least Privilege và trình bày kiến trúc tại sự kiện **AWS Cloud Mastery**.
