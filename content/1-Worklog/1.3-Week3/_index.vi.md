---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

* Thực hành khởi tạo máy chủ ảo Amazon EC2, tự động cài đặt phần mềm lúc khởi động bằng User Data và sao lưu ổ đĩa qua EBS Snapshots cùng Custom AMI.
* Quản trị máy chủ nằm trong Private Subnet an toàn qua AWS Systems Manager Session Manager kết hợp VPC Endpoints và ghi nhật ký phiên gõ lệnh lên S3 mà không cần mở cổng 22 SSH.
* Tìm hiểu cân bằng tải với Application Load Balancer, tự động co giãn máy chủ với Auto Scaling Group và truy vấn log trên Amazon CloudWatch.
* Tham dự 2 sự kiện trực tiếp tại văn phòng AWS Việt Nam ở tầng 26 Bitexco: **AWS Cloud & AI Day 2026 Watch Party** và **Fireside Chat with Dr. Werner Vogels**.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Khởi tạo Amazon EC2, User Data & Cài đặt Web Server:** <br> - Khởi tạo máy chủ Amazon Linux 2023 tại `ap-southeast-1`, cấu hình Security Group chỉ mở cổng HTTP cần thiết <br> - Viết script User Data tự động cài và bật dịch vụ Web Server ngay lần khởi động đầu tiên, sau đó kiểm tra trang phản hồi trên trình duyệt | 28/09/2026 | 28/09/2026 | [000004 - 2.3 Security Group for Linux](https://000004.awsfcaj.com/2-prerequiste/2.3-createsecuritygrouplinux/) <br> [000004 - 4.1 Launch Amazon Linux](https://000004.awsfcaj.com/4-launchlinuxinstance/4.1-createlinuxinstance/) <br> [000004 - 6.1.1 Prepare LAMP Server](https://000004.awsfcaj.com/6-awsfcjmanagement-linux/6.1-lampserveronec2linux/6.1.1-preparethelampserver/) <br> [AWS Docs - EC2 User Data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html) |
| 3 | **Tham dự AWS Cloud & AI Day 2026 Watch Party & Thực hành EBS Snapshot:** <br> - Lên văn phòng AWS Việt Nam tại tầng 26 Bitexco tham dự *AWS Cloud & AI Day 2026 - HCMC Watch Party*, nghe chia sẻ về Agentic AI, chuẩn hóa hạ tầng dữ liệu và kiểm soát quyền IAM khi đưa sản phẩm lên chạy thật <br> - Buổi tối thực hành chụp EBS Snapshot, đóng gói máy chủ thành Custom AMI rồi hủy AMI và xóa Snapshot để không tốn dung lượng lưu trữ | 29/09/2026 | 29/09/2026 | [Event 1 - Recap trên AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2292589671505992/) <br> [000004 - 5.2 Create EBS Snapshots](https://000004.awsfcaj.com/5-amazonec2basic/5.2-createec2snapshot/) <br> [000004 - 5.3 Create Custom AMI](https://000004.awsfcaj.com/5-amazonec2basic/5.3-createcustomami/) <br> [AWS Docs - Create EBS Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-creating-snapshot.html) |
| 4 | **Quản trị EC2 nội bộ bằng SSM Session Manager & Ghi Session Logs:** <br> - Gắn IAM Role chứa quyền `AmazonSSMManagedInstanceCore` cho EC2 nằm trong Private Subnet và tạo đủ 3 Interface VPC Endpoints gồm `ssm`, `ssmmessages`, `ec2messages` <br> - Mở cửa sổ dòng lệnh trực tiếp trên trình duyệt không cần khóa SSH hay mở cổng 22, đồng thời bật lưu Session Logs về S3 để xem lại toàn bộ lịch sử câu lệnh đã gõ | 30/09/2026 | 30/09/2026 | [000058 - 2.2 Create IAM Role](https://000058.awsfcaj.com/2-prerequiste/2.2-createiamrole/) <br> [000058 - 3.2.2 Create VPC Endpoint](https://000058.awsfcaj.com/3-accessibilitytoinstances/3.2-private-instance/3.2.2-createvpcendpoint/) <br> [000058 - 3.2.3 Connect Private EC2](https://000058.awsfcaj.com/3-accessibilitytoinstances/3.2-private-instance/3.2.3-connectec2/) <br> [000058 - 4.4 Monitor Session Logs](https://000058.awsfcaj.com/4-s3log/4.4-configsessionlogs/) |
| 5 | **Thực hành Application Load Balancer, Auto Scaling & CloudWatch Logs:** <br> - Tạo Launch Template, Target Group và Application Load Balancer phân phối lưu lượng cho nhóm máy chủ trong Auto Scaling Group <br> - Mở Amazon CloudWatch xem các chỉ số CPU, thử lọc dòng nhật ký bằng CloudWatch Logs Insights và đặt ngưỡng CloudWatch Alarm | 01/10/2026 | 01/10/2026 | [000006 - 3. Create Launch Template](https://000006.awsfcaj.com/3-create-launch-template/) <br> [000006 - 4.2 Create Load Balancer](https://000006.awsfcaj.com/4-setup-load-balancer/4.2-create-load-balancer/) <br> [000006 - 6. Create Auto Scaling Group](https://000006.awsfcaj.com/6-create-auto-scaling-group/) <br> [000008 - 4.2 CloudWatch Logs Insights](https://000008.awsfcaj.com/4-cloud-watch-logs/4.2-logs-insights/) <br> [000008 - 5. CloudWatch Alarms](https://000008.awsfcaj.com/5-cloud-watch-alarm/) |
| 6 | **Tham dự Fireside Chat cùng Dr. Werner Vogels & Dọn dẹp tài nguyên:** <br> - Sáng Thứ Sáu tham dự buổi trò chuyện *Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam* tại tầng 26 Bitexco, ghi chép tư duy *The Frugal Architect* đặt chi phí và bảo mật ngay từ bản vẽ đầu tiên <br> - Buổi chiều kiểm tra khả năng tự bù máy lỗi của Auto Scaling Group rồi xóa sạch ASG, ALB, VPC Endpoints và các máy EC2 thử nghiệm | 02/10/2026 | 02/10/2026 | [Event 2 - Bài đăng trên AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2293508058080820/) <br> [000006 - 7.3 Test Dynamic Scaling](https://000006.awsfcaj.com/7-test-solutions/7.3-test-dynamic-scaling-solution/) <br> [000006 - 8. Cleanup Resources](https://000006.awsfcaj.com/8-cleanup/) <br> [000058 - 6. Cleanup Resources](https://000058.awsfcaj.com/6-cleanup/) |

### Kết quả đạt được trong tuần 3

* Thực hành trọn vẹn quy trình khởi tạo EC2 với User Data, sao lưu EBS Snapshot và đóng gói Custom AMI.
* Truy cập quản trị thành công EC2 trong mạng kín bằng **SSM Session Manager** qua VPC Endpoints, không mở cổng 22 và lưu được nhật ký phiên làm việc sang S3 để phục vụ kiểm tra truy vết.
* Hiểu cách phối hợp Application Load Balancer, Auto Scaling Group cùng CloudWatch Logs Insights và CloudWatch Alarms.
* Thu hoạch nhiều bài học thực tế từ hai sự kiện trực tiếp tại văn phòng AWS Việt Nam, đặc biệt là lời khuyên của CTO Amazon Dr. Werner Vogels về thiết kế hệ thống tiết kiệm chi phí và tính trước tình huống lỗi.
