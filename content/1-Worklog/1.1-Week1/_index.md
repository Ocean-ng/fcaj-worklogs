---
title: "Week 1 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives

* Review FCAJ internship rules and set up my bilingual Hugo report site.
* Create an AWS Free Tier account, enable Root MFA, configure AWS Budgets, and complete the 5 credit tasks.
* Practice basic AWS IAM permissions, Switch Role, and AWS CLI v2 setup.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Read FCAJ program guidelines and the 7-section report structure <br> - Installed Git, Hugo, and VS Code and tested the bilingual template <br> - Compared AWS Free Plan and Paid Plan limits | 14/09/2026 | 14/09/2026 | [Cloud Journey - FCJ Workforce](https://cloudjourney.awsfcaj.com/8-fcjworkforce/) <br> [000001 - Free vs Paid Plan](https://000001.awsfcaj.com/2-so-s%C3%A1nh-chi-ti%E1%BA%BFt-free-plan-vs-paid-plan/) |
| Tue | - Created my AWS Free Tier account for $100 credit and enabled Root Virtual MFA <br> - Set up a Cost Budget with email alerts <br> - Checked AWS Support plans and case creation steps | 15/09/2026 | 15/09/2026 | [000001 - Claim $100 Credit](https://000001.awsfcaj.com/3-chi%E1%BA%BFn-l%C6%B0%E1%BB%A3c-nh%E1%BA%ADn-%C4%91%E1%BB%A7-200-credit/) <br> [AWS Docs - Root Virtual MFA](https://docs.aws.amazon.com/IAM/latest/UserGuide/enable-virt-mfa-for-root.html) <br> [000007 - Cost Budget](https://000007.awsfcaj.com/2-cost-budgets/) |
| Wed | - Completed the 5 extra credit tasks: EC2, Bedrock Playground, Budgets, Lambda, and RDS, then deleted test resources <br> - Listed credit-draining services to avoid leaving on: NAT Gateway, idle Elastic IP, RDS | 16/09/2026 | 16/09/2026 | [000001 - 5 Credit Tasks](https://000001.awsfcaj.com/4-h%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/) <br> [000001 - Services to Avoid](https://000001.awsfcaj.com/6-danh-s%C3%A1ch-s%C3%A1t-th%E1%BB%A7-credit-c%E1%BA%A7n-tr%C3%A1nh/) |
| Thu | - Read IAM Policy JSON syntax <br> - Set Account Password Policy and created `AdminGroup` and `AdminUser` instead of using Root | 17/09/2026 | 17/09/2026 | [000002 - IAM Policy](https://000002.awsfcaj.com/1-introduction/1.2-iam-policy/) <br> [000002 - Create Admin User](https://000002.awsfcaj.com/2-create-admin-user-and-group/2.2-create-admin-user/) |
| Fri | - Tested Switch Role with `OperatorUser` and cleaned up lab users <br> - Installed AWS CLI v2, ran `aws configure` for `ap-southeast-1`, and tested `aws sts get-caller-identity` | 18/09/2026 | 18/09/2026 | [000002 - Switch Role](https://000002.awsfcaj.com/4-switch-roles/4.3-switchrole/) <br> [000011 - Install AWS CLI](https://000011.awsfcaj.com/3-installcli/) <br> [AWS CLI - sts get-caller-identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) |

### Week 1 Achievements

* Set up my local bilingual Hugo report site and created an AWS account protected with Root MFA and Budgets.
* Claimed extra onboarding credits and noted resources that must be cleaned up right after labs.
* Separated daily work into an IAM Admin User, practiced Switch Role, and configured AWS CLI v2.
