# 12.02 — Capstone implementation and verification

**Level 04** · Capstone and interview preparation · Week 24–26

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-12-Lesson-01-Capstone-design-and-decisions.md) · [Next lesson](IAM-Phase-12-Lesson-03-Interview-rehearsal-and-portfolio-review.md)

## How it works

Implement one complete path before adding more features. A useful first path starts at OIDC sign-in, resolves the active membership, reads an authorized payslip and produces a safe audit event. Then add lifecycle and failure cases.

**Flow**

> Sign-in → membership → permission and ownership → scoped record → audit evidence

## Reading

- [OWASP REST security](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

## Practice

Build with your preferred stack, for example ASP.NET Core, React, PostgreSQL and Redis. Add a standards-based provider, protected API, client credentials job, session revocation and secret storage. Test wrong tenant, removed membership, expired session and unavailable dependency. Deliver OpenAPI, setup instructions, test results and deployment rollback steps.

## Interview rehearsal

**How do you distinguish implemented features from plans?**

Keep an evidence table naming each feature, test, result and limitation. Mark designs that have not been run.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
