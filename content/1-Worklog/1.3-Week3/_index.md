---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives

* Launch Amazon EC2 instances, automate initial software setup with User Data, and back up storage via EBS Snapshots and Custom AMIs.
* Manage Private Subnet instances securely through AWS Systems Manager Session Manager with VPC Endpoints and S3 session logging without opening SSH port 22.
* Practice load distribution with Application Load Balancer, horizontal scaling with Auto Scaling Groups, and log querying in Amazon CloudWatch.
* Attend 2 in-person events at the AWS Vietnam office on Floor 26 of Bitexco: **AWS Cloud & AI Day 2026 Watch Party** and **Fireside Chat with Dr. Werner Vogels**.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Amazon EC2 Launch, User Data & Web Server Setup:** <br> - Launched an Amazon Linux 2023 EC2 instance in `ap-southeast-1` with a Security Group restricted to required HTTP traffic <br> - Wrote a User Data bootstrap script to install and start the web server automatically on first boot and verified the page in the browser | 28/09/2026 | 28/09/2026 | [000004 - 2.3 Security Group for Linux](https://000004.awsfcaj.com/2-prerequiste/2.3-createsecuritygrouplinux/) <br> [000004 - 4.1 Launch Amazon Linux](https://000004.awsfcaj.com/4-launchlinuxinstance/4.1-createlinuxinstance/) <br> [000004 - 6.1.1 Prepare LAMP Server](https://000004.awsfcaj.com/6-awsfcjmanagement-linux/6.1-lampserveronec2linux/6.1.1-preparethelampserver/) <br> [AWS Docs - EC2 User Data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html) |
| Tue | **AWS Cloud & AI Day 2026 Watch Party & EBS Snapshot Lab:** <br> - Attended *AWS Cloud & AI Day 2026 - HCMC Watch Party* at the AWS Vietnam office on Floor 26 of Bitexco, listening to sessions on Agentic AI, data foundations, and IAM access control when moving workloads to production <br> - Practiced creating EBS Snapshots and packaging a Custom AMI in the evening, then deregistered the AMI and deleted snapshots afterward | 29/09/2026 | 29/09/2026 | [Event 1 - AWS Study Group VN Recap](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2292589671505992/) <br> [000004 - 5.2 Create EBS Snapshots](https://000004.awsfcaj.com/5-amazonec2basic/5.2-createec2snapshot/) <br> [000004 - 5.3 Create Custom AMI](https://000004.awsfcaj.com/5-amazonec2basic/5.3-createcustomami/) <br> [AWS Docs - Create EBS Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-creating-snapshot.html) |
| Wed | **Private EC2 Administration via SSM Session Manager & Session Logs:** <br> - Attached an IAM Role with `AmazonSSMManagedInstanceCore` to a Private Subnet EC2 instance and created the 3 Interface VPC Endpoints `ssm`, `ssmmessages`, and `ec2messages` <br> - Opened an interactive browser shell without SSH keys or inbound port 22, and configured Session Logs delivery to S3 to inspect recorded shell commands | 30/09/2026 | 30/09/2026 | [000058 - 2.2 Create IAM Role](https://000058.awsfcaj.com/2-prerequiste/2.2-createiamrole/) <br> [000058 - 3.2.2 Create VPC Endpoint](https://000058.awsfcaj.com/3-accessibilitytoinstances/3.2-private-instance/3.2.2-createvpcendpoint/) <br> [000058 - 3.2.3 Connect Private EC2](https://000058.awsfcaj.com/3-accessibilitytoinstances/3.2-private-instance/3.2.3-connectec2/) <br> [000058 - 4.4 Monitor Session Logs](https://000058.awsfcaj.com/4-s3log/4.4-configsessionlogs/) |
| Thu | **Application Load Balancer, Auto Scaling & CloudWatch Logs:** <br> - Built a Launch Template, Target Group, and Application Load Balancer fronting an EC2 Auto Scaling Group <br> - Checked CPU metrics in Amazon CloudWatch, ran sample queries in CloudWatch Logs Insights, and configured a CloudWatch Alarm | 01/10/2026 | 01/10/2026 | [000006 - 3. Create Launch Template](https://000006.awsfcaj.com/3-create-launch-template/) <br> [000006 - 4.2 Create Load Balancer](https://000006.awsfcaj.com/4-setup-load-balancer/4.2-create-load-balancer/) <br> [000006 - 6. Create Auto Scaling Group](https://000006.awsfcaj.com/6-create-auto-scaling-group/) <br> [000008 - 4.2 CloudWatch Logs Insights](https://000008.awsfcaj.com/4-cloud-watch-logs/4.2-logs-insights/) <br> [000008 - 5. CloudWatch Alarms](https://000008.awsfcaj.com/5-cloud-watch-alarm/) |
| Fri | **Fireside Chat with Dr. Werner Vogels & Lab Cleanup:** <br> - Joined *Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam* on Floor 26 of Bitexco on Friday morning, taking notes on *The Frugal Architect* mindset of treating cost and security as first-class design constraints <br> - Verified Auto Scaling replacement behavior in the afternoon and deleted the ASG, ALB, VPC Endpoints, and test EC2 instances | 02/10/2026 | 02/10/2026 | [Event 2 - AWS Study Group VN Post](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2293508058080820/) <br> [000006 - 7.3 Test Dynamic Scaling](https://000006.awsfcaj.com/7-test-solutions/7.3-test-dynamic-scaling-solution/) <br> [000006 - 8. Cleanup Resources](https://000006.awsfcaj.com/8-cleanup/) <br> [000058 - 6. Cleanup Resources](https://000058.awsfcaj.com/6-cleanup/) |

### Week 3 Achievements

* Practiced EC2 provisioning with User Data scripts, EBS Snapshot backups, and Custom AMI creation.
* Connected to Private Subnet EC2 instances via **SSM Session Manager** over VPC Endpoints with port 22 closed, and recorded session command logs to S3 for auditability.
* Learned how Application Load Balancers, Auto Scaling Groups, CloudWatch Logs Insights, and CloudWatch Alarms work together.
* Gained valuable perspective from two live events at AWS Vietnam, especially Amazon CTO Dr. Werner Vogels' advice on cost-aware architecture and designing for failure.
