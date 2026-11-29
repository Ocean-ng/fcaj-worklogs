---
title: "Week 4 Worklog"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives

* Survey everyday pain points in our parents' work together as a team to identify practical ideas for an AWS web application.
* Practice object storage management on Amazon S3 using Bucket Versioning and automated storage tier transitions with Lifecycle Rules.
* Secure S3 data using Block Public Access, CloudFront-restricted access, default SSE-S3 encryption, and time-limited Pre-signed URLs.
* Deploy a relational Amazon RDS database inside Private Subnets with Security Group chaining from the application tier, and practice database backups.
* Learn NoSQL key design on Amazon DynamoDB covering Partition Keys, Sort Keys, Global Secondary Indexes, and On-Demand vs. Provisioned capacity modes.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Team Problem Discovery Survey & Amazon S3 Lab:** <br> - Met with teammates to survey day-to-day difficulties in our parents' work to spark practical ideas for a real-world AWS web application <br> - Created an S3 Bucket in `ap-southeast-1`, tested object recovery under Bucket Versioning, and configured a Lifecycle Rule to transition and expire old object versions | 05/10/2026 | 05/10/2026 | [000057 - 2.1 Create S3 Bucket](https://000057.awsfcaj.com/2-prerequiste/2.1-creates3bucket/) <br> [000057 - 2.2 Upload Data](https://000057.awsfcaj.com/2-prerequiste/2.2-uploaddata/) <br> [000057 - 8. Bucket Versioning](https://000057.awsfcaj.com/8-versioning/) <br> [AWS Docs - S3 Lifecycle Management](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| Tue | **S3 Block Public Access, CloudFront Delivery & Pre-signed URLs:** <br> - Kept all 4 Block All Public Access toggles active on S3 while serving static files through Amazon CloudFront <br> - Compared default SSE-S3 encryption against SSE-KMS and generated a short-lived Pre-signed URL via AWS CLI to share a private object safely | 06/10/2026 | 06/10/2026 | [000057 - 7.1 Block All Public Access](https://000057.awsfcaj.com/7-cloudfront/7.1-block_all_public_access/) <br> [000057 - 7.2 Configure CloudFront](https://000057.awsfcaj.com/7-cloudfront/7.2-configure_amazon_cloudfront/) <br> [000011 - 5. AWS CLI with Amazon S3](https://000011.awsfcaj.com/5-s3/) <br> [AWS Docs - S3 Pre-signed URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html) |
| Wed | **Provisioning Amazon RDS in Private Subnets:** <br> - Studied high-availability failover in Multi-AZ deployments versus read scaling with Read Replicas <br> - Created a DB Subnet Group spanning Private Subnets, launched an RDS instance, and locked the database Security Group to accept traffic only from the EC2 application Security Group | 07/10/2026 | 07/10/2026 | [000005 - 2.2 Create Security Group](https://000005.awsfcaj.com/2-prerequiste/2.2-create-ec2-sg/) <br> [000005 - 2.3 Create DB Subnet Group](https://000005.awsfcaj.com/2-prerequiste/2.3-create-rds-subnet-group/) <br> [000005 - 3. Create RDS Instance](https://000005.awsfcaj.com/3-create-rds/) <br> [AWS Docs - RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) |
| Thu | **EC2-to-RDS App Connection, DB Snapshots & RDS Cleanup:** <br> - Deployed the sample application on EC2 connected to the private RDS instance to verify read/write queries <br> - Took a manual DB Snapshot, reviewed Automated Backups and Point-in-Time Recovery, and deleted both the RDS and EC2 instances right after testing | 08/10/2026 | 08/10/2026 | [000005 - 4. Launch EC2 Instance](https://000005.awsfcaj.com/4-create-ec2/) <br> [000005 - 5. Application Deployment](https://000005.awsfcaj.com/5-deploy-app/) <br> [000005 - 6. Backup and Restore](https://000005.awsfcaj.com/6-backup/) <br> [000005 - 7. Clean Up Resources](https://000005.awsfcaj.com/7-cleanup/) |
| Fri | **Hands-on NoSQL with Amazon DynamoDB:** <br> - Studied Partition Key, Sort Key, Global Secondary Index design, and On-Demand versus Provisioned capacity modes <br> - Created sample DynamoDB tables via Console and AWS CloudShell, compared targeted `Query` calls on base keys and GSIs against full table `Scan`, and cleaned up lab tables | 09/10/2026 | 09/10/2026 | [000060 - 1.2 Primary Key](https://000060.awsfcaj.com/1-introduce/1.2-primarykey/) <br> [000060 - 1.3 Secondary Index](https://000060.awsfcaj.com/1-introduce/1.3-secondaryindexes/) <br> [000060 - 1.6 Read/Write Capacity Mode](https://000060.awsfcaj.com/1-introduce/1.6-readwritecapacitymode/) <br> [000060 - 2.1.8 Query GSI](https://000060.awsfcaj.com/2-prerequiste/2.1-useawsmanagementconsole/2.1.8-querytheglobalsecondaryindex/) <br> [000060 - 4. Clean Up Resource](https://000060.awsfcaj.com/4-cleanupresource/) |

### Week 4 Achievements

* Combined S3 Versioning with Lifecycle Rules and protected private buckets using Block Public Access, CloudFront delivery, and Pre-signed URLs.
* Successfully connected an EC2 application tier to an isolated Amazon RDS instance inside Private Subnets.
* Understood DynamoDB primary keys, Global Secondary Indexes, and `Query` access patterns, laying the groundwork for our team's Serverless project data model.
