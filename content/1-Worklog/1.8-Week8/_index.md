---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

* Build all 4 internal Staff workspaces for **SecureTable**: Reception (`reception.html`), Kitchen (`kitchen.html`), Inventory (`inventory.html`), and Admin (`finance.html` & `audit.html`).
* Implement shared UI helpers (`ui.js` & `shell.js`) enforcing **strict XSS prevention** by binding all API-supplied strings exclusively via `textContent` / `createTextNode` (zero `innerHTML`).
* Align with the team on cost-effective default encryption at rest for S3 and DynamoDB.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Developing Reception Workspace (`reception.html` & `reception.js`):** <br> - Build an interactive table overview showing `AVAILABLE`, `OCCUPIED`, and `CLOSING` states, table QR link helpers, and live bill details <br> - Implement flows for opening bills and confirming bill closure (paid, unpaid, or empty bill) | 02/11/2026 | 02/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html |
| Tue | **Developing Kitchen Queue Display (`kitchen.html` & `kitchen.js`):** <br> - Build per-portion kitchen slips showing table number, customer notes, and elapsed wait-time badges (highlighting items waiting >10–20 minutes) <br> - Add two-tap confirmation (`armButton`) for **Complete** actions and structured reason dialogs for **Reject** actions (out of ingredient vs. other reasons) | 03/11/2026 | 03/11/2026 | https://docs.aws.amazon.com/lambda/latest/dg/welcome.html |
| Wed | **Developing Inventory Workspace (`inventory.html` & `inventory.js`):** <br> - Implement tabbed workflows for recording ingredient stock receipts, confirming physical stock counts, and submitting audited receipt corrections | 04/11/2026 | 04/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| Thu | **Building Admin Dashboards (`finance.html` & `audit.html`):** <br> - Build the financial summary view (`finance.js`) and the read-only **Audit Dashboard** (`audit.js`) supporting 1–31 day date filtering, actor/action filters, summary bar charts, and cursor-based pagination | 05/11/2026 | 05/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_detect_investigate_events.html |
| Fri | **Hardening `ui.js` Against XSS & Encryption Cost Review:** <br> - Standardize the `h()` DOM builder in `ui.js` so every dynamic field (dish names, guest notes, audit records) renders via `textContent` and `createTextNode`, **never `innerHTML`** <br> - Agree with teammates to rely on free default encryption (`SSE-S3` and DynamoDB AWS-owned keys) rather than paid customer-managed KMS keys | 06/11/2026 | 06/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/EncryptionAtRest.html |

### Week 8 Achievements

* Completed operational web interfaces across all 4 Cognito staff roles (`RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN`) connected through a shared navigation shell (`shell.js`).
* Prevented **DOM-based XSS** vulnerabilities across guest notes and staff inputs through strict `textContent` rendering in `ui.js`.
* Delivered a searchable **Audit Dashboard** giving administrators clear visibility into bill closures, dish rejections, stock-outs, and receipt adjustments.
