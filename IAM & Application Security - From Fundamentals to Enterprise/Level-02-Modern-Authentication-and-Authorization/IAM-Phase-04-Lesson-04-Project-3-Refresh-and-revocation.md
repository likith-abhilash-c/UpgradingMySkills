# 04.04 — Project 3 - Refresh and revocation

**Level 02** · Tokens and JWT · Week 6–7

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-04-Lesson-03-Claims-and-API-validation.md) · [Next lesson](IAM-Phase-05-Lesson-01-Roles-permissions-and-groups.md)

## How it works

A refresh token can outlive an access token. Rotation replaces it on use. A server tracking a token family can respond to reuse by invalidating the active family and requiring sign-in. Already issued self-contained access tokens can remain usable until expiry unless checked separately.

**Flow**

> Sign in → short access lifetime → refresh and rotate → revoke family on logout

## Reading

- [RFC 9700 · OAuth security](https://www.rfc-editor.org/rfc/rfc9700.html)
- [RFC 8725 · JWT best practices](https://www.rfc-editor.org/rfc/rfc8725.html)

## Practice

Use a local standards-based issuer and protected API. Demonstrate expiry, successful refresh and logout. Test the provider’s configured reuse behavior with dummy fixtures. Document access-token lifetime, signing keys, secure storage and simultaneous refresh handling.

## Interview rehearsal

**Why might logout leave an API call valid briefly?**

The API may validate a previously issued token locally without consulting the issuer. Define an acceptable delay or require a fresh status decision.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
