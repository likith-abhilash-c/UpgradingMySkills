# 06.06 — Project 5 - Federated login

**Level 02** · OAuth 2.0, OIDC and SAML · Week 10–12

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-06-Lesson-05-SAML-federation.md) · [Next lesson](IAM-Phase-07-Lesson-01-SSO-federation-and-logout.md)

## How it works

A local account can map to several verified external identities. Never merge accounts solely because two providers return the same email. Require authenticated proof of control before linking and keep a path for recovery.

**Flow**

> Google or Microsoft → OIDC callback → issuer and subject lookup → local profile

## Reading

- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)
- [RFC 9700 · OAuth security](https://www.rfc-editor.org/rfc/rfc9700.html)

## Practice

Use maintained OIDC middleware with test registrations for Google and Microsoft. Configure code flow with PKCE and explicit callbacks. Test first login, repeat login, consent cancellation, email collision and authenticated linking. Deliver a mapping table and sequence diagram.

## Interview rehearsal

**Why use issuer and subject together?**

Two issuers can use the same subject value for different people. The pair identifies the external subject in its issuer context.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
