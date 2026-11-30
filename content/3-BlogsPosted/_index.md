---
title: "Blogs Posted"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

> This section compiles **6 knowledge-sharing posts and study notes** on AWS Cloud Security, Serverless automation, and Generative AI safety written from official AWS documentation and published in the [AWS Study Group VN](https://www.facebook.com/groups/660548818043427/user/100016726392723) community.

### [Blog 1 - Exploring the Shared Responsibility Model and Amazon S3 Data Security](3.1-blog1/)
A study summary covering the **AWS Shared Responsibility Model** across Amazon EC2 and Amazon S3, focusing on **S3 Block Public Access**, default **SSE-S3** encryption at rest, and **S3 Versioning** storage cost considerations.

### [Blog 2 - AWS Shared Responsibility Model](3.2-blog2/)
A clear comparison between AWS responsibilities under **“Security of the Cloud”** and customer responsibilities under **“Security in the Cloud”** across EC2 instances and managed services like S3, paired with a design review checklist.

### [Blog 3 - AWS Security: Starting with Identity and Access Control](3.3-blog3/)
Four practical identity and access principles from the **AWS Well-Architected Security Pillar**: protecting the Root user with MFA, adopting federation and temporary IAM Role credentials, scoping **Least Privilege** down to S3 prefixes, and reviewing management events in **AWS CloudTrail**.

### [Blog 4 - Protecting Origins Behind Amazon CloudFront: Preventing Edge WAF Bypass](3.4-blog4/)
How to prevent attackers from bypassing CloudFront and hitting backend origins directly: enforcing **Origin Access Control** on private S3 buckets and pairing **AWS WAF with auto-rotated `X-Origin-Verify` headers via AWS Secrets Manager and Lambda** on Application Load Balancers.

### [Blog 5 - Time-Based Task Automation on AWS with Amazon EventBridge Scheduler](3.5-blog5/)
Replacing idle 24/7 cron servers with **Amazon EventBridge Scheduler**: managing recurring schedules and auto-deleting one-time schedules in local timezones such as `Asia/Ho_Chi_Minh`, backed by Retry Policies, SQS Dead-Letter Queues, and scoped IAM Execution Roles.

### [Blog 6 - Generative AI Application Security: Enforcing Safety Controls with Amazon Bedrock Guardrails and IAM](3.6-blog6/)
Addressing Prompt Injection and sensitive PII exposure when building with foundation models on AWS: configuring **Amazon Bedrock Guardrails** filters and enforcing the **`bedrock:GuardrailIdentifier`** IAM condition key so no model call can bypass safety checks.
