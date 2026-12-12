# 06.04 — OpenID Connect sign-in

**Level 02** · OAuth 2.0, OIDC and SAML · Week 10–12

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-06-Lesson-03-Service-device-and-delegated-downstream-flows.md) · [Next lesson](IAM-Phase-06-Lesson-05-SAML-federation.md)

## How it works

OIDC adds authentication to OAuth. Discovery advertises issuer metadata and endpoints. The client validates the ID token, including issuer, audience, signature, time and nonce when sent. State correlates the callback. Nonce associates an ID token with a sign-in request. Match UserInfo subject to the ID token.

**Flow**

> Client → openid scope → authorization code → ID token validation → local session

## Reading

- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)
- [RFC 9700 · OAuth security](https://www.rfc-editor.org/rfc/rfc9700.html)

## Practice

Draw sign-in and logout separately. Record what happens to the application session and provider session. Use issuer plus subject as the external identity key and explain why email can change.

## Interview rehearsal

**Should a client send an ID token as its API credential?**

No. The ID token is intended for the client. Request an access token for the API.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
