# 04.02 — Signatures, encryption and key rotation

**Level 02** · Tokens and JWT · Week 6–7

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-04-Lesson-01-Opaque-tokens-bearer-tokens-and-JWTs.md) · [Next lesson](IAM-Phase-04-Lesson-03-Claims-and-API-validation.md)

## How it works

A common compact signed JWT has Base64URL header, payload and signature segments. JWS protects integrity. JWE provides encryption. HS256 uses a shared secret. RS256 and ES256 use private signing and public verification keys. A JWK represents a key and a JWKS is a set. A key ID helps choose among trusted keys.

**Flow**

> Issuer signs privately → API selects trusted public key → verifies signature

## Reading

- [RFC 8725 · JWT best practices](https://www.rfc-editor.org/rfc/rfc8725.html)
- [OWASP secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

## Practice

Draw a timeline for publishing a new public key, starting new signatures and retiring the old key after valid tokens age out. Explain why symmetric verification secrets must stay private. Use only synthetic data.

## Interview rehearsal

**Can a reader see the claims in a signed JWT?**

Usually yes. Encoding is reversible. Omit sensitive data unless the design explicitly protects confidentiality.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
