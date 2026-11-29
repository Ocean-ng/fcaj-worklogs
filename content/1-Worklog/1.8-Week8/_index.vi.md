---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

* Bắt đầu lập trình phiên bản Frontend **React + Vite** cho dự án nhóm **SecureTable** trong thư mục `frontend/`, hỗ trợ song ngữ Việt - Anh và giao diện khách hàng kèm cổng nhân viên.
* Xây dựng bộ cấu hình kết nối AWS `awsConfig.js`, mô-đun xác thực **Amazon Cognito User Pool** trong `cognitoAuth.js`, `LoginPage.jsx` và các màn hình vận hành chính gồm sơ đồ bàn, bếp, kho, tài chính và bảng theo dõi an ninh.
* Giữ nguyên tắc bảo mật phía trình duyệt: chỉ lưu phiên trong `sessionStorage`, tách riêng biến môi trường qua `.env.example` và không nhúng cứng khóa bí mật trong mã nguồn.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Khởi tạo dự án React + Vite & Xây dựng trang khách hàng công khai:** <br> - Dựng cấu trúc `frontend/` với `package.json`, `vite.config.js`, `index.html`, `styles.css`, bộ từ điển song ngữ `i18n.js` và bộ điều hướng `Root.jsx`, `App.jsx` <br> - Xây dựng giao diện giới thiệu nhà hàng và thực đơn 4 nhóm món trong `PublicSite.jsx`, `HomePage.jsx`, `MenuPage.jsx`, `DishCard.jsx` và `publicMenu.js` | 02/11/2026 | 02/11/2026 | [frontend/src - Commit 0dc2ff7](https://github.com/deniedp4kg/Restaurant_Management_AWS/tree/0dc2ff7/frontend/src) <br> [frontend/src/public/HomePage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/public/HomePage.jsx) <br> [frontend/src/public/MenuPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/public/MenuPage.jsx) <br> [frontend/src/i18n.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/i18n.js) |
| 3 | **Xây dựng kết nối Amazon Cognito trong `awsConfig.js`, `cognitoAuth.js` & `LoginPage.jsx`:** <br> - Viết `awsConfig.js` đọc thông số `VITE_AWS_REGION`, `VITE_API_GATEWAY_URL`, `VITE_COGNITO_USER_POOL_ID`, `VITE_COGNITO_CLIENT_ID` thay vì viết cứng trong code <br> - Viết `cognitoAuth.js` và `LoginPage.jsx` hỗ trợ luồng đăng nhập nhân viên không mở tự đăng ký, xử lý bước đổi mật khẩu lần đầu `NEW_PASSWORD_REQUIRED`, thiết lập TOTP MFA và giữ phiên theo `sessionStorage` | 03/11/2026 | 03/11/2026 | [frontend/src/config/awsConfig.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/config/awsConfig.js) <br> [frontend/src/services/cognitoAuth.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/cognitoAuth.js) <br> [frontend/src/pages/LoginPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/LoginPage.jsx) <br> [AWS Docs - Cognito Using the ID Token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) |
| 4 | **Xây dựng màn hình Sơ đồ bàn & Hóa đơn `FloorPlanPage.jsx`:** <br> - Làm sơ đồ bàn cho Lễ tân và Phục vụ gồm trạng thái bàn trống, đang phục vụ, mở hóa đơn mới, chọn món kèm khóa chống gửi trùng `Idempotency-Key` <br> - Làm màn hình xem chi tiết hóa đơn dạng text và biểu mẫu đóng hóa đơn `PAID` hoặc `UNPAID` bắt buộc ghi rõ lý do | 04/11/2026 | 04/11/2026 | [frontend/src/pages/FloorPlanPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/FloorPlanPage.jsx) <br> [AWS Docs - DynamoDB Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |
| 5 | **Xây dựng màn hình Bếp `KitchenPage.jsx` & Kho `InventoryPage.jsx`:** <br> - Làm hàng đợi chế biến trong `KitchenPage.jsx` có tự động làm mới định kỳ, xem định mức nguyên liệu từng món, bấm hoàn tất hoặc từ chối khi hết nguyên liệu <br> - Làm màn hình `InventoryPage.jsx` theo dõi mức tồn nguyên liệu, tạo phiếu nhập kho nhiều dòng, kiểm kê thử `dry_run` và xem lịch sử biến động tồn kho | 05/11/2026 | 05/11/2026 | [frontend/src/pages/KitchenPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/KitchenPage.jsx) <br> [frontend/src/pages/InventoryPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/InventoryPage.jsx) |
| 6 | **Xây dựng trang Tài chính `FinanceAndAdminPage.jsx` & Bảo mật `SecurityDashboardPage.jsx`:** <br> - Làm giao diện tổng hợp doanh thu theo ngày, quản lý danh mục, thực đơn và công thức nguyên liệu trong `FinanceAndAdminPage.jsx` <br> - Xây dựng `SecurityDashboardPage.jsx` theo đúng định hướng ngành An toàn thông tin để hiển thị Audit Logs, trạng thái phân quyền RBAC và các thiết lập bảo vệ tầng Web trên AWS | 06/11/2026 | 06/11/2026 | [frontend/src/pages/FinanceAndAdminPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/FinanceAndAdminPage.jsx) <br> [frontend/src/pages/SecurityDashboardPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/SecurityDashboardPage.jsx) <br> [AWS Docs - Detect and Investigate Events](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_detect_investigate_events.html) |

### Kết quả đạt được trong tuần 8

* Dựng xong bộ khung đầy đủ các màn hình cho khách hàng và nhân viên trong phiên bản Frontend React + Vite của nhóm.
* Tách bạch cấu hình AWS vào `awsConfig.js`, tích hợp luồng đăng nhập Amazon Cognito kèm MFA và phân quyền theo từng vai trò nghiệp vụ.
* Hoàn thiện màn hình **Security Dashboard & Audit Logs** bám sát chuyên ngành An toàn thông tin.
