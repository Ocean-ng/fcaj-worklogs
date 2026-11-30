---
title: "Week 11 Worklog"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

* Collaborate with the team to improve the Frontend into a lightweight static bundle behind Private S3 + CloudFront OAC at `https://d2ywqygwcyo1r7.cloudfront.net/`.
* Run live E2E tests, check the team's `2-Proposal` and `5-Workshop`, and integrate them into my personal report site.
* Re-test the live system, record and edit the Demo video with noise removal and music, create a YouTube account to upload the Demo, and log Blogs 4-6 approved on `29/11`.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Synced with teammates after Cognito commit `8dace72` on the team repo <br> - Collaborated with the team to improve the Frontend into a plain HTML/CSS/JS `FrontEnd/` bundle matched to the 8 Lambdas for direct S3 upload | 23/11/2026 | 23/11/2026 | [Commit 8dace72 - Cognito Update](https://github.com/deniedp4kg/Restaurant_Management_AWS/commit/8dace72) <br> [AWS Docs - S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) <br> [AWS Docs - Cognito Authorize](https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html) |
| Tue | - Checked Private S3 with Block all public access, CloudFront OAC, AWS WAF Free Plan, and `Default root object: index.html` <br> - Verified live `https://d2ywqygwcyo1r7.cloudfront.net/`, updated `config.js`, ran CloudFront Invalidation, and tested PKCE login via `/callback.html` | 24/11/2026 | 24/11/2026 | [SecureTable Live](https://d2ywqygwcyo1r7.cloudfront.net/) <br> [AWS Docs - S3 with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> [AWS Docs - CloudFront Invalidation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html) <br> [AWS Docs - WAF with CloudFront](https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-features.html) |
| Wed | - Verified `/v1/*` routing to `SecureTable-API` with `CachingDisabled` and `AllViewerExceptHostHeader` <br> - Ran E2E tests across QR `/?table=T01`, Reception, Kitchen, Inventory, Finance, Audit Logs, and `/aws/lambda/SecureTable-*` CloudWatch Logs | 25/11/2026 | 25/11/2026 | [SecureTable Live](https://d2ywqygwcyo1r7.cloudfront.net/) <br> [000085 - CloudWatch Logs](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-1-cloudwatch-log/) <br> [AWS Docs - CloudTrail Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| Thu | - Read and checked our team's **2 - Proposal** and **5 - Workshop** to catch any errors or mix-ups against the live app <br> - Integrated Proposal and Workshop into my Hugo report repo and verified bilingual VI/EN images, diagrams, and links | 26/11/2026 | 26/11/2026 | [000094 - Configure CloudFront](https://000094.awsfcaj.com/1.3-c%E1%BA%A5u-h%C3%ACnh-amazon-cloudfront/) <br> [000001 - Free vs Paid Plan](https://000001.awsfcaj.com/2-so-s%C3%A1nh-chi-ti%E1%BA%BFt-free-plan-vs-paid-plan/) <br> [GitHub - Ocean-ng/fcaj-worklogs](https://github.com/Ocean-ng/fcaj-worklogs) |
| Fri | - Audited our team's improved `FrontEnd/` and `Lambda/` bundle for `config.js` placeholders, `auth.js` PKCE, and `ui.js` `textContent` <br> - Submitted Blogs 4-6 to AWS Study Group VN, updated my 3 Event recaps, and prepared the Demo script | 27/11/2026 | 27/11/2026 | [Team Repo - FrontEnd](https://github.com/deniedp4kg/Restaurant_Management_AWS/tree/main/FrontEnd) <br> [FrontEnd/auth.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/main/FrontEnd/auth.js) <br> [FrontEnd/ui.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/main/FrontEnd/ui.js) <br> [AWS Blog - CloudFront Origin Security](https://aws.amazon.com/blogs/security/how-to-enhance-amazon-cloudfront-origin-security-with-aws-waf-and-aws-secrets-manager/) |
| Sat | - Rehearsed the Demo script with teammates on `https://d2ywqygwcyo1r7.cloudfront.net/` <br> - Tested edge cases including Kitchen out-of-stock rejection, unpaid bill close reasons, and sample data stability | 28/11/2026 | 28/11/2026 | [SecureTable Live](https://d2ywqygwcyo1r7.cloudfront.net/) <br> [FrontEnd/table.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/main/FrontEnd/table.js) <br> [FrontEnd/reception.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/main/FrontEnd/reception.js) |
| Sun | - Re-tested the full live site, recorded the **SecureTable Demo**, edited the video with **noise removal and background music**, created a YouTube account, and uploaded the Demo video <br> - Logged **Blogs 4-6 approved on `29/11`**, updated all 6 Blogs, Self-Evaluation, Feedback, and reviewed FCAJ rules | 29/11/2026 | 29/11/2026 | [YouTube - Demo SecureTable](https://youtu.be/akbeSvHdy8U) <br> [SecureTable Live](https://d2ywqygwcyo1r7.cloudfront.net/) <br> [Blog 4 - CloudFront Security](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351199092311716) <br> [Blog 5 - EventBridge Scheduler](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351200155644943) <br> [Blog 6 - Bedrock Guardrails](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351201175644841) <br> [Live Report - GitHub Pages](https://ocean-ng.github.io/fcaj-worklogs/) |

### Week 11 Achievements

* Verified the live HTTPS app at `https://d2ywqygwcyo1r7.cloudfront.net/` behind Private S3 + CloudFront OAC + AWS WAF.
* Checked and integrated the team Proposal and Workshop, and finished recording, editing with noise removal and music, and uploading the Demo video to YouTube on `29/11`.
* Completed all 6 approved AWS Study Group VN Blogs and aligned every personal section with FCAJ rules.
