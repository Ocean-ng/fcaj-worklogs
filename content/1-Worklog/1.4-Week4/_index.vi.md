---
title: "Worklog Tuần 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

* Cùng nhóm khảo sát khó khăn trong công việc của ba mẹ để tìm ý tưởng làm web AWS.
* Thực hành lưu trữ và bảo mật trên Amazon S3 gồm Versioning, Lifecycle, Block Public Access và Pre-signed URL.
* Dựng thử cơ sở dữ liệu Amazon RDS trong Private Subnet và làm quen NoSQL Amazon DynamoDB.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Cùng nhóm khảo sát khó khăn trong công việc hằng ngày của ba mẹ để tìm ý tưởng làm web AWS <br> - Tạo S3 Bucket, bật Versioning test khôi phục tệp xóa nhầm và đặt Lifecycle Rule | 05/10/2026 | 05/10/2026 | [000057 - Create S3 Bucket](https://000057.awsfcaj.com/2-prerequiste/2.1-creates3bucket/) <br> [000057 - Bucket Versioning](https://000057.awsfcaj.com/8-versioning/) <br> [AWS Docs - S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| 3 | - Giữ bật Block All Public Access trên S3 và nối thử qua CloudFront <br> - So sánh SSE-S3 với SSE-KMS, chạy CLI tạo Pre-signed URL chia sẻ tệp có thời hạn | 06/10/2026 | 06/10/2026 | [000057 - Block Public Access](https://000057.awsfcaj.com/7-cloudfront/7.1-block_all_public_access/) <br> [000011 - AWS CLI with S3](https://000011.awsfcaj.com/5-s3/) <br> [AWS Docs - S3 Pre-signed URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html) |
| 4 | - Phân biệt RDS Multi-AZ với Read Replicas <br> - Tạo DB Subnet Group trong Private Subnet, khởi tạo RDS và khóa Security Group chỉ nhận từ EC2 | 07/10/2026 | 07/10/2026 | [000005 - DB Subnet Group](https://000005.awsfcaj.com/2-prerequiste/2.3-create-rds-subnet-group/) <br> [000005 - Create RDS](https://000005.awsfcaj.com/3-create-rds/) <br> [AWS Docs - RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) |
| 5 | - Kết nối từ EC2 vào RDS nội bộ thử đọc/ghi dữ liệu <br> - Chụp DB Snapshot, xem PITR rồi xóa sạch RDS và EC2 tránh tốn phí | 08/10/2026 | 08/10/2026 | [000005 - Deploy App](https://000005.awsfcaj.com/5-deploy-app/) <br> [000005 - Backup & Restore](https://000005.awsfcaj.com/6-backup/) <br> [000005 - Cleanup](https://000005.awsfcaj.com/7-cleanup/) |
| 6 | - Học Partition Key, Sort Key, GSI và chế độ On-Demand với Provisioned trên DynamoDB <br> - Tạo bảng DynamoDB, thử `Query` theo GSI rồi dọn bảng lab | 09/10/2026 | 09/10/2026 | [000060 - Primary Key](https://000060.awsfcaj.com/1-introduce/1.2-primarykey/) <br> [000060 - Query GSI](https://000060.awsfcaj.com/2-prerequiste/2.1-useawsmanagementconsole/2.1.8-querytheglobalsecondaryindex/) <br> [000060 - Cleanup](https://000060.awsfcaj.com/4-cleanupresource/) |

### Kết quả đạt được tuần 4

* Thu thập được những vấn đề thực tế từ công việc của ba mẹ để nhóm có chất liệu chọn đề tài.
* Biết cấu hình S3 Versioning, Lifecycle, Block Public Access và Pre-signed URL.
* Dựng và nối thành công EC2 với RDS trong Private Subnet, đồng thời nắm cách truy vấn DynamoDB bằng GSI.
