---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

* Thực hành theo dõi chi phí trên AWS Cost Explorer, giới hạn Region bằng IAM và tra cứu CloudTrail.
* Họp nhóm ngày `21/10/2026` chốt đề tài **Quản lý nhà hàng SecureTable** và phân chia công việc cho 4 thành viên.
* Thống nhất hướng kiến trúc Serverless và đọc kiểm tra bản Proposal nhóm.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thực hành lọc chi phí theo dịch vụ và gắn Cost Allocation Tags trên AWS Cost Explorer <br> - Xem cách viết IAM Policy giới hạn Region tạo tài nguyên | 19/10/2026 | 19/10/2026 | [000034 - Cost Explorer](https://000034.awsfcaj.com/1-cost-explorer/) <br> [000034 - Cost Allocation Tags](https://000034.awsfcaj.com/5-cost-allocation-tags/) <br> [000004 - Restrict Region IAM](https://000004.awsfcaj.com/8-costusagegovernance/8.1-iamretrictregion/) |
| 3 | - Tìm hiểu tra cứu 90 ngày sự kiện trên CloudTrail Event History và bảo mật dữ liệu S3 <br> - Cùng nhóm tổng hợp các ý tưởng khảo sát từ ngày `05/10` | 20/10/2026 | 20/10/2026 | [AWS Docs - CloudTrail Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) <br> [AWS Docs - S3 Security](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) |
| 4 | - Họp nhóm chốt đề tài **Quản lý nhà hàng SecureTable** giải quyết bài toán gọi món và quản lý nguyên liệu quán nhỏ <br> - Phân công 4 thành viên: mình đảm nhận mảng **Frontend và Security** gồm giao diện khách và nhân viên, bảo mật xác thực/chống XSS, cấu hình bảo vệ S3 + CloudFront OAC/WAF và quay Demo | 21/10/2026 | 21/10/2026 | [AWS Docs - Serverless Web Apps](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html) <br> [AWS Docs - Cognito Groups](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-user-groups.html) |
| 5 | - So sánh chi phí EC2 + RDS với hướng Serverless dưới $10/tháng ở `ap-southeast-1` <br> - Liệt kê thao tác khách quét QR và 4 nhóm nhân viên `RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN` | 22/10/2026 | 22/10/2026 | [AWS Pricing Calculator](https://calculator.aws/) <br> [AWS Docs - API Gateway Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| 6 | - Đọc và kiểm tra lại bản Proposal chung của nhóm do bạn Khang biên soạn để tránh sai sót, nhầm lẫn <br> - Lên kế hoạch dựng bản Frontend bằng React + Vite vào tháng 11 | 23/10/2026 | 23/10/2026 | [AWS Shared Responsibility](https://aws.amazon.com/compliance/shared-responsibility-model/) <br> [GitHub - Team Repository](https://github.com/deniedp4kg/Restaurant_Management_AWS) |

### Kết quả đạt được tuần 6

* Biết kiểm tra chi phí bằng Cost Explorer, giới hạn Region qua IAM và tra cứu CloudTrail.
* Chính thức chốt đề tài **Quản lý nhà hàng SecureTable** ngày `21/10/2026` và chia rõ nhiệm vụ 4 thành viên.
* Đọc rà soát xong bản Proposal chung và chốt hướng chuẩn bị giao diện trong tuần 7.
