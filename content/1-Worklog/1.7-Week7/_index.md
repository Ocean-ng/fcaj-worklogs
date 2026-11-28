---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives

* Build the QR table ordering interface for restaurant guests (`table.html` & `table.js`): table ID validation, **Guest Session** initialization, ingredient-aware menu availability, and **Ordered Items** tracking.
* Study and implement Staff authentication with **Amazon Cognito User Pools** using **OAuth 2.0 Authorization Code + PKCE (`S256`)** via Cognito **Managed Login / Hosted UI**.
* Develop `login.html`, `callback.html`, and `auth.js` to validate ID Token claims and route staff members to their workspace based on `cognito:groups`.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Building the Guest QR Ordering Page (`table.html`):** <br> - Design mobile-friendly layout components including the table badge, dish list, sticky bottom cart bar (`cart-bar`), order review `<dialog>`, and **Ordered Items** history sheet <br> - Render a clear prompt instructing diners to scan a valid table QR code whenever `?table=` is missing or malformed | 26/10/2026 | 26/10/2026 | https://aws.amazon.com/serverless/ |
| Tue | **Implementing Guest Session & Menu Logic in `table.js`:** <br> - Connect `POST /v1/guest/sessions` to obtain a bill-bound Guest Session Token when the table has an `OPEN` bill, blocking orders on unopened or closed bills <br> - Fetch `GET /v1/guest/menu` and disable selection whenever an item reports `UNAVAILABLE` or `max_portions = 0` | 27/10/2026 | 27/10/2026 | https://000078.awsfcaj.com/ |
| Wed | **Studying Amazon Cognito OAuth 2.0 Authorization Code + PKCE:** <br> - Review Cognito **Single-page application (SPA)** App Client setup (no client secret, self-registration disabled) using **Authorization code grant with PKCE (`S256`)** and Hosted UI / Managed Login | 28/10/2026 | 28/10/2026 | https://000081.awsfcaj.com/ <br> https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html |
| Thu | **Developing `auth.js`, `login.html` & `callback.html`:** <br> - Implement cryptographic `code_verifier` generation, SHA-256 `code_challenge` hashing, and CSRF `state` verification on `/callback.html` <br> - Validate ID Token claims (`iss`, `aud`, `token_use === 'id'`, `exp`) and parse `cognito:groups` to route users (`ADMIN -> /finance.html`, `RECEPTION -> /reception.html`, `KITCHEN -> /kitchen.html`, `INVENTORY -> /inventory.html`) | 29/10/2026 | 29/10/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html |
| Fri | **Testing Session Isolation & Clean Sign-Out:** <br> - Store Staff auth tokens in `sessionStorage` isolated from transient `guestToken` state on the Guest page <br> - Verify clean session clearing and Cognito logout redirection back to `/login.html` | 30/10/2026 | 30/10/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/security-creds.html |

### Week 7 Achievements

* Delivered a fast, account-free mobile QR ordering experience (`table.html` / `table.js`) reflecting live portion availability.
* Implemented standards-compliant **OAuth 2.0 Authorization Code + PKCE** authentication with **Amazon Cognito** with zero client secrets in frontend code.
* Reinforced defense-in-depth design: client-side `cognito:groups` routing only selects the UI screen, while real authorization is enforced by **Cognito Authorizer** and **AWS Lambda**.
