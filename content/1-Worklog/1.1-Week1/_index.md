---
title: "Week 1 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives

* Get familiar with the internship rules, grading rubric, and self-paced lab workflow of the First Cloud AI Journey program.
* Create an AWS Free Tier account, enable Virtual MFA on the Root User, configure cost alerts with AWS Budgets, and review the support case workflow in AWS Support.
* Complete the 5 service exploration tasks to claim additional hands-on credits and note high-cost services to avoid leaving active under the Free Plan.
* Practice Least Privilege access control using AWS IAM, Console Switch Role, and AWS CLI v2.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **FCAJ Onboarding & Report Site Setup:** <br> - Reviewed the program schedule, rules, and mandatory 7-section report structure of First Cloud AI Journey <br> - Installed Git, Hugo, and VS Code locally, cloned the Learn Theme template, and tested `hugo server` in both Vietnamese and English <br> - Read the comparison between AWS Free Tier Free Plan and Paid Plan accounts | 14/09/2026 | 14/09/2026 | [Cloud Journey - 8. FCJ Workforce](https://cloudjourney.awsfcaj.com/8-fcjworkforce/) <br> [Cloud Journey - 1. Explore AWS](https://cloudjourney.awsfcaj.com/1-explore/) <br> [000001 - 2. Free Plan vs Paid Plan](https://000001.awsfcaj.com/2-so-s%C3%A1nh-chi-ti%E1%BA%BFt-free-plan-vs-paid-plan/) |
| Tue | **AWS Account Creation, Root MFA & Budget Alerts:** <br> - Registered my personal AWS account for the initial $100 credit and enabled Virtual MFA on the Root User via an authenticator app <br> - Created a Cost Budget with email threshold notifications <br> - Explored AWS Support plans and severity selection when opening a support request | 15/09/2026 | 15/09/2026 | [000001 - 3. Claim $100 AWS Credit](https://000001.awsfcaj.com/3-chi%E1%BA%BFn-l%C6%B0%E1%BB%A3c-nh%E1%BA%ADn-%C4%91%E1%BB%A7-200-credit/) <br> [AWS Docs - Enable Virtual MFA for Root](https://docs.aws.amazon.com/IAM/latest/UserGuide/enable-virt-mfa-for-root.html) <br> [000007 - 2. Create Cost Budget](https://000007.awsfcaj.com/2-cost-budgets/) <br> [000009 - 3.1 Create Support Request](https://000009.awsfcaj.com/3-manage-cases/3.1-create-request/) |
| Wed | **5 Credit Tasks & High-Cost Service Checklist:** <br> - Completed the 5 onboarding tasks in the AWS Console covering EC2 launch, Amazon Bedrock Playground prompts, AWS Budgets verification, a sample AWS Lambda function, and a test database terminated right after credit confirmation <br> - Noted hourly-billed resources such as NAT Gateways, unattached Elastic IPs, and idle RDS instances so credits are not drained during upcoming labs | 16/09/2026 | 16/09/2026 | [000001 - 4. Earn $100 More with 5 Activities](https://000001.awsfcaj.com/4-h%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/) <br> [000001 - 6. Services to Avoid on Free Plan](https://000001.awsfcaj.com/6-danh-s%C3%A1ch-s%C3%A1t-th%E1%BB%A7-credit-c%E1%BA%A7n-tr%C3%A1nh/) <br> [000001 - 8. Learning Roadmap with Free Tier](https://000001.awsfcaj.com/8-roadmap-h%E1%BB%8Dc-aws-v%E1%BB%9Bi-free-tier/) |
| Thu | **AWS IAM Users, Groups & Password Policy Lab:** <br> - Studied the JSON structure of IAM Policies including `Effect`, `Action`, `Resource`, and `Condition` <br> - Set up an Account Password Policy requiring strong character rules, then created `AdminGroup` and `AdminUser` for daily lab work instead of signing in as Root | 17/09/2026 | 17/09/2026 | [000002 - 1.2 IAM Policy](https://000002.awsfcaj.com/1-introduction/1.2-iam-policy/) <br> [000002 - 2.1 Create Admin Group](https://000002.awsfcaj.com/2-create-admin-user-and-group/2.1-create-admin-group/) <br> [000002 - 2.2 Create Admin User](https://000002.awsfcaj.com/2-create-admin-user-and-group/2.2-create-admin-user/) <br> [AWS Docs - IAM Password Policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_passwords_account-policy.html) |
| Fri | **IAM Switch Role, AWS CLI v2 Setup & Cleanup:** <br> - Created `OperatorUser` and practiced assuming temporary privileges via Console Switch Role <br> - Installed AWS CLI v2 on Windows, configured my profile in `ap-southeast-1` with `aws configure`, verified caller identity via `aws sts get-caller-identity`, and deleted test IAM users and roles | 18/09/2026 | 18/09/2026 | [000002 - 4.3 Switch Role](https://000002.awsfcaj.com/4-switch-roles/4.3-switchrole/) <br> [000002 - 5. Clean up resources](https://000002.awsfcaj.com/5-cleanup/) <br> [000011 - 3. Install AWS CLI](https://000011.awsfcaj.com/3-installcli/) <br> [000011 - 7. AWS CLI with IAM](https://000011.awsfcaj.com/7-iam/) <br> [AWS CLI - sts get-caller-identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) |

### Week 1 Achievements

* Set up my local bilingual Hugo report repository and understood the FCAJ internship schedule and requirements.
* Created my AWS account, secured the Root User with MFA, claimed the extra exploration credits, and enabled automated email budget alerts.
* Separated everyday lab operations into a group-managed IAM User, understood JSON IAM Policy syntax, and practiced temporary role switching.
* Configured AWS CLI v2 targeting `ap-southeast-1` and built the habit of cleaning up lab resources right after each session.
