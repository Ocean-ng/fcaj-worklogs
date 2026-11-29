---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives

* Sketch mobile-friendly layouts for QR-scanning restaurant guests alongside clear operational screens for all 4 staff departments.
* Test a quick local UI mockup and align with the team on writing the production `FrontEnd/` in **zero-dependency vanilla HTML, CSS, and JavaScript** for direct upload to Amazon S3 + CloudFront.
* Build the shared `style.css`, `icons.svg`, `favicon.svg`, root router `index.html` parsing `?table=T01`, and `config.js`, while practicing private S3 delivery via **CloudFront Origin Access Control**.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Guest & Staff Sitemap and Screen Wireframing:** <br> - Mapped screen transitions from table QR links `/?table=T01` to the guest ordering page and from `/` to staff sign-in across `Reception`, `Kitchen`, `Inventory`, and `Admin` <br> - Selected a warm cream `#efe4c8` and terracotta `#a34925` palette with high-legibility typography and large mobile tap targets | 19/10/2026 | 19/10/2026 | [000079 - 2. Front-end Deployment](https://000079.awsfcaj.com/2-front-end-deployment/) <br> [WAI-ARIA - Tabs Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) <br> [SecureTable - FrontEnd Directory](https://github.com/Akvlol/SecureTable-source-code/tree/main/FrontEnd) |
| Tue | **Local UI Prototyping & Standardizing the 24-File Static Structure:** <br> - Built a quick local `React + Vite` layout draft to test dish cards and table grid spacing <br> - Agreed with the team to implement the deployed `FrontEnd/` as **24 dependency-free HTML, CSS, and JS files** separated by role so Workshop readers can upload the folder straight to S3 without Node.js or build tooling | 20/10/2026 | 20/10/2026 | [000094 - 1.1 Create S3 Bucket](https://000094.awsfcaj.com/1.1-t%E1%BA%A1o-nh%C3%B3m-s3/) <br> [000094 - 1.2 Upload index.html](https://000094.awsfcaj.com/1.2-t%E1%BA%A3i-l%C3%AAn-t%E1%BB%87p-index.html/) <br> [AWS Docs - Serverless Web Applications](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html) |
| Wed | **Coding `style.css`, `icons.svg`, `favicon.svg` & Entry Router `index.html`:** <br> - Created responsive design tokens and layouts in `style.css` and bundled reusable vector icons into `icons.svg` <br> - Implemented `index.html` reading query parameters via `URLSearchParams(location.search)`: redirecting `?table=T01` via `location.replace` to `/table.html?table=T01` and routing bare visits to `/login.html` | 21/10/2026 | 21/10/2026 | [FrontEnd/index.html#L14-L19](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/index.html#L14-L19) <br> [FrontEnd/style.css](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/style.css) <br> [FrontEnd/icons.svg](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/icons.svg) <br> [AWS Docs - CloudFront Default Root Object](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DefaultRootObject.html) |
| Thu | **Practicing Private S3 Hosting with CloudFront OAC:** <br> - Walked through connecting CloudFront to a private S3 bucket keeping `Object Ownership: ACLs disabled` and **Block all public access** enabled rather than turning on public S3 Static Website Hosting <br> - Verified the S3 Bucket Policy granting read access solely to CloudFront via **Origin Access Control** in Sign requests mode | 22/10/2026 | 22/10/2026 | [000094 - 1.3 Configure CloudFront](https://000094.awsfcaj.com/1.3-c%E1%BA%A5u-h%C3%ACnh-amazon-cloudfront/) <br> [000094 - 1.4 Clean Up Resources](https://000094.awsfcaj.com/1.4-d%E1%BB%8Dn-d%E1%BA%B9p-t%C3%A0i-nguy%C3%AAn/) <br> [AWS Docs - Restrict Access to S3 with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> [AWS Docs - S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| Fri | **Reviewing CloudFront Free Plan + AWS WAF & Isolating `config.js`:** <br> - Checked included features under the **CloudFront Free Plan** and attached **AWS WAF** protection for CloudFront distributions <br> - Isolated `cognitoDomain`, `clientId`, and `userPoolId` inside `config.js` locked with `Object.freeze` so application scripts contain zero hardcoded account identifiers | 23/10/2026 | 23/10/2026 | [FrontEnd/config.js](https://github.com/Akvlol/SecureTable-source-code/blob/main/FrontEnd/config.js) <br> [000026 - 3.1 Web ACLs with Managed Rules](https://000026.awsfcaj.com/3-useawswaf/3.1-createswebacl/) <br> [AWS Docs - WAF with CloudFront](https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-features.html) |

### Week 6 Achievements

* Standardized a clean, auditable vanilla HTML, CSS, and JS `FrontEnd/` structure ready for direct S3 upload with zero build steps.
* Completed `style.css`, `icons.svg`, `config.js`, and the `index.html` entry router splitting `?table=T01` guest links from `/login.html` staff visits.
* Mastered **Private S3 + CloudFront OAC** configuration and **CloudFront Free Plan + AWS WAF** boundaries aligned with our team's budget.
