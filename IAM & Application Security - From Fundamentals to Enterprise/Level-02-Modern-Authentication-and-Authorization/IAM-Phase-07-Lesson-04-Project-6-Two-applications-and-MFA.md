# 07.04 — Project 6 - Two applications and MFA

**Level 02** · SSO, MFA and passwordless login · Week 13–14

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-07-Lesson-03-Passwordless-sign-in-and-passkeys.md) · [Next lesson](../Level-03-Enterprise-Implementation/IAM-Phase-08-Lesson-01-Entra-tenants-and-application-identities.md)

## How it works

Shared sign-in does not imply identical authorization. Two clients can trust the same provider while using different callback URLs, application sessions and assurance requirements.

**Flow**

> Employee → shared IdP → HR portal or expenses app → step-up for bank change

## Reading

- [Keycloak administration guide](https://www.keycloak.org/docs/latest/server_admin/)
- [NIST authentication and authenticator management](https://pages.nist.gov/800-63-4/sp800-63b.html)

## Practice

Connect two local clients to one test realm. Verify SSO, independent app permissions, a fresh MFA requirement for bank changes and local versus shared logout. Save a session-state diagram and recovery checklist.

## Interview rehearsal

**What would you check if step-up keeps repeating?**

Check requested assurance, returned authentication evidence, freshness rules and the app’s session update logic.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
