---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives

* Study Amazon EC2 virtual servers including instance families, Amazon Machine Images, Key Pairs, and User Data scripts.
* Manage block storage using Amazon EBS Volumes and Snapshots alongside shared file storage on Amazon EFS.
* Practice administering Private Subnet EC2 instances securely via AWS Systems Manager Session Manager without opening port 22.
* Learn traffic distribution and automatic scaling with Application Load Balancer and EC2 Auto Scaling.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Amazon EC2 & User Data Automation:** <br> - Review EC2 instance families and pricing options <br> - Launch Amazon Linux 2023 and Windows Server EC2 instances <br> - Write User Data scripts to install and start Nginx/Apache automatically on boot | 28/09/2026 | 28/09/2026 | https://000004.awsfcaj.com/ |
| Tue | **Amazon EBS Storage & AWS Cloud & AI Day 2026 Watch Party:** <br> - Attach `gp3` EBS volumes, take EBS Snapshots, and build Custom AMIs <br> - Attend *"AWS Cloud & AI Day 2026 - HCMC Watch Party"* at the AWS Vietnam office on the 26th floor of Bitexco to learn about Agentic AI and cloud modernization | 29/09/2026 | 29/09/2026 | https://000004.awsfcaj.com/ <br> https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html |
| Wed | **Secure Administration with SSM Session Manager:** <br> - Compare traditional Bastion Hosts with AWS Systems Manager Session Manager <br> - Create an IAM Role with `AmazonSSMManagedInstanceCore` attached to EC2 <br> - Open shell sessions to Private Subnet EC2 instances directly in the browser without Inbound Port 22 or SSH keys | 30/09/2026 | 30/09/2026 | https://000058.awsfcaj.com/ |
| Thu | **Application Load Balancer & Auto Scaling:** <br> - Configure Application Load Balancer and Target Groups across subnets <br> - Set up Launch Templates and Auto Scaling Groups to scale EC2 instances based on CPU load | 01/10/2026 | 01/10/2026 | https://000006.awsfcaj.com/ |
| Fri | **AWS Fireside Chat Event & Resource Cleanup:** <br> - Attend *"Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam"* with Amazon CTO Dr. Werner Vogels at Bitexco <br> - Test instance replacement behind the ALB and clean up ASG, ALB, EC2 instances, and EBS resources | 02/10/2026 | 02/10/2026 | https://000006.awsfcaj.com/ |

### Week 3 Achievements

* Automated EC2 server bootstrapping with User Data and packaged reusable server environments as Custom AMIs.
* Practiced attaching, snapshotting, and restoring block storage with Amazon EBS.
* Adopted **AWS Systems Manager Session Manager** to eliminate SSH key exposure and keep Inbound Port 22 closed.
* Built a resilient web tier combining Application Load Balancer with EC2 Auto Scaling Groups.
