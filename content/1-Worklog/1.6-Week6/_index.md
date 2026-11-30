---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives

* Practice AWS Cost Explorer filtering, IAM Region guardrails, and CloudTrail event lookup.
* Meet on `21/10/2026` to pick our **SecureTable Restaurant Management** project and split 4 team roles.
* Align on Serverless architecture and review the team Proposal.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Practiced filtering costs by service and Cost Allocation Tags in AWS Cost Explorer <br> - Reviewed IAM Policy conditions to restrict AWS Regions | 19/10/2026 | 19/10/2026 | [000034 - Cost Explorer](https://000034.awsfcaj.com/1-cost-explorer/) <br> [000034 - Cost Allocation Tags](https://000034.awsfcaj.com/5-cost-allocation-tags/) <br> [000004 - Restrict Region IAM](https://000004.awsfcaj.com/8-costusagegovernance/8.1-iamretrictregion/) |
| Tue | - Reviewed 90-day CloudTrail Event History lookup and S3 security guidelines <br> - Reviewed the survey ideas gathered on `05/10` with teammates | 20/10/2026 | 20/10/2026 | [AWS Docs - CloudTrail Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) <br> [AWS Docs - S3 Security](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) |
| Wed | - Selected **SecureTable Restaurant Management** for QR ordering and small eatery ingredient tracking <br> - Split 4 roles: I took **Frontend and Security** covering Guest/Staff UI, browser auth/XSS protection, S3 + CloudFront OAC/WAF security, and product Demo | 21/10/2026 | 21/10/2026 | [AWS Docs - Serverless Web Apps](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html) <br> [AWS Docs - Cognito Groups](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-user-groups.html) |
| Thu | - Compared EC2 + RDS costs with a sub-$10/month Serverless stack in `ap-southeast-1` <br> - Listed Guest QR flows and 4 Staff roles `RECEPTION`, `KITCHEN`, `INVENTORY`, and `ADMIN` | 22/10/2026 | 22/10/2026 | [AWS Pricing Calculator](https://calculator.aws/) <br> [AWS Docs - API Gateway Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Fri | - Read and checked the team Proposal written by our teammate Khang to catch any errors or mix-ups <br> - Planned starting our React + Vite Frontend in November | 23/10/2026 | 23/10/2026 | [AWS Shared Responsibility](https://aws.amazon.com/compliance/shared-responsibility-model/) <br> [GitHub - Team Repository](https://github.com/deniedp4kg/Restaurant_Management_AWS) |

### Week 6 Achievements

* Practiced Cost Explorer tracking, IAM Region restrictions, and CloudTrail inspection.
* Officially picked **SecureTable Restaurant Management** on `21/10/2026` and divided all 4 team roles.
* Reviewed the shared Proposal and planned UI design prep for Week 7.
