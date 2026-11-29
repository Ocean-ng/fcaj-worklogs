---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

* Build all 4 Staff workspaces in **SecureTable**: Reception `reception.html`, Kitchen `kitchen.html`, Inventory `inventory.html`, plus Admin Finance `finance.html` and Audit `audit.html`.
* Write shared UI utilities in `ui.js` and the top bar in `shell.js`, binding every API string through `textContent` instead of `innerHTML` to prevent XSS.
* Agree with teammates on using free default encryption at rest on S3 and DynamoDB.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Developing Reception Workspace `reception.html` & `reception.js`:** <br> - Build the table floor grid showing `FREE`, `OCCUPIED`, and `CLOSING` states, quick table QR link copy, and active bill details <br> - Add guest-count dialogs when opening bills and bill-closing forms supporting `PAID` or `UNPAID` with a required note, plus safe continuation of `CLOSING` bills | 02/11/2026 | 02/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html |
| Tue | **Developing Kitchen Queue Display `kitchen.html` & `kitchen.js`:** <br> - Build per-portion kitchen slips showing table numbers and elapsed wait times, highlighting items waiting over 10 and 20 minutes <br> - Implement two-tap `armButton` confirmation for **Complete** and a two-step warning dialog before reporting `OUT_OF_STOCK` ingredients or `OTHER` rejection reasons | 03/11/2026 | 03/11/2026 | https://docs.aws.amazon.com/lambda/latest/dg/welcome.html |
| Wed | **Developing Inventory Workspace `inventory.html` & `inventory.js`:** <br> - Create stock tabs filtering `OK`, `LOW`, and `OUT_OF_STOCK` ingredients, multi-line stock receipts, latest-receipt adjustments, and end-of-day stock counts with a preview step before confirmation | 04/11/2026 | 04/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| Thu | **Building Admin Dashboards `finance.html` & `audit.html`:** <br> - Build `finance.js` showing collected revenue, COGS, stock loss, and native SVG daily bar charts in Vietnam time <br> - Build read-only `audit.js` supporting 1-to-31 day filters, SVG daily activity charts, JSON record inspection, and cursor pagination on `/v1/staff/audit-logs` | 05/11/2026 | 05/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_detect_investigate_events.html |
| Fri | **Hardening `ui.js` Against XSS & Encryption Cost Review:** <br> - Audit the `h()` DOM helper in `ui.js` so dish names, unpaid bill notes, rejection reasons, stock entries, and audit rows all render via `textContent` and `createTextNode`, never `innerHTML` <br> - Confirm with the team that we will use default `SSE-S3` and DynamoDB AWS-owned encryption keys to stay within budget | 06/11/2026 | 06/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/EncryptionAtRest.html |

### Week 8 Achievements

* Finished all 4 staff role interfaces `RECEPTION`, `KITCHEN`, `INVENTORY`, and `ADMIN` with a shared `shell.js` header and dependency-free SVG charts.
* Eliminated **DOM-based XSS** risks across all pages by strictly rendering text nodes via `textContent`.
* Delivered clear **Finance** and **Audit Logs** views for transparent bill and stock reconciliation.
