---
title: "Week 1 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives

* Familiarize with the workflow, rules, and training roadmap of the First Cloud AI Journey (FCAJ) program.
* Understand core Cloud Computing concepts, service models (IaaS, PaaS, SaaS), and the AWS Global Infrastructure.
* Set up an AWS Free Tier account, secure the Root account, and configure cost alerts with AWS Budgets.
* Learn and practice identity management and access control following the Principle of Least Privilege using AWS IAM and AWS CLI.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Orientation & Onboarding:** <br> - Read FCAJ program guidelines, working culture, and evaluation criteria <br> - Set up personal workspace (Git, Hugo, VS Code) and initialize the internship report site | 14/09/2026 | 14/09/2026 | https://cloudjourney.awsfcaj.com/ |
| Tue | **Cloud Fundamentals & AWS Global Infrastructure:** <br> - Study Cloud Computing concepts and the 6 core advantages of cloud adoption <br> - Explore AWS Global Infrastructure: Regions, Availability Zones (AZs), and Edge Locations <br> - Survey core service categories: Compute, Storage, Networking, Database, and Security | 15/09/2026 | 15/09/2026 | https://cloudjourney.awsfcaj.com/ <br> https://aws.amazon.com/about-aws/global-infrastructure/ |
| Wed | **AWS Account Creation & Cost Protection:** <br> - Register an AWS Free Tier account and verify payment details <br> - Enable Multi-Factor Authentication (Virtual MFA) for the Root user <br> - Configure AWS Budgets and Billing Alarms to monitor usage thresholds | 16/09/2026 | 16/09/2026 | https://000001.awsfcaj.com/ <br> https://000007.awsfcaj.com/ |
| Thu | **Identity Management with AWS IAM:** <br> - Study AWS IAM components: Users, Groups, Roles, and JSON Policies <br> - Create an IAM Admin User to replace the Root User for daily administrative operations <br> - Configure IAM Password Policy and group-based permission assignments | 17/09/2026 | 17/09/2026 | https://000002.awsfcaj.com/ |
| Fri | **Switch Role & AWS CLI Practice:** <br> - Practice delegated access using IAM Roles and Switch Role <br> - Install AWS CLI v2, generate Access Keys, and configure profiles via `aws configure` <br> - Test CLI queries (`aws sts get-caller-identity`, `aws iam list-users`) and clean up test resources | 18/09/2026 | 18/09/2026 | https://000002.awsfcaj.com/ <br> https://000011.awsfcaj.com/ |

### Week 1 Achievements

* Understood the FCAJ training roadmap and the architecture of AWS Global Infrastructure (Regions, Availability Zones, Edge Locations).
* Created and secured a personal AWS account with Virtual MFA on the Root account and automated cost alerts via AWS Budgets.
* Mastered core AWS IAM concepts and applied the Principle of Least Privilege by isolating the Root account from daily operations.
* Configured and verified AWS CLI v2 alongside the AWS Management Console for efficient resource management.
