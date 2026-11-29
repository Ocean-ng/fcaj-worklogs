---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

* Complete same-origin API routing through CloudFront into **Amazon API Gateway REST API**, cleanly separating `/v1/guest/*` calls from staff `STAuth.api('/v1/staff/*')` requests.
* Attach retry-safe **`Idempotency-Key`** UUID headers to order, bill, and stock mutations, and build tab-aware `autoRefresh` polling that pauses on hidden tabs to save Lambda invocations.
* Study our team's scheduled reporting and 13-table DynamoDB-to-S3 backup workflow, and attend **AWS Cloud Mastery** at the AWS Vietnam office.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Same-Origin `/v1/guest/*` & `/v1/staff/*` Wiring via CloudFront:** <br> - Implemented `STAuth.api()` in `auth.js` enforcing `/v1/staff/` prefixes, attaching `Authorization: Bearer` ID Tokens, and setting `cache: 'no-store'` <br> - Coordinated with our Backend teammate on the CloudFront `/v1/*` behavior targeting API Gateway with `Origin path: /dev`, `CachingDisabled`, and `AllViewerExceptHostHeader` to avoid cross-origin CORS preflight overhead | 09/11/2026 | 09/11/2026 | [FrontEnd/auth.js#L117-L132](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/auth.js#L117-L132) <br> [AWS Docs - CloudFront Managed Cache Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html) <br> [AWS Docs - CloudFront Origin Request Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-origin-request-policies.html) |
| Tue | **`Idempotency-Key` Retries & `visibilitychange` `autoRefresh`:** <br> - Preserved the same UUID `Idempotency-Key` across retries when guests resubmit an order in `table.js`, when Reception opens or resumes closing a bill in `reception.js`, and when Inventory commits stock receipts <br> - Built `autoRefresh()` in `ui.js` polling every 15s on Kitchen and 30s on Reception while listening to `document.hidden` and `visibilitychange` so background tabs and open modals trigger zero idle API requests | 10/11/2026 | 10/11/2026 | [FrontEnd/ui.js#L185-L207](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/ui.js#L185-L207) <br> [MDN - Document visibilitychange Event](https://developer.mozilla.org/en-US/docs/Web/API/Document/visibilitychange_event) <br> [AWS Docs - DynamoDB Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |
| Wed | **`requireRole()` Guards & Clear `401 / 403 / 409 / 429` Error Mapping:** <br> - Verified `STAuth.requireRole()` redirecting staff back to their assigned workspace if they navigate to another role's page URL <br> - Wrote `errText()` in `ui.js` translating HTTP `401`, `403`, `409 Conflict`, `429`, and offline errors into clear Vietnamese prompts for restaurant staff | 11/11/2026 | 11/11/2026 | [FrontEnd/auth.js#L108-L116](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/auth.js#L108-L116) <br> [FrontEnd/ui.js#L240-L249](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/ui.js#L240-L249) <br> [AWS Docs - API Gateway Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Thu | **Reviewing Scheduled Reports & 13-Table DynamoDB Backups:** <br> - Studied `SecureTable-Report` and `SecureTable-Backup` triggered by **Amazon EventBridge Scheduler** to dispatch **Amazon SNS** email summaries and export all 13 DynamoDB tables to the backup S3 bucket | 12/11/2026 | 12/11/2026 | [Lambda/Report](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/Report) <br> [Lambda/Backup](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda/Backup) <br> [000059 - 4. Create Amazon SNS Topic](https://000059.awsfcaj.com/4-createsnstopic/) <br> [AWS Docs - EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) <br> [AWS Docs - DynamoDB Data Export to S3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html) |
| Fri | **Testing `aria-busy` Button Locks & Serverless Log Monitoring:** <br> - Tested `busy()` double-submit locks, `empty()` zero-data states, and network retry banners across all 9 HTML pages <br> - Reviewed the Serverless CloudWatch Logs and Alarm lab ahead of our team's end-to-end integration tests | 13/11/2026 | 13/11/2026 | [FrontEnd/ui.js#L160-L173](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/ui.js#L160-L173) <br> [000085 - 2.1 Debug with CloudWatch Logs](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-1-cloudwatch-log/) <br> [000085 - 2.3 Alerts with CloudWatch Alarm](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-3-cloudwatch-alarm/) |
| Sat | **Attending AWS Cloud Mastery at Bitexco:** <br> - Joined the Saturday morning *AWS Cloud Mastery* session on Floor 26 of Bitexco, learning from Mentors and Solutions Architects about common student pitfalls such as overly permissive IAM policies and architecture diagrams drifting from actual deployed resources | 14/11/2026 | 14/11/2026 | [Event 3 - AWS Study Group VN Recap](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2340764136688545/) <br> [AWS Docs - IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |

### Week 9 Achievements

* Completed same-origin `/v1/guest/*` and `/v1/staff/*` integration behind CloudFront with `Idempotency-Key` duplicate protection and `visibilitychange`-aware `autoRefresh`.
* Connected my understanding of the interactive ordering flows with the automated reporting and 13-table DynamoDB S3 export pipeline.
* Applied practical takeaways from **AWS Cloud Mastery** to tighten our architecture review and project documentation.
