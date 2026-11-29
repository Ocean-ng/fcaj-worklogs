---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Đọc sâu và tổng hợp tài liệu gốc của AWS về **Shared Responsibility Model**, **bảo mật dữ liệu trên Amazon S3** cùng **quản lý định danh IAM & AWS CloudTrail** để viết 3 bài chia sẻ lên cộng đồng **AWS Study Group VN**.
* Tinh chỉnh trải nghiệm di động, giữ vị trí con trỏ bàn phím khi tăng giảm món và điều hướng phím mũi tên giữa các tab theo chuẩn WAI-ARIA trên Frontend **SecureTable**.
* Đối chiếu toàn bộ đường dẫn `/v1/guest/*`, `/v1/staff/*` và cấu trúc dữ liệu trả về khớp với 8 hàm Lambda trước khi đẩy 24 tệp `FrontEnd/` lên kho Git chung của nhóm.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Đọc tài liệu gốc về Shared Responsibility Model & IAM Least Privilege:** <br> - Đọc và ghi chép sự khác biệt về phần việc bảo mật của khách hàng giữa dịch vụ hạ tầng Amazon EC2 và dịch vụ được quản lý Amazon S3 <br> - Hệ thống hóa 4 nguyên tắc nền tảng trong AWS Well-Architected Security Pillar: bật MFA cho Root User, dùng thông tin xác thực tạm thời qua IAM Role và giới hạn quyền Least Privilege theo đúng prefix tài nguyên | 16/11/2026 | 16/11/2026 | [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) <br> [AWS Docs - Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) <br> [AWS Docs - IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| 3 | **Nghiên cứu Bảo mật Amazon S3 & Tra cứu sự kiện trên AWS CloudTrail:** <br> - Xem kỹ 4 thiết lập Block Public Access bật mặc định cho S3 bucket mới, cơ chế mã hóa tĩnh mặc định SSE-S3 và lưu ý chi phí khi giữ nhiều phiên bản object bằng S3 Versioning <br> - Đọc cách tra cứu lịch sử hoạt động quản trị trong 90 ngày gần nhất trên CloudTrail Event History và soạn bản nháp cho 3 bài viết chia sẻ | 17/11/2026 | 17/11/2026 | [AWS Docs - S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) <br> [AWS Docs - S3 Server-Side Encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html) <br> [AWS Docs - S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) <br> [AWS Docs - View CloudTrail Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| 4 | **Đăng 3 bài chia sẻ lên AWS Study Group VN & Tinh chỉnh WAI-ARIA Tabs:** <br> - Đăng 3 bài ghi chép bảo mật AWS lên nhóm Facebook **AWS Study Group VN** và được quản trị viên phê duyệt <br> - Chỉnh lại hàm `tabs()` trong `ui.js` hỗ trợ phím `ArrowLeft`, `ArrowRight`, `Home`, `End` kèm cập nhật `location.hash` và giữ nguyên focus nút cộng/trừ món trong `table.js` | 18/11/2026 | 18/11/2026 | [Blog 1 - S3 Data Security](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341017026663256) <br> [Blog 2 - Shared Responsibility Model](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341013596663599) <br> [Blog 3 - IAM & CloudTrail](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341006246664334) <br> [FrontEnd/ui.js#L210-L237](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/ui.js#L210-L237) <br> [FrontEnd/table.js#L71-L86](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/table.js#L71-L86) |
| 5 | **Đối chiếu đặc tả API giữa `FrontEnd/` và 8 hàm Lambda:** <br> - Cùng các bạn làm Backend rà khớp từng trường JSON của `/v1/guest/sessions`, `/v1/guest/menu`, `/v1/guest/orders` và nhóm `/v1/staff/tables`, `/v1/staff/bills`, `/v1/staff/kitchen/*`, `/v1/staff/ingredients`, `/v1/staff/inventory/*`, `/v1/staff/finance/*`, `/v1/staff/audit-logs` | 19/11/2026 | 19/11/2026 | [SecureTable - Lambda Directory](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda) <br> [AWS Docs - API Gateway Lambda Proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| 6 | **Rà soát thông tin nhạy cảm & Đẩy 24 tệp `FrontEnd/` lên GitHub nhóm:** <br> - Kiểm tra lại `config.js` chỉ chứa giá trị mẫu `<your-cognito-domain>`, `<your-app-client-id>`, `<your-user-pool-id>`, không để sót ID tài khoản AWS thật hay khóa truy cập, rồi đẩy toàn bộ 24 tệp trong `FrontEnd/` lên repo chung của nhóm | 20/11/2026 | 20/11/2026 | [FrontEnd/config.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/config.js) <br> [SecureTable - FrontEnd Source Code](https://github.com/Akvlol/SecureTable-source-code/tree/main/FrontEnd) |

### Kết quả đạt được trong tuần 10

* Hoàn thành và được duyệt đăng **3 bài viết chia sẻ về bảo mật AWS** trên cộng đồng **AWS Study Group VN**.
* Giao diện **SecureTable** phản hồi mượt trên điện thoại, giữ đúng vị trí focus bàn phím và hỗ trợ điều hướng tab chuẩn WAI-ARIA.
* Toàn bộ 24 tệp trong `FrontEnd/` khớp đồng bộ với 8 hàm Lambda của nhóm và sạch thông tin nhạy cảm khi công khai trên GitHub.
