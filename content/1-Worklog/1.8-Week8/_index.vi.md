---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

* Bắt đầu code Frontend React + Vite trong `frontend/` hỗ trợ song ngữ Việt - Anh cho khách và nhân viên.
* Xây dựng cấu hình `awsConfig.js`, đăng nhập Cognito User Pool và các màn hình bàn, bếp, kho, tài chính.
* Làm thêm màn hình `SecurityDashboardPage.jsx` theo dõi Audit Logs và phân quyền RBAC.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Khởi tạo dự án React + Vite trong `frontend/` gồm `vite.config.js`, `styles.css`, `i18n.js` và bộ điều hướng `App.jsx` <br> - Dựng trang giới thiệu và thực đơn 4 nhóm món trong `HomePage.jsx`, `MenuPage.jsx`, `DishCard.jsx` | 02/11/2026 | 02/11/2026 | [frontend/src - Commit 0dc2ff7](https://github.com/deniedp4kg/Restaurant_Management_AWS/tree/0dc2ff7/frontend/src) <br> [HomePage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/public/HomePage.jsx) <br> [MenuPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/public/MenuPage.jsx) <br> [i18n.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/i18n.js) |
| 3 | - Viết `awsConfig.js` đọc biến `VITE_*` để không nhúng cứng khóa cấu hình AWS trong code <br> - Làm luồng đăng nhập Cognito, đổi mật khẩu lần đầu `NEW_PASSWORD_REQUIRED` và TOTP MFA trong `cognitoAuth.js`, `LoginPage.jsx` | 03/11/2026 | 03/11/2026 | [awsConfig.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/config/awsConfig.js) <br> [cognitoAuth.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/cognitoAuth.js) <br> [LoginPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/LoginPage.jsx) <br> [AWS Docs - Cognito ID Token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) |
| 4 | - Code màn hình sơ đồ bàn `FloorPlanPage.jsx` cho Lễ tân xem bàn trống, mở hóa đơn mới và gửi món kèm `Idempotency-Key` <br> - Bổ sung xem chi tiết hóa đơn và đóng bill `PAID` hoặc `UNPAID` bắt buộc ghi lý do | 04/11/2026 | 04/11/2026 | [FloorPlanPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/FloorPlanPage.jsx) <br> [AWS Docs - DynamoDB Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |
| 5 | - Code hàng đợi bếp `KitchenPage.jsx` tự làm mới định kỳ, xem định mức nguyên liệu và bấm hoàn tất hoặc từ chối món <br> - Code màn hình kho `InventoryPage.jsx` tạo phiếu nhập kho nhiều dòng, kiểm kê thử `dry_run` và xem lịch sử biến động tồn | 05/11/2026 | 05/11/2026 | [KitchenPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/KitchenPage.jsx) <br> [InventoryPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/InventoryPage.jsx) |
| 6 | - Code tổng hợp doanh thu, thực đơn và công thức món trong `FinanceAndAdminPage.jsx` <br> - Làm `SecurityDashboardPage.jsx` hiển thị Audit Logs và phân quyền RBAC theo chuyên ngành An toàn thông tin | 06/11/2026 | 06/11/2026 | [FinanceAndAdminPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/FinanceAndAdminPage.jsx) <br> [SecurityDashboardPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/SecurityDashboardPage.jsx) <br> [AWS Docs - Detect Events](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_detect_investigate_events.html) |

### Kết quả đạt được tuần 8

* Dựng xong bộ khung màn hình khách hàng và 4 nhóm nhân viên bằng React + Vite.
* Tách biến cấu hình AWS sang `awsConfig.js` và hoàn thiện đăng nhập Cognito kèm MFA trong `sessionStorage`.
* Hoàn thiện thêm màn hình Security Dashboard & Audit Logs bám sát chuyên ngành.
