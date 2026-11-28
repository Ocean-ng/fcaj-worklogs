---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives

* Build the QR table ordering interface for restaurant guests (`table.html` & `table.js`): table ID regex validation (`^T[A-Z0-9_-]{1,30}$`), **Guest Session** initialization, portion-capped menu availability (`max_portions`), and **Ordered Items** status tracking.
* Study and implement Staff authentication with **Amazon Cognito User Pools** using **OAuth 2.0 Authorization Code + PKCE (`S256`)** via Cognito **Managed Login / Hosted UI**.
* Develop `login.html`, `callback.html`, `callback.js`, and `auth.js` to exchange authorization codes, verify ID Token claims, and route staff members according to `cognito:groups`.

### Tasks Implemented This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|------|-----------|-------------|----------------|---------------|
| Mon | **Building the Guest QR Ordering Page (`table.html`):** <br> - Design mobile-friendly layout components including the table badge, dish list, sticky bottom cart bar (`cart-bar`), order review `<dialog>`, and **Ordered Items** section <br> - Render a clear prompt instructing diners to scan a valid table QR code whenever `?table=` is missing or invalid | 26/10/2026 | 26/10/2026 | https://aws.amazon.com/serverless/ |
| Tue | **Implementing Guest Session, Menu & Order History in `table.js`:** <br> - Call `POST /v1/guest/sessions` to obtain `guest_session_token` for `OPEN` bills (handling `409` unopened-table states cleanly) <br> - Load `GET /v1/guest/menu` (disabling items marked `UNAVAILABLE` or `max_portions = 0`) and group portion statuses (`ORDERED`, `COMPLETED`, `REJECTED`, excluding rejected portions from subtotals) via `GET /v1/guest/orders` | 27/10/2026 | 27/10/2026 | https://000078.awsfcaj.com/ |
| Wed | **Studying Amazon Cognito OAuth 2.0 Authorization Code + PKCE:** <br> - Review Cognito **Single-page application (SPA)** App Client settings (no client secret, self-registration disabled) using **Authorization code grant with PKCE (`S256`)** and Hosted UI / Managed Login | 28/10/2026 | 28/10/2026 | https://000081.awsfcaj.com/ <br> https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html |
| Thu | **Developing `auth.js`, `login.html` & `callback.html`:** <br> - Generate random `code_verifier` and SHA-256 `code_challenge`, strip `?code=` from the URL bar immediately via `history.replaceState` on `/callback.html`, and enforce 10-minute CSRF `state` validation <br> - Verify ID Token claims (`iss`, `aud`, `token_use === 'id'`, `exp`) and read `cognito:groups` to route users (`ADMIN -> /finance.html`, `RECEPTION -> /reception.html`, `KITCHEN -> /kitchen.html`, `INVENTORY -> /inventory.html`) | 29/10/2026 | 29/10/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html |
| Fri | **Testing Tab-Scoped Session Storage & Clean Sign-Out:** <br> - Persist only `id_token` inside tab-scoped `sessionStorage` (without storing long-lived refresh tokens), isolated from transient `guestToken` state on the Guest page <br> - Verify `logout()` clears local session keys and redirects through Cognito `/logout` (`logout_uri: /login.html`) | 30/10/2026 | 30/10/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/security-creds.html |

### Week 7 Achievements

* Delivered a responsive, account-free mobile QR ordering page (`table.html` / `table.js`) with real-time portion limits and accurate order history subtotals.
* Implemented secure **OAuth 2.0 Authorization Code + PKCE** authentication with **Amazon Cognito** (stripping URL auth codes, persisting no refresh tokens, and embedding zero client secrets).
* Maintained strict separation between UI convenience routing (`cognito:groups`) and backend enforcement (**Cognito Authorizer** + **AWS Lambda**).
