---
title: "Worklog Tuần 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1

* Làm quen với quy trình làm việc, nội quy và lộ trình học tập của chương trình First Cloud AI Journey.
* Nắm vững khái niệm cơ bản về điện toán đám mây, các mô hình IaaS, PaaS, SaaS và hạ tầng toàn cầu AWS Global Infrastructure.
* Tạo tài khoản AWS Free Tier, bật xác thực đa yếu tố MFA cho tài khoản Root và thiết lập cảnh báo chi phí với AWS Budgets.
* Tìm hiểu và thực hành quản lý định danh, cấp quyền tối thiểu Least Privilege với AWS IAM và AWS CLI.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Định hướng & Onboarding:** <br> - Tìm hiểu quy định, cách làm việc và tiêu chí chấm điểm của chương trình FCAJ <br> - Cài đặt công cụ làm việc gồm Git, Hugo, VS Code và dựng khung trang báo cáo thực tập | 14/09/2026 | 14/09/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | **Nền tảng Cloud & Hạ tầng AWS:** <br> - Tìm hiểu tổng quan về Cloud Computing và 6 lợi ích chính của điện toán đám mây <br> - Đọc về kiến trúc AWS Global Infrastructure gồm Regions, Availability Zones và Edge Locations <br> - Xem qua các nhóm dịch vụ chính: Compute, Storage, Networking, Database và Security | 15/09/2026 | 15/09/2026 | https://cloudjourney.awsfcaj.com/ <br> https://aws.amazon.com/about-aws/global-infrastructure/ |
| 4 | **Khởi tạo & Bảo mật AWS Account:** <br> - Đăng ký tài khoản AWS Free Tier và xác minh thẻ thanh toán <br> - Bật Virtual MFA cho tài khoản Root <br> - Cấu hình AWS Budgets và Billing Alarm để theo dõi hạn mức chi tiêu | 16/09/2026 | 16/09/2026 | https://000001.awsfcaj.com/ <br> https://000007.awsfcaj.com/ |
| 5 | **Quản lý định danh với AWS IAM:** <br> - Học về các thành phần trong AWS IAM: Users, Groups, Roles và JSON Policies <br> - Tạo IAM Admin User để dùng hằng ngày thay cho Root User <br> - Cài đặt IAM Password Policy và gán quyền theo nhóm | 17/09/2026 | 17/09/2026 | https://000002.awsfcaj.com/ |
| 6 | **Thực hành Switch Role & AWS CLI:** <br> - Thực hành cấp quyền tạm thời bằng IAM Role và tính năng Switch Role <br> - Cài đặt AWS CLI v2, tạo Access Key cho IAM User và cấu hình qua `aws configure` <br> - Thử kiểm tra danh tính bằng lệnh `aws sts get-caller-identity`, `aws iam list-users` rồi xóa các tài nguyên thử nghiệm | 18/09/2026 | 18/09/2026 | https://000002.awsfcaj.com/ <br> https://000011.awsfcaj.com/ |

### Kết quả đạt được trong tuần 1

* Nắm rõ quy trình thực tập FCAJ và cách tổ chức hạ tầng Regions, Availability Zones, Edge Locations của AWS.
* Tạo xong tài khoản AWS cá nhân, khóa bảo mật Root bằng MFA và đặt cảnh báo ngân sách tự động trên AWS Budgets.
* Hiểu cách phân quyền trên AWS IAM theo nguyên tắc Least Privilege, không dùng tài khoản Root cho các thao tác thường ngày.
* Biết kết hợp cả giao diện AWS Management Console và dòng lệnh AWS CLI v2 khi kiểm tra tài nguyên.
