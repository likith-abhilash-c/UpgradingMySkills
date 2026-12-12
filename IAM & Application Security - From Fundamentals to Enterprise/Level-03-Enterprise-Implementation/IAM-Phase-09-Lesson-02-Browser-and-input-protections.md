# 09.02 — Browser and input protections

**Level 03** · API and application security · Week 18–19

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-09-Lesson-01-OWASP-and-application-security-requirements.md) · [Next lesson](IAM-Phase-09-Lesson-03-API-credentials-monitoring-and-operations.md)

## How it works

Cross-site scripting (XSS) occurs when untrusted content executes in a browser. Use context-aware encoding and safe rendering APIs. Content Security Policy (CSP) restricts permitted content sources. CORS controls cross-origin browser reads. CSRF protection addresses unwanted authenticated actions. Parameterized SQL keeps data separate from query syntax.

**Flow**

> Request → schema validation → parameterized query → safe rendering → browser policies

## Reading

- [OWASP CSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP REST security](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)

## Practice

Review a local profile form. Specify accepted fields, lengths, output context, CSRF protection and allowed origins. Check that unexpected fields are ignored or rejected. For server-side URL fetching, restrict destinations and outbound access to reduce SSRF risk.

## Interview rehearsal

**Does CORS replace API authorization?**

No. CORS is a browser policy. Every client still needs appropriate authorization at the server.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
