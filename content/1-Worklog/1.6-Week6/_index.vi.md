---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

* Thực hành quản trị chi phí trên AWS Cost Explorer, giới hạn quyền dùng dịch vụ bằng IAM Policy và tìm hiểu sâu hơn về AWS CloudTrail cùng bảo mật S3.
* Họp nhóm vào ngày `21/10/2026` để chính thức chốt đề tài **Quản lý nhà hàng SecureTable** từ những khó khăn thực tế đã khảo sát hôm `05/10` và phân công rõ nhiệm vụ cho 4 thành viên.
* Thống nhất kiến trúc **AWS Serverless** tại Region `ap-southeast-1`, rà soát rủi ro mã QR tại bàn, đối chiếu dự toán chi phí $7.60/tháng và đọc rà soát bản Proposal chung của nhóm.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Quản trị chi phí với AWS Cost Explorer & Giới hạn vùng qua IAM:** <br> - Thực hành lọc và nhóm chi phí theo dịch vụ, gắn Cost Allocation Tags trên AWS Cost Explorer <br> - Đọc cách viết IAM Policy giới hạn Region được phép tạo tài nguyên và giới hạn loại máy chủ để tránh phát sinh chi phí ngoài ý muốn | 19/10/2026 | 19/10/2026 | [000034 - 1. Cost Explorer Basics](https://000034.awsfcaj.com/1-cost-explorer/) <br> [000034 - 2. Filter and Group Costs](https://000034.awsfcaj.com/2-filter-and-group/) <br> [000034 - 5. Cost Allocation Tags](https://000034.awsfcaj.com/5-cost-allocation-tags/) <br> [000004 - 8.1 Restrict Usage by Region](https://000004.awsfcaj.com/8-costusagegovernance/8.1-iamretrictregion/) |
| 3 | **Tìm hiểu AWS CloudTrail Event History & Bảo mật Amazon S3:** <br> - Tra cứu cách theo dõi lịch sử sự kiện quản trị trong 90 ngày gần nhất bằng CloudTrail Event History và đọc danh sách thực hành tốt khi bảo vệ dữ liệu trên Amazon S3 <br> - Cùng nhóm tổng hợp ưu nhược điểm của các ý tưởng website thu thập từ đợt khảo sát ngày `05/10` để chuẩn bị chốt đề tài | 20/10/2026 | 20/10/2026 | [AWS Docs - View CloudTrail Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) <br> [AWS Docs - S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) <br> [AWS Docs - S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| 4 | **Chốt đề tài Quản lý nhà hàng SecureTable & Phân chia vai trò nhóm:** <br> - Họp nhóm thống nhất chọn đề tài **SecureTable - hệ thống quản lý nguyên liệu và gọi món bằng mã QR cho quán ăn quy mô nhỏ** nhằm giải quyết các khó khăn ghi đơn giấy, lệch tồn kho và đối chiếu sổ sách thủ công <br> - Chốt phân công 4 thành viên: mình đảm nhận **Frontend cho khách và nhân viên, bảo mật xác thực/chống XSS phía trình duyệt, triển khai S3 + CloudFront OAC và quay Demo sản phẩm** | 21/10/2026 | 21/10/2026 | [AWS Docs - Serverless Web Applications](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html) <br> [AWS Docs - Cognito User Pool Groups](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-user-groups.html) <br> [AWS Docs - API Gateway Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| 5 | **Thống nhất kiến trúc Serverless, Dự toán chi phí & Rủi ro mã QR:** <br> - So sánh chi phí chạy EC2 + RDS 24/7 với mô hình **AWS Serverless** gồm S3, CloudFront, API Gateway REST, 8 hàm Lambda, 13 bảng DynamoDB, Cognito, EventBridge Scheduler và SNS tại `ap-southeast-1` để giữ mức dự toán khoảng $7.60/tháng <br> - Liệt kê thao tác của khách quét QR không cần tài khoản cùng 4 nhóm nhân viên `RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN` và thống nhất chỉ cấp phiên Guest Session khi bàn đang có hóa đơn `OPEN` | 22/10/2026 | 22/10/2026 | [AWS Pricing Calculator](https://calculator.aws/) <br> [AWS Docs - API Gateway Lambda Proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) <br> [AWS Docs - DynamoDB Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |
| 6 | **Đọc và kiểm tra bản Proposal nhóm & Lên kế hoạch phát triển Frontend:** <br> - Đọc kỹ và kiểm tra lại sơ đồ kiến trúc `SecureTable_Architecture`, lộ trình và bản Proposal chung do thành viên cùng nhóm biên soạn để tránh sai sót, nhầm lẫn về luồng dữ liệu <br> - Thống nhất xây dựng bản Frontend thử nghiệm bằng React + Vite chạy tĩnh trên S3 + CloudFront, dự kiến bắt đầu viết mã nguồn trong tháng 11 sau khi hoàn tất phác thảo giao diện và đặc tả API | 23/10/2026 | 23/10/2026 | [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) <br> [AWS Docs - Restrict Access to S3 with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> [GitHub - Team Repository](https://github.com/deniedp4kg/Restaurant_Management_AWS) |

### Kết quả đạt được trong tuần 6

* Biết cách theo dõi chi phí trên AWS Cost Explorer, đặt điều kiện giới hạn Region trong IAM Policy và tra cứu lịch sử sự kiện trên CloudTrail.
* Chính thức chốt đề tài **Quản lý nhà hàng SecureTable** ngày `21/10/2026`, phân công rõ nhiệm vụ 4 thành viên và nắm vững toàn bộ kiến trúc Serverless $7.60/tháng trong bản Proposal chung của nhóm.
* Xác định rõ phạm vi Frontend, yêu cầu bảo mật phía trình duyệt và kế hoạch triển khai S3 + CloudFront OAC để chuẩn bị thiết kế chi tiết trước khi bước vào lập trình trong tháng 11.
