---
title: "Blog 6"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 3.6. </b> "
---

# Generative AI Application Security: Enforcing Safety Controls with Amazon Bedrock Guardrails and IAM

* **Published on:** [AWS Study Group VN Facebook Group Post](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351201175644841)
* **Author:** Thuy Nga

---

When integrating Large Language Models into applications via **Amazon Bedrock**, security challenges extend beyond network rules or API Gateway controls to AI-specific risks: adversarial Prompt Injection and Jailbreak attempts, System Prompt Leakage, and accidental submission of sensitive personal data such as emails, phone numbers, or national IDs inside chat inputs.

**Amazon Bedrock Guardrails** acts as an inline safety control inspecting both model inputs and generated outputs. From a security governance standpoint, however, a practical question arises: how can we guarantee that no backend Lambda function or developer calls a model directly while forgetting to attach the Guardrail?

![IAM Policy-Based Enforcement for Amazon Bedrock Guardrails](/images/3-BlogsPosted/blog6-bedrock-guardrails-iam.jpg)

### 1. Core Filtering Layers in Amazon Bedrock Guardrails

* **Prompt Attack Filter:** Detects and blocks Prompt Injection and Jailbreak inputs attempting to bypass safety rules or trick the model into printing its System Prompt verbatim.
* **Sensitive Information Filters:** Automatically blocks or masks personal identifiers before prompts reach the model or before responses return to users.
* **Content Filters & Denied Topics:** Filters harmful content and restricts the assistant strictly to its intended business domain, declining out-of-scope sensitive topics.
* **Contextual Grounding Check:** Checks grounding against source context to reduce hallucinated answers in RAG pipelines.

### 2. Enforcing Guardrails via the `bedrock:GuardrailIdentifier` IAM Condition Key

Relying solely on reminders to pass the `guardrailIdentifier` parameter in application code leaves room for a single missed update to bypass safety filtering.

Amazon Bedrock supports locking the `bedrock:GuardrailIdentifier` condition directly inside the IAM Policy attached to the application's IAM Role or an AWS Organizations Service Control Policy:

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

* When an `InvokeModel` or `Converse` call includes the approved Guardrail ARN, the request executes normally.
* If a request omits the Guardrail or specifies the wrong version, AWS IAM denies the call upfront with `AccessDeniedException` before any input reaches the model.

### Checklist When Building GenAI Applications on AWS

* Never place API keys, secrets, or authorization logic inside System Prompts - enforce all access checks in backend code and AWS IAM.
* Enable Prompt Attack Filters and PII masking on Bedrock Guardrails for every user-facing AI feature.
* Use the `bedrock:GuardrailIdentifier` condition key in IAM Policies so every model invocation is forced through the approved Guardrail.
* Monitor Guardrail intervention logs in Amazon CloudWatch to spot Prompt Injection probing early.

### References

1. [Amazon Bedrock Guardrails announces IAM policy-based enforcement to deliver safe AI interactions - AWS Machine Learning Blog](https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-guardrails-announces-iam-policy-based-enforcement-to-deliver-safe-ai-interactions/)
2. [Stop harmful content in models using Amazon Bedrock Guardrails - Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html)
3. [Designing for the inevitable: System prompt leakage and mitigations in generative AI applications - AWS Security Blog](https://aws.amazon.com/blogs/security/designing-for-the-inevitable-system-prompt-leakage-and-mitigations-in-generative-ai-applications/)
4. [Detect prompt attacks with Content filters - Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-prompt-attack.html)

`#AWS` `#CloudSecurity` `#GenerativeAI` `#AmazonBedrock` `#IAM`

---

### Post Screenshots on AWS Study Group VN

![Blog 6 Facebook Post Part 1 on AWS Study Group VN](/images/3-BlogsPosted/blog6-fb-post-1.jpg)

![Blog 6 Facebook Post Part 2 on AWS Study Group VN](/images/3-BlogsPosted/blog6-fb-post-2.jpg)
