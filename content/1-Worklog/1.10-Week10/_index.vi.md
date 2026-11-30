---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Tổng hợp tài liệu AWS về Shared Responsibility, S3 Security, IAM Least Privilege và CloudTrail để đăng 3 bài Blog đầu tiên.
* Nộp bản mã nguồn Frontend React + Vite trong `frontend/` lên repo nhóm `deniedp4kg/Restaurant_Management_AWS` ngày `18-19/11`.
* Rà soát hướng đưa Frontend lên Private S3 + CloudFront gọn nhẹ cho bài Workshop.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc tài liệu Shared Responsibility Model giữa EC2 với S3 và AWS Well-Architected Security Pillar <br> - Ghi chú nguyên tắc MFA cho Root, dùng IAM Role tạm thời và phân quyền Least Privilege cho bài Blog | 16/11/2026 | 16/11/2026 | [AWS Shared Responsibility](https://aws.amazon.com/compliance/shared-responsibility-model/) <br> [AWS Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) <br> [AWS Docs - IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| 3 | - Xem kỹ 4 thiết lập S3 Block Public Access, mã hóa SSE-S3, S3 Versioning và 90 ngày Event History trên CloudTrail <br> - Soạn hoàn chỉnh bản nháp 3 bài Blog bảo mật AWS đầu tiên | 17/11/2026 | 17/11/2026 | [AWS Docs - S3 Security](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) <br> [AWS Docs - S3 Encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html) <br> [AWS Docs - S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) <br> [AWS Docs - CloudTrail Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| 4 | - Đăng 3 bài Blog đầu tiên lên **AWS Study Group VN** và được duyệt ngày `18/11` <br> - Nộp trọn bộ 60 tệp `frontend/` kèm bản build `dist/index.html` lên repo nhóm qua commit `440207e` | 18/11/2026 | 18/11/2026 | [Blog 1 - S3 Data Security](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341017026663256) <br> [Blog 2 - Shared Responsibility](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341013596663599) <br> [Blog 3 - IAM & CloudTrail](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341006246664334) <br> [Commit 440207e - Ocean-ng](https://github.com/deniedp4kg/Restaurant_Management_AWS/commit/440207e) |
| 5 | - Chỉnh sửa thêm `FloorPlanPage.jsx`, `KitchenPage.jsx`, `InventoryPage.jsx`, `FinanceAndAdminPage.jsx` và `apiClient.js` theo phản hồi từ Backend <br> - Đẩy bản cập nhật hoàn chỉnh của `frontend/` lên repo nhóm qua commit `0dc2ff7` | 19/11/2026 | 19/11/2026 | [Commit 0dc2ff7 - Ocean-ng](https://github.com/deniedp4kg/Restaurant_Management_AWS/commit/0dc2ff7) <br> [FinanceAndAdminPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/FinanceAndAdminPage.jsx) <br> [apiClient.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/apiClient.js) |
| 6 | - Cùng nhóm rà soát bản `frontend/` và các thiết lập bảo mật vừa nộp cho Private S3 + CloudFront <br> - Trao đổi hướng để bạn Khang cải tiến và rút gọn từ nền Frontend & Security này thành gói tĩnh tải thẳng lên S3 không cần cài Node.js | 20/11/2026 | 20/11/2026 | [GitHub - Team Repository](https://github.com/deniedp4kg/Restaurant_Management_AWS) <br> [AWS Docs - S3 with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |

### Kết quả đạt được tuần 10

* Có 3 bài Blog bảo mật AWS đầu tiên được duyệt đăng trên **AWS Study Group VN** ngày `18/11`.
* Nộp hoàn chỉnh bộ mã nguồn React + Vite `frontend/` lên repo nhóm qua commit `440207e` và `0dc2ff7`.
* Rà soát xong phương án tinh gọn gói Frontend cho giai đoạn ghép hệ thống tuần 11.
