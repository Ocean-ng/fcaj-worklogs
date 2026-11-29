---
title: "Worklog Tuần 11"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

* Đưa toàn bộ tệp tĩnh `FrontEnd/` của **SecureTable** lên **Amazon S3 Bucket riêng tư** tại `ap-southeast-1` và phân phối qua **Amazon CloudFront** dùng Origin Access Control, bật **AWS WAF** trong gói CloudFront Free Plan và nối `/v1/*` về API Gateway.
* Điền thông số Cognito thật vào `config.js` và cùng cả nhóm chạy kiểm thử tích hợp từ đầu đến cuối.
* Chuẩn bị kịch bản và dữ liệu mẫu cho buổi **quay Demo sản phẩm của nhóm vào cuối tuần 28-29/11/2026**, đồng thời cập nhật trang báo cáo trên GitHub Pages.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Tạo Private S3 Bucket & Tải bộ tệp `FrontEnd/` lên S3:** <br> - Tạo S3 Bucket tại Region `ap-southeast-1`, giữ nguyên `ACLs disabled`, bật **Block all public access** và không mở Static Website Hosting công khai <br> - Tải 24 tệp của `FrontEnd/` lên bucket với `index.html` nằm ngay thư mục gốc | 23/11/2026 | 23/11/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html |
| 3 | **Cấu hình CloudFront OAC, AWS WAF & Cập nhật `config.js`:** <br> - Tạo CloudFront Distribution theo **CloudFront Free Plan**, bật **AWS WAF**, nối vào S3 Origin bằng **Origin Access Control** chế độ Sign requests và đặt `Default root object` là `index.html` <br> - Điền `cognitoDomain`, `clientId`, `userPoolId` thật vào `config.js`, tải đè lên S3, tạo CloudFront Invalidation cho `/config.js` và kiểm tra đăng nhập từ `/login.html` qua `/callback.html` | 24/11/2026 | 24/11/2026 | https://000094.awsfcaj.com/ <br> https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html |
| 4 | **Kiểm thử toàn luồng E2E cùng các thành viên trong nhóm:** <br> - Cùng nhóm kiểm tra behavior `/v1/*` trên CloudFront chuyển tiếp về API Gateway với `Origin path: /dev`, `CachingDisabled` và `AllViewerExceptHostHeader` <br> - Chạy thử trọn vẹn quy trình thực tế: Lễ tân mở bàn `T01` -> Khách quét QR gọi món -> Bếp bấm Xong và thử Từ chối món -> Kho tạo phiếu nhập nguyên liệu -> Lễ tân đóng hóa đơn -> Admin kiểm tra trang Thu chi và Nhật ký thao tác | 25/11/2026 | 25/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/opex-testing.html |
| 5 | **Đóng góp nội dung chương `5.3-Frontend-dev` cho Workshop nhóm:** <br> - Chụp lại các bước cấu hình S3, CloudFront OAC, Default root object và viết phần lưu ý triển khai cho mục **Triển khai Frontend** trong bài Workshop chung của nhóm | 26/11/2026 | 26/11/2026 | https://github.com/Akvlol/SecureTable-source-code/tree/main/FrontEnd |
| 6 | **Soạn kịch bản quay Demo ngày 28-29/11 & Cập nhật trang Báo cáo:** <br> - Chuẩn bị thứ tự trình bày và bộ dữ liệu thực đơn, nguyên liệu mẫu để trực tiếp quay **Demo sản phẩm SecureTable cho nhóm vào hai ngày 28-29/11/2026** <br> - Đưa Proposal, bộ Workshop từ `5.1` đến `5.10`, 3 bài Blog, 3 bài thu hoạch Event và Worklog lên trang GitHub Pages cá nhân | 27/11/2026 | 27/11/2026 | https://000026.awsfcaj.com/ <br> https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html |

### Kết quả đạt được trong tuần 11

* Đưa thành công giao diện **SecureTable** chạy qua HTTPS trên **Amazon CloudFront + Private S3 Bucket** có bảo vệ bằng OAC và AWS WAF.
* Kiểm chứng toàn bộ thao tác của khách gọi món QR và 4 nhóm nhân viên chạy ổn định từ giao diện xuống Cognito, API Gateway, 8 hàm Lambda và DynamoDB.
* Chuẩn bị đầy đủ kịch bản và dữ liệu cho buổi **quay Demo sản phẩm vào cuối tuần 28-29/11/2026**.
