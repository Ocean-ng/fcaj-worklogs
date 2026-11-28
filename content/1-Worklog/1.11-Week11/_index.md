---
title: "Week 11 Worklog"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

* Deploy **SecureTable**'s static `FrontEnd/` files to a **private Amazon S3 Bucket** delivered via **Amazon CloudFront** (with **Origin Access Control - OAC**, **AWS WAF** under the CloudFront Free Plan, and `/v1/*` API Gateway routing) in `ap-southeast-1`.
* Configure live Cognito parameters in `config.js` and run full End-to-End (E2E) integration tests across all roles with the team.
* Finalize the walkthrough script for **recording the team's product Demo (on 28–29/11/2026)** and sync my personal GitHub Pages report site.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Creating Private S3 Bucket & Uploading `FrontEnd/` Assets:** <br> - Create a private S3 Bucket in `ap-southeast-1` (`ACLs disabled` and **Block all public access** enabled, without public Static Website Hosting) <br> - Upload static `FrontEnd/` files with `index.html` at the bucket root | 23/11/2026 | 23/11/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html |
| Tue | **Configuring CloudFront (OAC, AWS WAF) & Live Cognito `config.js`:** <br> - Create a CloudFront Distribution under the **CloudFront Free Plan**, enable **AWS WAF**, connect the S3 Origin via **Origin Access Control (Sign requests)**, and set `Default root object: index.html` <br> - Update live `cognitoDomain`, `clientId`, and `userPoolId` in `config.js`, re-upload to S3 (with `/config.js` CloudFront invalidation), and verify `/login.html` -> `/callback.html` OAuth2 PKCE sign-in | 24/11/2026 | 24/11/2026 | https://000094.awsfcaj.com/ <br> https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html |
| Wed | **Team End-to-End (E2E) Integration Testing:** <br> - Verify the `/v1/*` CloudFront behavior forwarding to API Gateway (`Origin path: /dev`, `CachingDisabled`, `AllViewerExceptHostHeader`) with teammates <br> - Test the complete live workflow: Reception opens `T01` bill -> Guest scans QR and places order -> Kitchen completes/rejects items -> Inventory submits stock receipt -> Reception closes bill -> Admin verifies Finance & Audit Dashboard | 25/11/2026 | 25/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/opex-testing.html |
| Thu | **Contributing Section `5.3-Frontend-dev` to Team Workshop:** <br> - Capture S3, CloudFront OAC, and Default root object screenshots and write deployment notes for **`5.3-Frontend-dev`** in the team's shared Workshop guide | 26/11/2026 | 26/11/2026 | https://github.com/Akvlol/SecureTable-source-code/tree/main/FrontEnd |
| Fri | **Scripting Product Demo (28–29/11) & Updating Report Site:** <br> - Prepare the step-by-step demonstration script and sample menu/inventory dataset to **present and record the SecureTable product Demo for the team on 28–29/11/2026** <br> - Sync Proposal, Workshop chapters (`5.1` - `5.10`), Blogs, Events, and Worklogs on my GitHub Pages site | 27/11/2026 | 27/11/2026 | https://000026.awsfcaj.com/ <br> https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html |

### Week 11 Achievements

* Deployed **SecureTable**'s live web interface over HTTPS on **Amazon CloudFront + Private S3 Bucket (OAC)** protected by **AWS WAF**.
* Verified seamless end-to-end execution across Guest QR ordering and all 4 Staff roles backed by Cognito, API Gateway, 8 Lambda functions, and DynamoDB.
* Completed the demo walkthrough script and test data for **recording the team's product Demo on 28–29/11/2026**.
