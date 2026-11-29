---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

* Start building the **React + Vite** Frontend in `frontend/` for our team's **SecureTable** project, supporting bilingual Vietnamese/English public pages and staff portals.
* Implement AWS environment configuration in `awsConfig.js`, **Amazon Cognito User Pool** sign-in in `cognitoAuth.js` and `LoginPage.jsx`, and core operational screens for Floor Plan, Kitchen, Inventory, Finance, and Security Dashboard.
* Keep browser security hygiene strict: store active sessions only in `sessionStorage`, template AWS config via `.env.example`, and avoid hardcoded secrets.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **React + Vite Project Setup & Public Restaurant Pages:** <br> - Initialized `frontend/` with `package.json`, `vite.config.js`, `index.html`, `styles.css`, bilingual `i18n.js`, and navigation shells `Root.jsx` and `App.jsx` <br> - Built the public landing page and 4-category dish catalog in `PublicSite.jsx`, `HomePage.jsx`, `MenuPage.jsx`, `DishCard.jsx`, and `publicMenu.js` | 02/11/2026 | 02/11/2026 | [frontend/src - Commit 0dc2ff7](https://github.com/deniedp4kg/Restaurant_Management_AWS/tree/0dc2ff7/frontend/src) <br> [frontend/src/public/HomePage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/public/HomePage.jsx) <br> [frontend/src/public/MenuPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/public/MenuPage.jsx) <br> [frontend/src/i18n.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/i18n.js) |
| Tue | **Amazon Cognito Sign-In in `awsConfig.js`, `cognitoAuth.js` & `LoginPage.jsx`:** <br> - Built `awsConfig.js` reading `VITE_AWS_REGION`, `VITE_API_GATEWAY_URL`, `VITE_COGNITO_USER_POOL_ID`, and `VITE_COGNITO_CLIENT_ID` without hardcoding account values <br> - Implemented `cognitoAuth.js` and `LoginPage.jsx` for admin-provisioned staff accounts handling `NEW_PASSWORD_REQUIRED`, TOTP MFA challenges, and tab-scoped `sessionStorage` | 03/11/2026 | 03/11/2026 | [frontend/src/config/awsConfig.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/config/awsConfig.js) <br> [frontend/src/services/cognitoAuth.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/cognitoAuth.js) <br> [frontend/src/pages/LoginPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/LoginPage.jsx) <br> [AWS Docs - Cognito Using the ID Token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) |
| Wed | **Floor Plan & Billing Screen `FloorPlanPage.jsx`:** <br> - Built the interactive table floor grid showing open and occupied tables, opening bills, adding dish items with `Idempotency-Key` headers <br> - Added plain-text bill preview and `PAID`/`UNPAID` bill settlement requiring an explanation note for unpaid bills | 04/11/2026 | 04/11/2026 | [frontend/src/pages/FloorPlanPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/FloorPlanPage.jsx) <br> [AWS Docs - DynamoDB Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |
| Thu | **Kitchen Queue `KitchenPage.jsx` & Inventory `InventoryPage.jsx`:** <br> - Built the live KDS queue in `KitchenPage.jsx` with periodic refresh, recipe inspection, and `serve` / `reject` actions for out-of-stock dishes <br> - Built `InventoryPage.jsx` tracking stock levels, multi-line stock receipts, `dry_run` stock counts, and stock movement history | 05/11/2026 | 05/11/2026 | [frontend/src/pages/KitchenPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/KitchenPage.jsx) <br> [frontend/src/pages/InventoryPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/InventoryPage.jsx) |
| Fri | **Admin Finance `FinanceAndAdminPage.jsx` & `SecurityDashboardPage.jsx`:** <br> - Built daily/summary financial views plus menu, category, and recipe management inside `FinanceAndAdminPage.jsx` <br> - Built `SecurityDashboardPage.jsx` tailored to my Information Assurance background to surface Audit Logs, RBAC role visibility, and AWS web-tier protection checks | 06/11/2026 | 06/11/2026 | [frontend/src/pages/FinanceAndAdminPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/FinanceAndAdminPage.jsx) <br> [frontend/src/pages/SecurityDashboardPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/SecurityDashboardPage.jsx) <br> [AWS Docs - Detect and Investigate Events](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_detect_investigate_events.html) |

### Week 8 Achievements

* Built all major customer and staff screens inside our team's React + Vite Frontend codebase.
* Isolated AWS parameters in `awsConfig.js` and integrated Amazon Cognito sign-in with MFA and role-based routing.
* Added a dedicated **Security Dashboard & Audit Logs** screen reflecting my Information Assurance major.
