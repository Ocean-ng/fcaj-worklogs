---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

* Study official AWS documentation on the **Shared Responsibility Model**, **Amazon S3 data security**, **IAM Least Privilege**, and **AWS CloudTrail** to publish my first 3 study posts on **AWS Study Group VN**.
* Upload my completed 60-file React + Vite `frontend/` codebase to our team GitHub repository `deniedp4kg/Restaurant_Management_AWS` across `18/11` and `19/11/2026`.
* Discuss simplifying static Frontend S3 + CloudFront deployment with teammates ahead of Week 11 full-system integration.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Deep Dive into Shared Responsibility Model & IAM Least Privilege:** <br> - Documented how customer security responsibilities differ between Amazon EC2 infrastructure and managed storage on Amazon S3 <br> - Organized the 4 core identity practices from the AWS Well-Architected Security Pillar: Root MFA, temporary IAM Role credentials, and prefix-scoped Least Privilege policies | 16/11/2026 | 16/11/2026 | [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) <br> [AWS Docs - Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) <br> [AWS Docs - IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| Tue | **Amazon S3 Data Protection & AWS CloudTrail Event History Study:** <br> - Reviewed the 4 default S3 Block Public Access toggles, default SSE-S3 encryption, S3 Versioning storage trade-offs, and the 90-day management event window in CloudTrail Event History <br> - Drafted my first 3 AWS security community study posts | 17/11/2026 | 17/11/2026 | [AWS Docs - S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) <br> [AWS Docs - S3 Server-Side Encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html) <br> [AWS Docs - S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) <br> [AWS Docs - View CloudTrail Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| Wed | **Publishing First 3 Blogs on AWS Study Group VN & Uploading `frontend/` (`440207e`):** <br> - Published 3 AWS security study posts on the **AWS Study Group VN** Facebook group and received admin approval on `18/11/2026` <br> - Uploaded all 60 files of my React + Vite `frontend/` package including `frontend/dist/index.html` to `deniedp4kg/Restaurant_Management_AWS` via commit `440207e` | 18/11/2026 | 18/11/2026 | [Blog 1 - S3 Data Security](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341017026663256) <br> [Blog 2 - Shared Responsibility Model](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341013596663599) <br> [Blog 3 - IAM & CloudTrail](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341006246664334) <br> [GitHub Commit 440207e - Ocean-ng](https://github.com/deniedp4kg/Restaurant_Management_AWS/commit/440207e) |
| Thu | **Refining `frontend/` Pages & Pushing Commit `0dc2ff7`:** <br> - Updated `FloorPlanPage.jsx`, `KitchenPage.jsx`, `InventoryPage.jsx`, `FinanceAndAdminPage.jsx`, and `apiClient.js` after further Backend API alignment <br> - Pushed the updated `frontend/` build to our team repository via commit `0dc2ff7` | 19/11/2026 | 19/11/2026 | [GitHub Commit 0dc2ff7 - Ocean-ng](https://github.com/deniedp4kg/Restaurant_Management_AWS/commit/0dc2ff7) <br> [frontend/src/pages/FinanceAndAdminPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/FinanceAndAdminPage.jsx) <br> [frontend/src/services/apiClient.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/apiClient.js) |
| Fri | **Evaluating S3 + CloudFront Hosting Workflow for the Team Workshop:** <br> - Reviewed static hosting steps for `frontend/dist/` on Private S3 + CloudFront with teammates and discussed how to let Workshop readers upload Frontend assets straight to S3 without needing Node.js build tools | 20/11/2026 | 20/11/2026 | [GitHub - Team Repository](https://github.com/deniedp4kg/Restaurant_Management_AWS) <br> [AWS Docs - Restrict Access to S3 with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |

### Week 10 Achievements

* Published my **first 3 approved AWS Security posts** on **AWS Study Group VN** on `18/11/2026`.
* Delivered and uploaded my complete React + Vite Frontend codebase to our team GitHub repository via commits `440207e` and `0dc2ff7`.
* Identified hosting simplification requirements ahead of full Backend integration in Week 11.
