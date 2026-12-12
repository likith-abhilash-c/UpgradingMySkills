# 02.05 — Project 1 - User lifecycle service

**Level 01** · User management and credentials · Week 2–3

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-02-Lesson-04-Password-change-and-recovery.md) · [Next lesson](IAM-Phase-03-Lesson-01-Sessions-and-the-browser-cookie-jar.md)

## How it works

The account, its credentials and its profile change for different reasons. Restrict status transitions to authorized actors. A suspension should stop access without deleting the evidence needed for review. Deletion needs a defined retention and ownership policy.

**Flow**

> HR or registration → account service → credentials and profile → audit

## Reading

- [OWASP authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP forgot password](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)

## Practice

Build a local registration, verification, login, profile, recovery and suspension workflow with framework identity APIs. Use a test mail sink. Deliver a schema, login history and tests proving pending and suspended users cannot open the dashboard. Include reactivation and deletion rules.

## Interview rehearsal

**How would you troubleshoot a valid password rejected at sign-in?**

Check the internal reason, verification status, account state, throttling and MFA outcome using a correlation ID. Never request the password.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
