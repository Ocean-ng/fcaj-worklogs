---
title: "Blog 5"
date: 2026-11-30
weight: 5
chapter: false
pre: " <b> 3.5. </b> "
---

# Tự động hóa tác vụ theo thời gian trên AWS với Amazon EventBridge Scheduler

* **Nơi đăng:** [Bài viết trên nhóm Facebook AWS Study Group VN](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351200155644943)
* **Tác giả:** Thúy Nga

---

Trong quá trình làm dự án thực tế như gửi báo cáo doanh thu cuối ngày, xuất bản sao lưu dữ liệu hàng tuần, thu hồi phiên truy cập hết hạn hay hủy gói dịch vụ khi đến kỳ, bài toán hẹn giờ chạy tác vụ xuất hiện rất thường xuyên. Nếu giữ một máy chủ EC2 chạy 24/7 chỉ để vận hành `crontab`, hệ thống vừa tốn chi phí nhàn rỗi, vừa dễ gặp rủi ro gián đoạn nếu máy chủ đó gặp sự cố.

**Amazon EventBridge Scheduler** giúp giải quyết bài toán này theo hướng Serverless hoàn toàn, quản lý tập trung từ vài tác vụ định kỳ của dự án nhỏ đến hàng triệu lịch chạy độc lập mà không cần quản trị máy chủ.

![Kiến trúc lập lịch theo thời gian với Amazon EventBridge Scheduler, AWS Lambda và DynamoDB](/images/3-BlogsPosted/blog5-eventbridge-scheduler.png)

### 1. Điểm đáng chú ý khi dùng EventBridge Scheduler

* **Hỗ trợ cả lịch định kỳ và lịch chạy một lần tự hủy:** Ngoài biểu thức `cron()` và `rate()`, ứng dụng có thể dùng AWS Lambda tạo lịch chạy một lần `at(yyyy-mm-ddThh:mm:ss)` cho từng sự kiện cụ thể và bật chế độ tự động xóa lịch `ActionAfterCompletion = DELETE` ngay sau khi hoàn tất.
* **Hỗ trợ múi giờ địa phương:** Cho phép chọn trực tiếp múi giờ như `Asia/Ho_Chi_Minh` thay vì phải tự quy đổi thủ công sang giờ UTC.
* **Gọi trực tiếp hơn 270 dịch vụ AWS:** Không chỉ kích hoạt AWS Lambda, Scheduler còn có thể gọi thẳng API của Amazon SNS, SQS, Step Functions hoặc gọi lệnh `ExportTableToPointInTime` của DynamoDB.

### 2. Đảm bảo độ tin cậy và phân quyền an toàn

* **Retry Policy & Dead-Letter Queue:** Nếu hàm Lambda đích gặp lỗi tạm thời lúc lịch kích hoạt, Scheduler tự động thử lại theo cấu hình và đẩy sự kiện thất bại vào hàng đợi Amazon SQS DLQ để không bị mất tác vụ ngầm.
* **Flexible Time Window:** Với các báo cáo hoặc bản sao lưu không bắt buộc phải chạy chính xác từng giây `00:00:00`, bật khoảng thời gian linh hoạt như 15 phút giúp dàn đều tải, tránh gây nghẽn đột ngột cho bảng DynamoDB hoặc cơ sở dữ liệu phía sau.
* **Phân quyền IAM tối thiểu:** Mỗi lịch sử dụng IAM Execution Role riêng chỉ cấp quyền gọi đúng ARN của hàm Lambda hoặc tài nguyên mục tiêu cần thiết.

### Checklist khi áp dụng vào dự án

* Bật tự động xóa sau khi chạy với `ActionAfterCompletion = DELETE` đối với các lịch chạy một lần để tránh tồn đọng tài nguyên cũ.
* Cấu hình đúng múi giờ nghiệp vụ `Asia/Ho_Chi_Minh` cho các lịch tổng hợp báo cáo ngày hoặc tuần.
* Gắn SQS Dead-Letter Queue và theo dõi cảnh báo lỗi trên CloudWatch cho các tác vụ quan trọng như backup dữ liệu.
* Thiết kế hàm Lambda có tính Idempotent để nếu có retry thì kết quả dữ liệu vẫn nhất quán, không bị ghi trùng.

### Tài liệu tham khảo

1. [Introducing Amazon EventBridge Scheduler - AWS Compute Blog](https://aws.amazon.com/blogs/compute/introducing-amazon-eventbridge-scheduler/)
2. [What is Amazon EventBridge Scheduler? - User Guide](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
3. [Managing schedule retries and dead-letter queues - EventBridge Scheduler User Guide](https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule-dlq.html)
4. [Identity and Access Management for Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/security-iam.html)

`#AWS` `#Serverless` `#EventBridge` `#AWSLambda`

---

### Hình ảnh bài đăng trên AWS Study Group VN

![Bài đăng Blog 5 phần 1 trên AWS Study Group VN](/images/3-BlogsPosted/blog5-fb-post-1.jpg)

![Bài đăng Blog 5 phần 2 trên AWS Study Group VN](/images/3-BlogsPosted/blog5-fb-post-2.jpg)
