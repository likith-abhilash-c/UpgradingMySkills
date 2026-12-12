# 02.04 — Password change and recovery

**Level 01** · User management and credentials · Week 2–3

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-02-Lesson-03-Login-policies-and-account-status.md) · [Next lesson](IAM-Phase-02-Lesson-05-Project-1-User-lifecycle-service.md)

## How it works

A password change begins in an authenticated session and usually requires fresh verification. Recovery starts when the user cannot sign in. Send a purpose-bound, short-lived random link through a verified channel. Store a digest of the secret and consume it atomically. Notify the user and apply the session revocation policy.

**Flow**

> Request → generic acknowledgement → verified channel → single use → notification

## Reading

- [OWASP forgot password](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
- [OWASP session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

## Practice

Draw PasswordReset records and transitions for valid, expired and already-used links. Write a local test expecting a second submission to fail. Include what happens to other signed-in devices.

## Interview rehearsal

**Why avoid automatically signing in after reset?**

A separate normal sign-in ensures the usual authentication and MFA policies run after recovery.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
