---
title: "Blog 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

# Bảo vệ Origin phía sau Amazon CloudFront: Tránh lỗi "bật WAF ở biên nhưng để hở cửa sau"

* **Nơi đăng:** [Bài viết trên nhóm Facebook AWS Study Group VN](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351199092311716)
* **Tác giả:** Thúy Nga

---

Khi triển khai ứng dụng web trên AWS, nhiều hệ thống đặt **Amazon CloudFront** và **AWS WAF** ở phía trước để tối ưu tốc độ tải trang và lọc các request độc hại như SQL Injection, XSS hay HTTP Flood. Tuy nhiên, một lỗ hổng cấu hình rất dễ gặp là chỉ bật bảo vệ ở CloudFront nhưng lại để lộ đường dẫn trực tiếp vào Origin phía sau như S3 Bucket hoặc Application Load Balancer. Nếu kẻ tấn công tìm ra URL hoặc IP của Origin, họ có thể gửi request đi vòng qua CloudFront và bỏ qua hoàn toàn lớp tường lửa AWS WAF ở biên.

![Kiến trúc bảo vệ Origin phía sau Amazon CloudFront bằng AWS WAF và Secrets Manager](/images/3-BlogsPosted/blog4-cloudfront-waf-origin.png)

### 1. Với Origin là Amazon S3: Dùng Origin Access Control

Khi lưu giao diện web tĩnh trên S3, không nên bật chế độ Public Bucket. Thay vào đó, giữ nguyên 4 tùy chọn **S3 Block Public Access** và kết nối CloudFront với S3 qua **Origin Access Control**. CloudFront sẽ ký xác thực từng request gọi xuống S3 bằng giao thức SigV4, hỗ trợ cả bucket mã hóa bằng AWS KMS, còn S3 Bucket Policy chỉ cho phép duy nhất CloudFront Distribution của mình đọc dữ liệu qua điều kiện `AWS:SourceArn`.

### 2. Với Origin là ALB hoặc API: Kết hợp AWS WAF và `X-Origin-Verify` xoay vòng tự động

Với các Origin động như Application Load Balancer đặt ở Public Subnet, ta có thể khóa chặt luồng truy cập theo mô hình trên sơ đồ của AWS:

* **Lớp lọc ở biên:** Request của người dùng đi vào CloudFront và được kiểm tra bởi AWS WAF đầu tiên.
* **Đính kèm Custom Header bí mật:** Khi chuyển tiếp request hợp lệ về phía sau, CloudFront tự động chèn thêm header `X-Origin-Verify` chứa một chuỗi bí mật.
* **Xác thực tại Origin:** AWS WAF gắn trên ALB kiểm tra header `X-Origin-Verify`. Mọi request đi thẳng từ Internet vào ALB mà thiếu header này hoặc sai giá trị đều bị từ chối ngay. Ngoài ra có thể giới hạn thêm Security Group của ALB bằng CloudFront Managed Prefix List.
* **Xoay vòng khóa tự động:** Để tránh rủi ro lộ chuỗi bí mật tĩnh theo thời gian, AWS Secrets Manager kết hợp AWS Lambda sẽ tự động đổi giá trị mới định kỳ và cập nhật đồng bộ trên cả CloudFront lẫn WAF mà không gây gián đoạn truy cập.

### Checklist rà soát nhanh

* Kiểm tra xem có thể truy cập trực tiếp vào S3 URL hoặc ALB DNS name mà không đi qua CloudFront hay không.
* Ưu tiên dùng Origin Access Control thay cho cơ chế OAI cũ đối với S3 Origin.
* Với ALB Origin, kết hợp giới hạn Security Group theo Prefix List của CloudFront và xác thực header `X-Origin-Verify` xoay vòng qua Secrets Manager.
* Bật `Redirect HTTP to HTTPS` trên CloudFront để mã hóa toàn bộ dữ liệu trên đường truyền.

Bảo mật tầng biên chỉ thực sự hiệu quả khi Origin phía sau cũng được khóa chặt, đảm bảo mọi lưu lượng bắt buộc phải đi qua đúng cửa kiểm soát đã thiết kế.

### Tài liệu tham khảo

1. [How to enhance Amazon CloudFront origin security with AWS WAF and AWS Secrets Manager - AWS Security Blog](https://aws.amazon.com/blogs/security/how-to-enhance-amazon-cloudfront-origin-security-with-aws-waf-and-aws-secrets-manager/)
2. [Restricting access to an Amazon S3 origin - Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
3. [Restricting access to Application Load Balancers - Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html)
4. [AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html)

`#AWS` `#CloudSecurity` `#CloudFront` `#AWSWAF`

---

### Hình ảnh bài đăng trên AWS Study Group VN

![Bài đăng Blog 4 phần 1 trên AWS Study Group VN](/images/3-BlogsPosted/blog4-fb-post-1.jpg)

![Bài đăng Blog 4 phần 2 trên AWS Study Group VN](/images/3-BlogsPosted/blog4-fb-post-2.jpg)
