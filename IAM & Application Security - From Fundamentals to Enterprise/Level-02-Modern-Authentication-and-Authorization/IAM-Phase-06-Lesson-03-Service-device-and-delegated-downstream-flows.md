# 06.03 — Service, device and delegated downstream flows

**Level 02** · OAuth 2.0, OIDC and SAML · Week 10–12

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-06-Lesson-02-Authorization-code-with-PKCE.md) · [Next lesson](IAM-Phase-06-Lesson-04-OpenID-Connect-sign-in.md)

## How it works

Client credentials represents a confidential client acting for itself. Device authorization lets a user approve on a second device while the client polls. Token exchange can obtain a token appropriate for another audience. An on-behalf-of flow carries delegated user context downstream according to provider policy.

**Flow**

> User → API A → authorized exchange → token for API B → API B

## Reading

- [Microsoft client credentials](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow)
- [RFC 8628 · device authorization](https://www.rfc-editor.org/rfc/rfc8628.html)
- [RFC 8693 · token exchange](https://www.rfc-editor.org/rfc/rfc8693.html)

## Practice

Choose a flow for a nightly report, a TV app and a user-facing API calling payroll. Name the principal, audience and consent boundary for each. Compare a new grant with a refresh of an existing grant.

## Interview rehearsal

**Why avoid forwarding API A’s token to B?**

Its audience and permissions may be specific to A. B needs a token intended for B.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
