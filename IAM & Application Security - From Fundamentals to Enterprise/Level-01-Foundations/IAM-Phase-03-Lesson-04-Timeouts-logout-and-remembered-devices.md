# 03.04 — Timeouts, logout and remembered devices

**Level 01** · Sessions and cookies · Week 4–5

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-03-Lesson-03-CSRF-and-protected-operations.md) · [Next lesson](IAM-Phase-03-Lesson-05-Project-2-Distributed-session-login.md)

## How it works

An idle timeout measures inactivity. An absolute timeout caps total lifetime. Enforce both on the server. Logout invalidates the server session and expires the browser cookie. A remember-me feature should have its own revocable credential and expiry. Sensitive operations may require fresh authentication.

**Flow**

> Session created → activity updates idle deadline → earliest deadline ends session

## Reading

- [OWASP session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [NIST authentication and authenticator management](https://pages.nist.gov/800-63-4/sp800-63b.html)

## Practice

Assume a 15-minute idle limit and an 8-hour maximum. Start at 09:00 and make one request at 09:10. Explain why 09:26 needs login. Compare logout here, logout everywhere and revoking a remembered device.

## Interview rehearsal

**Does deleting the browser cookie revoke the server session?**

No. The server must also invalidate the session or otherwise reject the old identifier.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
