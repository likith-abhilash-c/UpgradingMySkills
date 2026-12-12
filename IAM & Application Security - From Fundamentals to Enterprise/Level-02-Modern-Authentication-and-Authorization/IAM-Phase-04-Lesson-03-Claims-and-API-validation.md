# 04.03 — Claims and API validation

**Level 02** · Tokens and JWT · Week 6–7

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-04-Lesson-02-Signatures-encryption-and-key-rotation.md) · [Next lesson](IAM-Phase-04-Lesson-04-Project-3-Refresh-and-revocation.md)

## How it works

Use an established validator configured with an expected issuer, audience, token type and allowed algorithms. Verify integrity and validity times. iss identifies the issuer, sub the subject, aud the recipient, exp expiry, nbf earliest use, iat issue time and jti a token identifier. Required claims depend on the profile.

**Flow**

> Incoming token → validate type, signature, issuer, audience and time → authorize action

## Reading

- [RFC 8725 · JWT best practices](https://www.rfc-editor.org/rfc/rfc8725.html)
- [OWASP REST security](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)

## Practice

Configure local middleware with a test issuer. Create unit fixtures for an expired token, wrong audience, valid token without permission and valid authorized request. Separate authentication failures from authorization denials.

## Interview rehearsal

**Why check audience after signature verification?**

One trusted issuer can serve several APIs. A correctly signed token meant for another API should not confer access here.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
