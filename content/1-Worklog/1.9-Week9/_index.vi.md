---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Hoàn thiện cơ chế gọi API cùng nguồn đi qua CloudFront tới **Amazon API Gateway REST API**, tách rõ luồng `/v1/guest/*` của khách và `STAuth.api` cho `/v1/staff/*` của nhân viên.
* Gắn khóa chống gửi trùng **`Idempotency-Key`** cho các thao tác ghi dữ liệu như đặt món, mở hóa đơn, đóng hóa đơn, nhập kho và viết bộ tự động tải lại `autoRefresh` tiết kiệm lượt gọi Lambda.
* Tìm hiểu luồng tự động gửi báo cáo và sao lưu dữ liệu bằng EventBridge Scheduler, SNS, DynamoDB Export to S3 của nhóm và tham dự sự kiện **AWS Cloud Mastery**.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Đấu nối API `/v1/guest/*` & `/v1/staff/*` qua CloudFront:** <br> - Viết `STAuth.api()` trong `auth.js` kiểm tra đường dẫn bắt đầu bằng `/v1/staff/`, tự đính kèm `Authorization: Bearer` và tắt lưu đệm trình duyệt với `cache: 'no-store'` <br> - Thống nhất với bạn làm Backend cấu hình behavior `/v1/*` trên CloudFront dùng `Origin path: /dev`, `CachingDisabled` và `AllViewerExceptHostHeader` để trình duyệt gọi thẳng cùng domain mà không cần cấu hình CORS riêng | 09/11/2026 | 09/11/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html |
| 3 | **Gắn `Idempotency-Key` & Viết `autoRefresh` nhận biết trạng thái tab:** <br> - Giữ nguyên mã UUID `Idempotency-Key` khi khách bấm gửi lại đơn trong `table.js`, khi Lễ tân mở hoặc đóng tiếp hóa đơn dở trong `reception.js` và khi Kho lưu phiếu để không bị nhân đôi bản ghi lúc mạng chập chờn <br> - Đặt chu kỳ `autoRefresh` 15 giây ở trang Bếp và 30 giây ở trang Lễ tân, tự ngắt khi tab bị ẩn hoặc khi nhân viên đang gõ trong hộp thoại | 10/11/2026 | 10/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| 4 | **Kiểm tra phân trang theo quyền `requireRole` & Bắt lỗi `401 / 403 / 409`:** <br> - Rà soát `STAuth.requireRole()` chặn mở nhầm trang giữa 4 nhóm `ADMIN`, `RECEPTION`, `KITCHEN`, `INVENTORY` <br> - Viết thông báo tiếng Việt rõ ràng khi phiên đăng nhập hết hạn, sai quyền hoặc gặp lỗi `409 Conflict` lúc bàn vừa đóng hay món vừa hết | 11/11/2026 | 11/11/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html |
| 5 | **Tìm hiểu luồng Báo cáo định kỳ & Sao lưu của nhóm:** <br> - Đọc tài liệu về **Amazon EventBridge Scheduler**, **Amazon SNS** và **DynamoDB PITR / Export to S3** cho 13 bảng dữ liệu để nắm rõ toàn bộ luồng gửi email báo cáo và sao lưu hàng tuần | 12/11/2026 | 12/11/2026 | https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html <br> https://000059.awsfcaj.com/ |
| 6 | **Kiểm thử giao diện & Tham dự AWS Cloud Mastery ngày 14/11:** <br> - Kiểm tra kỹ trạng thái chờ tải `aria-busy`, màn hình trống và nút thử lại khi rớt mạng trên tất cả các trang <br> - Sáng Thứ Bảy 14/11/2026 cùng nhóm lên tầng 26 Bitexco tham dự buổi chia sẻ **AWS Cloud Mastery** | 13/11/2026 | 14/11/2026 | https://000085.awsfcaj.com/ |

### Kết quả đạt được trong tuần 9

* Nối thông luồng gọi API `/v1/guest/*` và `/v1/staff/*` qua CloudFront vào API Gateway REST API, chống ghi trùng dữ liệu bằng `Idempotency-Key` và tránh gọi Lambda dư thừa nhờ `autoRefresh` tự dừng khi ẩn tab.
* Hiểu liền mạch cả phần xử lý đơn hàng trực tuyến lẫn phần lập lịch báo cáo và sao lưu tự động của **SecureTable**.
* Rút thêm nhiều kinh nghiệm thực tế về cách giới hạn IAM Policy và chuẩn bị bài thuyết trình dự án qua buổi **AWS Cloud Mastery**.
