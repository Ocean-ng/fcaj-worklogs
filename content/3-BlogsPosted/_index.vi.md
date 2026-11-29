---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

> Phần này tổng hợp **3 bài viết chia sẻ kiến thức và ghi chép học tập** về bảo mật trên AWS mà mình đã tự đọc từ tài liệu chính thức của AWS và đăng trên cộng đồng [AWS Study Group VN](https://www.facebook.com/groups/660548818043427/user/100016726392723).

### [Blog 1 - Tìm hiểu mô hình trách nhiệm chung và bảo mật dữ liệu Amazon S3](3.1-Blog1/)
Tổng hợp ghi chép khi tìm hiểu **AWS Shared Responsibility Model** đối với Amazon EC2 và Amazon S3, đi sâu vào các thiết lập bảo vệ dữ liệu trên S3 gồm **Block Public Access**, mã hóa mặc định **SSE-S3** và quản lý phiên bản với **S3 Versioning** kèm lưu ý về chi phí lưu trữ.

### [Blog 2 - AWS Shared Responsibility Model](3.2-Blog2/)
Phân tích ranh giới trách nhiệm bảo mật giữa AWS - **“Security of the Cloud”** và khách hàng - **“Security in the Cloud”**, làm rõ sự thay đổi phần việc của khách hàng giữa máy chủ EC2 và dịch vụ được quản lý như S3 cùng danh sách kiểm tra khi thiết kế hệ thống.

### [Blog 3 - AWS Security: Bắt đầu từ danh tính và quyền truy cập](3.3-Blog3/)
Hệ thống hóa 4 nguyên tắc bảo vệ danh tính và quyền truy cập theo **AWS Well-Architected Security Pillar**: bảo vệ Root User bằng MFA, dùng thông tin xác thực tạm thời qua IAM Role và Federation, giới hạn quyền **Least Privilege** theo prefix trên S3 và tra cứu lịch sử hoạt động qua **AWS CloudTrail**.
