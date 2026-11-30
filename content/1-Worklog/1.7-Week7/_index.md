---
title: "Week 7 Worklog"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives

* Sketch screen flows for Guest QR ordering and 4 Staff modules before coding in November.
* Study Amazon Cognito OAuth 2.0 + PKCE, DOM-based XSS prevention, and Private S3 + CloudFront OAC setup.
* Align on REST API `/v1/*` endpoints and error codes with the Backend teammates.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Sketched screen flows from QR `/?table=T01` to guest ordering and from `/` to `Reception`, `Kitchen`, `Inventory`, and `Admin` <br> - Picked a warm cream `#efe4c8` and earth brown `#a34925` palette with mobile-friendly touch targets | 26/10/2026 | 26/10/2026 | [000079 - Front-end Deployment](https://000079.awsfcaj.com/2-front-end-deployment/) <br> [WAI-ARIA - Tabs Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) |
| Tue | - Studied OAuth 2.0 + PKCE `S256` per RFC 7636 and Cognito `/oauth2/authorize`, `/oauth2/token`, `/logout` endpoints for SPAs <br> - Planned storing ID Tokens in `sessionStorage`, clearing `?code=` via `history.replaceState`, and separating `config.js` | 27/10/2026 | 27/10/2026 | [RFC 7636 - PKCE](https://datatracker.ietf.org/doc/html/rfc7636) <br> [AWS Docs - Cognito Authorize](https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html) <br> [AWS Docs - Cognito Token](https://docs.aws.amazon.com/cognito/latest/developerguide/token-endpoint.html) <br> [AWS Docs - Cognito Logout](https://docs.aws.amazon.com/cognito/latest/developerguide/logout-endpoint.html) |
| Wed | - Reviewed OWASP DOM-based XSS prevention and set a rule to render API data via `Node.textContent` instead of `innerHTML` <br> - Checked Page Visibility API `visibilitychange` to pause background refresh when staff hide the tab | 28/10/2026 | 28/10/2026 | [OWASP - DOM XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) <br> [MDN - Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent) <br> [MDN - visibilitychange](https://developer.mozilla.org/en-US/docs/Web/API/Document/visibilitychange_event) <br> [MDN - History.replaceState](https://developer.mozilla.org/en-US/docs/Web/API/History/replaceState) |
| Thu | - Studied keeping S3 private with Block Public Access, granting CloudFront access via OAC, and setting `Default root object` to `index.html` <br> - Reviewed CloudFront Free Plan + AWS WAF and `/v1/*` behavior with `CachingDisabled` and `AllViewerExceptHostHeader` | 29/10/2026 | 29/10/2026 | [AWS Docs - S3 with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> [AWS Docs - Default Root Object](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DefaultRootObject.html) <br> [AWS Docs - Managed Cache Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html) <br> [AWS Docs - WAF with CloudFront](https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-features.html) |
| Fri | - Met with teammates to align on `/v1/guest/*`, `/v1/staff/*` endpoints and `Idempotency-Key` headers against duplicate orders <br> - Agreed on handling `401`, `403`, `409 Conflict`, and `429` responses before starting Frontend coding in November | 30/10/2026 | 30/10/2026 | [AWS Docs - Cognito ID Token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) <br> [AWS Docs - Origin Request Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-origin-request-policies.html) <br> [AWS Docs - DynamoDB Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |

### Week 7 Achievements

* Finished screen flow sketches and color palette for the Guest menu and 4 Staff modules.
* Clarified Cognito PKCE auth, DOM-based XSS rules, and Private S3 + CloudFront OAC design.
* Finalized REST API endpoints and status codes with Backend teammates ahead of November coding.
