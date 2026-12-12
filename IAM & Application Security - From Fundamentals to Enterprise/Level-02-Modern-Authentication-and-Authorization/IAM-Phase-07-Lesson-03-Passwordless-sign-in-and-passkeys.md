# 07.03 — Passwordless sign-in and passkeys

**Level 02** · SSO, MFA and passwordless login · Week 13–14

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-07-Lesson-02-MFA-step-up-and-recovery.md) · [Next lesson](IAM-Phase-07-Lesson-04-Project-6-Two-applications-and-MFA.md)

## How it works

Passwordless methods include email magic links and public-key credentials with different assurance properties. WebAuthn enables a relying party to verify a signed challenge using a registered public key. A passkey can be unlocked locally by a PIN or biometric. FIDO2 also supports external security keys.

**Flow**

> Server challenge → authenticator verifies user locally → signed response → server verifies

## Reading

- [NIST authentication and authenticator management](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

## Practice

Draw registration and sign-in in separate lanes. Label the relying party, browser, authenticator and public key. Compare losing a security key with losing mailbox access. Design a second authenticator option.

## Interview rehearsal

**Does the website receive my fingerprint?**

In a typical WebAuthn flow the biometric check stays local. The site receives cryptographic evidence and verification flags.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
