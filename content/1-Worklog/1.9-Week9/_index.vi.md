---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Xây dựng lớp gọi API `apiClient.js` kèm dữ liệu mẫu `mockData.js`, đồng bộ sát với đặc tả Backend `backend_folder/securetable-api.md` mà thành viên phụ trách Backend vừa cập nhật lên repo nhóm vào ngày `11/11/2026`.
* Kiểm tra chống XSS phía giao diện, đóng gói thử bản dựng tĩnh `frontend/dist/index.html` và tìm hiểu luồng lập lịch báo cáo, sao lưu dữ liệu tự động bằng **EventBridge Scheduler, SNS và DynamoDB Export**.
* Tham dự sự kiện **AWS Cloud Mastery** tại văn phòng AWS Việt Nam sáng Thứ Bảy `14/11/2026`.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Viết lớp gọi API `apiClient.js` & Bộ dữ liệu mẫu `mockData.js`:** <br> - Viết các hàm gọi REST API có đính kèm token xác thực, khóa chống gửi trùng `Idempotency-Key` và xử lý mã phản hồi `401`, `403`, `409 Conflict` <br> - Tạo bộ dữ liệu mẫu thực đơn, bàn ăn, phiếu kho trong `mockData.js` để kiểm thử toàn bộ giao diện ngay cả khi API Backend đang hoàn thiện | 09/11/2026 | 09/11/2026 | [frontend/src/services/apiClient.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/apiClient.js) <br> [AWS Docs - API Gateway Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| 3 | **Rà soát chống XSS, Phân quyền vai trò & Cấu hình `.env`:** <br> - Kiểm tra lại toàn bộ cách hiển thị dữ liệu động từ API trên các màn hình nhân viên, tránh chèn HTML thô gây lỗi DOM-based XSS <br> - Ghi hướng dẫn cấu hình biến môi trường `VITE_*` và các lệnh chạy thử, deploy S3 + CloudFront trong `frontend/README.md` | 10/11/2026 | 10/11/2026 | [frontend/README.md](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/README.md) <br> [OWASP - DOM Based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) <br> [AWS Docs - IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| 4 | **Đồng bộ `apiClient.js` theo đặc tả `securetable-api.md` mới cập nhật:** <br> - Đọc bản đặc tả API `backend_folder/securetable-api.md` và sơ đồ kiến trúc do bạn phụ trách Backend đẩy lên repo nhóm ngày `11/11/2026` <br> - Đối chiếu lại ma trận quyền và đường dẫn `/v1/tables`, `/v1/bills`, `/v1/kitchen/queue`, `/v1/ingredients`, `/v1/inventory/*`, `/v1/finance/*`, `/v1/audit-logs` trong `apiClient.js` và `cognitoAuth.js` | 11/11/2026 | 11/11/2026 | [GitHub Commit 2025fee - securetable-api.md](https://github.com/deniedp4kg/Restaurant_Management_AWS/commit/2025fee) <br> [frontend/src/services/apiClient.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/apiClient.js) <br> [AWS Docs - API Gateway Lambda Proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| 5 | **Tìm hiểu luồng Báo cáo định kỳ & Sao lưu tự động của nhóm:** <br> - Đọc tài liệu **Amazon EventBridge Scheduler**, **Amazon SNS** và **DynamoDB Export to S3** để nắm rõ quy trình tự động gửi email báo cáo doanh thu và sao lưu bảng DynamoDB hằng tuần trong kiến trúc **SecureTable** | 12/11/2026 | 12/11/2026 | [000059 - 4. Create Amazon SNS Topic](https://000059.awsfcaj.com/4-createsnstopic/) <br> [AWS Docs - EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) <br> [AWS Docs - DynamoDB Data Export to S3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html) |
| 6 | **Đóng gói thử `frontend/dist/` & Kiểm thử hiển thị song ngữ:** <br> - Chạy đóng gói bản dựng tĩnh `frontend/dist/index.html` kèm thư mục hình ảnh món ăn, chạy thử cục bộ bằng `python -m http.server 8080` để kiểm tra tốc độ tải, nút chuyển ngôn ngữ VI / EN và bố cục di động | 13/11/2026 | 13/11/2026 | [frontend/README.md](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/README.md) <br> [frontend/src/i18n.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/i18n.js) |
| 7 | **Tham dự sự kiện AWS Cloud Mastery tại Bitexco:** <br> - Sáng Thứ Bảy từ `08:30 - 12:00` lên tầng 26 Bitexco tham dự *AWS Cloud Mastery*, ghi chép các lưu ý của anh chị Mentor về giới hạn quyền IAM, đồng bộ kiến trúc với mã nguồn thật và trình bày báo cáo | 14/11/2026 | 14/11/2026 | [Event 3 - Bài tổng kết trên AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2340764136688545/) <br> [AWS Docs - IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |

### Kết quả đạt được trong tuần 9

* Hoàn chỉnh lớp gọi API `apiClient.js`, đồng bộ đường dẫn và ma trận phân quyền theo đặc tả `securetable-api.md` ngày `11/11/2026` của nhóm.
* Đóng gói và chạy thử thành công bản dựng tĩnh `frontend/dist/` sẵn sàng đưa lên kho GitHub nhóm ở tuần 10.
* Tiếp thu thêm nhiều kinh nghiệm thực tế từ buổi **AWS Cloud Mastery** về bảo mật IAM và rà soát kiến trúc dự án.
