---
title: "Blog 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

# Protecting Origins Behind Amazon CloudFront: Preventing Edge WAF Bypass

* **Published on:** [AWS Study Group VN Facebook Group Post](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351199092311716)
* **Author:** Thuy Nga

---

When deploying web applications on AWS, many systems place **Amazon CloudFront** and **AWS WAF** in front of the application to speed up content delivery and filter malicious requests such as SQL Injection, XSS, and HTTP floods. However, an easy misconfiguration to overlook is enabling protection on CloudFront while leaving direct access open to the backend Origin such as an S3 Bucket or an Application Load Balancer. If an attacker discovers the Origin URL or IP address, they can send requests straight to the Origin and bypass the edge AWS WAF entirely.

![Protecting Origins Behind Amazon CloudFront with AWS WAF and Secrets Manager](/images/3-BlogsPosted/blog4-cloudfront-waf-origin.png)

### 1. For Amazon S3 Origins: Use Origin Access Control

When hosting static web assets on S3, never open the bucket publicly. Instead, keep all 4 **S3 Block Public Access** settings active and connect CloudFront to S3 via **Origin Access Control**. CloudFront signs every request sent to S3 using SigV4, including support for AWS KMS-encrypted buckets, while the S3 Bucket Policy allows read access strictly to your specific CloudFront Distribution via the `AWS:SourceArn` condition.

### 2. For ALB or API Origins: Combine AWS WAF with Auto-Rotated `X-Origin-Verify` Headers

For dynamic origins such as an Application Load Balancer placed in Public Subnets, origin access can be locked down following the AWS reference flow:

* **Edge Inspection:** User traffic enters CloudFront first and is inspected by AWS WAF at the edge.
* **Secret Custom Header Injection:** When forwarding valid requests downstream, CloudFront automatically attaches a custom `X-Origin-Verify` header carrying a secret token.
* **Origin Verification:** A regional AWS WAF attached to the ALB checks the `X-Origin-Verify` header. Any request arriving directly from the Internet without this header or carrying the wrong value is rejected immediately. You can also restrict the ALB Security Group using the CloudFront Managed Prefix List.
* **Automatic Secret Rotation:** To avoid static secret exposure over time, AWS Secrets Manager paired with AWS Lambda rotates the secret periodically and updates both CloudFront and WAF synchronously with zero downtime.

### Quick Review Checklist

* Check whether external users can reach the S3 URL or ALB DNS name directly without going through CloudFront.
* Prefer Origin Access Control over legacy OAI for S3 Origins.
* For ALB Origins, combine Security Group restrictions via the CloudFront Managed Prefix List with `X-Origin-Verify` header rotation through Secrets Manager.
* Enable `Redirect HTTP to HTTPS` on CloudFront to encrypt all traffic in transit.

Edge security is only effective when the downstream Origin is locked down as well, guaranteeing that every request passes through the intended inspection path.

### References

1. [How to enhance Amazon CloudFront origin security with AWS WAF and AWS Secrets Manager - AWS Security Blog](https://aws.amazon.com/blogs/security/how-to-enhance-amazon-cloudfront-origin-security-with-aws-waf-and-aws-secrets-manager/)
2. [Restricting access to an Amazon S3 origin - Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
3. [Restricting access to Application Load Balancers - Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html)
4. [AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html)

`#AWS` `#CloudSecurity` `#CloudFront` `#AWSWAF`

---

### Post Screenshots on AWS Study Group VN

![Blog 4 Facebook Post Part 1 on AWS Study Group VN](/images/3-BlogsPosted/blog4-fb-post-1.jpg)

![Blog 4 Facebook Post Part 2 on AWS Study Group VN](/images/3-BlogsPosted/blog4-fb-post-2.jpg)
