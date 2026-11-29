---
title: "Week 4 Worklog"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives

* Practice object storage on Amazon S3 across Storage Classes, Versioning, and Lifecycle Policies.
* Configure Amazon S3 security controls: Block Public Access, Bucket Policies, Server-Side Encryption, and temporary Pre-signed URLs.
* Study managed relational databases with Amazon RDS and NoSQL databases with Amazon DynamoDB.
* Connect application servers on EC2 securely to Amazon RDS isolated in Private Subnets.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Object Storage with Amazon S3:** <br> - Study Buckets, Objects, Keys, and storage tiers including S3 Standard, Intelligent-Tiering, and Glacier <br> - Create an S3 Bucket, enable Object Versioning, and set Lifecycle Rules to transition older objects automatically | 05/10/2026 | 05/10/2026 | https://000057.awsfcaj.com/ |
| Tue | **S3 Security & Pre-signed URLs:** <br> - Review S3 Block Public Access and write JSON Bucket Policies scoped to specific IAM Principals <br> - Compare server-side encryption options SSE-S3 and SSE-KMS <br> - Generate short-lived Pre-signed URLs via AWS CLI to share objects without making the bucket public | 06/10/2026 | 06/10/2026 | https://000057.awsfcaj.com/ <br> https://000070.awsfcaj.com/ |
| Wed | **Managed Relational Databases with Amazon RDS:** <br> - Compare Multi-AZ Deployments for high availability against Read Replicas for read scaling <br> - Create a DB Subnet Group inside Private Subnets <br> - Launch an RDS MySQL/PostgreSQL instance and restrict its Security Group to accept traffic only from the App Server Security Group | 07/10/2026 | 07/10/2026 | https://000005.awsfcaj.com/ |
| Thu | **App-to-DB Connectivity & Backups:** <br> - Connect from an EC2 App Server to the Private Subnet RDS instance and create a sample schema <br> - Take manual DB Snapshots and review Automated Backups and Point-in-Time Recovery | 08/10/2026 | 08/10/2026 | https://000005.awsfcaj.com/ |
| Fri | **Amazon DynamoDB & Weekly Cleanup:** <br> - Study Partition Keys, Sort Keys, and On-Demand vs. Provisioned capacity modes in Amazon DynamoDB <br> - Create a DynamoDB table, test item queries, and delete the RDS instance and test S3 buckets | 09/10/2026 | 09/10/2026 | https://000060.awsfcaj.com/ |

### Week 4 Achievements

* Managed object retention and storage costs on Amazon S3 with Versioning and Lifecycle Policies.
* Kept S3 buckets private using Block Public Access, Bucket Policies, SSE-S3 encryption, and Pre-signed URLs.
* Isolated Amazon RDS inside Private Subnets with Security Group chaining from the application tier.
* Understood practical use cases comparing relational databases on Amazon RDS with serverless NoSQL on Amazon DynamoDB.
