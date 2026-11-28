---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

* Systematically study official AWS documentation on the **Shared Responsibility Model**, **Amazon S3 Data Security**, and **IAM & AWS CloudTrail** to author knowledge-sharing posts for the **AWS Study Group VN** community.
* Polish UI responsiveness, smooth sheet/toast transitions, and WAI-ARIA keyboard accessibility across the **SecureTable** Frontend.
* Cross-check every `/v1/guest/*` and `/v1/staff/*` REST API endpoint, JSON payload, and 4-group Staff permission boundary against the team's 8 Backend Lambda functions before publishing to the shared GitHub repository.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Deep-Dive into Shared Responsibility & IAM Security:** <br> - Study the AWS Well-Architected Security Pillar, Root user MFA protection, temporary credentials (IAM Roles / Federation), and Least-Privilege policy scoping | 16/11/2026 | 16/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html <br> https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html |
| Tue | **Studying Amazon S3 Security & AWS CloudTrail Scope:** <br> - Review S3 default protections (4 Block Public Access settings, SSE-S3 encryption at rest, S3 Versioning storage cost trade-offs) and 90-day CloudTrail Event History management-event coverage <br> - Draft practical checklists and diagrams for community sharing | 17/11/2026 | 17/11/2026 | https://aws.amazon.com/compliance/shared-responsibility-model/ <br> https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html |
| Wed | **Publishing 3 Posts on AWS Study Group VN & UI Polish:** <br> - Publish 3 AWS Cloud Security posts to the **AWS Study Group VN** Facebook group <br> - Refine **SecureTable** mobile bottom-sheet transitions, keyboard focus preservation across stepper updates, and WAI-ARIA tab navigation | 18/11/2026 | 18/11/2026 | https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html |
| Thu | **Cross-Checking Frontend Calls Against All 8 Backend Lambdas:** <br> - Audit every Guest route (`/v1/guest/sessions`, `/v1/guest/menu`, `/v1/guest/orders`) and Staff route (`/v1/staff/tables`, `/v1/staff/bills`, `/v1/staff/kitchen/*`, `/v1/staff/ingredients`, `/v1/staff/inventory/*`, `/v1/staff/finance/*`, `/v1/staff/audit-logs`) to match Backend response schemas 100% | 19/11/2026 | 19/11/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-rest-api.html |
| Fri | **Secret Hygiene Audit & Publishing `FrontEnd/` to Team GitHub:** <br> - Verify `config.js` contains only clean placeholders (`<your-cognito-domain>`, `<your-app-client-id>`, `<your-user-pool-id>`) with zero hardcoded account secrets, and publish all 24 static `FrontEnd/` files to the team repository | 20/11/2026 | 20/11/2026 | https://000079.awsfcaj.com/ |

### Week 10 Achievements

* Published 3 approved community posts on **AWS Shared Responsibility**, **S3 Data Security**, **IAM Least Privilege**, and **CloudTrail** in **AWS Study Group VN**.
* Delivered a polished, responsive, accessible **SecureTable** web interface across mobile and desktop screens.
* Verified 100% alignment between all 24 `FrontEnd/` files and the team's 8 Lambda functions with zero exposed credentials on GitHub.
