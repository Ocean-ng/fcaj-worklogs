---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Hoàn thiện cơ chế gọi API cùng nguồn (`fetch('/v1/...')` đi qua CloudFront tới **Amazon API Gateway REST API**) cho toàn bộ các trang Guest và Staff của **SecureTable**.
* Tích hợp khóa chống gửi trùng **`Idempotency-Key`** khi đặt món, cơ chế tự làm mới thông minh (`autoRefresh` tạm dừng khi ẩn tab trình duyệt) để tiết kiệm lượt gọi Lambda và xử lý mã lỗi `401 / 403`.
* Tìm hiểu luồng tự động hóa báo cáo và sao lưu (`EventBridge Scheduler + SNS + DynamoDB Export to S3`) của nhóm và tham dự sự kiện **AWS Cloud Mastery**.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Đấu nối luồng gọi API `/v1/*` qua cùng domain CloudFront:** <br> - Chuẩn hóa hàm gọi `fetch('/v1' + path, { cache: 'no-store' })` đính kèm `Authorization: Bearer <token>` (ID Token của Staff hoặc Guest Session Token) <br> - Phối hợp với bạn làm Backend thiết kế đường đi qua CloudFront behavior `/v1/*` (`Origin path: /dev`, `CachingDisabled`, `AllViewerExceptHostHeader`) để không phát sinh lỗi CORS chéo nguồn | 09/11/2026 | 09/11/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html |
| 3 | **Xử lý `Idempotency-Key` & Làm mới tự động tiết kiệm chi phí:** <br> - Sinh khóa UUID `Idempotency-Key` lưu trong `pendingKey` ở `table.js` để giữ nguyên khi gửi lại cùng một đơn lúc mạng chập chờn, chống ghi trùng đơn vào DynamoDB <br> - Viết hàm `autoRefresh` (chu kỳ 15 giây cho Bếp) tự động tạm dừng khi `document.hidden === true` để tránh gọi API/Lambda lãng phí khi nhân viên chuyển tab | 10/11/2026 | 10/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| 4 | **Đồng bộ kiểm tra nhóm quyền `requireRole` & Xử lý lỗi `401 / 403`:** <br> - Hoàn thiện `STAuth.requireRole()` chặn truy cập nhầm trang giữa 4 nhóm `ADMIN`, `RECEPTION`, `KITCHEN`, `INVENTORY` <br> - Hiển thị hộp thông báo (`notice` / `toast`) rõ ràng khi API trả về `401 Unauthorized` hoặc `403 Forbidden` | 11/11/2026 | 11/11/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html |
| 5 | **Tìm hiểu luồng Automation Báo cáo & Backup của dự án:** <br> - Đọc tài liệu về **Amazon EventBridge Scheduler**, **Amazon SNS** và **DynamoDB PITR / Export to S3** (13 bảng nghiệp vụ) để hiểu rõ cơ chế gửi báo cáo email và sao lưu hàng tuần của hệ thống | 12/11/2026 | 12/11/2026 | https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html <br> https://000059.awsfcaj.com/ |
| 6 | **Kiểm thử các trạng thái giao diện & Tham dự AWS Cloud Mastery (14/11):** <br> - Kiểm thử đầy đủ các trạng thái đang tải (`aria-busy`), danh sách trống (`empty`) và mất kết nối mạng trên mọi trang <br> - Tham dự buổi chia sẻ trực tiếp **AWS Cloud Mastery** (Sáng Thứ Bảy 14/11/2026 tại Tầng 26 Bitexco) cùng nhóm | 13/11/2026 | 14/11/2026 | https://000085.awsfcaj.com/ |

### Kết quả đạt được trong tuần 9

* Đấu nối mạch lạc tầng giao tiếp `/v1/*` giữa trình duyệt, CloudFront và API Gateway REST API, chống gửi trùng đơn nhờ `Idempotency-Key` và tối ưu số lượt gọi Lambda nhờ cơ chế `autoRefresh` nhận biết trạng thái tab.
* Nắm vững toàn bộ kiến trúc của **SecureTable** từ luồng giao dịch trực tuyến đến luồng lập lịch tự động ngầm.
* Đúc kết thêm nhiều lưu ý thực tế về rà soát IAM Least Privilege và trình bày kiến trúc tại sự kiện **AWS Cloud Mastery**.
