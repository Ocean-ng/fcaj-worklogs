---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

* Tìm hiểu dịch vụ máy chủ ảo Amazon EC2 gồm các dòng Instance, Amazon Machine Image, Key Pair và User Data.
* Nắm cách quản lý ổ đĩa khối Amazon EBS qua Volumes, Snapshots và dịch vụ chia sẻ tệp Amazon EFS.
* Thực hành quản trị máy chủ trong Private Subnet an toàn bằng AWS Systems Manager Session Manager mà không cần mở cổng 22 SSH.
* Tìm hiểu cân bằng tải với Application Load Balancer và tự động co giãn số lượng máy chủ với EC2 Auto Scaling.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Amazon EC2 & User Data:** <br> - Tìm hiểu các nhóm EC2 Instance và cách tính phí theo nhu cầu sử dụng <br> - Khởi tạo thử máy chủ Amazon Linux 2023 và Windows Server trên EC2 <br> - Viết User Data script tự động cài Web Server Nginx/Apache ngay khi máy khởi động | 28/09/2026 | 28/09/2026 | https://000004.awsfcaj.com/ |
| 3 | **Lưu trữ Amazon EBS & Tham dự AWS Cloud & AI Day 2026 Watch Party:** <br> - Thực hành gắn thêm ổ đĩa EBS `gp3`, chụp EBS Snapshot và tạo Custom AMI <br> - Tham dự sự kiện *"AWS Cloud & AI Day 2026 - HCMC Watch Party"* tại văn phòng AWS Việt Nam ở tầng 26 Bitexco, lắng nghe chia sẻ về Agentic AI và hiện đại hóa ứng dụng trên Cloud | 29/09/2026 | 29/09/2026 | https://000004.awsfcaj.com/ <br> https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html |
| 4 | **Quản trị máy chủ an toàn với SSM Session Manager:** <br> - So sánh cách dùng Bastion Host truyền thống với AWS Systems Manager Session Manager <br> - Tạo IAM Role gắn quyền `AmazonSSMManagedInstanceCore` cho EC2 <br> - Truy cập cửa sổ dòng lệnh của EC2 nằm trong Private Subnet ngay trên trình duyệt mà không cần mở cổng 22 hay giữ file SSH Key | 30/09/2026 | 30/09/2026 | https://000058.awsfcaj.com/ |
| 5 | **Application Load Balancer & Auto Scaling:** <br> - Tìm hiểu cách phân phối tải với Application Load Balancer và Target Groups <br> - Cấu hình Launch Template và Auto Scaling Group tự động tăng giảm số máy EC2 theo mức tải CPU | 01/10/2026 | 01/10/2026 | https://000006.awsfcaj.com/ |
| 6 | **Tham dự sự kiện AWS & Dọn dẹp tài nguyên:** <br> - Tham dự buổi trò chuyện *"Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam"* cùng CTO Amazon tại tầng 26 Bitexco <br> - Thử nghiệm khả năng tự khôi phục máy chủ phía sau ALB rồi xóa sạch ASG, ALB, EC2 và EBS sau buổi lab | 02/10/2026 | 02/10/2026 | https://000006.awsfcaj.com/ |

### Kết quả đạt được trong tuần 3

* Biết cách tự động hóa bước cài đặt ban đầu cho máy chủ EC2 bằng User Data và đóng gói lại thành Custom AMI.
* Hiểu quy trình gắn ổ đĩa, sao lưu và khôi phục dữ liệu trên EC2 bằng EBS Volumes và EBS Snapshots.
* Thực hành thành công **AWS Systems Manager Session Manager**, tránh rủi ro lộ khóa SSH và không phải mở cổng 22 trên Security Group.
* Nắm được cách kết hợp Application Load Balancer với Auto Scaling Group để giữ ứng dụng hoạt động ổn định khi có máy chủ gặp sự cố.
