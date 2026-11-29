---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2

* Nắm vững kiến trúc mạng đám mây trên AWS qua dịch vụ Amazon VPC.
* Hiểu cách chia dải địa chỉ CIDR và tách biệt Public Subnet với Private Subnet trên nhiều Availability Zones.
* Thực hành cấu hình định tuyến bằng Route Tables, Internet Gateway và NAT Gateway.
* Phân biệt và thiết lập kiểm soát lưu lượng mạng với Security Groups và Network ACLs.
* Tìm hiểu mô hình kết nối mạng qua VPC Peering và AWS Site-to-Site VPN.

### Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|------|-----------|-------------|----------------|---------------|
| 2 | **Quy hoạch mạng Amazon VPC:** <br> - Tìm hiểu khái niệm Amazon VPC và cách chia dải CIDR như `10.0.0.0/16` <br> - Thiết kế sơ đồ mạng Multi-AZ gồm các Public Subnets và Private Subnets <br> - Thực hành tạo Custom VPC và Subnets trên AWS Console | 21/09/2026 | 21/09/2026 | https://000003.awsfcaj.com/ |
| 3 | **Định tuyến & Kết nối Internet:** <br> - Tìm hiểu cách hoạt động của Route Table và Internet Gateway <br> - Gắn Internet Gateway vào VPC và trỏ tuyến `0.0.0.0/0` trên Public Route Table ra Internet Gateway <br> - Bật tự động cấp IPv4 công khai cho Public Subnet | 22/09/2026 | 22/09/2026 | https://000003.awsfcaj.com/ |
| 4 | **Bảo mật tầng mạng với Security Group & NACL:** <br> - So sánh cơ chế Stateful ở mức máy chủ của Security Group với cơ chế Stateless ở mức Subnet của Network ACL <br> - Cấu hình Inbound/Outbound Rules giới hạn IP và cổng truy cập <br> - Thử chặn và mở gói tin ICMP, SSH, HTTP để quan sát kết quả | 23/09/2026 | 23/09/2026 | https://000003.awsfcaj.com/ |
| 5 | **NAT Gateway cho Private Subnet:** <br> - Tìm hiểu cách cho máy chủ trong Private Subnet tải bản vá từ Internet mà không lộ địa chỉ IP công khai <br> - Tạo NAT Gateway đặt tại Public Subnet kèm Elastic IP <br> - Cập nhật Private Route Table đưa lưu lượng đi ra qua NAT Gateway | 24/09/2026 | 24/09/2026 | https://000003.awsfcaj.com/ |
| 6 | **Kết nối VPC Peering & VPN:** <br> - Thực hành nối hai VPC bằng VPC Peering và cập nhật Route Tables hai chiều <br> - Đọc về kiến trúc AWS Site-to-Site VPN với Virtual Private Gateway và Customer Gateway <br> - Xóa ngay NAT Gateway, Elastic IP và tài nguyên lab sau khi làm xong để không phát sinh phí | 25/09/2026 | 25/09/2026 | https://000019.awsfcaj.com/ <br> https://000003.awsfcaj.com/ |

### Kết quả đạt được trong tuần 2

* Tự thiết kế và tạo hoàn chỉnh một Custom VPC chạy trên nhiều Availability Zones, tách rõ vùng mạng công cộng và vùng mạng nội bộ.
* Hiểu rõ luồng đi của gói tin qua Route Tables, Internet Gateway và NAT Gateway.
* Biết cách phối hợp Network ACL ở biên Subnet với Security Group trên từng máy chủ và phân biệt rõ Stateful với Stateless khi kiểm tra lỗi kết nối.
* Nắm được cách nối nhiều VPC qua VPC Peering và kết nối mạng doanh nghiệp qua Site-to-Site VPN.
