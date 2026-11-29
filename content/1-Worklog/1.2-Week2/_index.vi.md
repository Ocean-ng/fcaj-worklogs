---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2

* Nắm cách quy hoạch dải IP CIDR và chia tách Public Subnet với Private Subnet trải trên nhiều Availability Zones trong Amazon VPC.
* Thực hành cấu hình bảng định tuyến Route Tables, Internet Gateway và kiểm tra sơ đồ kết nối qua VPC Resource Map.
* Phân biệt cơ chế lọc gói tin của Security Group với Network ACL, đồng thời bật thử VPC Flow Logs để quan sát lưu lượng mạng bị chặn hoặc cho phép.
* Thực hành tạo NAT Gateway, kiểm tra đường đi bằng Reachability Analyzer, nối hai mạng qua VPC Peering và tìm hiểu kiến trúc Site-to-Site VPN.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Quy hoạch CIDR & Tạo Custom VPC, Subnets:** <br> - Ôn lại cách chia subnet từ dải `10.0.0.0/16` và lưu ý 5 địa chỉ IP đầu/cuối do AWS giữ riêng trong mỗi subnet <br> - Tạo Custom VPC kèm cặp Public Subnet và Private Subnet nằm trên 2 Availability Zones tại `ap-southeast-1` | 21/09/2026 | 21/09/2026 | [000003 - 1.1 Subnets](https://000003.awsfcaj.com/1-introduce/1.1-subnets/) <br> [000003 - 3.1 Create VPC](https://000003.awsfcaj.com/3-prerequisite/3.1-createvpc/) <br> [000003 - 3.2 Create Subnet](https://000003.awsfcaj.com/3-prerequisite/3.2-createsubnet/) <br> [AWS Docs - Configure Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) |
| 3 | **Cấu hình Internet Gateway & Bảng định tuyến Route Tables:** <br> - Gắn Internet Gateway vào Custom VPC và tách riêng Public Route Table với Private Route Table <br> - Trỏ tuyến `0.0.0.0/0` trên Public Route Table ra Internet Gateway, sau đó mở VPC Resource Map đối chiếu lại từng liên kết để tránh gán nhầm subnet nội bộ ra ngoài | 22/09/2026 | 22/09/2026 | [000003 - 1.2 Route Table](https://000003.awsfcaj.com/1-introduce/1.2-routetable/) <br> [000003 - 1.3 Internet Gateway](https://000003.awsfcaj.com/1-introduce/1.3-internetgateway/) <br> [000003 - 2.3 VPC Resource Map](https://000003.awsfcaj.com/2-firewallinvpc/2.3-vpc-resource-map/) <br> [000003 - 3.3 Create Internet Gateway](https://000003.awsfcaj.com/3-prerequisite/3.3-createigw/) <br> [000003 - 3.4 Create Route Table](https://000003.awsfcaj.com/3-prerequisite/3.4-createroutetable/) |
| 4 | **Thực hành Security Group, Network ACL & Bật VPC Flow Logs:** <br> - So sánh tính chất Stateful của Security Group với Stateless của Network ACL bằng cách thử chặn chiều Ephemeral Ports trên NACL <br> - Bật VPC Flow Logs cho VPC vừa tạo để tập đọc các bản ghi `ACCEPT` và `REJECT` phục vụ việc kiểm tra gói tin dưới góc nhìn mạng và an toàn thông tin | 23/09/2026 | 23/09/2026 | [000003 - 2.1 Security Group](https://000003.awsfcaj.com/2-firewallinvpc/2.1-securitygroup/) <br> [000003 - 2.2 Network ACLs](https://000003.awsfcaj.com/2-firewallinvpc/2.2-networkacls/) <br> [000003 - 3.5 Create Security Group](https://000003.awsfcaj.com/3-prerequisite/3.5-createsecuritygroup/) <br> [000003 - 3.6 Enable VPC Flow Logs](https://000003.awsfcaj.com/3-prerequisite/3.6-enablevpcflowlogs/) <br> [AWS Docs - VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/fl-overview.html) |
| 5 | **Triển khai EC2, NAT Gateway & Gỡ lỗi định tuyến:** <br> - Tạo máy chủ EC2 ở Public Subnet và Private Subnet, đặt NAT Gateway kèm Elastic IP tại Public Subnet <br> - Xử lý lỗi máy Private ban đầu không tải được gói cập nhật do quên gắn Private Subnet vào đúng Private Route Table, sau đó kiểm chứng lại đường đi bằng VPC Reachability Analyzer | 24/09/2026 | 24/09/2026 | [000003 - 4.1 Create EC2 Server](https://000003.awsfcaj.com/4-createec2server/4.1-createec2/) <br> [000003 - 4.2 Test Connection](https://000003.awsfcaj.com/4-createec2server/4.2-connectec2/) <br> [000003 - 4.3 Create NAT Gateway](https://000003.awsfcaj.com/4-createec2server/4.3-natgateway/) <br> [000003 - 4.4 Reachability Analyzer](https://000003.awsfcaj.com/4-createec2server/4.4-createreachabilityanalyzer/) |
| 6 | **Thực hành VPC Peering, đọc Site-to-Site VPN & Dọn sạch tài nguyên:** <br> - Tạo kết nối VPC Peering giữa hai VPC không trùng dải CIDR, cập nhật Route Tables hai chiều và thử kiểm tra phân giải tên miền nội bộ <br> - Đọc mô hình kết nối Site-to-Site VPN với Virtual Private Gateway và Customer Gateway, rồi xóa ngay NAT Gateway, giải phóng Elastic IP và xóa toàn bộ lab trước cuối tuần | 25/09/2026 | 25/09/2026 | [000019 - 4. Create Peering Connection](https://000019.awsfcaj.com/4-vpcpeering/) <br> [000019 - 5. Route Tables](https://000019.awsfcaj.com/5-routetables/) <br> [000019 - 6. Cross-Peer DNS](https://000019.awsfcaj.com/6-crosspeerdns/) <br> [000003 - 5.2 Configure VPN Connection](https://000003.awsfcaj.com/5-vpnsitetosite/5.2-vpnsitetosite/) <br> [000003 - 6. Cleaning Up Resources](https://000003.awsfcaj.com/6-cleanup/) |

### Kết quả đạt được trong tuần 2

* Tự dựng hoàn chỉnh mạng Custom VPC đa vùng khả dụng, tách rõ vùng mạng công khai và vùng mạng riêng tư trên AWS Console.
* Biết cách kiểm tra bảng định tuyến qua VPC Resource Map, dùng Reachability Analyzer khi kết nối lỗi và đọc bản ghi `ACCEPT` / `REJECT` trong VPC Flow Logs.
* Phân biệt rõ cách hoạt động của Security Group và Network ACL ở cả chiều gói tin đi vào lẫn gói tin phản hồi.
* Thực hành xong VPC Peering và xóa kịp thời NAT Gateway cùng Elastic IP để không bị trừ phí ngầm cuối tuần.
