---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

* Thực hành các bài lab Serverless nền tảng gồm nối giao diện Frontend với Amazon API Gateway, AWS Lambda, DynamoDB và xác thực qua Amazon Cognito.
* Đọc các nguyên tắc thiết kế của **AWS Well-Architected Framework** cùng tài liệu Serverless Applications Lens để chuẩn bị làm đề tài nhóm.
* Cùng nhóm khảo sát bài toán vận hành quán ăn nhỏ 10 bàn, chốt đề tài **SecureTable** trên kiến trúc **AWS Serverless** tại `ap-southeast-1` với dự toán $7.60/tháng và phân công rõ phần việc cho 4 thành viên.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Thực hành lab Serverless Lambda, API Gateway & Frontend:** <br> - Làm bài lab kết nối AWS Lambda ghi dữ liệu vào DynamoDB với IAM Policy giới hạn đúng quyền cần thiết <br> - Thực hành dựng giao diện tĩnh gọi REST API trên Amazon API Gateway, kiểm thử bằng Postman và trên trình duyệt rồi dọn tài nguyên lab | 12/10/2026 | 12/10/2026 | [000078 - 3.2 Write Data by Lambda](https://000078.awsfcaj.com/3-write-data-to-dynaomodb/3-2-write-data-by-lambda/) <br> [000079 - 2. Front-end Deployment](https://000079.awsfcaj.com/2-front-end-deployment/) <br> [000079 - 4.1 Create API Methods](https://000079.awsfcaj.com/4-config-api-gw/4-1-create-methods/) <br> [000079 - 6. Test APIs with Front-end](https://000079.awsfcaj.com/6-test-front-end/) |
| 3 | **Thực hành lab Xác thực Cognito & Đọc Well-Architected:** <br> - Làm bài lab tạo Amazon Cognito User Pool và kiểm tra luồng đăng nhập từ giao diện Frontend trước khi gọi API bảo vệ <br> - Đọc trụ cột Bảo mật và Tối ưu chi phí trong AWS Well-Architected Framework để chuẩn bị thảo luận kiến trúc nhóm | 13/10/2026 | 13/10/2026 | [000081 - 2. Create User Pool](https://000081.awsfcaj.com/2-create-user-pool/) <br> [000081 - 4. Test with Front-end](https://000081.awsfcaj.com/4-test-front-end/) <br> [AWS Docs - Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) <br> [AWS Docs - Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html) |
| 4 | **Họp nhóm khảo sát nghiệp vụ & Chốt kiến trúc Serverless:** <br> - Trao đổi thực tế các điểm hay sai sót ở quán ăn nhỏ khoảng 10 bàn như ghi giấy nhầm món, không biết nguyên liệu sắp cạn lúc khách đặt và đối chiếu doanh thu thủ công cuối ngày <br> - So sánh chi phí nuôi EC2 + RDS + NAT Gateway chạy 24/7 với hướng **AWS Serverless** gồm S3, CloudFront, API Gateway REST, 8 hàm Lambda, 13 bảng DynamoDB, Cognito, EventBridge Scheduler và SNS, thống nhất chọn Serverless để giữ chi phí dưới $10/tháng | 14/10/2026 | 14/10/2026 | [AWS Docs - Serverless Web Applications](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html) <br> [AWS Pricing Calculator](https://calculator.aws/) <br> [000060 - 1.1 DynamoDB Core Components](https://000060.awsfcaj.com/1-introduce/1.1-corecomponentsofamazondynamodb/) |
| 5 | **Phân chia vai trò 4 thành viên & Liệt kê màn hình người dùng:** <br> - Chốt phân công trong nhóm: mình đảm nhận **Frontend cho khách và nhân viên, bảo mật xác thực/chống XSS phía trình duyệt, triển khai S3 + CloudFront OAC và quay Demo sản phẩm** <br> - Ghi chi tiết các thao tác cần có của khách quét QR không cần tài khoản và 4 nhóm nhân viên trên Cognito gồm `RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN` | 15/10/2026 | 15/10/2026 | [AWS Docs - Cognito User Pool Groups](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-user-groups.html) <br> [AWS Docs - API Gateway Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| 6 | **Rà soát rủi ro mã QR cố định, Dự toán $7.60 & Hoàn thiện Proposal:** <br> - Thảo luận cách hạn chế đơn giả khi mã QR dán cố định trên bàn: chỉ cấp phiên Guest Session khi bàn đang có hóa đơn `OPEN` do Lễ tân mở và khóa đặt thêm ngay khi hóa đơn đóng <br> - Cùng nhóm kiểm tra lại sơ đồ kiến trúc `SecureTable_Architecture`, bảng dự toán $7.60/tháng cho khoảng 40.000 REST API requests và hoàn chỉnh bản Proposal song ngữ | 16/10/2026 | 16/10/2026 | [AWS Docs - API Gateway Lambda Proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) <br> [AWS Docs - DynamoDB Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) <br> [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) |

### Kết quả đạt được trong tuần 5

* Thực hành trước luồng kết nối Frontend tĩnh với API Gateway, Lambda, DynamoDB và Cognito User Pool qua các bài lab Serverless trên FCAJ.
* Chốt đề tài nhóm **SecureTable** tại Region `ap-southeast-1` theo mô hình Serverless tiết kiệm với mức dự toán kế hoạch $7.60/tháng.
* Phân định rõ phần việc cá nhân và nắm chắc quy tắc nghiệp vụ của khách gọi món QR cùng 4 bộ phận nhân viên để bắt tay vào dựng giao diện ở tuần 6.
