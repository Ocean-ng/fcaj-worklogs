---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

* Build `apiClient.js` with `mockData.js` and sync against `securetable-api.md` pushed on `11/11`.
* Audit XSS handling, test the static `frontend/dist/` build, and review EventBridge Scheduler, SNS, and DynamoDB Export.
* Attend **AWS Cloud Mastery** at Bitexco on Saturday morning `14/11/2026`.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Built `apiClient.js` with auth tokens, `Idempotency-Key`, and `401`, `403`, `409 Conflict` handling <br> - Created `mockData.js` with sample menu, tables, and stock receipts for local UI testing | 09/11/2026 | 09/11/2026 | [apiClient.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/apiClient.js) <br> [AWS Docs - API Gateway Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Tue | - Reviewed dynamic API rendering across staff views to prevent DOM-based XSS <br> - Documented `VITE_*` env vars and S3 + CloudFront deploy steps in `frontend/README.md` | 10/11/2026 | 10/11/2026 | [frontend/README.md](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/README.md) <br> [OWASP - DOM XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) |
| Wed | - Read `backend_folder/securetable-api.md` pushed by our Backend teammate on `11/11` <br> - Matched `/v1/tables`, `/v1/bills`, `/v1/kitchen/queue`, `/v1/inventory/*`, `/v1/finance/*`, and `/v1/audit-logs` in `apiClient.js` | 11/11/2026 | 11/11/2026 | [Commit 2025fee - securetable-api.md](https://github.com/deniedp4kg/Restaurant_Management_AWS/commit/2025fee) <br> [apiClient.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/apiClient.js) <br> [AWS Docs - Lambda Proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Thu | - Read docs on Amazon EventBridge Scheduler, Amazon SNS, and DynamoDB Export to S3 <br> - Understood our team's scheduled revenue email and weekly DynamoDB backup flows | 12/11/2026 | 12/11/2026 | [000059 - Amazon SNS](https://000059.awsfcaj.com/4-createsnstopic/) <br> [AWS Docs - EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) <br> [AWS Docs - DynamoDB Export S3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html) |
| Fri | - Built `frontend/dist/index.html` with dish assets and tested locally via `python -m http.server 8080` <br> - Verified load speed, VI/EN switching, and mobile responsive layouts | 13/11/2026 | 13/11/2026 | [frontend/README.md](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/README.md) <br> [i18n.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/i18n.js) |
| Sat | - Attended **AWS Cloud Mastery** from `08:30 - 12:00` on the 26th floor of Bitexco <br> - Took notes from mentors on IAM least privilege, keeping diagrams aligned with real code, and report quality | 14/11/2026 | 14/11/2026 | [Event 3 - AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2340764136688545/) <br> [AWS Docs - IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |

### Week 9 Achievements

* Finished `apiClient.js` and aligned it with `securetable-api.md` from `11/11`.
* Built and locally tested the static `frontend/dist/` bundle ready for Week 10 GitHub upload.
* Picked up practical IAM and reporting tips from **AWS Cloud Mastery**.
