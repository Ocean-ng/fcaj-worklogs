---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives

* Practice AWS cost visibility in Cost Explorer, service restriction guardrails via IAM Policy, and deeper CloudTrail and S3 security controls.
* Meet with the team on `21/10/2026` to officially select our **SecureTable Restaurant Management** project inspired by the `05/10` parent-work survey and divide roles among all 4 members.
* Align on the **AWS Serverless** architecture in `ap-southeast-1`, mitigate static table QR risks, review our $7.60/month cost plan, and read through our team's shared Proposal.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **AWS Cost Explorer Governance & IAM Region Restrictions:** <br> - Practiced filtering and grouping usage by service and organizing Cost Allocation Tags in AWS Cost Explorer <br> - Studied IAM Policy conditions to restrict allowed AWS Regions and instance families to avoid unintended charges | 19/10/2026 | 19/10/2026 | [000034 - 1. Cost Explorer Basics](https://000034.awsfcaj.com/1-cost-explorer/) <br> [000034 - 2. Filter and Group Costs](https://000034.awsfcaj.com/2-filter-and-group/) <br> [000034 - 5. Cost Allocation Tags](https://000034.awsfcaj.com/5-cost-allocation-tags/) <br> [000004 - 8.1 Restrict Usage by Region](https://000004.awsfcaj.com/8-costusagegovernance/8.1-iamretrictregion/) |
| Tue | **AWS CloudTrail Event History & Amazon S3 Security Study:** <br> - Studied how CloudTrail Event History records 90 days of management events per Region and reviewed Amazon S3 security best practices <br> - Compared pros and cons of the web app ideas gathered from our `05/10` survey to prepare for topic selection | 20/10/2026 | 20/10/2026 | [AWS Docs - View CloudTrail Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) <br> [AWS Docs - S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) <br> [AWS Docs - S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| Wed | **Selecting the SecureTable Restaurant Project & 4-Member Role Split:** <br> - Held our team meeting and officially selected **SecureTable - a QR ordering and ingredient management system for small restaurants** to address paper slip mistakes, stock drift, and manual revenue tallying <br> - Finalized our 4-member split: I took ownership of **Guest and Staff Frontend development, browser auth/XSS hardening, private S3 + CloudFront OAC deployment, and product Demo recording** | 21/10/2026 | 21/10/2026 | [AWS Docs - Serverless Web Applications](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html) <br> [AWS Docs - Cognito User Pool Groups](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-user-groups.html) <br> [AWS Docs - API Gateway Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Thu | **Serverless Architecture, $7.60 Estimate & Static QR Risk Design:** <br> - Compared 24/7 EC2 + RDS costs against **AWS Serverless** using S3, CloudFront, API Gateway REST, 8 Lambda functions, 13 DynamoDB tables, Cognito, EventBridge Scheduler, and SNS in `ap-southeast-1` to stay near $7.60/month <br> - Mapped actions for account-free QR Guests and the 4 Staff groups `RECEPTION`, `KITCHEN`, `INVENTORY`, and `ADMIN`, requiring an active `OPEN` bill before issuing any Guest Session | 22/10/2026 | 22/10/2026 | [AWS Pricing Calculator](https://calculator.aws/) <br> [AWS Docs - API Gateway Lambda Proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) <br> [AWS Docs - DynamoDB Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |
| Fri | **Reading & Checking Team Proposal and Frontend Planning:** <br> - Read and double-checked the `SecureTable_Architecture` diagram, milestone plan, and shared team Proposal authored by our teammate to prevent errors or mix-ups in system flows <br> - Agreed to start building our Frontend using React + Vite compiled for static S3 + CloudFront hosting in November after finalizing wireframes and API contracts | 23/10/2026 | 23/10/2026 | [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) <br> [AWS Docs - Restrict Access to S3 with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> [GitHub - Team Repository](https://github.com/deniedp4kg/Restaurant_Management_AWS) |

### Week 6 Achievements

* Practiced Cost Explorer analysis, IAM Region guardrails, and CloudTrail event inspection.
* Officially selected our **SecureTable Restaurant Management** project on `21/10/2026`, assigned clear 4-member roles, and aligned on our $7.60/month Serverless architecture in the team Proposal.
* Defined Frontend scope, browser security goals, and the Private S3 + CloudFront OAC hosting plan ahead of detailed design and November implementation.
