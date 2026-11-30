---
title: "Week 8 Worklog"
date: 2026-11-30
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

* Start coding the bilingual React + Vite Frontend in `frontend/` for guests and staff.
* Build `awsConfig.js`, Cognito User Pool login, and core views for tables, kitchen, inventory, and finance.
* Add `SecurityDashboardPage.jsx` for Audit Logs and RBAC visibility.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Initialized React + Vite in `frontend/` with `vite.config.js`, `styles.css`, `i18n.js`, and `App.jsx` <br> - Built the landing page and 4-category guest menu in `HomePage.jsx`, `MenuPage.jsx`, and `DishCard.jsx` | 02/11/2026 | 02/11/2026 | [frontend/src - Commit 0dc2ff7](https://github.com/deniedp4kg/Restaurant_Management_AWS/tree/0dc2ff7/frontend/src) <br> [HomePage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/public/HomePage.jsx) <br> [MenuPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/public/MenuPage.jsx) <br> [i18n.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/i18n.js) |
| Tue | - Wrote `awsConfig.js` to read `VITE_*` env vars instead of hardcoding AWS config values <br> - Built Cognito login, `NEW_PASSWORD_REQUIRED`, and TOTP MFA flows in `cognitoAuth.js` and `LoginPage.jsx` | 03/11/2026 | 03/11/2026 | [awsConfig.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/config/awsConfig.js) <br> [cognitoAuth.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/cognitoAuth.js) <br> [LoginPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/LoginPage.jsx) <br> [AWS Docs - Cognito ID Token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) |
| Wed | - Built `FloorPlanPage.jsx` for Reception to view open tables, start bills, and send orders with `Idempotency-Key` <br> - Added bill detail views and `PAID` / `UNPAID` close forms requiring a reason | 04/11/2026 | 04/11/2026 | [FloorPlanPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/FloorPlanPage.jsx) <br> [AWS Docs - DynamoDB Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |
| Thu | - Built `KitchenPage.jsx` with periodic queue refresh, ingredient breakdowns, and complete or reject actions <br> - Built `InventoryPage.jsx` for multi-line stock receipts, `dry_run` stocktakes, and ledger history | 05/11/2026 | 05/11/2026 | [KitchenPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/KitchenPage.jsx) <br> [InventoryPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/InventoryPage.jsx) |
| Fri | - Built daily revenue summaries, menu items, and recipes in `FinanceAndAdminPage.jsx` <br> - Built `SecurityDashboardPage.jsx` for Audit Logs and RBAC views matching my Information Assurance major | 06/11/2026 | 06/11/2026 | [FinanceAndAdminPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/FinanceAndAdminPage.jsx) <br> [SecurityDashboardPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/SecurityDashboardPage.jsx) <br> [AWS Docs - Detect Events](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_detect_investigate_events.html) |

### Week 8 Achievements

* Completed the main Guest and Staff screen layouts in React + Vite.
* Separated AWS config into `awsConfig.js` and added Cognito MFA login stored in `sessionStorage`.
* Built the Security Dashboard & Audit Logs view aligned with my Information Assurance track.
