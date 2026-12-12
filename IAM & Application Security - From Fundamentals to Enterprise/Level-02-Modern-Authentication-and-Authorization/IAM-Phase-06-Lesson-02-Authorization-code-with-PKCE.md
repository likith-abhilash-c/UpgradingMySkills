# 06.02 — Authorization code with PKCE

**Level 02** · OAuth 2.0, OIDC and SAML · Week 10–12

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-06-Lesson-01-OAuth-roles-and-delegated-access.md) · [Next lesson](IAM-Phase-06-Lesson-03-Service-device-and-delegated-downstream-flows.md)

## How it works

The client creates a high-entropy verifier and sends its S256 challenge with the authorization request. The returning code is exchanged with the verifier at the token endpoint. Bind the callback to the initiating browser transaction and validate state when used. Use exact registered redirects. Avoid implicit access-token delivery and the password grant.

**Flow**

> Client → authorization endpoint → callback with code → token endpoint with verifier → API

## Reading

- [RFC 9700 · OAuth security](https://www.rfc-editor.org/rfc/rfc9700.html)

## Practice

Draw browser and backend lanes. Mark the challenge, verifier, state and code. Explain why a browser app cannot protect a bundled secret. Document how cancellation ends the transaction.

## Interview rehearsal

**What does PKCE bind together?**

The authorization request and code exchange. A code alone is insufficient without the corresponding verifier.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
