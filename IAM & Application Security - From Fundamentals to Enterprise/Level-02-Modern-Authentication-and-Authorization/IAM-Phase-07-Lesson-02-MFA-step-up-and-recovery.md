# 07.02 — MFA, step-up and recovery

**Level 02** · SSO, MFA and passwordless login · Week 13–14

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-07-Lesson-01-SSO-federation-and-logout.md) · [Next lesson](IAM-Phase-07-Lesson-03-Passwordless-sign-in-and-passkeys.md)

## How it works

Factors include knowledge, possession and inherence. HOTP uses a counter and TOTP uses time. Push prompts require careful user confirmation. Adaptive policies consider risk. Step-up requires stronger or fresher authentication before a sensitive action. Recovery must preserve the required assurance.

**Flow**

> Normal session → sensitive change → fresh verification → short authorization window

## Reading

- [NIST authentication and authenticator management](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

## Practice

Design enrollment, recovery codes and lost-device handling for payroll changes. Compare a password plus PIN with a password plus authenticator. Document how replacement factors are verified and old factors retired.

## Interview rehearsal

**Are two passwords MFA?**

No. Both are knowledge factors. A second factor must provide a distinct kind of evidence.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
