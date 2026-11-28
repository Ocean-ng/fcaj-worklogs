---
title: "Worklog Tuần 11"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

* Triển khai bộ tệp giao diện tĩnh `FrontEnd/` của **SecureTable** lên **Amazon S3 Bucket riêng tư** và phân phối qua **Amazon CloudFront** (bật **Origin Access Control - OAC**, **AWS WAF** trong gói CloudFront Free Plan và định tuyến `/v1/*` về API Gateway) tại Region `ap-southeast-1`.
* Cập nhật thông số Cognito thật vào `config.js` và phối hợp cùng toàn nhóm chạy kiểm thử tích hợp End-to-End (E2E) xuyên suốt toàn hệ thống.
* Xây dựng kịch bản chi tiết cho buổi **quay Demo sản phẩm của nhóm (diễn ra vào cuối tuần 28–29/11/2026)** và cập nhật đầy đủ trang báo cáo cá nhân trên GitHub Pages.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Tạo Private S3 Bucket & Upload mã nguồn `FrontEnd/`:** <br> - Tạo S3 Bucket tại Region `ap-southeast-1` (giữ nguyên `ACLs disabled` và bật **Block all public access**, không bật Static Website Hosting công khai) <br> - Upload các tệp tĩnh của `FrontEnd/` lên bucket với `index.html` đặt tại thư mục gốc | 23/11/2026 | 23/11/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html |
| 3 | **Cấu hình CloudFront (OAC, AWS WAF) & Kết nối Cognito `config.js`:** <br> - Tạo CloudFront Distribution theo **CloudFront Free Plan**, bật **AWS WAF**, kết nối S3 Origin bằng **Origin Access Control (Sign requests)** và đặt `Default root object: index.html` <br> - Điền `cognitoDomain`, `clientId`, `userPoolId` thực tế vào `config.js`, upload đè lên S3 (kèm CloudFront Invalidation `/config.js`) và kiểm tra luồng đăng nhập `/login.html` -> `/callback.html` | 24/11/2026 | 24/11/2026 | https://000094.awsfcaj.com/ <br> https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html |
| 4 | **Kiểm thử tích hợp toàn luồng (E2E) cùng các thành viên trong nhóm:** <br> - Cùng nhóm kiểm tra behavior `/v1/*` trên CloudFront nối sang API Gateway (`Origin path: /dev`, `CachingDisabled`, `AllViewerExceptHostHeader`) <br> - Test trọn vẹn luồng nghiệp vụ: Reception mở bàn `T01` & mở bill -> Guest quét QR gọi món -> Kitchen bấm Xong / Từ chối món -> Inventory tạo phiếu nhập kho -> Reception chốt hóa đơn -> Admin đối chiếu Finance & Audit Dashboard | 25/11/2026 | 25/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/opex-testing.html |
| 5 | **Đóng góp tài liệu `5.3-Frontend-dev` cho bộ Workshop nhóm:** <br> - Chụp ảnh màn hình cấu hình S3, CloudFront OAC, Default root object và biên soạn các lưu ý kỹ thuật cho chương **Triển khai Frontend (`5.3-Frontend-dev`)** trong bộ tài liệu Workshop chung của nhóm | 26/11/2026 | 26/11/2026 | https://github.com/Akvlol/SecureTable-source-code/tree/main/FrontEnd |
| 6 | **Lên kịch bản quay Demo sản phẩm (28–29/11) & Cập nhật trang Báo cáo:** <br> - Soạn kịch bản phân cảnh chi tiết và dữ liệu mẫu thực đơn/nguyên liệu để mình trực tiếp thực hiện **buổi Demo và quay video minh chứng sản phẩm SecureTable cho nhóm vào ngày 28–29/11/2026** <br> - Đồng bộ Proposal, bộ tài liệu Workshop (`5.1` - `5.10`), Blogs, Events và Worklog lên trang báo cáo GitHub Pages cá nhân | 27/11/2026 | 27/11/2026 | https://000026.awsfcaj.com/ <br> https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html |

### Kết quả đạt được trong tuần 11

* Triển khai thành công giao diện **SecureTable** chạy thực tế qua HTTPS trên **Amazon CloudFront + Private S3 Bucket (OAC)** kết hợp **AWS WAF**.
* Xác nhận toàn bộ luồng Guest gọi món QR và 4 vai trò nhân viên hoạt động trơn tru từ giao diện CloudFront xuống Cognito, API Gateway, 8 hàm Lambda và DynamoDB.
* Sẵn sàng kịch bản và dữ liệu cho buổi **Demo & quay video minh chứng sản phẩm vào ngày 28–29/11/2026**.
