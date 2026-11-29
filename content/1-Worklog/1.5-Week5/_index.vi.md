---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

* Thực hành chuỗi bài lab Serverless nền tảng kết nối giao diện web tĩnh với Amazon API Gateway, AWS Lambda, DynamoDB và xác thực người dùng bằng Amazon Cognito.
* Thực hành bảo vệ ứng dụng web ở tầng biên với AWS WAF, phân phối nội dung tĩnh qua Amazon CloudFront + S3 Origin và giám sát log Serverless với CloudWatch, AWS X-Ray.
* Tìm hiểu Amazon SNS và đọc 6 trụ cột của **AWS Well-Architected Framework** để chuẩn bị lựa chọn đề tài dự án nhóm ở tuần 6.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Thực hành lab Serverless Lambda, API Gateway & Frontend:** <br> - Làm bài lab tạo hàm AWS Lambda ghi dữ liệu vào Amazon DynamoDB với IAM Policy giới hạn đúng quyền cần thiết <br> - Thực hành dựng giao diện tĩnh gọi REST API trên Amazon API Gateway, kiểm thử bằng Postman và trên trình duyệt rồi dọn tài nguyên lab | 12/10/2026 | 12/10/2026 | [000078 - 2.3 IAM Policy for Lambda](https://000078.awsfcaj.com/2-resize-image-function/2-3-create-policy-access-s3/) <br> [000078 - 3.2 Write Data by Lambda](https://000078.awsfcaj.com/3-write-data-to-dynaomodb/3-2-write-data-by-lambda/) <br> [000079 - 2. Front-end Deployment](https://000079.awsfcaj.com/2-front-end-deployment/) <br> [000079 - 4.1 Create API Methods](https://000079.awsfcaj.com/4-config-api-gw/4-1-create-methods/) <br> [000079 - 6. Test APIs with Front-end](https://000079.awsfcaj.com/6-test-front-end/) |
| 3 | **Thực hành lab Xác thực người dùng với Amazon Cognito:** <br> - Tạo Amazon Cognito User Pool, gắn bảo vệ cho API Gateway và hàm Lambda, sau đó kiểm tra luồng đăng nhập từ trang Frontend mẫu <br> - Xóa sạch User Pool, API Gateway và Lambda thử nghiệm sau khi hoàn thành bài lab | 13/10/2026 | 13/10/2026 | [000081 - 2. Create User Pool](https://000081.awsfcaj.com/2-create-user-pool/) <br> [000081 - 3. Create API and Lambda](https://000081.awsfcaj.com/3-create-api-and-lambda-function/) <br> [000081 - 4. Test with Front-end](https://000081.awsfcaj.com/4-test-front-end/) <br> [000081 - 5. Clean Up](https://000081.awsfcaj.com/5-cleanup/) |
| 4 | **Thực hành tường lửa ứng dụng web với AWS WAF:** <br> - Triển khai ứng dụng mẫu, tạo Web ACL với AWS Managed Rules và thử viết Custom Rule lọc request bất thường <br> - Bật Request Logging để đọc bản ghi các request bị chặn hoặc đếm thử, rồi dọn sạch Web ACL và tài nguyên bài lab | 14/10/2026 | 14/10/2026 | [000026 - 2.2 Deploy Sample Web App](https://000026.awsfcaj.com/2-prepare/2.2-deploythesamplewebapp/) <br> [000026 - 3.1 Web ACLs with Managed Rules](https://000026.awsfcaj.com/3-useawswaf/3.1-createswebacl/) <br> [000026 - 3.2 Custom Rule](https://000026.awsfcaj.com/3-useawswaf/3.2-createcustomrule/) <br> [000026 - 3.5 Request Logging](https://000026.awsfcaj.com/3-useawswaf/3.5-logging/) <br> [000026 - 4. Resource Cleanup](https://000026.awsfcaj.com/4-cleanup/) |
| 5 | **Thực hành CloudFront với S3 Origin & Giám sát Serverless Logs:** <br> - Dựng bài lab phân phối tệp `index.html` từ S3 Bucket qua Amazon CloudFront rồi dọn sạch Distribution sau khi kiểm tra <br> - Thực hành xem lỗi Lambda trên CloudWatch Logs, đặt CloudWatch Alarm và theo dõi đường đi request bằng AWS X-Ray | 15/10/2026 | 15/10/2026 | [000094 - 1.1 Create S3 Bucket](https://000094.awsfcaj.com/1.1-t%E1%BA%A1o-nh%C3%B3m-s3/) <br> [000094 - 1.3 Configure CloudFront](https://000094.awsfcaj.com/1.3-c%E1%BA%A5u-h%C3%ACnh-amazon-cloudfront/) <br> [000085 - 2.1 Debug with CloudWatch Logs](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-1-cloudwatch-log/) <br> [000085 - 3. Tracing with X-Ray](https://000085.awsfcaj.com/3-x-ray-trace/) <br> [000085 - 4. Cleanup](https://000085.awsfcaj.com/4-cleanup/) |
| 6 | **Tìm hiểu Amazon SNS & Đọc AWS Well-Architected Framework:** <br> - Xem bài lab tạo SNS Topic và lọc thông báo sự kiện kiểu Fan-Out trên Amazon SNS <br> - Đọc trụ cột Bảo mật và Tối ưu chi phí trong AWS Well-Architected Framework cùng hướng dẫn ứng dụng web Serverless để nhóm có cơ sở đánh giá các ý tưởng khảo sát từ ngày `05/10` | 16/10/2026 | 16/10/2026 | [000059 - 4. Create Amazon SNS Topic](https://000059.awsfcaj.com/4-createsnstopic/) <br> [000059 - 9. Test Fan-Out & Filtering](https://000059.awsfcaj.com/9-test/) <br> [AWS Docs - Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) <br> [AWS Docs - Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html) <br> [AWS Docs - Serverless Web Applications](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html) |

### Kết quả đạt được trong tuần 5

* Hoàn thành loạt bài lab Serverless cốt lõi từ Frontend, CloudFront, API Gateway, Lambda, DynamoDB đến xác thực Amazon Cognito và tường lửa AWS WAF.
* Biết cách kiểm tra nhật ký request của WAF, debug hàm Lambda trên CloudWatch Logs và theo dõi dấu vết bằng X-Ray.
* Nắm vững các nguyên tắc bảo mật và tối ưu chi phí của **AWS Well-Architected Framework** để sẵn sàng bước vào giai đoạn chọn đề tài nhóm ở tuần 6.
