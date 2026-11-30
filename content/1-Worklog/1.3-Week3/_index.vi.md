---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

* Thực hành Amazon EC2, User Data, EBS Snapshot và quản trị máy nội bộ bằng SSM Session Manager không mở cổng 22.
* Làm quen Application Load Balancer, Auto Scaling Group và xem log trên CloudWatch.
* Tham dự 2 sự kiện tại văn phòng AWS Việt Nam tầng 26 Bitexco.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tạo EC2 Amazon Linux 2023 và cấu hình Security Group mở HTTP <br> - Viết User Data tự cài Web Server lúc khởi động và kiểm tra trên trình duyệt | 28/09/2026 | 28/09/2026 | [000004 - Launch Amazon Linux](https://000004.awsfcaj.com/4-launchlinuxinstance/4.1-createlinuxinstance/) <br> [AWS Docs - EC2 User Data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html) |
| 3 | - Tham dự *AWS Cloud & AI Day 2026 - HCMC Watch Party* tại tầng 26 Bitexco <br> - Tối về làm lab chụp EBS Snapshot và tạo Custom AMI rồi dọn sạch | 29/09/2026 | 29/09/2026 | [Event 1 - Recap AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2292589671505992/) <br> [000004 - EBS Snapshots](https://000004.awsfcaj.com/5-amazonec2basic/5.2-createec2snapshot/) |
| 4 | - Gắn role `AmazonSSMManagedInstanceCore` và dựng 3 VPC Endpoints để vào Private EC2 bằng SSM Session Manager không cần SSH key <br> - Bật lưu Session Logs về S3 để xem lại lệnh đã chạy | 30/09/2026 | 30/09/2026 | [000058 - VPC Endpoint](https://000058.awsfcaj.com/3-accessibilitytoinstances/3.2-private-instance/3.2.2-createvpcendpoint/) <br> [000058 - Session Logs](https://000058.awsfcaj.com/4-s3log/4.4-configsessionlogs/) |
| 5 | - Tạo Launch Template, Application Load Balancer và Auto Scaling Group <br> - Thử lọc log bằng CloudWatch Logs Insights và đặt CloudWatch Alarm | 01/10/2026 | 01/10/2026 | [000006 - Load Balancer](https://000006.awsfcaj.com/4-setup-load-balancer/4.2-create-load-balancer/) <br> [000006 - Auto Scaling Group](https://000006.awsfcaj.com/6-create-auto-scaling-group/) <br> [000008 - Logs Insights](https://000008.awsfcaj.com/4-cloud-watch-logs/4.2-logs-insights/) |
| 6 | - Sáng từ `08:30` dự *Fireside Chat with Dr. Werner Vogels* tại tầng 26 Bitexco <br> - Chiều test tự thay máy của ASG rồi xóa hết ALB, ASG, EC2 và VPC Endpoints | 02/10/2026 | 02/10/2026 | [Event 2 - Fireside Chat Dr. Werner](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2293508058080820/) <br> [000006 - Cleanup](https://000006.awsfcaj.com/8-cleanup/) <br> [000058 - Cleanup](https://000058.awsfcaj.com/6-cleanup/) |

### Kết quả đạt được tuần 3

* Biết dựng EC2 kèm User Data, sao lưu EBS Snapshot và quản trị Private EC2 an toàn bằng SSM Session Manager có lưu Session Logs.
* Hiểu cách kết hợp ALB, Auto Scaling Group và CloudWatch Logs Insights.
* Ghi nhận nhiều góc nhìn thực tế từ 2 sự kiện tại văn phòng AWS Việt Nam, đặc biệt là tư duy *The Frugal Architect*.
