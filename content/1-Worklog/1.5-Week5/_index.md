---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives

* Complete core Serverless labs across Lambda, API Gateway, DynamoDB, and Amazon Cognito.
* Practice AWS WAF, CloudFront with S3 Origin, CloudWatch Logs, and AWS X-Ray.
* Study Amazon SNS and the AWS Well-Architected Framework.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Built a Lambda writing to DynamoDB with scoped IAM permissions <br> - Connected a static frontend to API Gateway REST methods, tested via Postman, and cleaned up | 12/10/2026 | 12/10/2026 | [000078 - Write Data by Lambda](https://000078.awsfcaj.com/3-write-data-to-dynaomodb/3-2-write-data-by-lambda/) <br> [000079 - Front-end Deployment](https://000079.awsfcaj.com/2-front-end-deployment/) <br> [000079 - Test APIs with Front-end](https://000079.awsfcaj.com/6-test-front-end/) |
| Tue | - Created an Amazon Cognito User Pool protecting API Gateway and Lambda <br> - Tested sign-in from the sample frontend and cleaned up resources | 13/10/2026 | 13/10/2026 | [000081 - Create User Pool](https://000081.awsfcaj.com/2-create-user-pool/) <br> [000081 - Test with Front-end](https://000081.awsfcaj.com/4-test-front-end/) <br> [000081 - Clean Up](https://000081.awsfcaj.com/5-cleanup/) |
| Wed | - Built an AWS WAF Web ACL with Managed Rules and a sample Custom Rule <br> - Enabled Request Logging to inspect blocked requests, then deleted lab resources | 14/10/2026 | 14/10/2026 | [000026 - Web ACL Managed Rules](https://000026.awsfcaj.com/3-useawswaf/3.1-createswebacl/) <br> [000026 - Request Logging](https://000026.awsfcaj.com/3-useawswaf/3.5-logging/) <br> [000026 - Cleanup](https://000026.awsfcaj.com/4-cleanup/) |
| Thu | - Tested serving static S3 content through CloudFront and cleaned up <br> - Debugged Lambda logs in CloudWatch, created an Alarm, and checked X-Ray traces | 15/10/2026 | 15/10/2026 | [000094 - Configure CloudFront](https://000094.awsfcaj.com/1.3-c%E1%BA%A5u-h%C3%ACnh-amazon-cloudfront/) <br> [000085 - CloudWatch Logs](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-1-cloudwatch-log/) <br> [000085 - X-Ray Trace](https://000085.awsfcaj.com/3-x-ray-trace/) |
| Fri | - Reviewed Amazon SNS Fan-Out and message filtering <br> - Read Security and Cost Optimization pillars in Well-Architected ahead of topic selection | 16/10/2026 | 16/10/2026 | [000059 - Create SNS Topic](https://000059.awsfcaj.com/4-createsnstopic/) <br> [AWS Docs - Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) <br> [AWS Docs - Cost Optimization](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html) |

### Week 5 Achievements

* Completed foundational Serverless labs spanning Frontend, CloudFront, API Gateway, Lambda, DynamoDB, Cognito, and AWS WAF.
* Practiced reading WAF logs, Lambda CloudWatch Logs, and X-Ray traces.
* Reviewed Well-Architected security and cost guidelines before choosing our project.
