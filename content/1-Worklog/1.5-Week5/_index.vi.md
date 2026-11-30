---
title: "Worklog Tuần 5"
date: 2026-11-30
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

* Thực hành chuỗi lab Serverless gồm Lambda, API Gateway, DynamoDB và xác thực Amazon Cognito.
* Thực hành AWS WAF, CloudFront với S3 Origin, CloudWatch Logs và AWS X-Ray.
* Tìm hiểu Amazon SNS và đọc AWS Well-Architected Framework.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Làm lab Lambda ghi dữ liệu vào DynamoDB với IAM Policy giới hạn quyền <br> - Nối giao diện tĩnh với REST API trên API Gateway, test bằng Postman rồi dọn lab | 12/10/2026 | 12/10/2026 | [000078 - Write Data by Lambda](https://000078.awsfcaj.com/3-write-data-to-dynaomodb/3-2-write-data-by-lambda/) <br> [000079 - Front-end Deployment](https://000079.awsfcaj.com/2-front-end-deployment/) <br> [000079 - Test APIs with Front-end](https://000079.awsfcaj.com/6-test-front-end/) |
| 3 | - Tạo Amazon Cognito User Pool bảo vệ API Gateway và Lambda <br> - Test luồng đăng nhập từ giao diện mẫu rồi xóa tài nguyên thử nghiệm | 13/10/2026 | 13/10/2026 | [000081 - Create User Pool](https://000081.awsfcaj.com/2-create-user-pool/) <br> [000081 - Test with Front-end](https://000081.awsfcaj.com/4-test-front-end/) <br> [000081 - Clean Up](https://000081.awsfcaj.com/5-cleanup/) |
| 4 | - Tạo Web ACL trên AWS WAF với Managed Rules và viết thử Custom Rule <br> - Bật Request Logging để đọc log request bị chặn rồi dọn tài nguyên | 14/10/2026 | 14/10/2026 | [000026 - Web ACL Managed Rules](https://000026.awsfcaj.com/3-useawswaf/3.1-createswebacl/) <br> [000026 - Request Logging](https://000026.awsfcaj.com/3-useawswaf/3.5-logging/) <br> [000026 - Cleanup](https://000026.awsfcaj.com/4-cleanup/) |
| 5 | - Làm lab nối S3 tĩnh qua CloudFront Distribution rồi xóa sau khi test <br> - Xem lỗi Lambda trên CloudWatch Logs, đặt Alarm và thử trace với AWS X-Ray | 15/10/2026 | 15/10/2026 | [000094 - Configure CloudFront](https://000094.awsfcaj.com/1.3-c%E1%BA%A5u-h%C3%ACnh-amazon-cloudfront/) <br> [000085 - CloudWatch Logs](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-1-cloudwatch-log/) <br> [000085 - X-Ray Trace](https://000085.awsfcaj.com/3-x-ray-trace/) |
| 6 | - Xem lab Amazon SNS Fan-Out và lọc thông báo <br> - Đọc trụ cột Security, Cost Optimization trong Well-Architected để nhóm đánh giá ý tưởng dự án | 16/10/2026 | 16/10/2026 | [000059 - Create SNS Topic](https://000059.awsfcaj.com/4-createsnstopic/) <br> [AWS Docs - Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) <br> [AWS Docs - Cost Optimization](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html) |

### Kết quả đạt được tuần 5

* Thực hành xong chuỗi lab Serverless từ Frontend, CloudFront, API Gateway, Lambda, DynamoDB đến Cognito và AWS WAF.
* Biết đọc WAF Request Logging, CloudWatch Logs của Lambda và trace trên X-Ray.
* Nắm nguyên tắc bảo mật và chi phí trong AWS Well-Architected Framework trước khi chốt đề tài.
