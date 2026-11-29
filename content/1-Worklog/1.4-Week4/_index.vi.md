---
title: "Worklog Tuần 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

* Tìm hiểu và thực hành dịch vụ lưu trữ đối tượng Amazon S3 gồm các lớp lưu trữ, Versioning và Lifecycle Policies.
* Nắm chắc các thiết lập bảo mật trên Amazon S3: Block Public Access, Bucket Policy, mã hóa phía máy chủ và cấp link tạm thời bằng Pre-signed URL.
* Tìm hiểu cơ sở dữ liệu quan hệ Amazon RDS và cơ sở dữ liệu NoSQL Amazon DynamoDB.
* Thực hành kết nối từ máy chủ ứng dụng EC2 vào cơ sở dữ liệu RDS đặt trong Private Subnet.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Lưu trữ đối tượng với Amazon S3:** <br> - Tìm hiểu cấu trúc Buckets, Objects, Keys và sự khác nhau giữa S3 Standard, Intelligent-Tiering và S3 Glacier <br> - Tạo S3 Bucket, bật Object Versioning và cấu hình Lifecycle Rule tự động chuyển dữ liệu cũ sang lớp lưu trữ rẻ hơn | 05/10/2026 | 05/10/2026 | https://000057.awsfcaj.com/ |
| 3 | **Bảo mật S3 & Pre-signed URL:** <br> - Kiểm tra chế độ S3 Block Public Access và viết JSON Bucket Policy giới hạn quyền theo IAM Principal <br> - So sánh cơ chế mã hóa dữ liệu tĩnh SSE-S3 và SSE-KMS <br> - Tạo Pre-signed URL qua AWS CLI để chia sẻ tệp tin trong thời gian ngắn mà không cần mở public bucket | 06/10/2026 | 06/10/2026 | https://000057.awsfcaj.com/ <br> https://000070.awsfcaj.com/ |
| 4 | **Cơ sở dữ liệu Amazon RDS:** <br> - Phân biệt cơ chế dự phòng Multi-AZ Deployment với mở rộng đọc qua Read Replicas trên Amazon RDS <br> - Tạo DB Subnet Group nằm trong các Private Subnets <br> - Khởi tạo RDS MySQL/PostgreSQL và khóa Security Group chỉ nhận kết nối từ Security Group của máy chủ ứng dụng | 07/10/2026 | 07/10/2026 | https://000005.awsfcaj.com/ |
| 5 | **Kết nối App - DB & Sao lưu dữ liệu:** <br> - Kết nối từ EC2 App Server vào RDS trong Private Subnet và tạo bảng dữ liệu thử nghiệm <br> - Thực hành chụp DB Snapshot thủ công và tìm hiểu Automated Backup, Point-in-Time Recovery | 08/10/2026 | 08/10/2026 | https://000005.awsfcaj.com/ |
| 6 | **Tìm hiểu Amazon DynamoDB & Tổng kết:** <br> - Tìm hiểu cách thiết kế Partition Key, Sort Key và hai chế độ tính phí On-Demand với Provisioned trên Amazon DynamoDB <br> - Thực hành tạo bảng DynamoDB, thêm và truy vấn bản ghi mẫu, sau đó xóa RDS instance và các bucket thử nghiệm | 09/10/2026 | 09/10/2026 | https://000060.awsfcaj.com/ |

### Kết quả đạt được trong tuần 4

* Biết cách quản lý phiên bản tệp tin và tối ưu chi phí lưu trữ dài hạn trên Amazon S3 bằng Versioning và Lifecycle Policies.
* Giữ S3 Bucket ở chế độ riêng tư, kiểm soát truy cập bằng Bucket Policy, mã hóa SSE-S3 và dùng Pre-signed URL khi cần chia sẻ tạm thời.
* Triển khai được Amazon RDS nằm kín trong Private Subnet, chỉ cho phép tầng ứng dụng kết nối vào qua Security Group.
* Hiểu rõ khi nào nên dùng cơ sở dữ liệu quan hệ Amazon RDS và khi nào phù hợp với NoSQL như Amazon DynamoDB.
