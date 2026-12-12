# 04.01 — Opaque tokens, bearer tokens and JWTs

**Level 02** · Tokens and JWT · Week 6–7

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](../Level-01-Foundations/IAM-Phase-03-Lesson-05-Project-2-Distributed-session-login.md) · [Next lesson](IAM-Phase-04-Lesson-02-Signatures-encryption-and-key-rotation.md)

## How it works

Opaque describes a value whose meaning the caller cannot inspect. Bearer describes how possession authorizes use. JWT describes a claims format. These properties are independent. An access token authorizes API calls, a refresh token requests new access tokens and an ID token describes authentication to a client.

**Flow**

> Client → access token → resource API · Client → refresh token → authorization server

## Reading

- [RFC 8725 · JWT best practices](https://www.rfc-editor.org/rfc/rfc8725.html)
- [RFC 9700 · OAuth security](https://www.rfc-editor.org/rfc/rfc9700.html)
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)

## Practice

Make a table of recipient, purpose, storage and expiry for each token. Compare local signature validation with a server lookup for an opaque reference. Identify which component can report revocation.

## Interview rehearsal

**Can an opaque token be a bearer token?**

Yes. Its format is opaque and its use can still depend on possession alone.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
