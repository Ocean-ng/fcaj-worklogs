---
title: "Week 4 Worklog"
date: 2026-11-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives

* Survey difficulties in our parents' work with teammates to discover AWS web app ideas.
* Practice Amazon S3 storage and security covering Versioning, Lifecycle, Block Public Access, and Pre-signed URLs.
* Deploy Amazon RDS inside Private Subnets and learn Amazon DynamoDB basics.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Surveyed day-to-day difficulties in our parents' work with teammates to find real AWS project ideas <br> - Created an S3 Bucket, tested Versioning recovery, and added a Lifecycle Rule | 05/10/2026 | 05/10/2026 | [000057 - Create S3 Bucket](https://000057.awsfcaj.com/2-prerequiste/2.1-creates3bucket/) <br> [000057 - Bucket Versioning](https://000057.awsfcaj.com/8-versioning/) <br> [AWS Docs - S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| Tue | - Kept Block All Public Access enabled on S3 while serving through CloudFront <br> - Compared SSE-S3 vs SSE-KMS and created a short-lived Pre-signed URL via CLI | 06/10/2026 | 06/10/2026 | [000057 - Block Public Access](https://000057.awsfcaj.com/7-cloudfront/7.1-block_all_public_access/) <br> [000011 - AWS CLI with S3](https://000011.awsfcaj.com/5-s3/) <br> [AWS Docs - S3 Pre-signed URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html) |
| Wed | - Compared RDS Multi-AZ failover with Read Replicas <br> - Created a Private DB Subnet Group, launched RDS, and restricted its Security Group to EC2 only | 07/10/2026 | 07/10/2026 | [000005 - DB Subnet Group](https://000005.awsfcaj.com/2-prerequiste/2.3-create-rds-subnet-group/) <br> [000005 - Create RDS](https://000005.awsfcaj.com/3-create-rds/) <br> [AWS Docs - RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) |
| Thu | - Connected EC2 to the private RDS database to verify reads and writes <br> - Took a DB Snapshot, reviewed PITR, and deleted RDS and EC2 after testing | 08/10/2026 | 08/10/2026 | [000005 - Deploy App](https://000005.awsfcaj.com/5-deploy-app/) <br> [000005 - Backup & Restore](https://000005.awsfcaj.com/6-backup/) <br> [000005 - Cleanup](https://000005.awsfcaj.com/7-cleanup/) |
| Fri | - Learned DynamoDB Partition Keys, Sort Keys, GSIs, and On-Demand vs Provisioned capacity <br> - Created a sample table, ran `Query` against a GSI, and cleaned up | 09/10/2026 | 09/10/2026 | [000060 - Primary Key](https://000060.awsfcaj.com/1-introduce/1.2-primarykey/) <br> [000060 - Query GSI](https://000060.awsfcaj.com/2-prerequiste/2.1-useawsmanagementconsole/2.1.8-querytheglobalsecondaryindex/) <br> [000060 - Cleanup](https://000060.awsfcaj.com/4-cleanupresource/) |

### Week 4 Achievements

* Gathered practical business pain points from our parents' work to help choose our team topic.
* Practiced S3 Versioning, Lifecycle Rules, Block Public Access, and Pre-signed URLs.
* Connected EC2 to private RDS and practiced DynamoDB GSI queries.
