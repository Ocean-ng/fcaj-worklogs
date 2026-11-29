---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives

* Sketch the UI sitemap and responsive screen wireframes for QR Guests and all 4 Staff workspaces ahead of November coding.
* Study **Amazon Cognito OAuth 2.0 Authorization Code + PKCE**, **DOM-based XSS** defense standards, and **WAI-ARIA** keyboard accessibility patterns.
* Review **Private S3 + CloudFront OAC**, **CloudFront Free Plan + AWS WAF**, non-cached `/v1/*` API routing, and finalize REST API contracts with Backend teammates.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **UI Sitemap & Guest/Staff Screen Wireframing:** <br> - Sketched screen flows from table QR links `/?table=T01` to the guest ordering page and from `/` to staff sign-in across `Reception`, `Kitchen`, `Inventory`, and `Admin` <br> - Aligned on a warm cream `#efe4c8` and terracotta `#a34925` palette with high-legibility fonts and large mobile tap targets | 26/10/2026 | 26/10/2026 | [000079 - 2. Front-end Deployment](https://000079.awsfcaj.com/2-front-end-deployment/) <br> [WAI-ARIA - Tabs Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) |
| Tue | **Studying Amazon Cognito OAuth 2.0 Authorization Code + PKCE:** <br> - Read RFC 7636 PKCE `S256` specifications alongside Cognito `/oauth2/authorize`, `/oauth2/token`, and `/logout` docs for public Single-page applications without a Client Secret <br> - Designed our browser auth flow: random `code_verifier`, stripping `?code=` via `history.replaceState`, keeping ID Tokens strictly in tab-scoped `sessionStorage`, and isolating Cognito settings in `config.js` | 27/10/2026 | 27/10/2026 | [IETF RFC 7636 - PKCE for OAuth Public Clients](https://datatracker.ietf.org/doc/html/rfc7636) <br> [AWS Docs - Cognito /oauth2/authorize Endpoint](https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html) <br> [AWS Docs - Cognito /oauth2/token Endpoint](https://docs.aws.amazon.com/cognito/latest/developerguide/token-endpoint.html) <br> [AWS Docs - Cognito /logout Endpoint](https://docs.aws.amazon.com/cognito/latest/developerguide/logout-endpoint.html) |
| Wed | **DOM-Based XSS Defense & Idle-Safe Polling Research:** <br> - Studied the OWASP **DOM-Based XSS Prevention Cheat Sheet**, establishing a strict coding rule to render all API text through `Node.textContent` and `createTextNode` with zero `innerHTML` <br> - Reviewed the Page Visibility API `visibilitychange` event to pause background polling automatically when staff switch browser tabs | 28/10/2026 | 28/10/2026 | [OWASP - DOM Based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) <br> [MDN - Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent) <br> [MDN - Document visibilitychange Event](https://developer.mozilla.org/en-US/docs/Web/API/Document/visibilitychange_event) <br> [MDN - History.replaceState](https://developer.mozilla.org/en-US/docs/Web/API/History/replaceState) |
| Thu | **Studying Private S3 + CloudFront OAC, WAF & `/v1/*` Routing:** <br> - Reviewed private S3 setup with Block Public Access, `ACLs disabled`, CloudFront Origin Access Control in Sign requests mode, and `Default root object` set to `index.html` <br> - Checked **CloudFront Free Plan + AWS WAF** features and `CachingDisabled` + `AllViewerExceptHostHeader` policies for same-origin `/v1/*` routing to API Gateway | 29/10/2026 | 29/10/2026 | [AWS Docs - Restrict Access to S3 with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> [AWS Docs - CloudFront Default Root Object](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DefaultRootObject.html) <br> [AWS Docs - CloudFront Managed Cache Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html) <br> [AWS Docs - WAF with CloudFront](https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-features.html) |
| Fri | **Team REST API Contract Alignment Before Coding:** <br> - Aligned with Backend teammates on `/v1/guest/sessions`, `/v1/guest/menu`, `/v1/guest/orders`, and `/v1/staff/*` routes covering Reception, Kitchen, Inventory, Finance, and Audit Logs <br> - Agreed on retry-safe `Idempotency-Key` headers and consistent `401`, `403`, `409 Conflict`, and `429` error responses so Frontend coding can start cleanly in November | 30/10/2026 | 30/10/2026 | [AWS Docs - Cognito Using the ID Token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) <br> [AWS Docs - CloudFront Origin Request Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-origin-request-policies.html) <br> [AWS Docs - DynamoDB Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |

### Week 7 Achievements

* Completed UI wireframes and visual guidelines for both mobile QR Guests and all 4 Staff workspaces.
* Finalized browser security specifications for **Amazon Cognito OAuth 2.0 + PKCE**, `textContent`-only **DOM-based XSS** protection, and **Private S3 + CloudFront OAC + `/v1/*`**.
* Locked down REST API contracts and status codes with Backend teammates ahead of November implementation.
