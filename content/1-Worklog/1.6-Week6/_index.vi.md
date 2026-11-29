---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

* Phác thảo bố cục màn hình dễ thao tác trên điện thoại của khách quét mã QR tại bàn lẫn trên màn hình làm việc của 4 bộ phận nhân viên.
* Dựng thử bản mẫu giao diện trên máy cá nhân và chốt với nhóm viết bộ `FrontEnd/` chính thức bằng **HTML, CSS, JavaScript thuần không phụ thuộc thư viện ngoài** để tải trực tiếp lên Amazon S3 + CloudFront.
* Xây dựng bộ giao diện nền `style.css`, `icons.svg`, `favicon.svg`, trang điều hướng `index.html` có đọc tham số URL `?table=T01` và tệp cấu hình `config.js`, đồng thời nắm cách khóa S3 riêng tư bằng **CloudFront Origin Access Control**.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Phác thảo Sitemap & Bố cục màn hình Guest - Staff:** <br> - Vẽ sơ đồ luồng màn hình từ đường dẫn mã QR tại bàn `/?table=T01` sang trang gọi món khách hàng và từ `/` sang trang đăng nhập cho 4 nhóm `Reception`, `Kitchen`, `Inventory`, `Admin` <br> - Chọn bảng màu nền kem ấm `#efe4c8` kết hợp nâu đất `#a34925`, cỡ chữ rõ và vùng chạm nút lớn cho điện thoại di động | 19/10/2026 | 19/10/2026 | [000079 - 2. Front-end Deployment](https://000079.awsfcaj.com/2-front-end-deployment/) <br> [WAI-ARIA - Tabs Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) <br> [SecureTable - FrontEnd Directory](https://github.com/Akvlol/SecureTable-source-code/tree/main/FrontEnd) |
| 3 | **Thử nghiệm bản mẫu cục bộ & Chốt cấu trúc 24 tệp tĩnh:** <br> - Dựng nhanh giao diện nháp bằng `React + Vite` trên máy cá nhân để căn thử bố cục thẻ món ăn và sơ đồ bàn <br> - Họp nhóm thống nhất chuyển bộ `FrontEnd/` chính thức sang **HTML, CSS, JS thuần gồm 24 tệp tách bạch theo từng vai trò** để bất kỳ người đọc nào làm theo bài Workshop cũng tải thẳng lên S3 được ngay mà không cần cài Node.js hay chạy lệnh build | 20/10/2026 | 20/10/2026 | [000094 - 1.1 Create S3 Bucket](https://000094.awsfcaj.com/1.1-t%E1%BA%A1o-nh%C3%B3m-s3/) <br> [000094 - 1.2 Upload index.html](https://000094.awsfcaj.com/1.2-t%E1%BA%A3i-l%C3%AAn-t%E1%BB%87p-index.html/) <br> [AWS Docs - Serverless Web Applications](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html) |
| 4 | **Viết `style.css`, `icons.svg`, `favicon.svg` & Trang điều hướng `index.html`:** <br> - Viết bộ biến giao diện, lưới hiển thị đáp ứng nhiều kích cỡ màn hình trong `style.css` và gom toàn bộ biểu tượng dùng chung vào sprite `icons.svg` <br> - Viết `index.html` đọc query parameter bằng `URLSearchParams(location.search)`: nếu có tham số `?table=T01` thì chuyển hướng bằng `location.replace` sang `/table.html?table=T01`, nếu không có thì đưa về `/login.html` | 21/10/2026 | 21/10/2026 | [FrontEnd/index.html#L14-L19](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/index.html#L14-L19) <br> [FrontEnd/style.css](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/style.css) <br> [FrontEnd/icons.svg](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/icons.svg) <br> [AWS Docs - CloudFront Default Root Object](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DefaultRootObject.html) |
| 5 | **Thực hành lưu trữ Private S3 kết hợp CloudFront OAC:** <br> - Làm bài lab kết nối CloudFront với S3 Origin, giữ nguyên `Object Ownership: ACLs disabled` và bật **Block all public access** thay vì mở S3 Static Website Hosting công khai <br> - Kiểm tra Bucket Policy chỉ cho phép dịch vụ CloudFront đọc tệp qua **Origin Access Control** chế độ Sign requests | 22/10/2026 | 22/10/2026 | [000094 - 1.3 Configure CloudFront](https://000094.awsfcaj.com/1.3-c%E1%BA%A5u-h%C3%ACnh-amazon-cloudfront/) <br> [000094 - 1.4 Clean Up Resources](https://000094.awsfcaj.com/1.4-d%E1%BB%8Dn-d%E1%BA%B9p-t%C3%A0i-nguy%C3%AAn/) <br> [AWS Docs - Restrict Access to S3 with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> [AWS Docs - S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| 6 | **Tìm hiểu CloudFront Free Plan + AWS WAF & Tách tệp `config.js`:** <br> - Xem phạm vi quyền lợi của gói **CloudFront Free Plan** có tích hợp sẵn bảo vệ cơ bản của **AWS WAF** trên phân phối CloudFront <br> - Tách riêng các thông số `cognitoDomain`, `clientId`, `userPoolId` vào `config.js` và khóa bất biến bằng `Object.freeze` để các tệp logic không chứa cứng mã tài khoản AWS | 23/10/2026 | 23/10/2026 | [FrontEnd/config.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/config.js) <br> [000026 - 3.1 Web ACLs with Managed Rules](https://000026.awsfcaj.com/3-useawswaf/3.1-createswebacl/) <br> [AWS Docs - WAF with CloudFront](https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-features.html) |

### Kết quả đạt được trong tuần 6

* Chốt cấu trúc `FrontEnd/` thuần HTML, CSS, JS gọn nhẹ, dễ kiểm tra từng dòng mã và tải trực tiếp lên S3 không cần bước đóng gói trung gian.
* Hoàn thành `style.css`, `icons.svg`, `config.js` và trang gốc `index.html` phân tách tự động đường dẫn mã QR `?table=T01` với đường dẫn nhân viên.
* Nắm rõ cách dựng **Private S3 + CloudFront OAC** và tận dụng **CloudFront Free Plan kèm AWS WAF** đúng với ngân sách của nhóm.
