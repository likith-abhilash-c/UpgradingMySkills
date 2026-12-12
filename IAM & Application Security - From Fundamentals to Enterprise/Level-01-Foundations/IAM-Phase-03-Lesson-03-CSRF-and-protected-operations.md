# 03.03 — CSRF and protected operations

**Level 01** · Sessions and cookies · Week 4–5

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-03-Lesson-02-Cookie-scope-and-browser-storage.md) · [Next lesson](IAM-Phase-03-Lesson-04-Timeouts-logout-and-remembered-devices.md)

## How it works

Cross-site request forgery matters when a browser automatically attaches authority such as cookies. A framework antiforgery token lets the server verify that a state-changing submission includes the expected evidence. SameSite and origin checks are additional controls. Keep GET operations free of state changes.

**Flow**

> Render form with token → submit form and cookie → validate token → authorize change

## Reading

- [OWASP CSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

## Practice

Enable framework antiforgery checks on a local profile form. Write integration tests for a valid submission and a missing token. Verify the rejected request changes no profile data.

## Interview rehearsal

**Why does the API still check ownership after CSRF validation?**

A valid form submission can still request an operation outside the user’s permissions.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
