---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

* Build all 4 internal Staff workspaces for **SecureTable**: Reception (`reception.html`), Kitchen (`kitchen.html`), Inventory (`inventory.html`), and Admin (`finance.html` & `audit.html`).
* Implement shared UI helpers (`ui.js` & `shell.js`) enforcing **strict XSS prevention** by binding all API and user strings exclusively via `textContent` / `createTextNode` (zero `innerHTML`).
* Align with the team on cost-effective default encryption at rest for S3 and DynamoDB.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Developing Reception Workspace (`reception.html` & `reception.js`):** <br> - Build an interactive floor map displaying live table states (`FREE`, `OCCUPIED`, `CLOSING`), one-click table QR link copy (`/?table=T01`), and active bill details <br> - Implement guest-count bill opening dialogs and bill settlement forms (`PAID` vs. `UNPAID` with mandatory audit note, plus safe resumption of `CLOSING` bills) | 02/11/2026 | 02/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html |
| Tue | **Developing Kitchen Queue Display (`kitchen.html` & `kitchen.js`):** <br> - Build per-portion kitchen slips showing table badges and elapsed wait timers (highlighting items waiting >=10 and >=20 minutes) <br> - Add two-tap confirmation (`armButton`) for **Complete** actions and a two-step warning flow when **Rejecting due to `OUT_OF_STOCK` ingredients** (zeroing stock and cascading rejection to related pending portions) or `OTHER` reasons | 03/11/2026 | 03/11/2026 | https://docs.aws.amazon.com/lambda/latest/dg/welcome.html |
| Wed | **Developing Inventory Workspace (`inventory.html` & `inventory.js`):** <br> - Build tabbed stock management (`OK`, `LOW`, `OUT_OF_STOCK`): multi-line stock-in receipts, latest-receipt corrections, and end-of-day stock counts with a **Preview -> Confirm** workflow | 04/11/2026 | 04/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| Thu | **Building Admin Dashboards (`finance.html` & `audit.html`):** <br> - Build the Finance statement view (`finance.js`: collected revenue, COGS, stock loss, and native SVG daily bar charts in `Asia/Ho_Chi_Minh` time) <br> - Build the read-only **Audit Dashboard** (`audit.js`: 1–31 day filtering, SVG daily activity chart, JSON detail modal, and cursor pagination over `/v1/staff/audit-logs`) | 05/11/2026 | 05/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_detect_investigate_events.html |
| Fri | **Hardening `ui.js` Against XSS & Encryption Cost Review:** <br> - Standardize the `h()` DOM builder in `ui.js` so every dynamic string (dish names, unpaid bill notes, rejection reasons, stock records, audit entries) renders via `textContent` and `createTextNode`, **never `innerHTML`** <br> - Agree with teammates to rely on free default encryption (`SSE-S3` and DynamoDB AWS-owned keys) to stay within budget | 06/11/2026 | 06/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/EncryptionAtRest.html |

### Week 8 Achievements

* Completed operational web interfaces across all 4 Cognito staff roles (`RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN`) with a shared navigation shell (`shell.js`) and zero-dependency SVG charts.
* Eliminated **DOM-based XSS** exposure across all screens through strict `textContent` DOM construction in `ui.js`.
* Delivered clear **Finance** and **Audit Logs** dashboards supporting full operational reconciliation.
