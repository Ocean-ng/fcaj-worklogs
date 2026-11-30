---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

* Study AWS docs on Shared Responsibility, S3 Security, IAM Least Privilege, and CloudTrail to publish my first 3 Blogs.
* Push the React + Vite `frontend/` package to `deniedp4kg/Restaurant_Management_AWS` on `18-19/11`.
* Review how to deliver static Frontend assets cleanly on Private S3 + CloudFront for the Workshop.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Read AWS Shared Responsibility differences between EC2 and S3 plus the Well-Architected Security Pillar <br> - Outlined Root MFA, temporary IAM Role credentials, and Least Privilege notes for my Blogs | 16/11/2026 | 16/11/2026 | [AWS Shared Responsibility](https://aws.amazon.com/compliance/shared-responsibility-model/) <br> [AWS Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) <br> [AWS Docs - IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| Tue | - Reviewed S3 Block Public Access settings, SSE-S3, S3 Versioning, and 90-day CloudTrail Event History <br> - Finished drafting the first 3 AWS security Blogs | 17/11/2026 | 17/11/2026 | [AWS Docs - S3 Security](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) <br> [AWS Docs - S3 Encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html) <br> [AWS Docs - S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) <br> [AWS Docs - CloudTrail Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| Wed | - Published my first 3 AWS Blogs on **AWS Study Group VN**, approved on `18/11` <br> - Pushed all 60 `frontend/` source files and `dist/index.html` to the team repo via commit `440207e` | 18/11/2026 | 18/11/2026 | [Blog 1 - S3 Data Security](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341017026663256) <br> [Blog 2 - Shared Responsibility](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341013596663599) <br> [Blog 3 - IAM & CloudTrail](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2341006246664334) <br> [Commit 440207e - Ocean-ng](https://github.com/deniedp4kg/Restaurant_Management_AWS/commit/440207e) |
| Thu | - Updated `FloorPlanPage.jsx`, `KitchenPage.jsx`, `InventoryPage.jsx`, `FinanceAndAdminPage.jsx`, and `apiClient.js` after Backend feedback <br> - Pushed the updated `frontend/` package to the team repo via commit `0dc2ff7` | 19/11/2026 | 19/11/2026 | [Commit 0dc2ff7 - Ocean-ng](https://github.com/deniedp4kg/Restaurant_Management_AWS/commit/0dc2ff7) <br> [FinanceAndAdminPage.jsx](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/pages/FinanceAndAdminPage.jsx) <br> [apiClient.js](https://github.com/deniedp4kg/Restaurant_Management_AWS/blob/0dc2ff7/frontend/src/services/apiClient.js) |
| Fri | - Reviewed my submitted `frontend/` and security controls for Private S3 + CloudFront with teammates <br> - Discussed having Khang improve and streamline this Frontend & Security foundation into a static bundle that uploads straight to S3 without Node.js | 20/11/2026 | 20/11/2026 | [GitHub - Team Repository](https://github.com/deniedp4kg/Restaurant_Management_AWS) <br> [AWS Docs - S3 with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |

### Week 10 Achievements

* Had my first 3 AWS security Blogs approved on **AWS Study Group VN** on `18/11`.
* Uploaded the completed React + Vite `frontend/` package via commits `440207e` and `0dc2ff7`.
* Aligned on simplifying static Frontend packaging ahead of Week 11 integration.
