---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Đọc sâu và tổng hợp tài liệu gốc của AWS về **Shared Responsibility Model**, **bảo mật dữ liệu Amazon S3**, **IAM Least Privilege** và **AWS CloudTrail** để đăng 3 bài viết chia sẻ đầu tiên lên cộng đồng **AWS Study Group VN**.
* Nộp bản mã nguồn Frontend React + Vite hoàn chỉnh trong thư mục `frontend/` gồm 60 tệp lên kho GitHub chung của nhóm `deniedp4kg/Restaurant_Management_AWS` trong hai ngày `18/11` và `19/11/2026`.
* Phối hợp với các thành viên đánh giá phương án tối giản hóa gói triển khai tĩnh cho S3 + CloudFront ở giai đoạn ghép hệ thống tuần 11.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Đọc tài liệu gốc về Shared Responsibility Model & IAM Least Privilege:** <br> - Ghi chép sự khác biệt về trách nhiệm bảo mật của khách hàng giữa dịch vụ hạ tầng Amazon EC2 và dịch vụ được quản lý Amazon S3 <br> - Hệ thống hóa 4 nguyên tắc cốt lõi trong AWS Well-Architected Security Pillar: bật MFA cho Root User, ưu tiên thông tin xác thực tạm thời qua IAM Role và giới hạn quyền Least Privilege theo prefix tài nguyên | 16/11/2026 | 16/11/2026 | [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) <br> [AWS Docs - Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) <br> [AWS Docs - IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| 3 | **Nghiên cứu Bảo mật Amazon S3 & Tra cứu sự kiện AWS CloudTrail:** <br> - Xem kỹ 4 thiết lập Block Public Access mặc định trên S3, mã hóa tĩnh SSE-S3, chi phí lưu nhiều phiên bản khi bật S3 Versioning và giới hạn 90 ngày management events của CloudTrail Event History <br> - Soạn hoàn chỉnh bản nháp cho 3 bài viết chia sẻ kiến thức bảo mật AWS | 17/11/2026 | 17/11/2026 | [AWS Docs - S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) <br> [AWS Docs - S3 Server-Side Encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html) <br> [AWS Docs - S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) <br> [AWS Docs - View CloudTrail Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| 4 | **Đăng 3 bài Blog đầu tiên lên AWS Study Group VN & Nộp bản `frontend/` lên GitHub nhóm:** <br> - Đăng 3 bài ghi chép bảo mật AWS lên nhóm Facebook **AWS Study Group VN** và được quản trị viên duyệt đăng ngày `18/11/2026` <br> - Nộp trọn bộ 60 tệp mã nguồn cùng bản dựng `frontend/dist/index.html` lên kho GitHub chung `deniedp4kg/Restaurant_Management_AWS` qua commit `440207e` | 18/11/2026 | 18/11/2026 | [Blog 1 - S3 Data Security](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341017026663256) <br> [Blog 2 - Shared Responsibility Model](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341013596663599) <br> [Blog 3 - IAM & CloudTrail](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341006246664334) <br> [GitHub Commit 440207e - Ocean-ng](https://github.com/deniedp4kg/Restaurant_Management_AWS/commit/440207e) |
| 5 | **Cập nhật hoàn thiện `frontend/` khớp thêm API & Đẩy commit `0dc2ff7`:** <br> - Điều chỉnh bổ sung các màn hình `FloorPlanPage.jsx`, `KitchenPage.jsx`, `InventoryPage.jsx`, `FinanceAndAdminPage.jsx` và `apiClient.js` sau khi đối chiếu thêm chi tiết nghiệp vụ với Backend <br> - Đẩy bản cập nhật hoàn chỉnh của `frontend/` lên kho GitHub nhóm qua commit `0dc2ff7` | 19/11/2026 | 19/11/2026 | [GitHub Commit 0dc2ff7 - Ocean-ng](https://github.com/deniedp4kg/Restaurant_Management_AWS/commit/0dc2ff7) <br> [frontend/src/pages/FinanceAndAdminPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/FinanceAndAdminPage.jsx) <br> [frontend/src/services/apiClient.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/apiClient.js) |
| 6 | **Đánh giá phương án đưa Frontend lên S3 + CloudFront cho bài Workshop:** <br> - Cùng nhóm rà soát quy trình triển khai bản dựng tĩnh `frontend/dist/` lên Private S3 + CloudFront và trao đổi cách giúp người đọc Workshop có thể tải thẳng mã nguồn giao diện lên S3 gọn nhẹ nhất mà không cần cài môi trường build Node.js | 20/11/2026 | 20/11/2026 | [GitHub - Team Repository](https://github.com/deniedp4kg/Restaurant_Management_AWS) <br> [AWS Docs - Restrict Access to S3 with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |

### Kết quả đạt được trong tuần 10

* Có **3 bài viết chia sẻ đầu tiên về bảo mật AWS** được duyệt đăng trên cộng đồng **AWS Study Group VN** ngày `18/11/2026`.
* Hoàn thành và nộp công khai bộ mã nguồn Frontend React + Vite của bản thân lên repo nhóm qua hai commit `440207e` và `0dc2ff7`.
* Rà soát xong các điểm cần tinh gọn khi ghép Frontend với hệ thống Backend Lambda thật trong tuần 11.
