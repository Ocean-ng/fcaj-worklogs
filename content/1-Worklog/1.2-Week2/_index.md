---
title: "Week 2 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives

* Understand cloud networking architecture on AWS using Amazon VPC.
* Plan CIDR address ranges and separate Public Subnets from Private Subnets across multiple Availability Zones.
* Configure network routing using Route Tables, Internet Gateway, and NAT Gateway.
* Differentiate and configure network filtering with Security Groups and Network ACLs.
* Study private connectivity patterns using VPC Peering and AWS Site-to-Site VPN.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Amazon VPC Planning:** <br> - Study Amazon VPC concepts and CIDR subnetting such as `10.0.0.0/16` <br> - Design a Multi-AZ network layout with Public and Private Subnets <br> - Create a Custom VPC and Subnets on the AWS Management Console | 21/09/2026 | 21/09/2026 | https://000003.awsfcaj.com/ |
| Tue | **Routing & Internet Connectivity:** <br> - Study Route Table and Internet Gateway behavior <br> - Attach an Internet Gateway to the VPC and point `0.0.0.0/0` in the Public Route Table to it <br> - Enable Auto-assign Public IPv4 on Public Subnets | 22/09/2026 | 22/09/2026 | https://000003.awsfcaj.com/ |
| Wed | **Network Security with Security Groups & NACLs:** <br> - Compare stateful instance-level Security Groups against stateless subnet-level Network ACLs <br> - Configure Inbound and Outbound rules restricting source IPs and ports <br> - Test packet filtering behavior across ICMP, SSH, and HTTP traffic | 23/09/2026 | 23/09/2026 | https://000003.awsfcaj.com/ |
| Thu | **NAT Gateway for Private Subnets:** <br> - Allow Private Subnet instances to download OS updates outbound without exposing a public IP <br> - Provision a NAT Gateway in the Public Subnet with an Elastic IP <br> - Update the Private Route Table to send outbound traffic through the NAT Gateway | 24/09/2026 | 24/09/2026 | https://000003.awsfcaj.com/ |
| Fri | **VPC Peering & Site-to-Site VPN:** <br> - Connect two VPCs privately via VPC Peering and update route tables in both directions <br> - Review AWS Site-to-Site VPN components including Virtual Private Gateway and Customer Gateway <br> - Delete the NAT Gateway, Elastic IP, and lab resources immediately after testing to avoid idle charges | 25/09/2026 | 25/09/2026 | https://000019.awsfcaj.com/ <br> https://000003.awsfcaj.com/ |

### Week 2 Achievements

* Provisioned a Multi-AZ Custom VPC cleanly separating public resources from private workloads.
* Understood packet routing across Route Tables, Internet Gateways, and NAT Gateways.
* Combined subnet-level NACLs with instance-level Security Groups and understood how stateful vs. stateless rules affect troubleshooting.
* Gained foundational knowledge of inter-VPC connectivity with VPC Peering and hybrid links via Site-to-Site VPN.
