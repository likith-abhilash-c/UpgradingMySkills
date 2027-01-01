# 05.02.02 · XSS CSRF and CORS

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-01-Identity-sessions-and-authorization.md) · [Next Lesson](Phase-02-Lesson-03-Tenant-isolation-and-policy-tests.md)

**⬜ Not Started** · Advanced · 6 h including practice · High interview priority

**Prerequisite** — [Identity sessions and authorization](Phase-02-Lesson-01-Identity-sessions-and-authorization.md)

## The problem

Moving the UI to a second origin breaks authenticated saves.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Production readiness lab**.

## How it works

Angular escapes interpolated text and sanitizes supported binding contexts.

Direct DOM sinks and trust bypasses need review. XSS executes untrusted content in a page. CSRF abuses automatically attached credentials. Use appropriate anti-CSRF tokens, origin validation and cookie policy. CORS controls browser access to cross-origin responses and may require a preflight. It is separate from user authorization.

## Worked example

Use this fragment in an Angular component template with the fields described below.

```html
<p>{{ ticket.title }}</p>
<a [href]="ticket.helpUrl">Help</a>
```

### Predict, then check

The title is text. Angular applies URL-context handling to href. Apply an application destination policy for external links. Prefer same-origin /api deployment when feasible and verify server-side XSRF token validation for cookie-authenticated writes.

## Troubleshooting drill

A server can receive a request even when the browser blocks access to its response. Inspect OPTIONS separately from the actual request. Credentialed cross-origin reads require an explicit permitted origin and correct credentials configuration.

## Practical assignment · Production readiness lab

In a local test app render a title containing literal `<b>Help</b>`. Verify text stays literal. Test a valid write and a missing CSRF token with a test account. Document allowed origins, methods and headers.

## Interview rehearsal

**Does HttpOnly eliminate XSS risk?**

**30 seconds** — It reduces access to cookie contents. Executing code in the origin can still interact with the application. Keep safe sinks, a restrictive CSP and server-side checks.

**Two-minute answer outline** — I identify whether the problem involves executing content, attaching credentials or reading a cross-origin response. Those are separate browser behaviors and require different controls.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would trace a cookie-authenticated write through origin checks, CSRF validation and authorization. I would inspect rendering contexts independently and verify that trusted origins are narrow enough for credentialed traffic.

**Interviewer follow-up** — Why can a browser report CORS failure after a server has processed a request?

## Reading path

- **🔴 Mandatory reading** · [Angular security](https://angular.dev/best-practices/security) · 15 min
  - Focus on security contexts. For interviews, be ready to recognize risky rendering.

- **🟡 Recommended reading** · [Cross-Site Request Forgery Prevention - OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) · 12 min
  - Focus on token patterns. For interviews, be ready to defend authenticated writes.

- **🟢 Advanced and optional reading** · [Cross-Origin Resource Sharing (CORS) - HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) · 20 min
  - Focus on preflight and credentials. For interviews, be ready to diagnose cross-origin failures.

## Quick revision and self-check

> Angular escapes interpolated text and sanitizes supported binding contexts. It reduces access to cookie contents. Executing code in the origin can still interact with the application. Keep safe sinks, a restrictive CSP and server-side checks.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-02-Lesson-01-Identity-sessions-and-authorization.md) · [Next Lesson](Phase-02-Lesson-03-Tenant-isolation-and-policy-tests.md)
