# 03.05 — Project 2 - Distributed session login

**Level 01** · Sessions and cookies · Week 4–5

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-03-Lesson-04-Timeouts-logout-and-remembered-devices.md) · [Next lesson](../Level-02-Modern-Authentication-and-Authorization/IAM-Phase-04-Lesson-01-Opaque-tokens-bearer-tokens-and-JWTs.md)

## How it works

With multiple app instances, a shared store such as Redis can make a session available across nodes. Use a consistent key namespace, expiry policy and framework protection keys where required. Treat an unavailable store as an inability to establish session validity.

**Flow**

> Browser → load balancer → app A or B → shared session store

## Reading

- [OWASP session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

## Practice

Run two local app instances using the same test store. Sign in through A and load the profile through B. Log out through B and verify A refuses the session. Add concurrent-device controls and an unavailable-store test. Deliver a sequence diagram and results.

## Interview rehearsal

**Why might login break only after scaling out?**

Nodes may use different session stores, key material or cookie settings. Compare configuration and session lookup outcomes across instances.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
