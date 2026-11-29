---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives

* Review the **AWS Well-Architected Framework** ahead of our team project phase.
* Survey small restaurant workflows with teammates and finalize the **SecureTable** topic - a serverless ingredient management and QR ordering system in `ap-southeast-1`.
* Define roles across our 4-member team: taking responsibility for **Guest and Staff Frontend UI, browser-side security, S3 + CloudFront hosting, and product Demo recording**.
* Review the architecture diagram, role boundaries, and monthly cost estimate together.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **AWS Well-Architected Framework Study:** <br> - Read overview documentation on the 6 Well-Architected pillars, focusing on Security and Cost Optimization for small workloads | 12/10/2026 | 12/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html |
| Tue | **Team Problem Survey & Serverless Architecture Alignment:** <br> - Discuss operational issues in ~10-table restaurants such as paper order mistakes, stock discrepancies, and manual revenue tracking <br> - Agree on an **AWS Serverless** stack using S3, CloudFront, REST API Gateway, 8 Lambda functions, DynamoDB, Cognito, EventBridge Scheduler, and SNS to stay under $10/month | 13/10/2026 | 13/10/2026 | https://aws.amazon.com/serverless/ |
| Wed | **Team Role Allocation & Screen Flow Mapping:** <br> - Finalize 4-person task ownership: taking charge of **Frontend Web, client-side auth/XSS protection, S3/CloudFront deployment, and Product Demo** <br> - Map screen workflows for QR guests and the 4 Cognito Staff groups: `RECEPTION`, `KITCHEN`, `INVENTORY`, and `ADMIN` | 14/10/2026 | 14/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html |
| Thu | **Reviewing Architecture Diagram & Budget Estimate:** <br> - Trace browser request paths through **CloudFront + S3** into **API Gateway and Cognito** on `SecureTable_Architecture` <br> - Check the $7.60/month demo estimate for 10 tables and ~40,000 monthly API requests using AWS Pricing Calculator | 15/10/2026 | 15/10/2026 | https://calculator.aws/ |
| Fri | **Static QR Risk Discussion & Proposal Review:** <br> - Discuss limitations of fixed table QR codes with teammates, binding Guest Sessions strictly to `OPEN` bills and enforcing checks in Backend Lambdas <br> - Proofread the team's Vietnamese and English **Proposal** | 16/10/2026 | 16/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html |

### Week 5 Achievements

* Defined **SecureTable**'s functional scope and my exact Frontend, S3/CloudFront, and Demo responsibilities within the team.
* Understood why **AWS Serverless** at an estimated $7.60/month fits small restaurant workloads better than always-on EC2/RDS servers.
* Mapped user journeys for QR diners and all 4 staff groups ahead of Week 6 UI implementation.
