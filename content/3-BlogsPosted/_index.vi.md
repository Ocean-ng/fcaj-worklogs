---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

> Phần này tổng hợp **6 bài viết chia sẻ kiến thức và ghi chép học tập** về bảo mật đám mây AWS, tự động hóa Serverless và kiểm soát an toàn cho ứng dụng Generative AI mà mình đã tự đọc từ tài liệu chính thức của AWS và đăng trên cộng đồng [AWS Study Group VN](https://www.facebook.com/groups/660548818043427/user/100016726392723).

### [Blog 1 - Tìm hiểu mô hình trách nhiệm chung và bảo mật dữ liệu Amazon S3](3.1-Blog1/)
Tổng hợp ghi chép khi tìm hiểu **AWS Shared Responsibility Model** đối với Amazon EC2 và Amazon S3, đi sâu vào các thiết lập bảo vệ dữ liệu trên S3 gồm **Block Public Access**, mã hóa mặc định **SSE-S3** và quản lý phiên bản với **S3 Versioning** kèm lưu ý về chi phí lưu trữ.

### [Blog 2 - AWS Shared Responsibility Model](3.2-Blog2/)
Phân tích ranh giới trách nhiệm bảo mật giữa AWS - **“Security of the Cloud”** và khách hàng - **“Security in the Cloud”**, làm rõ sự thay đổi phần việc của khách hàng giữa máy chủ EC2 và dịch vụ được quản lý như S3 cùng danh sách kiểm tra khi thiết kế hệ thống.

### [Blog 3 - AWS Security: Bắt đầu từ danh tính và quyền truy cập](3.3-Blog3/)
Hệ thống hóa 4 nguyên tắc bảo vệ danh tính và quyền truy cập theo **AWS Well-Architected Security Pillar**: bảo vệ Root User bằng MFA, dùng thông tin xác thực tạm thời qua IAM Role và Federation, giới hạn quyền **Least Privilege** theo prefix trên S3 và tra cứu lịch sử hoạt động qua **AWS CloudTrail**.

### [Blog 4 - Bảo vệ Origin phía sau Amazon CloudFront: Tránh lỗi "bật WAF ở biên nhưng để hở cửa sau"](3.4-Blog4/)
Phân tích cách ngăn chặn hành vi đi vòng qua CloudFront để gọi thẳng vào tầng ứng dụng phía sau: dùng **Origin Access Control** cho S3 Bucket riêng tư và kết hợp **AWS WAF với header bí mật `X-Origin-Verify` xoay vòng tự động qua AWS Secrets Manager và Lambda** đối với Application Load Balancer.

### [Blog 5 - Tự động hóa tác vụ theo thời gian trên AWS với Amazon EventBridge Scheduler](3.5-Blog5/)
Chia sẻ kiến trúc hẹn giờ Serverless thay thế cho máy chủ chạy crontab 24/7 bằng **Amazon EventBridge Scheduler**: hỗ trợ cả lịch định kỳ và lịch chạy một lần tự xóa theo múi giờ `Asia/Ho_Chi_Minh`, đi kèm cơ chế Retry Policy, Dead-Letter Queue và phân quyền IAM tối thiểu.

### [Blog 6 - Bảo mật ứng dụng Generative AI: Bắt buộc kiểm duyệt an toàn bằng Amazon Bedrock Guardrails và IAM](3.6-Blog6/)
Tìm hiểu cách phòng chống rủi ro Prompt Injection và lộ thông tin định danh cá nhân khi tích hợp mô hình ngôn ngữ lớn trên AWS: bật các lớp lọc của **Amazon Bedrock Guardrails** và khóa chặt bằng điều kiện **`bedrock:GuardrailIdentifier`** trong IAM Policy để không lệnh gọi mô hình nào bỏ qua bước kiểm duyệt.
