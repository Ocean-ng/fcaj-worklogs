---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

* Study official AWS documentation on the **Shared Responsibility Model**, **Amazon S3 Data Security**, and **IAM & AWS CloudTrail** to write knowledge-sharing posts for the **AWS Study Group VN** community.
* Refine mobile sheet interactions, focus handling, and keyboard tab navigation across the **SecureTable** Frontend.
* Cross-check every `/v1/guest/*` and `/v1/staff/*` REST API endpoint, JSON field, and 4-group permission check against the team's 8 Backend Lambda functions before updating our shared GitHub repository.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Studying Shared Responsibility & IAM Security:** <br> - Read the AWS Well-Architected Security Pillar, covering Root MFA, temporary credentials via IAM Roles and Federation, and Least-Privilege policy scoping | 16/11/2026 | 16/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html <br> https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html |
| Tue | **Reviewing Amazon S3 Security & AWS CloudTrail Scope:** <br> - Examine default S3 Block Public Access settings, SSE-S3 encryption at rest, S3 Versioning storage cost trade-offs, and 90-day management event visibility in CloudTrail Event History <br> - Draft security checklists and diagrams for community sharing | 17/11/2026 | 17/11/2026 | https://aws.amazon.com/compliance/shared-responsibility-model/ <br> https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html |
| Wed | **Publishing 3 Posts on AWS Study Group VN & UI Polish:** <br> - Publish 3 AWS Cloud Security posts to the **AWS Study Group VN** Facebook group <br> - Polish mobile cart sheet transitions, preserve keyboard focus when updating dish quantities, and add WAI-ARIA arrow-key tab switching | 18/11/2026 | 18/11/2026 | https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html |
| Thu | **Cross-Checking Frontend Calls Against All 8 Backend Lambdas:** <br> - Verify Guest routes `/v1/guest/sessions`, `/v1/guest/menu`, `/v1/guest/orders` and Staff routes `/v1/staff/tables`, `/v1/staff/bills`, `/v1/staff/kitchen/*`, `/v1/staff/ingredients`, `/v1/staff/inventory/*`, `/v1/staff/finance/*`, and `/v1/staff/audit-logs` against Backend response payloads | 19/11/2026 | 19/11/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-rest-api.html |
| Fri | **Checking Secret Hygiene & Pushing `FrontEnd/` to Team GitHub:** <br> - Confirm `config.js` keeps clean `<your-cognito-domain>`, `<your-app-client-id>`, and `<your-user-pool-id>` placeholders with no live account IDs, then push all 24 `FrontEnd/` files to the shared team repository | 20/11/2026 | 20/11/2026 | https://000079.awsfcaj.com/ |

### Week 10 Achievements

* Had 3 posts on **AWS Shared Responsibility**, **S3 Data Security**, **IAM Least Privilege**, and **CloudTrail** approved in **AWS Study Group VN**.
* Delivered a responsive, accessible **SecureTable** web UI across phones and desktops.
* Confirmed all 24 `FrontEnd/` files match our 8 Lambda functions with zero exposed secrets on GitHub.
