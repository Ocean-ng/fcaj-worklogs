---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives

* Study the core principles of the **AWS Well-Architected Framework** in preparation for the team project phase.
* Collaborate with teammates to survey small restaurant workflows and finalize the **SecureTable** project scope (an AWS Serverless Ingredient Management and QR Code Ordering System in `ap-southeast-1`).
* Define clear 4-member team responsibilities: taking ownership of **Frontend development (Guest & Staff UI), browser-side security integration, S3 + CloudFront hosting, and product Demo recording**.
* Review the team's architecture diagram, access model (account-free Guest + 4 Cognito Staff groups), and monthly budget estimate.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **AWS Well-Architected Framework Study:** <br> - Read overview documentation on the 6 AWS Well-Architected pillars, focusing on Security and Cost Optimization for small workloads | 12/10/2026 | 12/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html |
| Tue | **Team Problem Survey & Serverless Architecture Alignment:** <br> - Discuss operational pain points in ~10-table eateries (paper order mistakes, stock discrepancies, manual revenue tallying) <br> - Agree as a team on a **100% AWS Serverless** stack (S3, CloudFront, REST API Gateway, 8 Lambda functions, DynamoDB, Cognito, EventBridge Scheduler, SNS) to stay under $10/month | 13/10/2026 | 13/10/2026 | https://aws.amazon.com/serverless/ |
| Wed | **Team Role Allocation & User Flow Mapping:** <br> - Finalize responsibilities: taking charge of **Frontend Web, client-side auth/XSS protection, S3/CloudFront delivery, and Product Demo** <br> - Map screen interactions for `Guest` (QR ordering) and the 4 Cognito Staff groups: `RECEPTION`, `KITCHEN`, `INVENTORY`, and `ADMIN` | 14/10/2026 | 14/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html |
| Thu | **Reviewing Architecture Diagram & Budget Estimate:** <br> - Walk through browser-to-cloud request flows (**CloudFront + S3** -> **API Gateway / Cognito**) with teammates on `SecureTable_Architecture` <br> - Review the monthly cost estimate (~$7.60/month for 10 tables, ~40,000 REST API requests/month) referenced against AWS Pricing Calculator | 15/10/2026 | 15/10/2026 | https://calculator.aws/ |
| Fri | **QR Session Risk Review & Team Proposal Finalization:** <br> - Discuss static table QR security limitations with the team (binding Guest Sessions strictly to `OPEN` bills and enforcing authorization in Backend Lambdas) <br> - Proofread the team's bilingual Vietnamese/English **Proposal** document | 16/10/2026 | 16/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html |

### Week 5 Achievements

* Clarified **SecureTable**'s functional scope and my exact responsibilities within the team (Frontend UI, S3/CloudFront delivery, and Product Demo).
* Understood the cost and operational rationale behind choosing **AWS Serverless** (~$7.60/month demo budget) over always-on EC2/RDS servers.
* Mapped user journeys for QR guests and all 4 staff groups in preparation for Week 6 UI design.
