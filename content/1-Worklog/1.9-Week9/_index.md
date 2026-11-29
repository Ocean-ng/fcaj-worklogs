---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

* Finalize same-origin API calls routed through CloudFront to **Amazon API Gateway REST API**, separating `/v1/guest/*` requests from Staff `STAuth.api` requests under `/v1/staff/*`.
* Attach **`Idempotency-Key`** headers to write operations including order submission, bill opening/closing, and stock entries, alongside tab-aware `autoRefresh` polling.
* Review the team's scheduled reporting and backup workflows on EventBridge Scheduler, SNS, and DynamoDB Export to S3, and attend **AWS Cloud Mastery**.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Wiring `/v1/guest/*` & `/v1/staff/*` APIs via CloudFront:** <br> - Enforce the `/v1/staff/` prefix check, `Authorization: Bearer` header, and `cache: 'no-store'` inside `STAuth.api()` in `auth.js`, separate from Guest `/v1/guest/*` calls in `table.js` <br> - Align with Backend teammates on the CloudFront `/v1/*` behavior using `Origin path: /dev`, `CachingDisabled`, and `AllViewerExceptHostHeader` so same-origin requests need no separate CORS setup | 09/11/2026 | 09/11/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html |
| Tue | **Implementing `Idempotency-Key` & Tab-Aware `autoRefresh`:** <br> - Reuse UUID `Idempotency-Key` values across order retries in `table.js`, bill open/close retries in `reception.js`, and inventory writes to prevent duplicate records on unstable connections <br> - Set `autoRefresh` to 15s on Kitchen and 30s on Reception, pausing automatically whenever the browser tab is hidden or an input dialog is open | 10/11/2026 | 10/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| Wed | **Verifying `requireRole` Guards & `401 / 403 / 409` Messages:** <br> - Check `STAuth.requireRole()` guards across `ADMIN`, `RECEPTION`, `KITCHEN`, and `INVENTORY` pages <br> - Display clear status notices for expired tokens, permission denials, and `409 Conflict` responses when a bill closes or stock runs out | 11/11/2026 | 11/11/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html |
| Thu | **Studying Scheduled Reporting & Backup Workflows:** <br> - Read documentation on **Amazon EventBridge Scheduler**, **Amazon SNS**, and **DynamoDB PITR / Export to S3** across our 13 operational tables to understand automated email reports and weekly backups | 12/11/2026 | 12/11/2026 | https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html <br> https://000059.awsfcaj.com/ |
| Fri | **Testing UI Edge States & Attending AWS Cloud Mastery on 14/11:** <br> - Test loading states with `aria-busy`, empty views, and network retry prompts across all pages <br> - Attend the **AWS Cloud Mastery** session on Saturday morning, 14/11/2026 at the 26th floor of Bitexco with teammates | 13/11/2026 | 14/11/2026 | https://000085.awsfcaj.com/ |

### Week 9 Achievements

* Connected `/v1/guest/*` and `/v1/staff/*` calls cleanly through CloudFront to REST API Gateway, protecting writes with `Idempotency-Key` and reducing idle Lambda calls with tab-aware `autoRefresh`.
* Gained a clear picture of both **SecureTable**'s live transaction flows and scheduled background jobs.
* Picked up practical advice on Least-Privilege IAM scoping and architecture reviews at **AWS Cloud Mastery**.
