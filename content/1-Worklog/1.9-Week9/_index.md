---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

* Build `apiClient.js` and `mockData.js`, then align endpoints and role permissions with the `backend_folder/securetable-api.md` contract uploaded by our Backend teammate on `11/11/2026`.
* Audit browser XSS handling, test the compiled static `frontend/dist/index.html` output locally, and study our team's **EventBridge Scheduler, SNS, and DynamoDB Export** automation flow.
* Attend **AWS Cloud Mastery** at the AWS Vietnam office on Saturday morning `14/11/2026`.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Building `apiClient.js` & Realistic `mockData.js`:** <br> - Wrote REST client wrappers attaching auth tokens, `Idempotency-Key` headers, and structured error handling for `401`, `403`, and `409 Conflict` <br> - Built realistic restaurant menus, table states, and stock fixtures in `mockData.js` to test every role workflow locally while Backend endpoints evolved | 09/11/2026 | 09/11/2026 | [frontend/src/services/apiClient.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/apiClient.js) <br> [AWS Docs - API Gateway Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Tue | **XSS Review, Role Matrix Checks & `.env` Deployment Guide:** <br> - Reviewed dynamic rendering across all staff pages to prevent unsafe raw HTML injection and DOM-based XSS <br> - Documented `VITE_*` configuration, local preview commands, and S3 + CloudFront sync steps inside `frontend/README.md` | 10/11/2026 | 10/11/2026 | [frontend/README.md](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/README.md) <br> [OWASP - DOM Based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) <br> [AWS Docs - IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| Wed | **Syncing `apiClient.js` with `securetable-api.md` Specification:** <br> - Reviewed `backend_folder/securetable-api.md` and the architecture diagrams pushed by our Backend teammate on `11/11/2026` <br> - Aligned `apiClient.js` and `cognitoAuth.js` with the permission matrix covering `/v1/tables`, `/v1/bills`, `/v1/kitchen/queue`, `/v1/ingredients`, `/v1/inventory/*`, `/v1/finance/*`, and `/v1/audit-logs` | 11/11/2026 | 11/11/2026 | [GitHub Commit 2025fee - securetable-api.md](https://github.com/deniedp4kg/Restaurant_Management_AWS/commit/2025fee) <br> [frontend/src/services/apiClient.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/apiClient.js) <br> [AWS Docs - API Gateway Lambda Proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Thu | **Reviewing Scheduled Reports & DynamoDB S3 Backups:** <br> - Studied **Amazon EventBridge Scheduler**, **Amazon SNS**, and **DynamoDB Export to S3** to understand our team's automated email revenue summaries and weekly database backup workflow | 12/11/2026 | 12/11/2026 | [000059 - 4. Create Amazon SNS Topic](https://000059.awsfcaj.com/4-createsnstopic/) <br> [AWS Docs - EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) <br> [AWS Docs - DynamoDB Data Export to S3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html) |
| Fri | **Testing `frontend/dist/` Bundle & Bilingual UI Checks:** <br> - Built the static `frontend/dist/index.html` output with dish assets and tested it locally via `python -m http.server 8080` across VI / EN switching and mobile viewports | 13/11/2026 | 13/11/2026 | [frontend/README.md](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/README.md) <br> [frontend/src/i18n.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/i18n.js) |
| Sat | **Attending AWS Cloud Mastery at Bitexco:** <br> - Attended *AWS Cloud Mastery* from `08:30 - 12:00` on Saturday morning at Level 26 Bitexco, noting Mentor feedback on strict IAM boundaries, architecture consistency, and technical reporting | 14/11/2026 | 14/11/2026 | [Event 3 - AWS Study Group VN Recap](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2340764136688545/) <br> [AWS Docs - IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |

### Week 9 Achievements

* Completed `apiClient.js` aligned with our Backend teammate's `11/11/2026` `securetable-api.md` specification.
* Verified the static `frontend/dist/` bundle locally ready for submission to our shared GitHub repository in Week 10.
* Applied practical Mentor takeaways from **AWS Cloud Mastery** to strengthen our project's IAM and documentation quality.
