---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives

* Complete core Serverless hands-on labs connecting a static Frontend to Amazon API Gateway, AWS Lambda, Amazon DynamoDB, and Amazon Cognito authentication.
* Practice edge web protection with AWS WAF, static delivery through Amazon CloudFront + S3 Origin, and Serverless observability with CloudWatch Logs and AWS X-Ray.
* Study Amazon SNS messaging and the **AWS Well-Architected Framework** to prepare for team project selection in Week 6.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Serverless Lambda, API Gateway & Frontend Labs:** <br> - Built an AWS Lambda function writing to Amazon DynamoDB with a tightly scoped IAM Policy <br> - Connected a static frontend page to Amazon API Gateway REST methods, tested endpoints via Postman and the browser, and cleaned up lab resources | 12/10/2026 | 12/10/2026 | [000078 - 2.3 IAM Policy for Lambda](https://000078.awsfcaj.com/2-resize-image-function/2-3-create-policy-access-s3/) <br> [000078 - 3.2 Write Data by Lambda](https://000078.awsfcaj.com/3-write-data-to-dynaomodb/3-2-write-data-by-lambda/) <br> [000079 - 2. Front-end Deployment](https://000079.awsfcaj.com/2-front-end-deployment/) <br> [000079 - 4.1 Create API Methods](https://000079.awsfcaj.com/4-config-api-gw/4-1-create-methods/) <br> [000079 - 6. Test APIs with Front-end](https://000079.awsfcaj.com/6-test-front-end/) |
| Tue | **User Authentication Lab with Amazon Cognito:** <br> - Created an Amazon Cognito User Pool protecting API Gateway and Lambda routes and tested user sign-in from the sample frontend <br> - Removed the test User Pool, API Gateway, and Lambda functions after finishing the lab | 13/10/2026 | 13/10/2026 | [000081 - 2. Create User Pool](https://000081.awsfcaj.com/2-create-user-pool/) <br> [000081 - 3. Create API and Lambda](https://000081.awsfcaj.com/3-create-api-and-lambda-function/) <br> [000081 - 4. Test with Front-end](https://000081.awsfcaj.com/4-test-front-end/) <br> [000081 - 5. Clean Up](https://000081.awsfcaj.com/5-cleanup/) |
| Wed | **Web Application Firewall Lab with AWS WAF:** <br> - Deployed a sample web application, created a Web ACL with AWS Managed Rules, and configured a Custom Rule to filter malicious patterns <br> - Enabled Request Logging to inspect blocked and counted requests, then cleaned up the Web ACL and lab resources | 14/10/2026 | 14/10/2026 | [000026 - 2.2 Deploy Sample Web App](https://000026.awsfcaj.com/2-prepare/2.2-deploythesamplewebapp/) <br> [000026 - 3.1 Web ACLs with Managed Rules](https://000026.awsfcaj.com/3-useawswaf/3.1-createswebacl/) <br> [000026 - 3.2 Custom Rule](https://000026.awsfcaj.com/3-useawswaf/3.2-createcustomrule/) <br> [000026 - 3.5 Request Logging](https://000026.awsfcaj.com/3-useawswaf/3.5-logging/) <br> [000026 - 4. Resource Cleanup](https://000026.awsfcaj.com/4-cleanup/) |
| Thu | **CloudFront S3 Origin & Serverless Log Monitoring Labs:** <br> - Served a sample `index.html` from an S3 Bucket behind Amazon CloudFront and deleted the test distribution afterward <br> - Practiced debugging Lambda execution in CloudWatch Logs, setting CloudWatch Alarms, and inspecting end-to-end traces with AWS X-Ray | 15/10/2026 | 15/10/2026 | [000094 - 1.1 Create S3 Bucket](https://000094.awsfcaj.com/1.1-t%E1%BA%A1o-nh%C3%B3m-s3/) <br> [000094 - 1.3 Configure CloudFront](https://000094.awsfcaj.com/1.3-c%E1%BA%A5u-h%C3%ACnh-amazon-cloudfront/) <br> [000085 - 2.1 Debug with CloudWatch Logs](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-1-cloudwatch-log/) <br> [000085 - 3. Tracing with X-Ray](https://000085.awsfcaj.com/3-x-ray-trace/) <br> [000085 - 4. Cleanup](https://000085.awsfcaj.com/4-cleanup/) |
| Fri | **Amazon SNS Fan-Out & AWS Well-Architected Study:** <br> - Reviewed SNS Topic setup and Fan-Out message filtering patterns on Amazon SNS <br> - Studied the Security Pillar, Cost Optimization Pillar, and Serverless Web Applications Lens to help our team evaluate the ideas gathered since `05/10` | 16/10/2026 | 16/10/2026 | [000059 - 4. Create Amazon SNS Topic](https://000059.awsfcaj.com/4-createsnstopic/) <br> [000059 - 9. Test Fan-Out & Filtering](https://000059.awsfcaj.com/9-test/) <br> [AWS Docs - Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) <br> [AWS Docs - Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html) <br> [AWS Docs - Serverless Web Applications](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html) |

### Week 5 Achievements

* Completed foundational Serverless labs spanning static Frontend delivery, CloudFront, API Gateway, Lambda, DynamoDB, Amazon Cognito, and AWS WAF.
* Practiced reading WAF request logs, debugging Lambda executions in CloudWatch Logs, and tracing Serverless calls via AWS X-Ray.
* Built a solid grasp of **AWS Well-Architected** security and cost optimization principles ahead of team project selection in Week 6.
