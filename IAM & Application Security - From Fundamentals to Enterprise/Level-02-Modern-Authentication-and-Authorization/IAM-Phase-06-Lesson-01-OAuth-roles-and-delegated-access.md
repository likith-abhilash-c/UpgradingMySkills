# 06.01 — OAuth roles and delegated access

**Level 02** · OAuth 2.0, OIDC and SAML · Week 10–12

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-05-Lesson-04-Project-4-Employee-authorization.md) · [Next lesson](IAM-Phase-06-Lesson-02-Authorization-code-with-PKCE.md)

## How it works

OAuth lets a client obtain limited access to a resource server. A resource owner can authorize delegated access through an authorization server. A client ID identifies an app. Confidential clients can protect credentials. Code delivered to browsers or installed on user devices cannot keep a shared secret confidential.

**Flow**

> User grants access → authorization server issues grant → client calls resource server

## Reading

- [RFC 9700 · OAuth security](https://www.rfc-editor.org/rfc/rfc9700.html)
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)

## Practice

Map a calendar scheduling app to all four roles. Choose the narrowest useful scope and define a registered redirect URI. Explain how declining consent affects the booking flow.

## Interview rehearsal

**Is an OAuth access token enough to implement user login?**

OAuth defines resource access. Use an authentication protocol such as OpenID Connect for interoperable sign-in.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
