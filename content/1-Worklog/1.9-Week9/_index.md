---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

* Complete the Admin dashboards covering Finance `finance.html` and read-only Audit Logs `audit.html` with native SVG daily bar charts.
* Wire same-origin CloudFront `/v1/*` API routing, retry-safe **`Idempotency-Key`** headers, tab-aware `autoRefresh`, and clear `401 / 403 / 409 / 429` error handling.
* Review our team's automated reporting and 13-table DynamoDB S3 export pipeline, polish WAI-ARIA keyboard tabs, and attend **AWS Cloud Mastery** on `14/11/2026`.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Admin Finance `finance.js` & Audit Logs `audit.js` Dashboards:** <br> - Coded `finance.js` summarizing collected revenue, unpaid bills, stock costs, and wastage alongside custom daily SVG bar charts in `Asia/Ho_Chi_Minh` time <br> - Coded the read-only `audit.js` log viewer supporting 1-to-31-day filtering, JSON event details, and `cursor` pagination on `/v1/staff/audit-logs` | 09/11/2026 | 09/11/2026 | [FrontEnd/finance.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/finance.js) <br> [FrontEnd/audit.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/audit.js) <br> [Lambda/AdminDashboard](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/AdminDashboard) <br> [AWS Docs - Detect and Investigate Events](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_detect_investigate_events.html) |
| Tue | **Wiring `STAuth.api`, `Idempotency-Key` & `visibilitychange` `autoRefresh`:** <br> - Coded `STAuth.api()` enforcing `/v1/staff/` paths, `Authorization: Bearer`, and `cache: 'no-store'` behind CloudFront `/v1/*` with `Origin path: /dev`, `CachingDisabled`, and `AllViewerExceptHostHeader` <br> - Preserved UUID `Idempotency-Key` across order and bill retries and coded `autoRefresh()` polling every 15s on Kitchen and 30s on Reception while pausing when `document.hidden` or modals are open | 10/11/2026 | 10/11/2026 | [FrontEnd/auth.js#L117-L132](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/auth.js#L117-L132) <br> [FrontEnd/ui.js#L185-L207](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/ui.js#L185-L207) <br> [MDN - Document visibilitychange Event](https://developer.mozilla.org/en-US/docs/Web/API/Document/visibilitychange_event) <br> [AWS Docs - CloudFront Managed Cache Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html) |
| Wed | **Verifying `requireRole()`, `errText()` & `aria-busy` Controls:** <br> - Verified `STAuth.requireRole()` redirecting staff back to their assigned portal if they visit another role's URL <br> - Wrote `errText()` translating `401`, `403`, `409 Conflict`, and `429` statuses into clear Vietnamese prompts and tested `busy()` double-submit locks and `empty()` states across all 9 HTML pages | 11/11/2026 | 11/11/2026 | [FrontEnd/auth.js#L108-L116](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/auth.js#L108-L116) <br> [FrontEnd/ui.js#L160-L173](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/ui.js#L160-L173) <br> [FrontEnd/ui.js#L240-L249](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/ui.js#L240-L249) |
| Thu | **Reviewing Scheduled Reports & 13-Table DynamoDB S3 Backups:** <br> - Studied `SecureTable-Report` and `SecureTable-Backup` triggered by **Amazon EventBridge Scheduler**, sending summaries through **Amazon SNS** and exporting all 13 DynamoDB tables to the backup S3 bucket | 12/11/2026 | 12/11/2026 | [Lambda/Report](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/Report) <br> [Lambda/Backup](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/Backup) <br> [AWS Docs - EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) <br> [AWS Docs - DynamoDB Data Export to S3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html) |
| Fri | **WAI-ARIA `tabs()` Navigation & Stepper Focus Polish:** <br> - Implemented `tabs()` in `ui.js` supporting `ArrowLeft`, `ArrowRight`, `Home`, and `End` keys synced with `location.hash` <br> - Refined the mobile slide-up cart sheet and preserved stepper button focus in `table.js` during DOM updates | 13/11/2026 | 13/11/2026 | [FrontEnd/ui.js#L210-L237](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/ui.js#L210-L237) <br> [FrontEnd/table.js#L71-L86](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/table.js#L71-L86) <br> [WAI-ARIA - Tabs Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) |
| Sat | **Attending AWS Cloud Mastery at Bitexco:** <br> - Attended *AWS Cloud Mastery* from `08:30 - 12:00` on Saturday morning at Level 26 Bitexco, picking up Mentor feedback on tight IAM policies, diagram alignment, and report quality | 14/11/2026 | 14/11/2026 | [Event 3 - AWS Study Group VN Recap](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2340764136688545/) <br> [AWS Docs - IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |

### Week 9 Achievements

* Completed all 4 Staff workspaces in **SecureTable** covering Reception, Kitchen, Inventory, and Admin Finance + Audit Logs.
* Connected same-origin `/v1/*` APIs with `Idempotency-Key` retry protection, tab-aware `autoRefresh`, and WAI-ARIA keyboard tab switching.
* Gathered actionable review points from **AWS Cloud Mastery** ahead of integration and deployment.
