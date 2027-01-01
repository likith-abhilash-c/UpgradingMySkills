# 05.02.01 · Identity sessions and authorization

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-04-Accessible-design-systems-and-localization.md) · [Next Lesson](Phase-02-Lesson-02-XSS-CSRF-and-CORS.md)

**⬜ Not Started** · Advanced · 6 h including practice · High interview priority

**Prerequisite** — [Accessible design systems and localization](Phase-01-Lesson-04-Accessible-design-systems-and-localization.md)

## The problem

A signed-in agent must not automatically gain administrator access.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Production readiness lab**.

## How it works

Authentication establishes identity.

Authorization decides what that identity can do to a resource. OpenID Connect adds identity to OAuth. In a backend-for-frontend design the backend handles the provider exchange and keeps tokens server-side. The browser holds an opaque session identifier. A trusted library verifies identity claims. Each API request resolves a session, tenant membership and operation policy.

## Worked example

Read this as a wire-format illustration. Blank lines separate sections or exchanges.

```http
Set-Cookie: __Host-desk=<opaque-id>; Path=/; Secure; HttpOnly; SameSite=Lax
```

### Predict, then check

This illustrative HTTPS cookie has no Domain attribute and is host scoped. HttpOnly limits script access to the value. The browser can still send it with requests. Rotate sessions after login or privilege change and invalidate them on logout.

## Troubleshooting drill

A valid session can still lack permission. Separate 401 from 403 in monitoring. Inspect cookie scope and expiry without logging secrets. A route guard alone cannot enforce ownership.

## Practical assignment · Production readiness lab

Diagram sign-in, provider callback, session creation, API read and logout. Use an established OIDC client with authorization code and PKCE in a sandbox. Test expired, revoked and insufficient-role sessions with synthetic accounts.

## Interview rehearsal

**Why distinguish ID and access tokens?**

**30 seconds** — An ID token conveys authentication to its relying party. An access token is intended for a resource server. Validate issuer, audience, lifetime and intended usage through a maintained library.

**Two-minute answer outline** — I separate proof of identity from the decision to allow a ticket change. A session resolves the actor. The API then checks active membership and the requested operation on that resource.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would draw the browser, identity provider, backend and session store. I would cover callback validation, session rotation, expiration, revocation and a role change during an open tab. I would test enforcement on the API directly with test identities.

**Interviewer follow-up** — How would a logout on one device affect another session?

## Reading path

- **🔴 Mandatory reading** · [Session Management - OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) · 15 min
  - Focus on cookie attributes. For interviews, be ready to protect session identifiers.

- **🟡 Recommended reading** · [OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · 12 min
  - Focus on deny by default. For interviews, be ready to enforce per-resource permissions.

- **🟢 Advanced and optional reading** · [Final: OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) · 20 min
  - Focus on authentication and claims. For interviews, be ready to distinguish token purposes.

- **🟢 Advanced and optional reading** · [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700.html) · 15 min
  - Focus on authorization code protection. For interviews, be ready to justify PKCE.

## Quick revision and self-check

> Authentication establishes identity. An ID token conveys authentication to its relying party. An access token is intended for a resource server. Validate issuer, audience, lifetime and intended usage through a maintained library.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-01-Lesson-04-Accessible-design-systems-and-localization.md) · [Next Lesson](Phase-02-Lesson-02-XSS-CSRF-and-CORS.md)
