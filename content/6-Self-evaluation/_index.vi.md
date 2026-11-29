---
title: "Tự đánh giá"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong thời gian thực tập tại **Công ty TNHH Amazon Web Services Việt Nam** qua chương trình **Workforce Bootcamp - First Cloud AI Journey** từ ngày **14/09/2026** đến ngày **14/12/2026**, mình đã có dịp hệ thống hóa và vận dụng kiến thức ngành **An toàn thông tin** học tại **Trường Đại học FPT cơ sở TP.HCM** vào môi trường điện toán đám mây thực tế.

Xuyên suốt kỳ thực tập, mình đi từ các bài thực hành nền tảng về Shared Responsibility Model, IAM, VPC, EC2, SSM, S3, RDS, DynamoDB và CloudTrail đến trực tiếp đảm nhận phần **Frontend, bảo mật giao diện và quay Demo sản phẩm** trong dự án nhóm **SecureTable** tại Region `ap-southeast-1`. Qua việc viết giao diện gọi món QR cho khách và 4 phân hệ nhân viên `Reception`, `Kitchen`, `Inventory`, `Admin`, tích hợp đăng nhập **Amazon Cognito** theo chuẩn OAuth 2.0 Authorization Code + PKCE, dựng DOM bằng `textContent` để chống XSS, đưa web tĩnh lên **Amazon S3 riêng tư kết hợp CloudFront OAC, AWS WAF** và thực hiện quay Demo cho cả nhóm, mình đã rèn luyện được kỹ năng làm sản phẩm thực tế, phối hợp nhóm và trình bày tài liệu song ngữ rõ ràng.

Dưới đây là bảng tự đánh giá trung thực quá trình học tập và làm việc của mình:

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | ----------------------------------- | ------------------------------------------------------------------------------------------------ | --- | --- | ---------- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Nắm vững nền tảng hạ tầng AWS & An toàn thông tin, áp dụng tốt vào bài lab và dự án nhóm trên AWS Console & CLI | ✅ | ☐ | ☐ |
| 2 | **Khả năng học hỏi** | Tiếp thu nhanh các dịch vụ AWS Serverless & Security, chủ động đọc tài liệu AWS Documentation và làm lab | ✅ | ☐ | ☐ |
| 3 | **Sự chủ động** | Tự tìm hiểu nguyên nhân khi gặp lỗi cấu hình, chủ động kiểm thử giao diện với API và xóa tài nguyên sau khi làm lab | ✅ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Hoàn thành đầy đủ worklog, bài blog, phần việc Frontend/Demo và phần nội dung đóng góp cho Workshop nhóm đúng hạn | ✅ | ☐ | ☐ |
| 5 | **Tính kỷ luật** | Tuân thủ đúng thời gian biểu, nội quy chương trình FCAJ và các nguyên tắc bảo vệ tài khoản AWS | ✅ | ☐ | ☐ |
| 6 | **Tính cầu tiến** | Lắng nghe góp ý từ mentor và các bạn trong nhóm để chỉnh sửa giao diện, luồng xử lý và tài liệu báo cáo | ✅ | ☐ | ☐ |
| 7 | **Kỹ năng giao tiếp & trình bày** | Trình bày báo cáo kỹ thuật, kịch bản quay Demo sản phẩm và hướng dẫn triển khai mạch lạc, dễ theo dõi | ☐ | ✅ | ☐ |
| 8 | **Hợp tác nhóm** | Phối hợp chặt với các thành viên nhóm `SecureTable` và các bạn cùng khóa khi thống nhất API, phân quyền và kiểm thử | ✅ | ☐ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Tôn trọng mentor, ban tổ chức chương trình và các thành viên trong cộng đồng AWS Study Group VN | ✅ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Bình tĩnh kiểm tra và xử lý các vướng mắc về mạng VPC, S3/CloudFront OAC, luồng đăng nhập Cognito PKCE và quyền IAM | ✅ | ☐ | ☐ |
| 11 | **Đóng góp vào dự án / cộng đồng** | Hoàn thành phần Frontend & Demo của dự án nhóm `SecureTable` và viết 3 bài chia sẻ về bảo mật AWS trên nhóm học tập | ✅ | ☐ | ☐ |
| 12 | **Đánh giá tổng thể** | Mức độ hoàn thành mục tiêu học tập và rèn luyện trong suốt kỳ thực tập | ✅ | ☐ | ☐ |

### Điểm mạnh đã phát huy

* **Chú trọng bảo mật trong từng chi tiết thực hành:** Luôn tuân thủ nguyên tắc cấp quyền tối thiểu Least Privilege, khóa S3 Bucket riêng tư phía sau **CloudFront OAC**, dùng luồng **OAuth 2.0 Authorization Code + PKCE** không để lộ khóa bí mật trên trình duyệt và chỉ dùng `textContent` khi hiển thị dữ liệu để chặn lỗi XSS.
* **Có ý thức theo dõi chi phí và dọn dẹp tài nguyên:** Giữ thói quen đặt cảnh báo trên AWS Budgets, chọn cấu hình tiết kiệm vừa với quy mô dự án nhỏ như CloudFront Free Plan, mã hóa mặc định miễn phí, tự ngắt `autoRefresh` khi ẩn tab và xóa sạch tài nguyên sau mỗi bài lab.
* **Ghi chép tài liệu rõ ràng, sát thực tế:** Trình bày trung thực Worklog, các bài Blog, bài thu hoạch Event và phần hướng dẫn triển khai ở cả hai bản tiếng Việt và tiếng Anh.

### Hướng hoàn thiện & phát triển tiếp theo

* **Rèn luyện thêm về Infrastructure as Code và DevSecOps:** Tìm hiểu sâu hơn về AWS CloudFormation, AWS SAM và Terraform để tự động hóa bước dựng hạ tầng và kiểm tra cấu hình bảo mật thay vì chỉ thao tác tay trên Console.
* **Cải thiện khả năng thuyết trình kỹ thuật bằng tiếng Anh:** Luyện tập thêm cách trình bày và giải thích lựa chọn kiến trúc đám mây ngắn gọn, tự tin hơn.
* **Ôn luyện chứng chỉ AWS quốc tế:** Tiếp tục học tập bài bản để thi chứng chỉ *AWS Certified Solutions Architect - Associate* và *AWS Certified Security - Specialty*.
