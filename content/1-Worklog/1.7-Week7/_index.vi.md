---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

* Phác thảo bố cục màn hình và sơ đồ luồng chuyển trang cho khách quét mã QR tại bàn cùng 4 phân hệ nhân viên trước khi bắt tay vào lập trình trong tháng 11.
* Nghiên cứu chuẩn xác thực **Amazon Cognito OAuth 2.0 Authorization Code + PKCE**, nguyên tắc phòng chống **DOM-based XSS** và tiêu chuẩn điều hướng **WAI-ARIA**.
* Đọc kỹ tài liệu cấu hình **Private S3 + CloudFront OAC**, gói **CloudFront Free Plan + AWS WAF**, cơ chế định tuyến `/v1/*` không cache và chốt đặc tả REST API với các thành viên làm Backend.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Phác thảo Sitemap & Khung bố cục màn hình Guest - Staff:** <br> - Vẽ phác thảo bố cục các trang từ đường dẫn QR `/?table=T01` sang trang gọi món khách hàng và từ `/` sang trang đăng nhập cho 4 nhóm `Reception`, `Kitchen`, `Inventory`, `Admin` <br> - Thống nhất tông màu kem ấm `#efe4c8` kết hợp nâu đất `#a34925`, cỡ chữ rõ và nút thao tác lớn dễ bấm trên điện thoại di động | 26/10/2026 | 26/10/2026 | [000079 - 2. Front-end Deployment](https://000079.awsfcaj.com/2-front-end-deployment/) <br> [WAI-ARIA - Tabs Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) |
| 3 | **Nghiên cứu Amazon Cognito OAuth 2.0 Authorization Code + PKCE:** <br> - Đọc đặc tả RFC 7636 về PKCE `S256` cùng tài liệu các endpoint `/oauth2/authorize`, `/oauth2/token`, `/logout` của Amazon Cognito cho Single-page application không dùng Client Secret <br> - Lên thiết kế luồng xác thực: sinh `code_verifier` ngẫu nhiên, xóa ngay tham số `?code=` bằng `history.replaceState`, chỉ giữ ID Token trong `sessionStorage` theo tab và tách riêng tệp `config.js` | 27/10/2026 | 27/10/2026 | [IETF RFC 7636 - PKCE for OAuth Public Clients](https://datatracker.ietf.org/doc/html/rfc7636) <br> [AWS Docs - Cognito /oauth2/authorize Endpoint](https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html) <br> [AWS Docs - Cognito /oauth2/token Endpoint](https://docs.aws.amazon.com/cognito/latest/developerguide/token-endpoint.html) <br> [AWS Docs - Cognito /logout Endpoint](https://docs.aws.amazon.com/cognito/latest/developerguide/logout-endpoint.html) |
| 4 | **Nghiên cứu chống DOM-based XSS & Tiết kiệm lượt gọi API phía trình duyệt:** <br> - Đọc tài liệu OWASP về phòng chống **DOM-based XSS**, thống nhất quy ước hiển thị toàn bộ dữ liệu từ API qua `Node.textContent` và `createTextNode`, không dùng `innerHTML` <br> - Tìm hiểu Page Visibility API với sự kiện `visibilitychange` để chuẩn bị cơ chế tự tạm dừng làm mới dữ liệu khi nhân viên ẩn tab trình duyệt | 28/10/2026 | 28/10/2026 | [OWASP - DOM Based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) <br> [MDN - Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent) <br> [MDN - Document visibilitychange Event](https://developer.mozilla.org/en-US/docs/Web/API/Document/visibilitychange_event) <br> [MDN - History.replaceState](https://developer.mozilla.org/en-US/docs/Web/API/History/replaceState) |
| 5 | **Nghiên cứu Private S3 + CloudFront OAC, WAF & Behavior `/v1/*`:** <br> - Đọc chi tiết cách giữ S3 riêng tư bằng Block Public Access, `ACLs disabled`, cấp quyền cho CloudFront qua OAC chế độ Sign requests và đặt `Default root object` là `index.html` <br> - Kiểm tra quyền lợi gói **CloudFront Free Plan + AWS WAF** và cấu hình Cache policy `CachingDisabled` kèm Origin request policy `AllViewerExceptHostHeader` cho đường dẫn `/v1/*` gọi cùng domain về API Gateway | 29/10/2026 | 29/10/2026 | [AWS Docs - Restrict Access to S3 with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> [AWS Docs - CloudFront Default Root Object](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DefaultRootObject.html) <br> [AWS Docs - CloudFront Managed Cache Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html) <br> [AWS Docs - WAF with CloudFront](https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-features.html) |
| 6 | **Họp nhóm thống nhất đặc tả REST API `/v1/*` trước khi lập trình:** <br> - Cùng các bạn làm Backend chốt danh sách endpoint `/v1/guest/sessions`, `/v1/guest/menu`, `/v1/guest/orders` và nhóm `/v1/staff/*` cho Lễ tân, Bếp, Kho, Thu chi và Audit Logs <br> - Thống nhất quy ước header `Idempotency-Key` chống gửi trùng đơn và các mã phản hồi `401`, `403`, `409 Conflict`, `429` để bắt đầu viết code Frontend từ đầu tháng 11 | 30/10/2026 | 30/10/2026 | [AWS Docs - Cognito Using the ID Token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) <br> [AWS Docs - CloudFront Origin Request Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-origin-request-policies.html) <br> [AWS Docs - DynamoDB Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |

### Kết quả đạt được trong tuần 7

* Hoàn tất bản phác thảo giao diện và bảng màu cho cả trang gọi món khách hàng lẫn 4 bộ phận nhân viên.
* Nắm vững thiết kế kỹ thuật cho **Amazon Cognito OAuth 2.0 + PKCE**, quy ước chống **DOM-based XSS** bằng `textContent`, cùng cấu trúc **Private S3 + CloudFront OAC + `/v1/*`**.
* Chốt xong bộ đặc tả REST API và mã lỗi với nhóm Backend để sẵn sàng bước vào giai đoạn viết mã nguồn Frontend trong tháng 11.
