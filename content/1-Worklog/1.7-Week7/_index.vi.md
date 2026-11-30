---
title: "Worklog Tuần 7"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

* Phác thảo bố cục màn hình cho khách quét mã QR và 4 phân hệ nhân viên trước khi bắt đầu code tháng 11.
* Nghiên cứu Amazon Cognito OAuth 2.0 + PKCE, cách chống DOM-based XSS và cấu hình Private S3 + CloudFront OAC.
* Thống nhất danh sách REST API `/v1/*` và mã lỗi với các thành viên Backend.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Phác thảo luồng màn hình từ QR `/?table=T01` sang trang gọi món khách và từ `/` sang 4 phân hệ `Reception`, `Kitchen`, `Inventory`, `Admin` <br> - Chọn tông màu kem ấm `#efe4c8`, nâu đất `#a34925` và cỡ nút lớn dễ thao tác trên điện thoại | 26/10/2026 | 26/10/2026 | [000079 - Front-end Deployment](https://000079.awsfcaj.com/2-front-end-deployment/) <br> [WAI-ARIA - Tabs Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) |
| 3 | - Đọc chuẩn OAuth 2.0 + PKCE `S256` theo RFC 7636 cùng các endpoint `/oauth2/authorize`, `/oauth2/token`, `/logout` của Cognito cho SPA <br> - Chốt hướng giữ ID Token trong `sessionStorage`, xóa `?code=` bằng `history.replaceState` và tách riêng `config.js` | 27/10/2026 | 27/10/2026 | [RFC 7636 - PKCE](https://datatracker.ietf.org/doc/html/rfc7636) <br> [AWS Docs - Cognito Authorize](https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html) <br> [AWS Docs - Cognito Token](https://docs.aws.amazon.com/cognito/latest/developerguide/token-endpoint.html) <br> [AWS Docs - Cognito Logout](https://docs.aws.amazon.com/cognito/latest/developerguide/logout-endpoint.html) |
| 4 | - Đọc OWASP về chống DOM-based XSS, quy ước hiển thị dữ liệu từ API qua `Node.textContent` thay vì `innerHTML` <br> - Xem Page Visibility API `visibilitychange` để tạm dừng làm mới dữ liệu khi ẩn tab trình duyệt | 28/10/2026 | 28/10/2026 | [OWASP - DOM XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) <br> [MDN - Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent) <br> [MDN - visibilitychange](https://developer.mozilla.org/en-US/docs/Web/API/Document/visibilitychange_event) <br> [MDN - History.replaceState](https://developer.mozilla.org/en-US/docs/Web/API/History/replaceState) |
| 5 | - Đọc cách giữ S3 riêng tư bằng Block Public Access, cấp quyền qua CloudFront OAC và đặt `Default root object` là `index.html` <br> - Xem gói CloudFront Free Plan + AWS WAF và cấu hình `/v1/*` với `CachingDisabled` kèm `AllViewerExceptHostHeader` | 29/10/2026 | 29/10/2026 | [AWS Docs - S3 with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> [AWS Docs - Default Root Object](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DefaultRootObject.html) <br> [AWS Docs - Managed Cache Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html) <br> [AWS Docs - WAF with CloudFront](https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-features.html) |
| 6 | - Họp nhóm chốt các endpoint `/v1/guest/*`, `/v1/staff/*` cùng header `Idempotency-Key` chống gửi trùng đơn <br> - Thống nhất mã lỗi `401`, `403`, `409 Conflict`, `429` để bắt đầu lập trình Frontend vào đầu tháng 11 | 30/10/2026 | 30/10/2026 | [AWS Docs - Cognito ID Token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) <br> [AWS Docs - Origin Request Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-origin-request-policies.html) <br> [AWS Docs - DynamoDB Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |

### Kết quả đạt được tuần 7

* Hoàn tất phác thảo luồng màn hình và bảng màu cho trang khách và 4 phân hệ nhân viên.
* Nắm rõ luồng Cognito PKCE, quy ước chống DOM-based XSS và cấu trúc Private S3 + CloudFront OAC.
* Chốt xong đặc tả REST API và mã phản hồi với nhóm Backend trước khi bắt đầu code tháng 11.
