# 06.05 — SAML federation

**Level 02** · OAuth 2.0, OIDC and SAML · Week 10–12

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-06-Lesson-04-OpenID-Connect-sign-in.md) · [Next lesson](IAM-Phase-06-Lesson-06-Project-5-Federated-login.md)

## How it works

An identity provider returns an XML response containing an assertion to the service provider’s Assertion Consumer Service (ACS). Metadata supplies endpoint and certificate information. A maintained SAML library checks trusted signatures, audience, destination, timing and request correlation where applicable.

**Flow**

> SP sends AuthnRequest → IdP authenticates → browser posts response to ACS → SP session

## Reading

- [Microsoft SAML SSO](https://learn.microsoft.com/en-us/entra/identity-platform/single-sign-on-saml-protocol)
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)

## Practice

Compare SP-initiated sign-in with an unsolicited IdP-initiated response. Identify the missing original request in the second case. Draw certificate rollover and contrast the assertion with an OIDC ID token.

## Interview rehearsal

**Why exchange metadata?**

It establishes expected identifiers, endpoints and key information. Changes must come through a trusted process.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
