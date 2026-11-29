---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

* Đọc các nguyên tắc của **AWS Well-Architected Framework** để chuẩn bị bước vào giai đoạn làm dự án nhóm.
* Cùng nhóm khảo sát quy trình vận hành thực tế ở quán ăn nhỏ và thống nhất đề tài **SecureTable** - hệ thống quản lý nguyên liệu và gọi món bằng mã QR trên AWS Serverless tại Region `ap-southeast-1`.
* Phân chia rõ phần việc giữa 4 thành viên: mình nhận mảng **Frontend cho khách và nhân viên, bảo mật phía trình duyệt, triển khai S3 + CloudFront và quay Demo sản phẩm**.
* Cùng nhóm rà soát sơ đồ kiến trúc, phân quyền người dùng và bảng dự toán chi phí hằng tháng.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Tìm hiểu AWS Well-Architected Framework:** <br> - Đọc tổng quan 6 trụ cột của AWS Well-Architected, tập trung vào mảng bảo mật và tối ưu chi phí cho hệ thống quy mô nhỏ | 12/10/2026 | 12/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html |
| 3 | **Họp nhóm khảo sát bài toán & Chốt kiến trúc Serverless:** <br> - Trao đổi về các vấn đề hay gặp ở quán ăn nhỏ khoảng 10 bàn như ghi nhầm đơn giấy, lệch tồn kho nguyên liệu và cộng sổ doanh thu thủ công <br> - Thống nhất chọn kiến trúc **AWS Serverless** gồm S3, CloudFront, API Gateway REST, 8 hàm Lambda, DynamoDB, Cognito, EventBridge Scheduler và SNS để giữ chi phí dưới $10/tháng | 13/10/2026 | 13/10/2026 | https://aws.amazon.com/serverless/ |
| 4 | **Phân chia công việc nhóm & Xác định luồng màn hình:** <br> - Chốt phân công trong nhóm 4 người: mình phụ trách **Frontend Web, xử lý đăng nhập/chống XSS phía trình duyệt, đưa web lên S3/CloudFront và quay Demo** <br> - Liệt kê thao tác cụ thể của khách quét QR gọi món và 4 nhóm nhân viên trên Cognito gồm `RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN` | 14/10/2026 | 14/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html |
| 5 | **Rà soát sơ đồ kiến trúc & Dự toán chi phí:** <br> - Cùng nhóm kiểm tra luồng đi từ trình duyệt qua **CloudFront + S3** vào **API Gateway và Cognito** trên sơ đồ `SecureTable_Architecture` <br> - Xem lại bảng dự toán $7.60/tháng cho quy mô 10 bàn và khoảng 40.000 API requests/tháng dựa trên AWS Pricing Calculator | 15/10/2026 | 15/10/2026 | https://calculator.aws/ |
| 6 | **Thảo luận rủi ro mã QR & Hoàn thiện Proposal nhóm:** <br> - Bàn với nhóm về hạn chế của mã QR dán cố định tại bàn, thống nhất ràng buộc phiên Guest Session theo hóa đơn đang `OPEN` và kiểm tra quyền ở Backend <br> - Đọc rà soát lại bản **Proposal** tiếng Việt và tiếng Anh của nhóm | 16/10/2026 | 16/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html |

### Kết quả đạt được trong tuần 5

* Xác định rõ phạm vi nghiệp vụ của **SecureTable** và nắm chắc phần việc mình phụ trách trong nhóm.
* Hiểu rõ lý do nhóm chọn kiến trúc **AWS Serverless** với mức dự toán $7.60/tháng thay vì nuôi máy chủ EC2 và RDS chạy liên tục.
* Nắm rõ luồng thao tác của khách gọi món QR và 4 bộ phận nhân viên để bắt đầu thiết kế giao diện ở tuần 6.
