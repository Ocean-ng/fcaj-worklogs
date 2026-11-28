---
title: "Tự đánh giá"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong thời gian thực tập tại **Công ty TNHH Amazon Web Services Việt Nam** (chương trình **Workforce Bootcamp - First Cloud AI Journey**) từ ngày **14/09/2026** đến ngày **14/12/2026**, mình đã có cơ hội quý báu để hệ thống hóa và vận dụng những kiến thức chuyên ngành **An toàn thông tin** tại **Trường Đại học FPT cơ sở TP.HCM** vào môi trường điện toán đám mây thực tế.

Mình đã hoàn thành lộ trình học tập từ nền tảng AWS Cloud & Security (Shared Responsibility Model, IAM, VPC, EC2/SSM, S3, RDS/DynamoDB, CloudTrail) đến trực tiếp đảm nhận vai trò **Frontend Developer, Bảo mật giao diện & Quay dựng Demo sản phẩm** trong dự án nhóm **SecureTable** (Hệ thống quản lý nguyên liệu và gọi món bằng mã QR trên nền tảng AWS Serverless tại Region `ap-southeast-1`). Thông qua việc xây dựng giao diện cho khách gọi món QR và 4 phân hệ nhân viên (`Reception`, `Kitchen`, `Inventory`, `Admin`), tích hợp xác thực **Amazon Cognito (OAuth 2.0 Authorization Code + PKCE)**, bảo vệ hiển thị chống XSS bằng `textContent`, triển khai website tĩnh lên **Private S3 + CloudFront (OAC, AWS WAF)** và thực hiện Demo toàn hệ thống cho nhóm, mình đã rèn luyện vững vàng kỹ năng phát triển ứng dụng đám mây an toàn, làm việc nhóm và viết tài liệu kỹ thuật song ngữ.

Để phản ánh trung thực quá trình rèn luyện trong kỳ thực tập, mình xin tự đánh giá bản thân theo các tiêu chí dưới đây:

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | ----------------------------------- | ------------------------------------------------------------------------------------------------ | --- | --- | ---------- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Hiểu biết nền tảng hạ tầng AWS & An toàn thông tin, áp dụng vào bài lab và dự án nhóm, sử dụng tốt AWS Console & CLI | ✅ | ☐ | ☐ |
| 2 | **Khả năng học hỏi** | Tiếp thu nhanh các dịch vụ AWS Serverless & Security, chủ động đọc tài liệu AWS Documentation và làm lab | ✅ | ☐ | ☐ |
| 3 | **Sự chủ động** | Tự giác tìm hiểu nguyên nhân lỗi cấu hình, chủ động kiểm thử giao diện - API và dọn dẹp tài nguyên sau khi thực hành | ✅ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Hoàn thành đầy đủ worklog, bài blog, phần việc Frontend/Demo và đóng góp tài liệu Workshop nhóm đúng tiến độ | ✅ | ☐ | ☐ |
| 5 | **Tính kỷ luật** | Tuân thủ nghiêm túc thời gian biểu, nội quy chương trình FCAJ và nguyên tắc bảo mật tài khoản AWS | ✅ | ☐ | ☐ |
| 6 | **Tính cầu tiến** | Lắng nghe góp ý từ mentor và các thành viên trong nhóm để điều chỉnh giao diện, kiến trúc và báo cáo | ✅ | ☐ | ☐ |
| 7 | **Kỹ năng giao tiếp & trình bày** | Trình bày báo cáo kỹ thuật, kịch bản Demo sản phẩm và hướng dẫn triển khai rõ ràng, mạch lạc | ☐ | ✅ | ☐ |
| 8 | **Hợp tác nhóm** | Phối hợp chặt chẽ cùng các bạn trong nhóm dự án `SecureTable` và lớp `FCAJ-FALL26` để thống nhất hợp đồng API, phân quyền và kiểm thử | ✅ | ☐ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Tôn trọng mentor, ban tổ chức chương trình và các thành viên trong cộng đồng AWS Study Group VN | ✅ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Phân tích có hệ thống các vướng mắc khi cấu hình mạng VPC, S3/CloudFront OAC, xác thực Cognito PKCE và phân quyền IAM | ✅ | ☐ | ☐ |
| 11 | **Đóng góp vào dự án / cộng đồng** | Đóng góp phần Frontend & Demo cho dự án nhóm `SecureTable` và biên soạn 3 bài chia sẻ về AWS Security trên cộng đồng | ✅ | ☐ | ☐ |
| 12 | **Đánh giá tổng thể** | Mức độ hoàn thành mục tiêu học tập và rèn luyện xuyên suốt kỳ thực tập | ✅ | ☐ | ☐ |

### Điểm mạnh đã phát huy

* **Tư duy bảo mật thực tế (Security-First Mindset):** Luôn áp dụng nguyên tắc đặc quyền tối thiểu (Least Privilege), giữ S3 Bucket ở chế độ riêng tư kết hợp **CloudFront OAC**, sử dụng luồng **OAuth 2.0 Authorization Code + PKCE** không lộ Client Secret trên trình duyệt và dựng DOM bằng `textContent` để chống XSS.
* **Ý thức kiểm soát chi phí & tài nguyên:** Duy trì thói quen đặt cảnh báo AWS Budgets, chọn giải pháp phù hợp ngân sách dự án nhỏ (CloudFront Free Plan, mã hóa mặc định miễn phí, tạm dừng `autoRefresh` khi ẩn tab) và dọn dẹp tài nguyên sau khi làm lab.
* **Trình bày tài liệu trung thực, rõ ràng:** Chăm chút nội dung Worklog, Blog, bài thu hoạch Event và hướng dẫn triển khai song ngữ Việt - Anh đồng bộ, sát thực tế công việc đã làm.

### Hướng hoàn thiện & phát triển tiếp theo

* **Nâng cao kỹ năng tự động hóa hạ tầng & bảo mật (IaC & DevSecOps):** Học sâu hơn về AWS CloudFormation, AWS SAM và Terraform để tự động hóa việc triển khai và kiểm tra cấu hình bảo mật thay vì chỉ thao tác trên Console.
* **Cải thiện kỹ năng thuyết trình kỹ thuật bằng Tiếng Anh:** Tiếp tục rèn luyện khả năng trình bày, giải thích và bảo vệ giải pháp kiến trúc đám mây tự tin, lưu loát hơn.
* **Chinh phục chứng chỉ AWS quốc tế:** Tiếp tục ôn tập bài bản hướng tới kỳ thi *AWS Certified Solutions Architect – Associate* và *AWS Certified Security – Specialty*.
