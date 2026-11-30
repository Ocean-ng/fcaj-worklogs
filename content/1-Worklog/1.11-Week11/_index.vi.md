---
title: "Worklog Tuần 11"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

* Phối hợp với nhóm cải tiến Frontend thành gói tĩnh gọn nhẹ chạy trên Private S3 + CloudFront OAC tại `https://d2ywqygwcyo1r7.cloudfront.net/`.
* Test E2E toàn luồng live, đọc kiểm tra `2-Proposal` và `5-Workshop` của nhóm rồi tích hợp lên trang báo cáo cá nhân.
* Test chắc lại hệ thống, quay, edit video Demo lọc tiếng ồn thêm nhạc nền, lập kênh YouTube đăng Demo và cập nhật đủ 6 bài Blog ngày `29/11`.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Trao đổi cùng nhóm sau commit Cognito `8dace72` trên repo chung <br> - Phối hợp với nhóm cải tiến Frontend từ nền đã xây dựng sang gói tĩnh `FrontEnd/` HTML/CSS/JS thuần khớp trực tiếp 8 hàm Lambda để tải thẳng lên S3 | 23/11/2026 | 23/11/2026 | [Commit 8dace72 - Cognito Update](https://github.com/deniedp4kg/Restaurant_Management_AWS/commit/8dace72) <br> [AWS Docs - S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) <br> [AWS Docs - Cognito Authorize](https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html) |
| 3 | - Kiểm tra S3 riêng tư bật Block all public access, CloudFront OAC, AWS WAF gói Free Plan và `Default root object: index.html` <br> - Kiểm tra trang live `https://d2ywqygwcyo1r7.cloudfront.net/`, cập nhật `config.js`, chạy Invalidation và test đăng nhập PKCE qua `/callback.html` | 24/11/2026 | 24/11/2026 | [SecureTable Live](https://d2ywqygwcyo1r7.cloudfront.net/) <br> [AWS Docs - S3 with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> [AWS Docs - CloudFront Invalidation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html) <br> [AWS Docs - WAF with CloudFront](https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-features.html) |
| 4 | - Kiểm tra behavior `/v1/*` chuyển về `SecureTable-API` với `CachingDisabled` và `AllViewerExceptHostHeader` <br> - Test E2E đủ luồng QR `/?table=T01`, Lễ tân, Bếp, Kho, Thu chi, Audit Logs và kiểm tra `/aws/lambda/SecureTable-*` trên CloudWatch Logs | 25/11/2026 | 25/11/2026 | [SecureTable Live](https://d2ywqygwcyo1r7.cloudfront.net/) <br> [000085 - CloudWatch Logs](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-1-cloudwatch-log/) <br> [AWS Docs - CloudTrail Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| 5 | - Đọc và kiểm tra lại toàn bộ **2 - Proposal** và **5 - Workshop** của nhóm để tránh sai sót, nhầm lẫn với hệ thống chạy thật <br> - Tích hợp Proposal và Workshop lên repo báo cáo Hugo cá nhân, kiểm tra ảnh, sơ đồ và link song ngữ VI/EN | 26/11/2026 | 26/11/2026 | [000094 - Configure CloudFront](https://000094.awsfcaj.com/1.3-c%E1%BA%A5u-h%C3%ACnh-amazon-cloudfront/) <br> [000001 - Free vs Paid Plan](https://000001.awsfcaj.com/2-so-s%C3%A1nh-chi-ti%E1%BA%BFt-free-plan-vs-paid-plan/) <br> [GitHub - Ocean-ng/fcaj-worklogs](https://github.com/Ocean-ng/fcaj-worklogs) |
| 6 | - Rà soát bản `FrontEnd/` cải tiến cùng `Lambda/` của nhóm gồm placeholder `config.js`, PKCE `auth.js` và `textContent` trong `ui.js` <br> - Soạn gửi duyệt 3 bài Blog 4, 5, 6 lên AWS Study Group VN, cập nhật 3 bài Event và viết kịch bản quay Demo | 27/11/2026 | 27/11/2026 | [Team Repo - FrontEnd](https://github.com/deniedp4kg/Restaurant_Management_AWS/tree/main/FrontEnd) <br> [FrontEnd/auth.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/main/FrontEnd/auth.js) <br> [FrontEnd/ui.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/main/FrontEnd/ui.js) <br> [AWS Blog - CloudFront Origin Security](https://aws.amazon.com/blogs/security/how-to-enhance-amazon-cloudfront-origin-security-with-aws-waf-and-aws-secrets-manager/) |
| 7 | - Diễn tập kịch bản Demo cùng nhóm trên `https://d2ywqygwcyo1r7.cloudfront.net/` <br> - Kiểm tra kỹ các tình huống Bếp báo hết món, Lễ tân đóng hóa đơn chưa thu và dữ liệu mẫu trước buổi quay | 28/11/2026 | 28/11/2026 | [SecureTable Live](https://d2ywqygwcyo1r7.cloudfront.net/) <br> [FrontEnd/table.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/main/FrontEnd/table.js) <br> [FrontEnd/reception.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/main/FrontEnd/reception.js) |
| CN | - Test lại toàn bộ hệ thống live rồi quay **Demo sản phẩm SecureTable**, edit video **lọc tiếng ồn, thêm nhạc nền**, lập tài khoản YouTube và đăng tải video Demo lên YouTube <br> - Ghi nhận **3 bài Blog 4, 5, 6 được duyệt ngày `29/11`**, cập nhật đủ 6 Blog, Tự đánh giá, Feedback và rà soát theo rules FCAJ | 29/11/2026 | 29/11/2026 | [YouTube - Demo SecureTable](https://youtu.be/akbeSvHdy8U) <br> [SecureTable Live](https://d2ywqygwcyo1r7.cloudfront.net/) <br> [Blog 4 - CloudFront Security](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351199092311716) <br> [Blog 5 - EventBridge Scheduler](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351200155644943) <br> [Blog 6 - Bedrock Guardrails](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351201175644841) <br> [Live Report - GitHub Pages](https://ocean-ng.github.io/fcaj-worklogs/vi/) |

### Kết quả đạt được tuần 11

* Hệ thống chạy ổn định qua HTTPS tại `https://d2ywqygwcyo1r7.cloudfront.net/` sau Private S3 + CloudFront OAC + AWS WAF.
* Đọc kiểm tra và tích hợp xong Proposal, Workshop cùng hoàn tất quay, edit lọc ồn thêm nhạc và đăng video Demo lên YouTube ngày `29/11`.
* Cập nhật đủ 6 bài Blog đã duyệt trên AWS Study Group VN và hoàn thiện các mục cá nhân đúng rules FCAJ.
