---
title: "Week 2 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives

* Build a Multi-AZ Custom VPC splitting Public and Private Subnets.
* Understand Route Tables, Internet Gateway, NAT Gateway, Security Groups, and Network ACLs.
* Enable VPC Flow Logs, practice VPC Peering, and review Site-to-Site VPN basics.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Reviewed CIDR subnetting from `10.0.0.0/16` <br> - Created a Custom VPC with Public and Private Subnets across 2 AZs in `ap-southeast-1` | 21/09/2026 | 21/09/2026 | [000003 - Subnets](https://000003.awsfcaj.com/1-introduce/1.1-subnets/) <br> [000003 - Create VPC](https://000003.awsfcaj.com/3-prerequisite/3.1-createvpc/) |
| Tue | - Attached an Internet Gateway and separated Public and Private Route Tables <br> - Checked subnet associations on VPC Resource Map | 22/09/2026 | 22/09/2026 | [000003 - Route Table](https://000003.awsfcaj.com/3-prerequisite/3.4-createroutetable/) <br> [000003 - VPC Resource Map](https://000003.awsfcaj.com/2-firewallinvpc/2.3-vpc-resource-map/) |
| Wed | - Compared stateful Security Groups with stateless Network ACLs <br> - Enabled VPC Flow Logs to inspect `ACCEPT` and `REJECT` packet logs | 23/09/2026 | 23/09/2026 | [000003 - Security Group](https://000003.awsfcaj.com/2-firewallinvpc/2.1-securitygroup/) <br> [000003 - Network ACLs](https://000003.awsfcaj.com/2-firewallinvpc/2.2-networkacls/) <br> [000003 - VPC Flow Logs](https://000003.awsfcaj.com/3-prerequisite/3.6-enablevpcflowlogs/) |
| Thu | - Launched Public/Private EC2 instances and a NAT Gateway with an Elastic IP <br> - Fixed a missing Private Route Table association and verified paths with Reachability Analyzer | 24/09/2026 | 24/09/2026 | [000003 - NAT Gateway](https://000003.awsfcaj.com/4-createec2server/4.3-natgateway/) <br> [000003 - Reachability Analyzer](https://000003.awsfcaj.com/4-createec2server/4.4-createreachabilityanalyzer/) |
| Fri | - Connected two VPCs via VPC Peering and updated Route Tables <br> - Read Site-to-Site VPN architecture and deleted NAT Gateway, Elastic IP, and lab VPCs | 25/09/2026 | 25/09/2026 | [000019 - VPC Peering](https://000019.awsfcaj.com/4-vpcpeering/) <br> [000003 - Site-to-Site VPN](https://000003.awsfcaj.com/5-vpnsitetosite/5.2-vpnsitetosite/) <br> [000003 - Cleanup](https://000003.awsfcaj.com/6-cleanup/) |

### Week 2 Achievements

* Built a Multi-AZ Custom VPC isolating public and private subnets.
* Distinguished Security Groups from Network ACLs, inspected VPC Flow Logs, and debugged routes using Reachability Analyzer.
* Completed the VPC Peering lab and deleted NAT Gateway and Elastic IP before the weekend.
