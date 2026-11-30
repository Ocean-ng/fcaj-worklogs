---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives

* Practice Amazon EC2, User Data, EBS Snapshots, and managing Private EC2 via SSM Session Manager without opening port 22.
* Set up Application Load Balancer, Auto Scaling Group, and query logs in CloudWatch.
* Attend 2 live events at the AWS Vietnam office on Floor 26 of Bitexco.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Launched Amazon Linux 2023 EC2 with an HTTP Security Group <br> - Added User Data to auto-install a web server on boot and verified it in the browser | 28/09/2026 | 28/09/2026 | [000004 - Launch Amazon Linux](https://000004.awsfcaj.com/4-launchlinuxinstance/4.1-createlinuxinstance/) <br> [AWS Docs - EC2 User Data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html) |
| Tue | - Attended *AWS Cloud & AI Day 2026 - HCMC Watch Party* at Level 26 Bitexco <br> - Practiced EBS Snapshots and Custom AMI creation in the evening, then cleaned up | 29/09/2026 | 29/09/2026 | [Event 1 - AWS Study Group VN Recap](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2292589671505992/) <br> [000004 - EBS Snapshots](https://000004.awsfcaj.com/5-amazonec2basic/5.2-createec2snapshot/) |
| Wed | - Attached `AmazonSSMManagedInstanceCore` and created 3 VPC Endpoints to access Private EC2 via SSM Session Manager without SSH keys <br> - Enabled Session Logs to S3 to inspect recorded shell commands | 30/09/2026 | 30/09/2026 | [000058 - VPC Endpoint](https://000058.awsfcaj.com/3-accessibilitytoinstances/3.2-private-instance/3.2.2-createvpcendpoint/) <br> [000058 - Session Logs](https://000058.awsfcaj.com/4-s3log/4.4-configsessionlogs/) |
| Thu | - Built a Launch Template, Application Load Balancer, and Auto Scaling Group <br> - Ran sample queries in CloudWatch Logs Insights and created a CloudWatch Alarm | 01/10/2026 | 01/10/2026 | [000006 - Load Balancer](https://000006.awsfcaj.com/4-setup-load-balancer/4.2-create-load-balancer/) <br> [000006 - Auto Scaling Group](https://000006.awsfcaj.com/6-create-auto-scaling-group/) <br> [000008 - Logs Insights](https://000008.awsfcaj.com/4-cloud-watch-logs/4.2-logs-insights/) |
| Fri | - Attended *Fireside Chat with Dr. Werner Vogels* starting at `08:30` at Level 26 Bitexco <br> - Tested ASG self-healing in the afternoon and cleaned up ALB, ASG, EC2, and VPC Endpoints | 02/10/2026 | 02/10/2026 | [Event 2 - Fireside Chat Dr. Werner](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2293508058080820/) <br> [000006 - Cleanup](https://000006.awsfcaj.com/8-cleanup/) <br> [000058 - Cleanup](https://000058.awsfcaj.com/6-cleanup/) |

### Week 3 Achievements

* Provisioned EC2 with User Data, took EBS Snapshots, and connected to Private EC2 safely via SSM Session Manager with S3 session logging.
* Learned how ALB, Auto Scaling Groups, and CloudWatch Logs Insights work together.
* Picked up practical architecture takeaways from 2 live AWS Vietnam events, especially *The Frugal Architect* mindset.
