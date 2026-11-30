---
title: "Blog 6"
date: 2026-11-30
weight: 6
chapter: false
pre: " <b> 3.6. </b> "
---

# Bảo mật ứng dụng Generative AI: Bắt buộc kiểm duyệt an toàn bằng Amazon Bedrock Guardrails và IAM

* **Nơi đăng:** [Bài viết trên nhóm Facebook AWS Study Group VN](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351201175644841)
* **Tác giả:** Thúy Nga

---

Khi tích hợp các mô hình ngôn ngữ lớn vào ứng dụng thông qua **Amazon Bedrock**, bài toán bảo mật không chỉ nằm ở tầng mạng hay API Gateway mà xuất hiện thêm những rủi ro đặc thù của AI: người dùng chèn câu lệnh thao túng mô hình như Prompt Injection hay Jailbreak, khai thác làm lộ câu lệnh hệ thống System Prompt Leakage hoặc vô tình gửi thông tin cá nhân nhạy cảm như email, số điện thoại, căn cước vào khung hội thoại.

**Amazon Bedrock Guardrails** đóng vai trò là lớp kiểm soát an toàn kiểm tra cả dữ liệu đầu vào lẫn phản hồi đầu ra của mô hình. Tuy nhiên, dưới góc độ quản trị bảo mật, một câu hỏi thực tế là: làm sao đảm bảo không một hàm backend hay lập trình viên nào gọi thẳng mô hình mà quên gắn Guardrail?

![Bắt buộc áp dụng Amazon Bedrock Guardrails bằng điều kiện IAM](/images/3-BlogsPosted/blog6-bedrock-guardrails-iam.jpg)

### 1. Các lớp lọc chính của Amazon Bedrock Guardrails

* **Prompt Attack Filter:** Phát hiện và chặn các câu lệnh Prompt Injection hoặc Jailbreak cố tình vượt qua quy tắc an toàn hay yêu cầu mô hình in lại nguyên văn System Prompt.
* **Sensitive Information Filters:** Tự động chặn hoặc che dấu thông tin định danh cá nhân trước khi đi vào mô hình hoặc trước khi trả kết quả về cho người dùng.
* **Content Filters & Denied Topics:** Lọc nội dung độc hại và giới hạn chatbot chỉ trả lời trong phạm vi nghiệp vụ cho phép, từ chối các chủ đề nhạy cảm ngoài phạm vi.
* **Contextual Grounding Check:** Hỗ trợ kiểm tra độ bám sát ngữ cảnh nguồn để giảm thiểu hiện tượng mô hình trả lời sai lệch trong các hệ thống RAG.

### 2. Khóa chặt bằng điều kiện IAM `bedrock:GuardrailIdentifier`

Nếu chỉ dựa vào việc nhắc nhở truyền tham số `guardrailIdentifier` trong code ứng dụng, một lần cập nhật thiếu sót vẫn có thể bỏ qua lớp bảo vệ này.

Amazon Bedrock hỗ trợ khóa điều kiện `bedrock:GuardrailIdentifier` ngay trong IAM Policy gắn vào IAM Role của ứng dụng hoặc Service Control Policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInvokeWithoutApprovedGuardrail",
      "Effect": "Deny",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream",
        "bedrock:Converse",
        "bedrock:ConverseStream"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "bedrock:GuardrailIdentifier": "arn:aws:bedrock:ap-southeast-1:123456789012:guardrail/abc123xyz"
        }
      }
    }
  ]
}
```

* Khi request gọi `InvokeModel` hoặc `Converse` có đính kèm đúng ARN của bộ Guardrail đã phê duyệt, lệnh gọi được thực thi bình thường.
* Nếu request thiếu Guardrail hoặc truyền sai phiên bản quy định, AWS IAM sẽ từ chối ngay từ đầu với lỗi `AccessDeniedException` trước khi dữ liệu chạm tới mô hình.

### Checklist khi xây dựng ứng dụng GenAI trên AWS

* Không bao giờ đặt API key, thông tin bí mật hoặc logic phân quyền vào trong System Prompt - mọi kiểm tra quyền truy cập phải thực hiện ở tầng Backend và IAM.
* Bật Prompt Attack Filter và lọc thông tin định danh cá nhân trên Bedrock Guardrails cho các tính năng AI mở ra cho người dùng.
* Dùng điều kiện `bedrock:GuardrailIdentifier` trong IAM Policy để bắt buộc mọi lệnh gọi mô hình đều đi qua Guardrail chuẩn.
* Theo dõi log can thiệp của Guardrail trên Amazon CloudWatch để phát hiện sớm các hành vi thử nghiệm tấn công Prompt Injection.

### Tài liệu tham khảo

1. [Amazon Bedrock Guardrails announces IAM policy-based enforcement to deliver safe AI interactions - AWS Machine Learning Blog](https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-guardrails-announces-iam-policy-based-enforcement-to-deliver-safe-ai-interactions/)
2. [Stop harmful content in models using Amazon Bedrock Guardrails - Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html)
3. [Designing for the inevitable: System prompt leakage and mitigations in generative AI applications - AWS Security Blog](https://aws.amazon.com/blogs/security/designing-for-the-inevitable-system-prompt-leakage-and-mitigations-in-generative-ai-applications/)
4. [Detect prompt attacks with Content filters - Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-prompt-attack.html)

`#AWS` `#CloudSecurity` `#GenerativeAI` `#AmazonBedrock` `#IAM`

---

### Hình ảnh bài đăng trên AWS Study Group VN

![Bài đăng Blog 6 phần 1 trên AWS Study Group VN](/images/3-BlogsPosted/blog6-fb-post-1.jpg)

![Bài đăng Blog 6 phần 2 trên AWS Study Group VN](/images/3-BlogsPosted/blog6-fb-post-2.jpg)
