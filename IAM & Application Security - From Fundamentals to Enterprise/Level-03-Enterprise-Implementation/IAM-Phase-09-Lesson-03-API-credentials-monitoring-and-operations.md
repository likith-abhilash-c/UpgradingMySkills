# 09.03 — API credentials, monitoring and operations

**Level 03** · API and application security · Week 18–19

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-09-Lesson-02-Browser-and-input-protections.md) · [Next lesson](IAM-Phase-09-Lesson-04-Project-8-Secure-REST-API.md)

## How it works

TLS protects transport. API keys often identify a calling application without identifying an end user. Keep secrets in a controlled store, rotate them and limit access. Rate limits protect capacity. Log decisions and correlation IDs while excluding credentials. Review dependency updates and certificate expiration.

**Flow**

> TLS → caller validation → limits and access checks → operation → redacted event

## Reading

- [OWASP REST security](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
- [OWASP secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [OWASP TLS](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)

## Practice

Design responses for missing credentials, insufficient access, excessive requests and internal failure. Compare 401, 403, 429 and 500. Add a secret rotation owner, certificate expiry alert and dependency review schedule.

## Interview rehearsal

**How do you troubleshoot an API failure without logging tokens?**

Use correlation IDs, sanitized validation reasons, issuer aliases and timestamps. Restrict event access and apply retention rules.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
