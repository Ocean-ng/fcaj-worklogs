---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

* Tìm hiểu các nguyên tắc cốt lõi của **AWS Well-Architected Framework** để chuẩn bị bước vào giai đoạn làm dự án nhóm.
* Cùng nhóm khảo sát thực tế quy trình vận hành quán ăn nhỏ, thống nhất đề tài **SecureTable** (Hệ thống quản lý nguyên liệu và gọi món bằng mã QR trên nền tảng AWS Serverless tại Region `ap-southeast-1`).
* Phân chia rõ vai trò giữa 4 thành viên trong nhóm: nhận nhiệm vụ phụ trách **Frontend (giao diện Guest & Staff), bảo mật tầng giao diện, triển khai S3 + CloudFront và quay dựng Demo sản phẩm**.
* Cùng nhóm rà soát sơ đồ kiến trúc, mô hình truy cập (Guest không cần tài khoản + 4 nhóm nhân viên Cognito) và dự toán ngân sách vận hành thử nghiệm.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Tìm hiểu AWS Well-Architected Framework:** <br> - Đọc tài liệu tổng quan về 6 trụ cột của AWS Well-Architected, chú trọng Security Pillar và Cost Optimization Pillar cho ứng dụng quy mô nhỏ | 12/10/2026 | 12/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html |
| 3 | **Họp nhóm khảo sát bài toán & Chốt kiến trúc Serverless:** <br> - Thảo luận bài toán thực tế tại quán ăn nhỏ ~10 bàn (nhầm đơn giấy, sai lệch nguyên liệu kho, tổng hợp doanh thu thủ công) <br> - Nhóm thống nhất chọn kiến trúc **100% AWS Serverless** (S3, CloudFront, API Gateway REST, 8 hàm Lambda, DynamoDB, Cognito, EventBridge Scheduler, SNS) để giữ dự toán dưới $10/tháng | 13/10/2026 | 13/10/2026 | https://aws.amazon.com/serverless/ |
| 4 | **Phân chia công việc nhóm & Xác định luồng người dùng:** <br> - Thống nhất phân công trong nhóm: mình đảm nhận mảng **Frontend Web, bảo mật hiển thị/xác thực phía trình duyệt, triển khai S3/CloudFront & phụ trách quay Demo** <br> - Phân tích chi tiết thao tác của `Guest` (quét QR gọi món) và 4 nhóm nhân viên Cognito: `RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN` | 14/10/2026 | 14/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html |
| 5 | **Phối hợp rà soát sơ đồ kiến trúc & Dự toán chi phí:** <br> - Cùng các bạn trong nhóm kiểm tra luồng dữ liệu từ trình duyệt người dùng qua **CloudFront + S3** vào **API Gateway / Cognito** trên bản vẽ `SecureTable_Architecture` <br> - Rà soát bảng dự toán chi phí (~$7.60/tháng cho 10 bàn, ~40.000 API requests/tháng) tham chiếu theo AWS Pricing Calculator | 15/10/2026 | 15/10/2026 | https://calculator.aws/ |
| 6 | **Góp ý rủi ro giao diện & Hoàn thiện Proposal nhóm:** <br> - Thảo luận cùng nhóm về giới hạn bảo mật của mã QR tĩnh tại bàn (khóa phiên Guest Session theo hóa đơn đang mở `OPEN`, xác thực quyền thực sự tại Backend) <br> - Rà soát nội dung bản đề xuất **Proposal** song ngữ Việt - Anh của nhóm | 16/10/2026 | 16/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html |

### Kết quả đạt được trong tuần 5

* Xác định rõ phạm vi nghiệp vụ của dự án **SecureTable** và nắm chắc phần việc cá nhân trong nhóm (Frontend, triển khai S3/CloudFront và Demo).
* Hiểu rõ lý do nhóm lựa chọn mô hình **AWS Serverless** để vừa đảm bảo tính nhất quán dữ liệu vừa giữ chi phí thử nghiệm ở mức thấp (~$7.60/tháng).
* Nắm vững luồng tương tác của khách gọi món QR và 4 nhóm quyền nhân viên để bắt tay thiết kế giao diện trong tuần 6.
