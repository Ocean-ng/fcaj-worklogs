---
title: "Week 11 Worklog"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

* Upload **SecureTable**'s static `FrontEnd/` files to a **private Amazon S3 Bucket** in `ap-southeast-1` and serve them through **Amazon CloudFront** with Origin Access Control, **AWS WAF** under the CloudFront Free Plan, and `/v1/*` API Gateway routing.
* Set live Cognito values in `config.js` and run full End-to-End integration tests with the whole team.
* Prepare the walkthrough script and sample data for **recording our team's product Demo over 28-29/11/2026**, and update my GitHub Pages report site.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Creating Private S3 Bucket & Uploading `FrontEnd/` Files:** <br> - Create a private S3 Bucket in `ap-southeast-1` with `ACLs disabled` and **Block all public access** enabled, leaving public Static Website Hosting off <br> - Upload all 24 `FrontEnd/` files with `index.html` at the root of the bucket | 23/11/2026 | 23/11/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html |
| Tue | **Configuring CloudFront OAC, AWS WAF & Live `config.js`:** <br> - Create a CloudFront Distribution under the **CloudFront Free Plan**, enable **AWS WAF**, connect the S3 Origin via **Origin Access Control** Sign requests, and set `Default root object` to `index.html` <br> - Fill live `cognitoDomain`, `clientId`, and `userPoolId` values into `config.js`, re-upload to S3, invalidate `/config.js` on CloudFront, and test sign-in from `/login.html` through `/callback.html` | 24/11/2026 | 24/11/2026 | https://000094.awsfcaj.com/ <br> https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html |
| Wed | **Team End-to-End Integration Testing:** <br> - Verify the `/v1/*` CloudFront behavior forwarding to API Gateway with `Origin path: /dev`, `CachingDisabled`, and `AllViewerExceptHostHeader` <br> - Walk through the complete workflow together: Reception opens table `T01` -> Guest scans QR and submits order -> Kitchen completes and rejects items -> Inventory records a stock receipt -> Reception closes the bill -> Admin checks Finance and Audit Logs | 25/11/2026 | 25/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/opex-testing.html |
| Thu | **Contributing Section `5.3-Frontend-dev` to Team Workshop:** <br> - Capture S3, CloudFront OAC, and Default root object screenshots and write deployment notes for **Frontend Deployment** in the shared Workshop guide | 26/11/2026 | 26/11/2026 | https://github.com/Akvlol/SecureTable-source-code/tree/main/FrontEnd |
| Fri | **Preparing the 28-29/11 Demo Script & Updating Report Site:** <br> - Write the step-by-step demo flow and prepare sample menu and ingredient records to **record the SecureTable product Demo for the team on 28-29/11/2026** <br> - Sync our Proposal, Workshop sections `5.1` to `5.10`, 3 Blogs, 3 Event reports, and Worklogs onto GitHub Pages | 27/11/2026 | 27/11/2026 | https://000026.awsfcaj.com/ <br> https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html |

### Week 11 Achievements

* Launched **SecureTable**'s web interface over HTTPS on **Amazon CloudFront + Private S3 Bucket** secured with OAC and AWS WAF.
* Confirmed smooth end-to-end operation across Guest QR ordering and all 4 Staff roles connected to Cognito, API Gateway, 8 Lambda functions, and DynamoDB.
* Prepared the complete walkthrough script and sample data for **recording our product Demo on 28-29/11/2026**.
