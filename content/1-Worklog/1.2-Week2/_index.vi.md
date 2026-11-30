---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2

* Tự dựng Custom VPC chia Public và Private Subnet trên 2 Availability Zones.
* Hiểu cách hoạt động của Route Table, Internet Gateway, NAT Gateway, Security Group và Network ACL.
* Bật thử VPC Flow Logs, thực hành VPC Peering và xem tổng quan Site-to-Site VPN.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Ôn cách chia dải IP CIDR từ `10.0.0.0/16` <br> - Tạo Custom VPC cùng cặp Public và Private Subnet trên 2 AZ ở `ap-southeast-1` | 21/09/2026 | 21/09/2026 | [000003 - Subnets](https://000003.awsfcaj.com/1-introduce/1.1-subnets/) <br> [000003 - Create VPC](https://000003.awsfcaj.com/3-prerequisite/3.1-createvpc/) |
| 3 | - Gắn Internet Gateway và tách Public Route Table với Private Route Table <br> - Kiểm tra lại đường đi trên VPC Resource Map để tránh gắn nhầm subnet | 22/09/2026 | 22/09/2026 | [000003 - Route Table](https://000003.awsfcaj.com/3-prerequisite/3.4-createroutetable/) <br> [000003 - VPC Resource Map](https://000003.awsfcaj.com/2-firewallinvpc/2.3-vpc-resource-map/) |
| 4 | - So sánh Security Group stateful với Network ACL stateless <br> - Bật VPC Flow Logs để xem thử bản ghi `ACCEPT` và `REJECT` | 23/09/2026 | 23/09/2026 | [000003 - Security Group](https://000003.awsfcaj.com/2-firewallinvpc/2.1-securitygroup/) <br> [000003 - Network ACLs](https://000003.awsfcaj.com/2-firewallinvpc/2.2-networkacls/) <br> [000003 - VPC Flow Logs](https://000003.awsfcaj.com/3-prerequisite/3.6-enablevpcflowlogs/) |
| 5 | - Dựng EC2 ở Public/Private Subnet và tạo NAT Gateway kèm Elastic IP <br> - Sửa lỗi Private EC2 không ra được mạng do thiếu route và test bằng Reachability Analyzer | 24/09/2026 | 24/09/2026 | [000003 - NAT Gateway](https://000003.awsfcaj.com/4-createec2server/4.3-natgateway/) <br> [000003 - Reachability Analyzer](https://000003.awsfcaj.com/4-createec2server/4.4-createreachabilityanalyzer/) |
| 6 | - Thực hành nối hai VPC bằng VPC Peering và cập nhật Route Tables <br> - Đọc qua mô hình Site-to-Site VPN rồi xóa sạch NAT Gateway, Elastic IP và VPC lab | 25/09/2026 | 25/09/2026 | [000019 - VPC Peering](https://000019.awsfcaj.com/4-vpcpeering/) <br> [000003 - Site-to-Site VPN](https://000003.awsfcaj.com/5-vpnsitetosite/5.2-vpnsitetosite/) <br> [000003 - Cleanup](https://000003.awsfcaj.com/6-cleanup/) |

### Kết quả đạt được tuần 2

* Tự dựng được Custom VPC đa AZ tách rõ Public và Private Subnet.
* Phân biệt được Security Group với Network ACL, biết đọc VPC Flow Logs và kiểm tra lỗi định tuyến qua Reachability Analyzer.
* Thực hành xong VPC Peering và xóa sạch NAT Gateway, Elastic IP cuối tuần.
