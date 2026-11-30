---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Viết lớp gọi API `apiClient.js`, dữ liệu mẫu `mockData.js` và đồng bộ theo `securetable-api.md` ngày `11/11`.
* Rà soát chống XSS, build thử bản tĩnh `frontend/dist/` và tìm hiểu luồng EventBridge Scheduler, SNS, DynamoDB Export.
* Tham dự sự kiện **AWS Cloud Mastery** tại Bitexco sáng Thứ Bảy `14/11/2026`.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Viết `apiClient.js` đính kèm token, `Idempotency-Key` và xử lý các mã `401`, `403`, `409 Conflict` <br> - Tạo `mockData.js` chứa thực đơn, bàn và phiếu kho mẫu để test giao diện lúc Backend đang hoàn thiện | 09/11/2026 | 09/11/2026 | [apiClient.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/apiClient.js) <br> [AWS Docs - API Gateway Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| 3 | - Rà soát lại cách hiển thị dữ liệu từ API trên các trang nhân viên để tránh lỗi DOM-based XSS <br> - Viết hướng dẫn biến `VITE_*` và cách deploy lên S3 + CloudFront trong `frontend/README.md` | 10/11/2026 | 10/11/2026 | [frontend/README.md](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/README.md) <br> [OWASP - DOM XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) |
| 4 | - Đọc `backend_folder/securetable-api.md` bạn Backend mới cập nhật lên repo nhóm ngày `11/11` <br> - Đối chiếu lại đường dẫn `/v1/tables`, `/v1/bills`, `/v1/kitchen/queue`, `/v1/inventory/*`, `/v1/finance/*`, `/v1/audit-logs` trong `apiClient.js` | 11/11/2026 | 11/11/2026 | [Commit 2025fee - securetable-api.md](https://github.com/deniedp4kg/Restaurant_Management_AWS/commit/2025fee) <br> [apiClient.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/apiClient.js) <br> [AWS Docs - Lambda Proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| 5 | - Đọc tài liệu Amazon EventBridge Scheduler, Amazon SNS và DynamoDB Export to S3 <br> - Nắm rõ luồng gửi email báo cáo doanh thu định kỳ và sao lưu bảng DynamoDB hằng tuần của nhóm | 12/11/2026 | 12/11/2026 | [000059 - Amazon SNS](https://000059.awsfcaj.com/4-createsnstopic/) <br> [AWS Docs - EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) <br> [AWS Docs - DynamoDB Export S3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html) |
| 6 | - Build thử `frontend/dist/index.html` kèm ảnh món ăn và chạy test cục bộ bằng `python -m http.server 8080` <br> - Kiểm tra tốc độ tải, nút chuyển ngôn ngữ VI/EN và hiển thị trên màn hình điện thoại | 13/11/2026 | 13/11/2026 | [frontend/README.md](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/README.md) <br> [i18n.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/i18n.js) |
| 7 | - Sáng `08:30 - 12:00` tham dự **AWS Cloud Mastery** tại tầng 26 Bitexco <br> - Ghi chép góp ý của Mentor về phân quyền IAM, khớp kiến trúc với code thật và trình bày báo cáo | 14/11/2026 | 14/11/2026 | [Event 3 - AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2340764136688545/) <br> [AWS Docs - IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |

### Kết quả đạt được tuần 9

* Hoàn thiện `apiClient.js` và đối chiếu khớp với đặc tả `securetable-api.md` ngày `11/11`.
* Build và test cục bộ thành công bản tĩnh `frontend/dist/` sẵn sàng nộp lên GitHub tuần 10.
* Tiếp thu nhiều lưu ý thực tế về IAM và trình bày báo cáo từ sự kiện **AWS Cloud Mastery**.
