---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

* Phác thảo bố cục giao diện (Wireframe) tối giản, ưu tiên hiển thị rõ ràng trên điện thoại (cho khách quét mã QR tại bàn) và máy tính bảng/laptop (cho nhân viên).
* Thử nghiệm bản mẫu giao diện cục bộ và thống nhất cùng nhóm chuẩn hóa bộ mã nguồn **Frontend tĩnh thuần (`HTML, CSS, JavaScript`)** để triển khai trực tiếp lên **Amazon S3 + CloudFront** không phụ thuộc bước build phức tạp khi người học làm theo Workshop.
* Nghiên cứu mô hình bảo vệ S3 Bucket riêng tư bằng **CloudFront Origin Access Control (OAC)** và gói **CloudFront Free Plan**.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Thiết kế Sitemap & Wireframe giao diện SecureTable:** <br> - Phác thảo luồng màn hình cho khách quét QR bàn (`/?table=T01`) và 4 phân hệ nhân viên (`Reception`, `Kitchen`, `Inventory`, `Admin`) <br> - Chọn bảng màu ấm (`#efe4c8` / `#a34925`), chữ to rõ để dễ thao tác nhanh trong môi trường quán ăn | 19/10/2026 | 19/10/2026 | https://000079.awsfcaj.com/ |
| 3 | **Thử nghiệm Prototype UI & Chuẩn hóa cấu trúc trang tĩnh:** <br> - Dựng thử nghiệm bố cục giao diện cục bộ (có thử qua bản mẫu `React + Vite` để căn chỉnh bố cục song ngữ và thẻ món ăn) <br> - Họp cùng nhóm thống nhất tổ chức bản triển khai AWS (`FrontEnd/`) bằng **HTML/CSS/JS thuần không phụ thuộc thư viện ngoài** (`index.html`, `table.html`, `login.html`, `callback.html`, `reception.html`, `kitchen.html`, `inventory.html`, `finance.html`, `audit.html`) để ai làm theo bài Workshop cũng có thể upload thẳng lên S3 | 20/10/2026 | 20/10/2026 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/GettingStarted.SimpleDistribution.html |
| 4 | **Xây dựng bộ CSS dùng chung (`style.css`), Icon SVG (`icons.svg`) & `index.html`:** <br> - Thiết kế hệ thống stylesheet dùng chung (`style.css`), bộ biểu tượng nhẹ (`icons.svg`, `favicon.svg`) và trang điều hướng gốc `index.html` (có tham số `?table=T01` thì chuyển vào `/table.html`, không có mã bàn thì chuyển về `/login.html`) | 21/10/2026 | 21/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html |
| 5 | **Nghiên cứu lưu trữ Frontend trên Private S3 + CloudFront (OAC):** <br> - Nghiên cứu cách lưu trữ web tĩnh mà **không bật S3 Static Website Hosting công khai**: giữ nguyên `ACLs disabled` cùng **Block all public access** và chỉ cho phép CloudFront đọc object qua **Origin Access Control (Sign requests)** | 22/10/2026 | 22/10/2026 | https://000094.awsfcaj.com/ <br> https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html |
| 6 | **Tìm hiểu CloudFront Free Plan & Thiết kế tệp cấu hình `config.js`:** <br> - Tìm hiểu phạm vi miễn phí của **CloudFront Free Plan** (kèm AWS WAF) <br> - Thiết kế tệp cấu hình tách rời `config.js` (`cognitoDomain`, `clientId`, `userPoolId`) đóng băng bằng `Object.freeze` để dễ dàng cập nhật thông số Cognito trên S3 mà không phải sửa mã nghiệp vụ | 23/10/2026 | 23/10/2026 | https://000026.awsfcaj.com/ |

### Kết quả đạt được trong tuần 6

* Chốt kiến trúc Frontend gọn nhẹ, trực quan, vừa có bản mẫu thử nghiệm cục bộ vừa chuẩn hóa bộ trang tĩnh `HTML/CSS/JS` phục vụ triển khai thực tế và hướng dẫn Workshop nhóm.
* Thiết kế rõ ràng cơ chế điều hướng từ mã QR bàn (`index.html?table=T01` -> `table.html`) tách biệt với luồng nhân viên (`login.html`).
* Nắm vững cách kết hợp **Private S3 Bucket + CloudFront OAC** và tệp cấu hình `config.js` không chứa khóa bí mật.
