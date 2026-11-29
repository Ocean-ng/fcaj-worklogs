---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

* Study and synthesize official AWS documentation on the **Shared Responsibility Model**, **Amazon S3 data security**, and **IAM & AWS CloudTrail** to publish 3 study posts on **AWS Study Group VN**.
* Polish mobile responsiveness, stepper focus retention, and WAI-ARIA arrow-key tab navigation across the **SecureTable** Frontend.
* Cross-check every `/v1/guest/*` and `/v1/staff/*` endpoint contract and JSON response field against all 8 Backend Lambda functions before pushing the 24 `FrontEnd/` files to our shared GitHub repository.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Deep Dive into Shared Responsibility Model & IAM Least Privilege:** <br> - Studied how customer security responsibilities shift between infrastructure-level Amazon EC2 and managed storage on Amazon S3 <br> - Organized the 4 core identity practices from the AWS Well-Architected Security Pillar: Root MFA, temporary credentials via IAM Roles, and prefix-scoped Least Privilege policies | 16/11/2026 | 16/11/2026 | [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) <br> [AWS Docs - Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) <br> [AWS Docs - IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| Tue | **Amazon S3 Data Protection & AWS CloudTrail Event History Study:** <br> - Reviewed the 4 default S3 Block Public Access settings on new buckets, default SSE-S3 encryption at rest, and storage cost trade-offs when retaining noncurrent object versions with S3 Versioning <br> - Reviewed the 90-day management event lookup window in CloudTrail Event History and drafted my 3 community study notes | 17/11/2026 | 17/11/2026 | [AWS Docs - S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) <br> [AWS Docs - S3 Server-Side Encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html) <br> [AWS Docs - S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) <br> [AWS Docs - View CloudTrail Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| Wed | **Publishing 3 Posts on AWS Study Group VN & WAI-ARIA Tab Polish:** <br> - Published 3 AWS security study posts on the **AWS Study Group VN** Facebook community and received admin approval <br> - Refined `tabs()` in `ui.js` to support `ArrowLeft`, `ArrowRight`, `Home`, and `End` keys with `location.hash` sync, and preserved stepper button focus in `table.js` | 18/11/2026 | 18/11/2026 | [Blog 1 - S3 Data Security](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341017026663256) <br> [Blog 2 - Shared Responsibility Model](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341013596663599) <br> [Blog 3 - IAM & CloudTrail](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341006246664334) <br> [FrontEnd/ui.js#L210-L237](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/ui.js#L210-L237) <br> [FrontEnd/table.js#L71-L86](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/table.js#L71-L86) |
| Thu | **Cross-Checking REST API Contracts Against All 8 Lambda Functions:** <br> - Verified JSON request and response fields with our Backend teammates across `/v1/guest/sessions`, `/v1/guest/menu`, `/v1/guest/orders` and `/v1/staff/tables`, `/v1/staff/bills`, `/v1/staff/kitchen/*`, `/v1/staff/ingredients`, `/v1/staff/inventory/*`, `/v1/staff/finance/*`, `/v1/staff/audit-logs` | 19/11/2026 | 19/11/2026 | [SecureTable - Lambda Directory](https://github.com/Akvlol/SecureTable-source-code/tree/main/Lambda) <br> [AWS Docs - API Gateway Lambda Proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Fri | **Secret Hygiene Audit & Pushing All 24 `FrontEnd/` Files to Team GitHub:** <br> - Confirmed `config.js` contained only clean `<your-cognito-domain>`, `<your-app-client-id>`, and `<your-user-pool-id>` placeholders with zero real AWS IDs or credentials, then pushed all 24 `FrontEnd/` files to our team repository | 20/11/2026 | 20/11/2026 | [FrontEnd/config.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/config.js) <br> [SecureTable - FrontEnd Source Code](https://github.com/Akvlol/SecureTable-source-code/tree/main/FrontEnd) |

### Week 10 Achievements

* Published **3 approved AWS Security study posts** on the **AWS Study Group VN** community.
* Delivered smooth mobile drawers, preserved stepper focus, and WAI-ARIA keyboard tab support across **SecureTable**.
* Pushed all 24 `FrontEnd/` files cleanly synchronized with our 8 Backend Lambda functions and free of exposed credentials on GitHub.
