---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Đọc và hệ thống hóa tài liệu chính thức của AWS về **Shared Responsibility Model**, **bảo mật dữ liệu trên Amazon S3** cùng **quản lý định danh IAM & AWS CloudTrail** để viết bài chia sẻ lên cộng đồng **AWS Study Group VN**.
* Chỉnh chu lại giao diện di động, chuyển động đóng/mở giỏ hàng và thao tác phím mũi tên giữa các tab trên Frontend **SecureTable**.
* Đối chiếu lại toàn bộ đường dẫn `/v1/guest/*` và `/v1/staff/*`, dữ liệu trả về và phân quyền 4 nhóm nhân viên khớp với 8 hàm Lambda trước khi đưa lên GitHub chung của nhóm.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Đọc sâu về Shared Responsibility Model & IAM Security:** <br> - Nghiên cứu tài liệu AWS Well-Architected Security Pillar, bảo vệ Root User bằng MFA, ưu tiên thông tin xác thực tạm thời qua IAM Role hoặc Federation và cấp quyền tối thiểu Least Privilege | 16/11/2026 | 16/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html <br> https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html |
| 3 | **Tìm hiểu Bảo mật Amazon S3 & AWS CloudTrail:** <br> - Xem kỹ 4 thiết lập Block Public Access mặc định trên S3, mã hóa tĩnh SSE-S3, tính năng S3 Versioning cùng chi phí lưu nhiều phiên bản và giới hạn tra cứu 90 ngày management events của CloudTrail Event History <br> - Soạn checklist và chuẩn bị hình minh họa để đăng bài lên nhóm học tập | 17/11/2026 | 17/11/2026 | https://aws.amazon.com/compliance/shared-responsibility-model/ <br> https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html |
| 4 | **Đăng 3 bài chia sẻ lên AWS Study Group VN & Tinh chỉnh giao diện:** <br> - Đăng 3 bài viết tổng hợp kiến thức bảo mật AWS lên nhóm Facebook **AWS Study Group VN** <br> - Chỉnh lại ngăn giỏ hàng trượt trên điện thoại, giữ nguyên vị trí con trỏ khi tăng giảm món và hỗ trợ chuyển tab bằng phím mũi tên theo chuẩn WAI-ARIA | 18/11/2026 | 18/11/2026 | https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html |
| 5 | **Đối chiếu đặc tả REST API giữa Frontend và 8 hàm Lambda:** <br> - Rà từng đường dẫn của khách gồm `/v1/guest/sessions`, `/v1/guest/menu`, `/v1/guest/orders` và của nhân viên dưới `/v1/staff/tables`, `/v1/staff/bills`, `/v1/staff/kitchen/*`, `/v1/staff/ingredients`, `/v1/staff/inventory/*`, `/v1/staff/finance/*`, `/v1/staff/audit-logs` cho khớp hoàn toàn với kết quả trả về từ Backend | 19/11/2026 | 19/11/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-rest-api.html |
| 6 | **Kiểm tra an toàn mã nguồn & Đẩy thư mục `FrontEnd/` lên Git nhóm:** <br> - Kiểm tra lại `config.js` chỉ để các giá trị mẫu `<your-cognito-domain>`, `<your-app-client-id>`, `<your-user-pool-id>`, không dính thông tin tài khoản thật, rồi cập nhật trọn bộ 24 tệp trong `FrontEnd/` lên kho Git chung của nhóm | 20/11/2026 | 20/11/2026 | https://000079.awsfcaj.com/ |

### Kết quả đạt được trong tuần 10

* Có 3 bài viết về **AWS Shared Responsibility Model**, **bảo mật S3**, **IAM Least Privilege** và **CloudTrail** được duyệt đăng trên cộng đồng **AWS Study Group VN**.
* Giao diện **SecureTable** mượt và dễ thao tác trên cả màn hình điện thoại lẫn máy tính.
* Toàn bộ 24 tệp trong `FrontEnd/` khớp đồng bộ với 8 hàm Lambda của nhóm và không chứa bất kỳ khóa nhạy cảm nào trên GitHub.
