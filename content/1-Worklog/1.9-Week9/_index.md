---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

* Finalize same-origin API integration (`fetch('/v1/...')` routed through CloudFront to **Amazon API Gateway REST API**) across all Guest and Staff pages of **SecureTable**.
* Implement **`Idempotency-Key`** headers on order submission, visibility-aware **`autoRefresh`** polling (pausing when tabs are hidden to save Lambda invocations), and clean `401 / 403` error handling.
* Study the team's scheduled reporting and backup workflows (`EventBridge Scheduler + SNS + DynamoDB Export to S3`) and attend **AWS Cloud Mastery**.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Wiring Same-Origin `/v1/*` API Calls via CloudFront:** <br> - Standardize `fetch('/v1' + path, { cache: 'no-store' })` helpers attaching `Authorization: Bearer <token>` (Staff ID Token or Guest Session Token) <br> - Align with Backend teammates on the CloudFront `/v1/*` behavior (`Origin path: /dev`, `CachingDisabled`, `AllViewerExceptHostHeader`) so browser requests avoid cross-origin CORS issues | 09/11/2026 | 09/11/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html |
| Tue | **Implementing `Idempotency-Key` & Cost-Aware `autoRefresh`:** <br> - Generate and preserve a UUID `Idempotency-Key` (`pendingKey` in `table.js`) across retries of the same order to prevent duplicate DynamoDB writes on unstable mobile networks <br> - Build `autoRefresh` (15s interval on Kitchen) that automatically pauses when `document.hidden === true` to eliminate idle API/Lambda invocations | 10/11/2026 | 10/11/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html |
| Wed | **Synchronizing `requireRole` Guards & `401 / 403` Feedback:** <br> - Finalize `STAuth.requireRole()` page guards across `ADMIN`, `RECEPTION`, `KITCHEN`, and `INVENTORY` screens <br> - Surface clear `notice` and `toast` alerts whenever API Gateway or Lambda returns `401 Unauthorized` or `403 Forbidden` | 11/11/2026 | 11/11/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html |
| Thu | **Studying Project Reporting & Backup Automation Flows:** <br> - Review **Amazon EventBridge Scheduler**, **Amazon SNS**, and **DynamoDB PITR / Export to S3** (13 operational tables) to understand how scheduled Admin email reports and weekly backups work | 12/11/2026 | 12/11/2026 | https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html <br> https://000059.awsfcaj.com/ |
| Fri | **Testing UI Edge States & Attending AWS Cloud Mastery (14/11):** <br> - Verify busy indicators (`aria-busy`), empty states, and network timeout messages across every page <br> - Attend the in-person **AWS Cloud Mastery** sharing session (Saturday morning, 14/11/2026 at Level 26 Bitexco) with teammates | 13/11/2026 | 14/11/2026 | https://000085.awsfcaj.com/ |

### Week 9 Achievements

* Connected Frontend pages cleanly to API Gateway via same-origin `/v1/*` CloudFront routing, preventing duplicate orders with `Idempotency-Key` and curbing idle Lambda calls with visibility-aware `autoRefresh`.
* Gained end-to-end clarity across both **SecureTable**'s online workflows and background automation jobs.
* Gathered practical IAM scoping and architecture review insights at the **AWS Cloud Mastery** event.
