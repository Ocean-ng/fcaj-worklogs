---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Nghiên cứu có hệ thống tài liệu chính thức của AWS về **Shared Responsibility Model**, **Bảo mật lưu trữ Amazon S3** và **Quản lý định danh IAM & AWS CloudTrail** để biên soạn bài chia sẻ kiến thức lên cộng đồng **AWS Study Group VN**.
* Tinh chỉnh toàn diện trải nghiệm giao diện, hiệu ứng chuyển cảnh mượt mà và khả năng tiếp cận bàn phím (WAI-ARIA tabs/dialogs) cho Frontend **SecureTable**.
* Rà soát đối chiếu từng đường dẫn `/v1/guest/*` và `/v1/staff/*`, cấu trúc dữ liệu và phân quyền của 4 nhóm nhân viên khớp 100% với 8 hàm Lambda của nhóm trước khi đưa lên GitHub chung.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Nghiên cứu sâu Shared Responsibility Model & IAM Security:** <br> - Đọc tài liệu AWS Well-Architected Security Pillar, bảo vệ Root User bằng MFA, sử dụng thông tin xác thực tạm thời (IAM Role / Federation) và nguyên tắc Least Privilege | 16/11/2026 | 16/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html <br> https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html |
| 3 | **Nghiên cứu Bảo mật Amazon S3 & AWS CloudTrail:** <br> - Tìm hiểu cơ chế mặc định trên S3 (4 cài đặt Block Public Access, mã hóa SSE-S3, S3 Versioning và lưu ý chi phí lưu nhiều phiên bản) cùng phạm vi tra cứu 90 ngày management events của CloudTrail Event History <br> - Biên soạn bản nháp và sơ đồ minh họa để đăng bài chia sẻ lên nhóm học tập | 17/11/2026 | 17/11/2026 | https://aws.amazon.com/compliance/shared-responsibility-model/ <br> https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html |
| 4 | **Đăng 3 bài chia sẻ lên AWS Study Group VN & Tinh chỉnh UI Frontend:** <br> - Đăng tải 3 bài viết tổng hợp kiến thức bảo mật AWS lên cộng đồng **AWS Study Group VN** <br> - Hoàn thiện giao diện, hiệu ứng đóng/mở giỏ hàng trên di động, giữ vị trí con trỏ bàn phím khi cập nhật món và điều hướng tab chuẩn WAI-ARIA cho Frontend **SecureTable** | 18/11/2026 | 18/11/2026 | https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html |
| 5 | **Đối chiếu đặc tả REST API giữa Frontend và 8 hàm Lambda:** <br> - Rà soát từng đường dẫn API của khách (`/v1/guest/sessions`, `/v1/guest/menu`, `/v1/guest/orders`) và nhân viên (`/v1/staff/tables`, `/v1/staff/bills`, `/v1/staff/kitchen/*`, `/v1/staff/ingredients`, `/v1/staff/inventory/*`, `/v1/staff/finance/*`, `/v1/staff/audit-logs`) khớp 100% với dữ liệu trả về của Backend | 19/11/2026 | 19/11/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-rest-api.html |
| 6 | **Kiểm tra an toàn mã nguồn & Đóng gói thư mục `FrontEnd/` lên Git nhóm:** <br> - Kiểm tra tệp `config.js` chỉ để placeholder mẫu (`<your-cognito-domain>`, `<your-app-client-id>`, `<your-user-pool-id>`), không lộ thông tin nhạy cảm, và hoàn tất bộ mã nguồn `FrontEnd/` (24 tệp HTML/CSS/JS/SVG) trên kho Git chung của nhóm | 20/11/2026 | 20/11/2026 | https://000079.awsfcaj.com/ |

### Kết quả đạt được trong tuần 10

* Hoàn thành 3 bài viết chuyên đề về **AWS Shared Responsibility Model**, **S3 Data Protection**, **IAM Least Privilege** và **CloudTrail** được phê duyệt trên cộng đồng **AWS Study Group VN**.
* Nâng cấp giao diện **SecureTable** trau chuốt, phản hồi nhanh trên cả điện thoại và máy tính.
* Đảm bảo toàn bộ 24 tệp trong thư mục `FrontEnd/` đồng bộ tuyệt đối với đặc tả REST API của 8 hàm Lambda và sạch thông tin nhạy cảm khi công bố trên GitHub.
