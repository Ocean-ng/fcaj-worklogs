---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives

* Complete foundational Serverless labs connecting a static Frontend to Amazon API Gateway, AWS Lambda, Amazon DynamoDB, and Amazon Cognito authentication.
* Study the **AWS Well-Architected Framework** and Serverless Applications Lens guidelines in preparation for our team project.
* Survey operational pain points in a small 10-table restaurant, finalize the **SecureTable** proposal on **AWS Serverless** in `ap-southeast-1` with a $7.60/month budget estimate, and assign clear responsibilities across all 4 team members.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Serverless Lambda, API Gateway & Frontend Labs:** <br> - Completed the lab writing records from AWS Lambda into DynamoDB with scoped IAM permissions <br> - Practiced connecting a static web frontend to Amazon API Gateway REST methods, tested requests in Postman and the browser, and cleaned up lab resources | 12/10/2026 | 12/10/2026 | [000078 - 3.2 Write Data by Lambda](https://000078.awsfcaj.com/3-write-data-to-dynaomodb/3-2-write-data-by-lambda/) <br> [000079 - 2. Front-end Deployment](https://000079.awsfcaj.com/2-front-end-deployment/) <br> [000079 - 4.1 Create API Methods](https://000079.awsfcaj.com/4-config-api-gw/4-1-create-methods/) <br> [000079 - 6. Test APIs with Front-end](https://000079.awsfcaj.com/6-test-front-end/) |
| Tue | **Cognito Authentication Lab & Well-Architected Review:** <br> - Completed the Amazon Cognito User Pool lab and tested frontend sign-in before calling protected API routes <br> - Read the Security Pillar and Cost Optimization Pillar of the AWS Well-Architected Framework ahead of our team architecture meeting | 13/10/2026 | 13/10/2026 | [000081 - 2. Create User Pool](https://000081.awsfcaj.com/2-create-user-pool/) <br> [000081 - 4. Test with Front-end](https://000081.awsfcaj.com/4-test-front-end/) <br> [AWS Docs - Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) <br> [AWS Docs - Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html) |
| Wed | **Team Problem Survey & Serverless Architecture Selection:** <br> - Discussed everyday issues in a small 10-table eatery such as misread paper order slips, unspotted ingredient shortages during peak hours, and manual end-of-day cash reconciliation <br> - Compared running 24/7 EC2 + RDS + NAT Gateway resources against a **100% AWS Serverless** design using S3, CloudFront, API Gateway REST, 8 Lambda functions, 13 DynamoDB tables, Cognito, EventBridge Scheduler, and SNS to stay well under $10/month | 14/10/2026 | 14/10/2026 | [AWS Docs - Serverless Web Applications](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html) <br> [AWS Pricing Calculator](https://calculator.aws/) <br> [000060 - 1.1 DynamoDB Core Components](https://000060.awsfcaj.com/1-introduce/1.1-corecomponentsofamazondynamodb/) |
| Thu | **4-Member Role Split & User Workflow Mapping:** <br> - Finalized team responsibilities: I took ownership of **Guest and Staff Frontend development, browser-side auth/XSS hardening, private S3 + CloudFront OAC deployment, and product Demo recording** <br> - Mapped screen-level actions for account-free QR Guests and the 4 Cognito Staff groups `RECEPTION`, `KITCHEN`, `INVENTORY`, and `ADMIN` | 15/10/2026 | 15/10/2026 | [AWS Docs - Cognito User Pool Groups](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-user-groups.html) <br> [AWS Docs - API Gateway Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Fri | **Static Table QR Risk Discussion, $7.60 Estimate & Proposal Review:** <br> - Agreed on mitigating fixed table QR abuse by issuing a Guest Session token only when Reception has opened an active `OPEN` bill for that table and rejecting orders once closed <br> - Reviewed the `SecureTable_Architecture` diagram, verified the $7.60/month estimate for ~40,000 REST API requests, and proofread the bilingual Proposal | 16/10/2026 | 16/10/2026 | [AWS Docs - API Gateway Lambda Proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) <br> [AWS Docs - DynamoDB Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) <br> [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) |

### Week 5 Achievements

* Practiced end-to-end Serverless frontend-to-API integration with API Gateway, Lambda, DynamoDB, and Cognito User Pools.
* Finalized the **SecureTable** team proposal in `ap-southeast-1` with a lean $7.60/month Serverless cost plan.
* Clarified my Frontend, UI security, S3/CloudFront deployment, and Demo responsibilities alongside the exact user flows for Week 6 UI implementation.
