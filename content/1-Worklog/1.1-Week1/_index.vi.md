---
title: "Worklog Tuần 1"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1

* Làm quen nội quy, lịch trình thực tập FCAJ và dựng khung trang báo cáo Hugo song ngữ.
* Tạo tài khoản AWS Free Tier, bật MFA cho Root User, đặt AWS Budgets và làm 5 nhiệm vụ nhận thêm credit.
* Thực hành phân quyền cơ bản với AWS IAM, Switch Role và cài AWS CLI v2.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc nội quy và cấu trúc 7 mục báo cáo của FCAJ <br> - Cài Git, Hugo, VS Code và chạy thử mẫu trang báo cáo song ngữ <br> - Xem khác biệt giữa AWS Free Plan và Paid Plan | 14/09/2026 | 14/09/2026 | [Cloud Journey - FCJ Workforce](https://cloudjourney.awsfcaj.com/8-fcjworkforce/) <br> [000001 - Free vs Paid Plan](https://000001.awsfcaj.com/2-so-s%C3%A1nh-chi-ti%E1%BA%BFt-free-plan-vs-paid-plan/) |
| 3 | - Tạo tài khoản AWS Free Tier nhận $100 credit và bật Virtual MFA cho Root <br> - Tạo Cost Budget gửi cảnh báo qua email <br> - Xem qua các gói AWS Support và cách mở ticket | 15/09/2026 | 15/09/2026 | [000001 - Tạo tài khoản](https://000001.awsfcaj.com/3-chi%E1%BA%BFn-l%C6%B0%E1%BB%A3c-nh%E1%BA%ADn-%C4%91%E1%BB%A7-200-credit/) <br> [AWS Docs - Root Virtual MFA](https://docs.aws.amazon.com/IAM/latest/UserGuide/enable-virt-mfa-for-root.html) <br> [000007 - Cost Budget](https://000007.awsfcaj.com/2-cost-budgets/) |
| 4 | - Làm 5 nhiệm vụ nhận thêm credit trên Console: EC2, Bedrock Playground, Budgets, Lambda, RDS rồi xóa ngay <br> - Ghi lại các dịch vụ dễ tốn credit như NAT Gateway, Elastic IP nhàn rỗi, RDS | 16/09/2026 | 16/09/2026 | [000001 - 5 nhiệm vụ credit](https://000001.awsfcaj.com/4-h%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/) <br> [000001 - Dịch vụ cần tránh](https://000001.awsfcaj.com/6-danh-s%C3%A1ch-s%C3%A1t-th%E1%BB%A7-credit-c%E1%BA%A7n-tr%C3%A1nh/) |
| 5 | - Đọc cấu trúc JSON của IAM Policy <br> - Đặt Password Policy, tạo `AdminGroup` và `AdminUser` để dùng thay cho Root | 17/09/2026 | 17/09/2026 | [000002 - IAM Policy](https://000002.awsfcaj.com/1-introduction/1.2-iam-policy/) <br> [000002 - Create Admin User](https://000002.awsfcaj.com/2-create-admin-user-and-group/2.2-create-admin-user/) |
| 6 | - Thực hành Switch Role với `OperatorUser` rồi dọn tài nguyên lab <br> - Cài AWS CLI v2, chạy `aws configure` ở `ap-southeast-1` và test `aws sts get-caller-identity` | 18/09/2026 | 18/09/2026 | [000002 - Switch Role](https://000002.awsfcaj.com/4-switch-roles/4.3-switchrole/) <br> [000011 - Install AWS CLI](https://000011.awsfcaj.com/3-installcli/) <br> [AWS CLI - sts get-caller-identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) |

### Kết quả đạt được tuần 1

* Dựng xong trang báo cáo Hugo song ngữ và tạo tài khoản AWS có MFA, Budgets cảnh báo chi phí.
* Nhận thêm credit thực hành và biết các dịch vụ cần xóa ngay sau khi lab.
* Tạo IAM Admin User dùng hằng ngày, hiểu Switch Role và cài xong AWS CLI v2.
