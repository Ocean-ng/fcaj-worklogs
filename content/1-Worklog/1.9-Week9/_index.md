---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

* Finalize same-origin API integration routed through CloudFront to **Amazon API Gateway REST API**, cleanly separating Guest `/v1/guest/*` calls from Staff `STAuth.api('/v1/staff/*')` calls.
* Attach **`Idempotency-Key`** headers across critical write operations (placing orders, opening/closing bills, recording inventory) and implement smart **`autoRefresh`** polling.
* Study the team's scheduled reporting and backup workflows (`EventBridge Scheduler + SNS + DynamoDB Export to S3`) and attend **AWS Cloud Mastery**.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Wiring Same-Origin `/v1/guest/*` & `/v1/staff/*` APIs via CloudFront:** <br> - Enforce `/v1/staff/` prefix validation and `Authorization: Bearer <id_token>` (`cache: 'no-store'`) in `STAuth.api()`, separated from Guest `/v1/guest/*` calls in `table.js` <br> - Align with Backend teammates on the CloudFront `/v1/*` behavior (`Origin path: /dev`, `CachingDisabled`, `AllViewerExceptHostHeader`) to avoid cross-origin CORS issues | 09/11/2026 | 09/11/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html |
| Tue | **Implementing `Idempotency-Key` & Smart `autoRefresh`:** <br> - Preserve UUID `Idempotency-Key` headers across order retries (`table.js`), bill open/close retries (`st_reception_close_<bill_id>` in `reception.js`), and inventory writes to prevent duplicate records on flaky networks <br> - Configure `autoRefresh` (15s on Kitchen, 30s on Reception) to pause automatically when `document.hidden === true` or while a modal/textarea is active | 10/11/2026 | 10/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| Wed | **Synchronizing `requireRole` Guards & `401 / 403 / 409` Handling:** <br> - Finalize `STAuth.requireRole()` page guards across `ADMIN`, `RECEPTION`, `KITCHEN`, and `INVENTORY` screens <br> - Surface clear user feedback for `401 / 403` auth errors and `409 Conflict` state transitions (closed bills or depleted stock) | 11/11/2026 | 11/11/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html |
| Thu | **Studying Project Reporting & Backup Automation Flows:** <br> - Review **Amazon EventBridge Scheduler**, **Amazon SNS**, and **DynamoDB PITR / Export to S3** (13 operational tables) to understand scheduled Admin email reports and weekly backups | 12/11/2026 | 12/11/2026 | https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html <br> https://000059.awsfcaj.com/ |
| Fri | **Testing UI Edge States & Attending AWS Cloud Mastery (14/11):** <br> - Verify busy indicators (`aria-busy`), empty states, and retry flows across every page <br> - Attend the in-person **AWS Cloud Mastery** sharing session (Saturday morning, 14/11/2026 at Level 26 Bitexco) with teammates | 13/11/2026 | 14/11/2026 | https://000085.awsfcaj.com/ |

### Week 9 Achievements

* Connected `/v1/guest/*` and `/v1/staff/*` requests cleanly through CloudFront -> REST API Gateway, safeguarding critical writes with `Idempotency-Key` and curbing unnecessary Lambda invocations via tab-aware `autoRefresh`.
* Gained end-to-end clarity across both **SecureTable**'s online workflows and background automation jobs.
* Gathered practical IAM scoping and architecture review insights at the **AWS Cloud Mastery** event.
