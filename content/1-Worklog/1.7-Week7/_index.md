---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives

* Build the QR table ordering interface in `table.html` and `table.js`, covering table ID validation, **Guest Session** creation, portion-limited menu availability, and **Ordered Items** status tracking.
* Study and integrate Staff authentication with **Amazon Cognito User Pools** using **OAuth 2.0 Authorization Code + PKCE** via Cognito Hosted UI / Managed Login.
* Complete `login.html`, `callback.html`, `callback.js`, and `auth.js` to exchange authorization codes, verify ID Token claims, and route staff members by `cognito:groups`.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Building the Guest QR Ordering Page `table.html`:** <br> - Design mobile layout elements including the table badge, dish list, sticky bottom cart bar, order review dialog, and **Ordered Items** panel <br> - Show a clear prompt asking diners to scan a table QR code whenever `?table=` is missing or invalid | 26/10/2026 | 26/10/2026 | https://aws.amazon.com/serverless/ |
| Tue | **Implementing Guest Session, Menu & Order History in `table.js`:** <br> - Call `POST /v1/guest/sessions` to obtain `guest_session_token` when the table has an `OPEN` bill, showing a clear message if the table is not open yet <br> - Fetch `GET /v1/guest/menu`, disable dishes marked `UNAVAILABLE` or `max_portions = 0`, and group `ORDERED`, `COMPLETED`, and `REJECTED` portions via `GET /v1/guest/orders` without charging rejected items | 27/10/2026 | 27/10/2026 | https://000078.awsfcaj.com/ |
| Wed | **Studying Amazon Cognito OAuth 2.0 Authorization Code + PKCE:** <br> - Review Cognito Single-page application App Client settings without a client secret, disable self-registration, and configure Authorization code grant with PKCE `S256` on Hosted UI | 28/10/2026 | 28/10/2026 | https://000081.awsfcaj.com/ <br> https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html |
| Thu | **Developing `auth.js`, `login.html` & `callback.html`:** <br> - Generate `code_verifier` and SHA-256 `code_challenge`, strip `?code=` from the address bar immediately via `history.replaceState` on `/callback.html`, and check CSRF `state` within a 10-minute window <br> - Validate `iss`, `aud`, `token_use`, and `exp` on the ID Token, then read `cognito:groups` to redirect staff to `/finance.html`, `/reception.html`, `/kitchen.html`, or `/inventory.html` | 29/10/2026 | 29/10/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html |
| Fri | **Testing Tab-Scoped Session Storage & Sign-Out:** <br> - Keep only `id_token` in tab-scoped `sessionStorage` without saving refresh tokens, separated from `guestToken` on the Guest page <br> - Verify sign-out clears local session keys and redirects through Cognito `/logout` back to `/login.html` | 30/10/2026 | 30/10/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/security-creds.html |

### Week 7 Achievements

* Completed the mobile QR ordering page in `table.html` and `table.js` with live portion limits and accurate subtotals.
* Integrated **OAuth 2.0 Authorization Code + PKCE** sign-in with **Amazon Cognito**, removing URL auth codes and keeping zero client secrets in frontend code.
* Kept UI role redirects separate from backend access enforcement in **Cognito Authorizer** and **AWS Lambda**.
