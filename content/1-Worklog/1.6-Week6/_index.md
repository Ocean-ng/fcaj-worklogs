---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives

* Sketch clean, mobile-friendly screen layouts for diners scanning table QR codes as well as tablet/desktop staff.
* Test local UI prototypes and agree with the team to write the deployed AWS `FrontEnd/` in **plain HTML, CSS, and JavaScript** so files upload directly to **Amazon S3 + CloudFront** without a build step.
* Study private S3 bucket protection with **CloudFront Origin Access Control** under the **CloudFront Free Plan**.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Sketching SecureTable Sitemap & Screen Layouts:** <br> - Lay out screens for table QR guests at `/?table=T01` and the 4 Staff workspaces `Reception`, `Kitchen`, `Inventory`, and `Admin` <br> - Pick a warm `#efe4c8` and `#a34925` color scheme with clear typography and large touch targets | 19/10/2026 | 19/10/2026 | https://000079.awsfcaj.com/ |
| Tue | **Local UI Prototyping & Standardizing Static Pages:** <br> - Test a quick local `React + Vite` layout mockup to refine menu cards <br> - Align with teammates to build the AWS `FrontEnd/` folder in **dependency-free HTML, CSS, and JS** across `index.html`, `table.html`, `login.html`, `callback.html`, `reception.html`, `kitchen.html`, `inventory.html`, `finance.html`, and `audit.html` for direct S3 upload in the Workshop | 20/10/2026 | 20/10/2026 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/GettingStarted.SimpleDistribution.html |
| Wed | **Writing `style.css`, SVG Icons `icons.svg` & Entry Page `index.html`:** <br> - Build the shared stylesheet `style.css` and SVG sprite files `icons.svg` and `favicon.svg` <br> - Write `index.html` to check URL query parameters, redirecting `?table=T01` to `/table.html` or falling back to `/login.html` for staff | 21/10/2026 | 21/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html |
| Thu | **Studying Private S3 Hosting with CloudFront OAC:** <br> - Read AWS documentation on serving static sites **without public S3 Static Website Hosting**, keeping `ACLs disabled` and **Block all public access** turned on while granting read access only to CloudFront via **Origin Access Control** | 22/10/2026 | 22/10/2026 | https://000094.awsfcaj.com/ <br> https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html |
| Fri | **Reviewing CloudFront Free Plan & Isolating `config.js`:** <br> - Check feature limits included in the **CloudFront Free Plan** and its bundled AWS WAF option <br> - Separate Cognito settings `cognitoDomain`, `clientId`, and `userPoolId` into `config.js` with `Object.freeze` so S3 deployments only update one small config file | 23/10/2026 | 23/10/2026 | https://000026.awsfcaj.com/ |

### Week 6 Achievements

* Finalized a lightweight, zero-dependency `HTML, CSS, JS` Frontend ready for direct S3 + CloudFront hosting.
* Separated table QR guest entry routing toward `table.html` from staff sign-in at `login.html`.
* Understood private S3 origin protection with **CloudFront OAC** and clean Cognito configuration via `config.js`.
