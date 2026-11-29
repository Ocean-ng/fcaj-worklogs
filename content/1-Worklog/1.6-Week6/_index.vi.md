---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

* Phác thảo bố cục màn hình gọn gàng, dễ nhìn trên điện thoại khi khách quét mã QR tại bàn lẫn trên laptop/máy tính bảng của nhân viên.
* Dựng thử bản mẫu giao diện trên máy cá nhân và thống nhất với nhóm viết bản triển khai chính thức bằng **HTML, CSS, JavaScript thuần** để tải thẳng lên **Amazon S3 + CloudFront** mà không cần bước đóng gói phức tạp.
* Tìm hiểu cách khóa S3 Bucket riêng tư bằng **CloudFront Origin Access Control** và phạm vi gói **CloudFront Free Plan**.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Phác thảo Sitemap & Bố cục màn hình SecureTable:** <br> - Vẽ khung các trang dành cho khách quét QR bàn `/?table=T01` và 4 phân hệ nhân viên `Reception`, `Kitchen`, `Inventory`, `Admin` <br> - Chọn tông màu kem - nâu ấm `#efe4c8` và `#a34925`, ưu tiên cỡ chữ rõ và nút bấm lớn cho màn hình cảm ứng | 19/10/2026 | 19/10/2026 | https://000079.awsfcaj.com/ |
| 3 | **Thử nghiệm bản mẫu & Chốt cấu trúc trang tĩnh:** <br> - Dựng thử giao diện mẫu bằng `React + Vite` trên máy để căn chỉnh bố cục thực đơn <br> - Họp nhóm thống nhất viết bộ `FrontEnd/` triển khai trên AWS bằng **HTML, CSS, JS thuần không dùng thư viện ngoài** gồm `index.html`, `table.html`, `login.html`, `callback.html`, `reception.html`, `kitchen.html`, `inventory.html`, `finance.html` và `audit.html` để người đọc Workshop có thể upload trực tiếp lên S3 | 20/10/2026 | 20/10/2026 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/GettingStarted.SimpleDistribution.html |
| 4 | **Viết `style.css`, bộ biểu tượng `icons.svg` & trang gốc `index.html`:** <br> - Xây dựng file giao diện chung `style.css`, gom biểu tượng SVG vào `icons.svg`, `favicon.svg` <br> - Viết `index.html` tự kiểm tra đường dẫn: nếu có `?table=T01` thì chuyển sang `/table.html`, ngược lại chuyển về trang đăng nhập nhân viên `/login.html` | 21/10/2026 | 21/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html |
| 5 | **Tìm hiểu lưu trữ Frontend trên Private S3 + CloudFront OAC:** <br> - Đọc tài liệu AWS về cách phân phối web tĩnh mà **không bật S3 Static Website Hosting công khai**: giữ nguyên `ACLs disabled`, bật **Block all public access** và chỉ cấp quyền đọc cho CloudFront qua **Origin Access Control** | 22/10/2026 | 22/10/2026 | https://000094.awsfcaj.com/ <br> https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html |
| 6 | **Xem gói CloudFront Free Plan & Tách tệp cấu hình `config.js`:** <br> - Kiểm tra các tính năng nằm trong gói miễn phí của **CloudFront Free Plan** và AWS WAF đi kèm <br> - Tách riêng tệp `config.js` chứa `cognitoDomain`, `clientId`, `userPoolId` và khóa bằng `Object.freeze` để khi triển khai trên S3 chỉ cần sửa một tệp cấu hình duy nhất | 23/10/2026 | 23/10/2026 | https://000026.awsfcaj.com/ |

### Kết quả đạt được trong tuần 6

* Chốt xong bộ khung Frontend tĩnh bằng `HTML, CSS, JS` nhẹ, dễ đọc và sẵn sàng đưa thẳng lên S3 + CloudFront.
* Tách rõ luồng vào trang từ mã QR bàn sang `table.html` và luồng nhân viên về `login.html`.
* Hiểu rõ cách khóa S3 Origin bằng **CloudFront OAC** và cách quản lý thông số Cognito an toàn trong `config.js`.
