---
title: "Worklog Tuần 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

* Khảo sát cùng nhóm những khó khăn thực tế trong công việc hằng ngày của ba mẹ để tìm ý tưởng làm ứng dụng web chạy trên AWS.
* Thực hành lưu trữ đối tượng trên Amazon S3 gồm quản lý phiên bản Bucket Versioning và tự động chuyển lớp lưu trữ bằng Lifecycle Rules.
* Nắm chắc cách giữ kín dữ liệu trên S3 bằng Block Public Access, Bucket Policy đi kèm CloudFront, mã hóa tĩnh SSE-S3 và chia sẻ tệp có thời hạn bằng Pre-signed URL.
* Triển khai cơ sở dữ liệu quan hệ Amazon RDS nằm trong Private Subnet, khóa chặt Security Group chỉ nhận kết nối từ tầng ứng dụng và thực hành sao lưu khôi phục.
* Làm quen cách thiết kế Partition Key, Sort Key, Global Secondary Index và hai chế độ tính phí trên cơ sở dữ liệu NoSQL Amazon DynamoDB.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Khảo sát tìm ý tưởng dự án AWS & Thực hành Amazon S3:** <br> - Cùng nhóm trao đổi, khảo sát những khó khăn thực tế của ba mẹ trong công việc hằng ngày để gợi mở ý tưởng xây dựng website giải quyết bài toán thực tế trên AWS <br> - Tạo S3 Bucket tại `ap-southeast-1`, tải tệp mẫu lên kiểm tra cơ chế ghi đè và khôi phục tệp xóa nhầm khi bật Bucket Versioning, cấu hình Lifecycle Rule chuyển phiên bản cũ sang lớp lưu trữ chi phí thấp | 05/10/2026 | 05/10/2026 | [000057 - 2.1 Create S3 Bucket](https://000057.awsfcaj.com/2-prerequiste/2.1-creates3bucket/) <br> [000057 - 2.2 Upload Data](https://000057.awsfcaj.com/2-prerequiste/2.2-uploaddata/) <br> [000057 - 8. Bucket Versioning](https://000057.awsfcaj.com/8-versioning/) <br> [AWS Docs - S3 Lifecycle Management](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| 3 | **Bảo mật S3 Block Public Access, CloudFront & Pre-signed URL:** <br> - Thử nghiệm giữ bật cả 4 tùy chọn Block All Public Access trên S3 nhưng vẫn phân phối nội dung tĩnh qua Amazon CloudFront <br> - Đọc so sánh mã hóa mặc định SSE-S3 với SSE-KMS và chạy lệnh AWS CLI tạo Pre-signed URL có hạn ngắn để mở tệp riêng tư mà không cần mở công khai bucket | 06/10/2026 | 06/10/2026 | [000057 - 7.1 Block All Public Access](https://000057.awsfcaj.com/7-cloudfront/7.1-block_all_public_access/) <br> [000057 - 7.2 Configure CloudFront](https://000057.awsfcaj.com/7-cloudfront/7.2-configure_amazon_cloudfront/) <br> [000011 - 5. AWS CLI with Amazon S3](https://000011.awsfcaj.com/5-s3/) <br> [AWS Docs - S3 Pre-signed URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html) |
| 4 | **Khởi tạo Amazon RDS trong Private Subnet:** <br> - Đọc phân biệt cơ chế dự phòng tự động Multi-AZ với mở rộng truy vấn đọc qua Read Replicas <br> - Tạo DB Subnet Group đặt trong các Private Subnets, khởi tạo RDS database instance và cấu hình Security Group của DB chỉ mở cổng cho Security Group của máy chủ EC2 | 07/10/2026 | 07/10/2026 | [000005 - 2.2 Create Security Group](https://000005.awsfcaj.com/2-prerequiste/2.2-create-ec2-sg/) <br> [000005 - 2.3 Create DB Subnet Group](https://000005.awsfcaj.com/2-prerequiste/2.3-create-rds-subnet-group/) <br> [000005 - 3. Create RDS Instance](https://000005.awsfcaj.com/3-create-rds/) <br> [AWS Docs - RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) |
| 5 | **Kết nối EC2 tới RDS, Sao lưu DB Snapshot & Dọn dẹp RDS:** <br> - Triển khai ứng dụng mẫu trên EC2 kết nối vào RDS nội bộ để kiểm tra thao tác thêm/đọc bản ghi <br> - Thực hành tạo bản sao lưu DB Snapshot, tìm hiểu cơ chế Point-in-Time Recovery rồi xóa ngay RDS instance và EC2 để không tốn phí chạy nền | 08/10/2026 | 08/10/2026 | [000005 - 4. Launch EC2 Instance](https://000005.awsfcaj.com/4-create-ec2/) <br> [000005 - 5. Application Deployment](https://000005.awsfcaj.com/5-deploy-app/) <br> [000005 - 6. Backup and Restore](https://000005.awsfcaj.com/6-backup/) <br> [000005 - 7. Clean Up Resources](https://000005.awsfcaj.com/7-cleanup/) |
| 6 | **Thực hành NoSQL với Amazon DynamoDB:** <br> - Học cách tổ chức dữ liệu theo Partition Key, Sort Key, Global Secondary Index và so sánh chế độ On-Demand với Provisioned Capacity <br> - Tạo bảng DynamoDB trên Console và qua AWS CloudShell, thử `Query` theo khóa chính và GSI hiệu quả hơn `Scan`, sau đó xóa bảng lab cuối buổi | 09/10/2026 | 09/10/2026 | [000060 - 1.2 Primary Key](https://000060.awsfcaj.com/1-introduce/1.2-primarykey/) <br> [000060 - 1.3 Secondary Index](https://000060.awsfcaj.com/1-introduce/1.3-secondaryindexes/) <br> [000060 - 1.6 Read/Write Capacity Mode](https://000060.awsfcaj.com/1-introduce/1.6-readwritecapacitymode/) <br> [000060 - 2.1.8 Query GSI](https://000060.awsfcaj.com/2-prerequiste/2.1-useawsmanagementconsole/2.1.8-querytheglobalsecondaryindex/) <br> [000060 - 4. Clean Up Resource](https://000060.awsfcaj.com/4-cleanupresource/) |

### Kết quả đạt được trong tuần 4

* Biết cách kết hợp S3 Versioning với Lifecycle Rules và bảo vệ bucket riêng tư bằng Block Public Access, CloudFront và Pre-signed URL.
* Dựng và kết nối thành công mô hình máy chủ ứng dụng EC2 gọi vào cơ sở dữ liệu Amazon RDS đặt kín trong Private Subnet.
* Nắm vững cách thiết kế khóa chính, chỉ mục phụ GSI và truy vấn `Query` trên Amazon DynamoDB - nền tảng quan trọng để hiểu cấu trúc dữ liệu cho dự án Serverless của nhóm ở giai đoạn tiếp theo.
