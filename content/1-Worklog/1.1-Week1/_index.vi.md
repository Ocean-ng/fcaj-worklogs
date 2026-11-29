---
title: "Worklog Tuần 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1

* Làm quen quy định thực tập, thang điểm báo cáo và cách tự học qua hệ thống bài lab của chương trình First Cloud AI Journey.
* Tạo tài khoản AWS Free Tier, bật xác thực đa yếu tố MFA cho Root User, đặt cảnh báo chi phí trên AWS Budgets và tìm hiểu quy trình mở yêu cầu hỗ trợ trên AWS Support.
* Hoàn thành 5 nhiệm vụ trải nghiệm dịch vụ để nhận thêm credit thực hành và nắm danh sách các dịch vụ dễ phát sinh phí cần tránh trên gói Free Plan.
* Thực hành phân quyền theo nguyên tắc Least Privilege với AWS IAM, tính năng Switch Role và dòng lệnh AWS CLI v2.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Onboarding FCAJ & Dựng khung trang báo cáo:** <br> - Đọc phổ biến lịch trình, nội quy và cấu trúc 7 phần báo cáo thực tập của chương trình First Cloud AI Journey <br> - Cài đặt Git, Hugo, VS Code trên máy cá nhân, clone mẫu giao diện Learn Theme và chạy thử `hugo server` cho cả hai bản tiếng Việt và tiếng Anh <br> - Đọc bài so sánh cơ chế tài khoản Free Plan với Paid Plan của AWS Free Tier mới | 14/09/2026 | 14/09/2026 | [Cloud Journey - 8. FCJ Workforce](https://cloudjourney.awsfcaj.com/8-fcjworkforce/) <br> [Cloud Journey - 1. Explore AWS](https://cloudjourney.awsfcaj.com/1-explore/) <br> [000001 - 2. Free Plan vs Paid Plan](https://000001.awsfcaj.com/2-so-s%C3%A1nh-chi-ti%E1%BA%BFt-free-plan-vs-paid-plan/) |
| 3 | **Khởi tạo AWS Account, bật MFA & Đặt cảnh báo chi phí:** <br> - Đăng ký tài khoản AWS cá nhân nhận $100 credit ban đầu và bật ngay Virtual MFA bằng ứng dụng xác thực cho tài khoản Root <br> - Thiết lập Cost Budget kèm cảnh báo gửi về email khi mức sử dụng chạm ngưỡng đặt trước <br> - Xem qua các gói hỗ trợ trên AWS Support Center và cách chọn mức độ ưu tiên khi tạo ticket | 15/09/2026 | 15/09/2026 | [000001 - 3. Tạo tài khoản nhận $100 credit](https://000001.awsfcaj.com/3-chi%E1%BA%BFn-l%C6%B0%E1%BB%A3c-nh%E1%BA%ADn-%C4%91%E1%BB%A7-200-credit/) <br> [AWS Docs - Enable Virtual MFA for Root](https://docs.aws.amazon.com/IAM/latest/UserGuide/enable-virt-mfa-for-root.html) <br> [000007 - 2. Create Cost Budget](https://000007.awsfcaj.com/2-cost-budgets/) <br> [000009 - 3.1 Create Support Request](https://000009.awsfcaj.com/3-manage-cases/3.1-create-request/) |
| 4 | **Làm 5 nhiệm vụ nhận thêm Credit & Ghi chú dịch vụ tốn phí:** <br> - Lần lượt thực hiện 5 tác vụ làm quen trên Console gồm khởi tạo thử máy EC2, thử câu lệnh trên Amazon Bedrock Playground, kiểm tra AWS Budgets, chạy thử hàm AWS Lambda và tạo thử cơ sở dữ liệu rồi xóa ngay sau khi hệ thống ghi nhận <br> - Ghi lại danh sách các tài nguyên tính phí theo giờ như NAT Gateway, Elastic IP nhàn rỗi hay RDS không tắt để tránh bị trừ lẹm credit trong các tuần làm lab sau | 16/09/2026 | 16/09/2026 | [000001 - 4. 5 nhiệm vụ nhận thêm credit](https://000001.awsfcaj.com/4-h%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/) <br> [000001 - 6. Dịch vụ ngốn credit cần tránh](https://000001.awsfcaj.com/6-danh-s%C3%A1ch-s%C3%A1t-th%E1%BB%A7-credit-c%E1%BA%A7n-tr%C3%A1nh/) <br> [000001 - 8. Lộ trình học với Free Tier](https://000001.awsfcaj.com/8-roadmap-h%E1%BB%8Dc-aws-v%E1%BB%9Bi-free-tier/) |
| 5 | **Thực hành AWS IAM Users, Groups & Password Policy:** <br> - Đọc cấu trúc JSON của IAM Policy gồm các trường `Effect`, `Action`, `Resource`, `Condition` <br> - Cài đặt Account Password Policy yêu cầu độ dài và ký tự phức tạp, sau đó tạo nhóm `AdminGroup` cùng tài khoản `AdminUser` để đăng nhập làm lab hằng ngày thay cho Root User | 17/09/2026 | 17/09/2026 | [000002 - 1.2 IAM Policy](https://000002.awsfcaj.com/1-introduction/1.2-iam-policy/) <br> [000002 - 2.1 Create Admin Group](https://000002.awsfcaj.com/2-create-admin-user-and-group/2.1-create-admin-group/) <br> [000002 - 2.2 Create Admin User](https://000002.awsfcaj.com/2-create-admin-user-and-group/2.2-create-admin-user/) <br> [AWS Docs - IAM Password Policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_passwords_account-policy.html) |
| 6 | **Thực hành Switch Role, cài đặt AWS CLI v2 & Dọn dẹp:** <br> - Tạo thêm `OperatorUser`, cấp quyền chuyển đổi vai trò tạm thời qua Switch Role trên Console để hiểu cơ chế cấp phát phiên ngắn hạn <br> - Cài AWS CLI v2 trên Windows, cấu hình profile qua `aws configure` tại `ap-southeast-1`, kiểm tra danh tính bằng `aws sts get-caller-identity` và xóa các user/role thử nghiệm cuối bài lab | 18/09/2026 | 18/09/2026 | [000002 - 4.3 Switch Role](https://000002.awsfcaj.com/4-switch-roles/4.3-switchrole/) <br> [000002 - 5. Clean up resources](https://000002.awsfcaj.com/5-cleanup/) <br> [000011 - 3. Install AWS CLI](https://000011.awsfcaj.com/3-installcli/) <br> [000011 - 7. AWS CLI with IAM](https://000011.awsfcaj.com/7-iam/) <br> [AWS CLI - sts get-caller-identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) |

### Kết quả đạt được trong tuần 1

* Dựng xong kho mã nguồn trang báo cáo Hugo song ngữ trên máy cá nhân và nắm rõ lộ trình thực tập FCAJ.
* Khởi tạo xong tài khoản AWS, khóa bảo vệ Root User bằng MFA, nhận thêm credit thực hành và bật cảnh báo ngân sách tự động qua email.
* Tách biệt tài khoản quản trị hằng ngày bằng IAM User thuộc nhóm riêng, hiểu cách đọc JSON Policy và cơ chế Switch Role.
* Cài đặt thành công AWS CLI v2 tại Region `ap-southeast-1` và rèn thói quen dọn sạch tài nguyên ngay sau mỗi buổi thực hành.
