---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

* Build all 4 staff operational workspaces in **SecureTable** covering Reception `reception.html`, Kitchen `kitchen.html`, Inventory `inventory.html`, plus Admin Finance `finance.html` and Audit Logs `audit.html`.
* Implement shared DOM helpers in `ui.js` and navigation chrome in `shell.js`, rendering every API string strictly through `textContent` and `createTextNode` to prevent **DOM-based XSS**.
* Review security service pricing with the team and standardize on free default encryption at rest across S3 and DynamoDB.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Reception Workspace `reception.html` & `reception.js`:** <br> - Built the live table floor grid showing `FREE`, `OCCUPIED`, and `CLOSING` states, one-click table QR link copying, and the bill detail drawer <br> - Implemented the party-size table opening modal and bill closing dialog requiring a mandatory note for `UNPAID` bills and supporting safe retry on `CLOSING` bills | 02/11/2026 | 02/11/2026 | [FrontEnd/reception.html](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/reception.html) <br> [FrontEnd/reception.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/reception.js) <br> [Lambda/Reception](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/Reception) |
| Tue | **Kitchen Queue Workspace `kitchen.html` & `kitchen.js`:** <br> - Designed per-portion ticket cards displaying table numbers and elapsed wait times with automatic visual escalation past 10 and 20 minutes <br> - Built the two-tap `armButton` confirmation for **Complete** actions and a two-step warning modal before rejecting dishes with `OUT_OF_STOCK` | 03/11/2026 | 03/11/2026 | [FrontEnd/kitchen.html](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/kitchen.html) <br> [FrontEnd/kitchen.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/kitchen.js) <br> [Lambda/Kitchen](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/Kitchen) |
| Wed | **Inventory Workspace `inventory.html` & `inventory.js`:** <br> - Created filtered tabs tracking ingredients across `OK`, `LOW`, and `OUT_OF_STOCK` stock thresholds <br> - Built multi-line stock receipt entry, latest-receipt correction, and end-of-day stock count reconciliation with a variance preview step prior to DynamoDB commit | 04/11/2026 | 04/11/2026 | [FrontEnd/inventory.html](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/inventory.html) <br> [FrontEnd/inventory.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/inventory.js) <br> [Lambda/Inventory](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/Inventory) <br> [AWS Docs - DynamoDB Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |
| Thu | **Admin Finance & Audit Dashboards `finance.html` & `audit.html`:** <br> - Coded `finance.js` summarizing collected revenue, unpaid bills, ingredient purchase costs, and wastage alongside custom daily SVG bar charts in `Asia/Ho_Chi_Minh` time <br> - Coded the read-only `audit.js` log viewer supporting 1-to-31-day date filters, expandable event JSON details, and `cursor` pagination against `/v1/staff/audit-logs` | 05/11/2026 | 05/11/2026 | [FrontEnd/finance.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/finance.js) <br> [FrontEnd/audit.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/audit.js) <br> [Lambda/AdminDashboard](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/AdminDashboard) <br> [AWS Docs - Detect and Investigate Events](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_detect_investigate_events.html) |
| Fri | **DOM XSS Review in `ui.js`, `shell.js` & Encryption-at-Rest Alignment:** <br> - Audited `h()` and `append()` in `ui.js` so every dynamic field such as dish names, `UNPAID` notes, rejection reasons, and audit payloads renders through `node.textContent` and `document.createTextNode` with zero `innerHTML` usage <br> - Agreed with the team to keep free default `SSE-S3` encryption on S3 and AWS-owned keys on DynamoDB instead of paid KMS Customer Managed Keys | 06/11/2026 | 06/11/2026 | [FrontEnd/ui.js#L9-L27](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/ui.js#L9-L27) <br> [FrontEnd/shell.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/shell.js) <br> [OWASP - DOM Based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) <br> [MDN - Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent) <br> [AWS Docs - DynamoDB Encryption at Rest](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/EncryptionAtRest.html) |

### Week 8 Achievements

* Delivered all operational screens for `RECEPTION`, `KITCHEN`, `INVENTORY`, and `ADMIN` sharing `shell.js` navigation and lightweight native SVG charts.
* Eliminated **DOM-based XSS** vectors across the client by enforcing `textContent` and `createTextNode` rendering inside `ui.js`.
* Built a dedicated **Audit Logs** view allowing restaurant owners to trace bill actions, dish rejections, and stock adjustments.
