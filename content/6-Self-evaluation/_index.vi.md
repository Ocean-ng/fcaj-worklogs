---
title: "Tự đánh giá"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong thời gian thực tập tại **Công ty TNHH Amazon Web Services Việt Nam** qua chương trình **Workforce Bootcamp - First Cloud AI Journey** từ ngày **14/09/2026** đến ngày **14/12/2026**, mình đã có dịp tiếp cận môi trường điện toán đám mây và vận dụng một phần kiến thức ngành **An toàn thông tin** học tại **Trường Đại học FPT cơ sở TP.HCM** vào sản phẩm thực tế của nhóm.

Xuyên suốt kỳ thực tập, mình đi từ các bài lab cơ bản về Shared Responsibility Model, IAM, VPC, EC2, SSM, S3, RDS, DynamoDB và CloudTrail đến phụ trách mảng **Frontend, Security và quay dựng Demo sản phẩm** trong dự án nhóm **SecureTable** tại Region `ap-southeast-1`. Qua việc trực tiếp xây dựng và nộp phiên bản Frontend React + Vite kèm các thiết lập bảo mật trên kho GitHub nhóm, sau đó phối hợp để bạn Khang cải tiến và tinh gọn thành gói 24 tệp tĩnh triển khai lên **Amazon S3 riêng tư kết hợp CloudFront OAC, AWS WAF** tại `d2ywqygwcyo1r7.cloudfront.net`, chạy kiểm thử E2E toàn luồng, đọc và kiểm tra kỹ mục **2 - Proposal** cùng **5 - Workshop** của nhóm để tránh sai sót, nhầm lẫn và quay dựng video Demo cho nhóm, mình đã học hỏi thêm nhiều kinh nghiệm phối hợp làm dự án và trình bày tài liệu song ngữ.

Dưới đây là bảng tự đánh giá quá trình học tập và làm việc của mình:

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | ----------------------------------- | ------------------------------------------------------------------------------------------------ | --- | --- | ---------- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Nắm các khái niệm cơ bản về hạ tầng AWS & An toàn thông tin, áp dụng vào bài lab và phần việc được giao trong dự án nhóm | ☐ | ☐ | ✅ |
| 2 | **Khả năng học hỏi** | Làm quen dần với các dịch vụ AWS thông qua việc đọc tài liệu AWS Documentation và thực hành bài lab | ☐ | ☐ | ✅ |
| 3 | **Sự chủ động** | Tự tìm hiểu khi gặp lỗi cấu hình, chủ động kiểm thử giao diện với API và xóa tài nguyên sau khi làm lab | ☐ | ✅ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Hoàn thành đầy đủ worklog, bài blog, phần việc Frontend & Security, kiểm thử E2E và quay dựng Demo sản phẩm đúng hạn | ✅ | ☐ | ☐ |
| 5 | **Tính kỷ luật** | Tuân thủ đúng thời gian biểu, nội quy chương trình FCAJ và các nguyên tắc bảo vệ tài khoản AWS | ✅ | ☐ | ☐ |
| 6 | **Tính cầu tiến** | Lắng nghe góp ý từ mentor và các bạn trong nhóm để chỉnh sửa giao diện, luồng xử lý và tài liệu báo cáo | ✅ | ☐ | ☐ |
| 7 | **Kỹ năng giao tiếp & trình bày** | Trình bày báo cáo kỹ thuật, kịch bản quay Demo sản phẩm và hướng dẫn triển khai mạch lạc, dễ theo dõi | ✅ | ☐ | ☐ |
| 8 | **Hợp tác nhóm** | Phối hợp chặt với các thành viên nhóm `SecureTable` và các bạn cùng khóa khi thống nhất API, phân quyền và kiểm thử | ✅ | ☐ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Tôn trọng mentor, ban tổ chức chương trình và các thành viên trong cộng đồng AWS Study Group VN | ✅ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Kiểm tra và xử lý các vướng mắc gặp phải về mạng VPC, S3/CloudFront OAC, luồng đăng nhập Cognito PKCE và quyền IAM | ☐ | ✅ | ☐ |
| 11 | **Đóng góp vào dự án / cộng đồng** | Hoàn thành phần Frontend, Security & Demo của dự án nhóm `SecureTable` và viết 6 bài chia sẻ kiến thức AWS trên nhóm học tập | ✅ | ☐ | ☐ |
| 12 | **Đánh giá tổng thể** | Mức độ hoàn thành mục tiêu học tập và rèn luyện trong suốt kỳ thực tập | ☐ | ✅ | ☐ |

### Điểm mạnh đã phát huy

* **Trách nhiệm và trình bày rõ ràng:** Hoàn thành đúng hạn phần việc Frontend, Security, quay dựng Demo cho nhóm và chăm chút trình bày Worklog, các bài Blog, bài thu hoạch Event ở cả hai bản tiếng Việt và tiếng Anh.
* **Cẩn thận với các thiết lập bảo mật cơ bản:** Giữ thói quen bật MFA cho tài khoản Root, khóa S3 Bucket riêng tư phía sau **CloudFront OAC**, dùng luồng **OAuth 2.0 Authorization Code + PKCE** không để lộ khóa bí mật trên trình duyệt và chỉ dùng `textContent` khi hiển thị dữ liệu để chặn lỗi XSS.
* **Theo dõi chi phí và dọn dẹp tài nguyên:** Đặt cảnh báo trên AWS Budgets, chọn cấu hình tiết kiệm vừa với dự án nhỏ như CloudFront Free Plan, tự ngắt `autoRefresh` khi ẩn tab và xóa tài nguyên sau khi thực hành.

### Hướng hoàn thiện & phát triển tiếp theo

* **Củng cố thêm kiến thức chuyên môn về Cloud & Blue Team:** Bổ sung nền tảng vững hơn về hạ tầng đám mây kết hợp đào sâu mảng phân tích log, điều tra số DFIR và ứng cứu sự cố trên môi trường Cloud.
* **Tăng tốc độ tiếp thu công nghệ mới:** Rèn thói quen đọc tài liệu kỹ thuật và thực hành lab nhiều hơn để nắm bắt các dịch vụ mới nhanh và chắc hơn.
* **Nâng cao kỹ năng ngoại ngữ chuyên ngành:** Luyện tập thêm tiếng Anh chuyên ngành An toàn thông tin để đọc tài liệu điều tra sự cố và trao đổi kỹ thuật tự tin hơn.
