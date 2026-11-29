---
title: "Week 2 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives

* Plan CIDR IP address ranges and isolate Public Subnets from Private Subnets across multiple Availability Zones in Amazon VPC.
* Configure Route Tables and an Internet Gateway, and verify network associations visually with the VPC Resource Map.
* Compare packet filtering between Security Groups and Network ACLs, and enable VPC Flow Logs to inspect accepted and rejected network traffic.
* Deploy a NAT Gateway, trace connectivity with Reachability Analyzer, connect two VPCs via VPC Peering, and study AWS Site-to-Site VPN architecture.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **CIDR Planning & Custom VPC / Subnet Creation:** <br> - Reviewed subnet sizing from `10.0.0.0/16` and the 5 reserved IP addresses per AWS subnet <br> - Created a Custom VPC with Public and Private Subnets spread across 2 Availability Zones in `ap-southeast-1` | 21/09/2026 | 21/09/2026 | [000003 - 1.1 Subnets](https://000003.awsfcaj.com/1-introduce/1.1-subnets/) <br> [000003 - 3.1 Create VPC](https://000003.awsfcaj.com/3-prerequisite/3.1-createvpc/) <br> [000003 - 3.2 Create Subnet](https://000003.awsfcaj.com/3-prerequisite/3.2-createsubnet/) <br> [AWS Docs - Configure Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) |
| Tue | **Internet Gateway & Route Table Configuration:** <br> - Attached an Internet Gateway to the Custom VPC and separated the Public Route Table from the Private Route Table <br> - Added the `0.0.0.0/0` route toward the Internet Gateway on the Public Route Table and cross-checked every subnet association on the VPC Resource Map | 22/09/2026 | 22/09/2026 | [000003 - 1.2 Route Table](https://000003.awsfcaj.com/1-introduce/1.2-routetable/) <br> [000003 - 1.3 Internet Gateway](https://000003.awsfcaj.com/1-introduce/1.3-internetgateway/) <br> [000003 - 2.3 VPC Resource Map](https://000003.awsfcaj.com/2-firewallinvpc/2.3-vpc-resource-map/) <br> [000003 - 3.3 Create Internet Gateway](https://000003.awsfcaj.com/3-prerequisite/3.3-createigw/) <br> [000003 - 3.4 Create Route Table](https://000003.awsfcaj.com/3-prerequisite/3.4-createroutetable/) |
| Wed | **Security Groups, Network ACLs & VPC Flow Logs:** <br> - Tested Stateful Security Group rules against Stateless Network ACL rules by observing blocked return traffic on Ephemeral Ports <br> - Enabled VPC Flow Logs on the lab VPC to read `ACCEPT` and `REJECT` flow records from a network defense and log analysis perspective | 23/09/2026 | 23/09/2026 | [000003 - 2.1 Security Group](https://000003.awsfcaj.com/2-firewallinvpc/2.1-securitygroup/) <br> [000003 - 2.2 Network ACLs](https://000003.awsfcaj.com/2-firewallinvpc/2.2-networkacls/) <br> [000003 - 3.5 Create Security Group](https://000003.awsfcaj.com/3-prerequisite/3.5-createsecuritygroup/) <br> [000003 - 3.6 Enable VPC Flow Logs](https://000003.awsfcaj.com/3-prerequisite/3.6-enablevpcflowlogs/) <br> [AWS Docs - VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/fl-overview.html) |
| Thu | **EC2 Instances, NAT Gateway & Route Debugging:** <br> - Launched test EC2 instances in both Public and Private Subnets and provisioned a NAT Gateway with an Elastic IP inside the Public Subnet <br> - Fixed an outbound connectivity issue caused by an unassociated Private Subnet route table, then verified the network path with VPC Reachability Analyzer | 24/09/2026 | 24/09/2026 | [000003 - 4.1 Create EC2 Server](https://000003.awsfcaj.com/4-createec2server/4.1-createec2/) <br> [000003 - 4.2 Test Connection](https://000003.awsfcaj.com/4-createec2server/4.2-connectec2/) <br> [000003 - 4.3 Create NAT Gateway](https://000003.awsfcaj.com/4-createec2server/4.3-natgateway/) <br> [000003 - 4.4 Reachability Analyzer](https://000003.awsfcaj.com/4-createec2server/4.4-createreachabilityanalyzer/) |
| Fri | **VPC Peering, Site-to-Site VPN Study & Resource Teardown:** <br> - Established a VPC Peering connection between two non-overlapping VPCs, added bidirectional routes, and tested Cross-Peer DNS resolution <br> - Read through the Site-to-Site VPN workflow with Virtual Private Gateway and Customer Gateway, then deleted the NAT Gateway, released the Elastic IP, and removed all lab VPCs before the weekend | 25/09/2026 | 25/09/2026 | [000019 - 4. Create Peering Connection](https://000019.awsfcaj.com/4-vpcpeering/) <br> [000019 - 5. Route Tables](https://000019.awsfcaj.com/5-routetables/) <br> [000019 - 6. Cross-Peer DNS](https://000019.awsfcaj.com/6-crosspeerdns/) <br> [000003 - 5.2 Configure VPN Connection](https://000003.awsfcaj.com/5-vpnsitetosite/5.2-vpnsitetosite/) <br> [000003 - 6. Cleaning Up Resources](https://000003.awsfcaj.com/6-cleanup/) |

### Week 2 Achievements

* Built a complete Multi-AZ Custom VPC separating public-facing resources from private subnets on the AWS Console.
* Practiced route inspection using VPC Resource Map, path troubleshooting with Reachability Analyzer, and reading `ACCEPT` / `REJECT` entries in VPC Flow Logs.
* Distinguished Stateful Security Groups from Stateless Network ACLs across both inbound requests and return traffic.
* Completed the VPC Peering lab and promptly deleted the NAT Gateway and Elastic IP so no idle charges accumulated over the weekend.
