# 02.03 — Login policies and account status

**Level 01** · User management and credentials · Week 2–3

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-02-Lesson-02-Password-hashing-and-credential-storage.md) · [Next lesson](IAM-Phase-02-Lesson-04-Password-change-and-recovery.md)

## How it works

Verify credentials through the framework, enforce account status and apply additional factors as required. Use rate limits and monitoring to limit repeated failures. Permanent lockouts can block legitimate users. Public messages should avoid revealing which accounts exist while internal events preserve useful reason codes.

**Flow**

> Sign-in → rate policy → verification → status and MFA → session

## Reading

- [OWASP authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [NIST authentication and authenticator management](https://pages.nist.gov/800-63-4/sp800-63b.html)

## Practice

Build a decision table for correct credentials, wrong credentials, unknown user, locked account and suspended employee. Separate the public response from the internal audit reason. Include a safe unlock process.

## Interview rehearsal

**Why keep detailed reasons internally?**

Support teams need to distinguish policy failures from credential failures without exposing account membership to anonymous callers.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
