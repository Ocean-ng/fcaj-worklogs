---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives

* Design mobile-first UI wireframes tailored for both mobile diners (scanning table QR codes) and tablet/desktop restaurant staff.
* Prototype UI layouts locally and align with the team on standardizing the AWS production Frontend (`FrontEnd/`) as **zero-dependency static `HTML, CSS, and JavaScript`** so Workshop readers can upload files directly to **Amazon S3 + CloudFront** without complex build toolchains.
* Study private S3 hosting secured with **CloudFront Origin Access Control (OAC)** under the **CloudFront Free Plan**.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Designing SecureTable Sitemap & UI Wireframes:** <br> - Sketch screen flows for table QR guests (`/?table=T01`) and the 4 Staff workspaces (`Reception`, `Kitchen`, `Inventory`, `Admin`) <br> - Choose a high-contrast warm palette (`#efe4c8` / `#a34925`) optimized for fast readability on phones and tablets | 19/10/2026 | 19/10/2026 | https://000079.awsfcaj.com/ |
| Tue | **Local UI Prototyping & Production Static Page Standardization:** <br> - Experiment with local UI layouts (including a bilingual `React + Vite` mockup for visual menu/layout exploration) <br> - Agree with teammates to structure the deployed AWS `FrontEnd/` using **dependency-free static HTML/CSS/JS** (`index.html`, `table.html`, `login.html`, `callback.html`, `reception.html`, `kitchen.html`, `inventory.html`, `finance.html`, `audit.html`) for clean S3 upload in the Workshop | 20/10/2026 | 20/10/2026 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/GettingStarted.SimpleDistribution.html |
| Wed | **Building Shared Styles (`style.css`), SVG Sprite (`icons.svg`) & `index.html`:** <br> - Author the shared responsive stylesheet (`style.css`), lightweight SVG icon sprite (`icons.svg`, `favicon.svg`), and root entry router `index.html` (redirecting `?table=T01` to `/table.html`, or `/login.html` when no table parameter is present) | 21/10/2026 | 21/10/2026 | https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-applications.html |
| Thu | **Studying Private S3 Hosting with CloudFront OAC:** <br> - Review AWS documentation on serving static sites **without public S3 Static Website Hosting**: keeping `ACLs disabled` and **Block all public access** enabled while granting read access exclusively to CloudFront via **Origin Access Control (Sign requests)** | 22/10/2026 | 22/10/2026 | https://000094.awsfcaj.com/ <br> https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html |
| Fri | **CloudFront Free Plan Review & Designing `config.js`:** <br> - Review **CloudFront Free Plan** allowances (including bundled AWS WAF protection) <br> - Design an isolated `config.js` file (`Object.freeze({ cognitoDomain, clientId, userPoolId })`) so Cognito settings can be updated on S3 without touching application logic | 23/10/2026 | 23/10/2026 | https://000026.awsfcaj.com/ |

### Week 6 Achievements

* Established a clean, dependency-free static `HTML/CSS/JS` Frontend structure ready for direct Amazon S3 + CloudFront deployment alongside local UI prototypes.
* Implemented clean entry routing separating table QR guests (`index.html?table=T01` -> `table.html`) from restaurant staff (`login.html`).
* Mastered **Private S3 + CloudFront OAC** security principles and secret-free frontend configuration via `config.js`.
