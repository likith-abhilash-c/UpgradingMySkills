# 09.01 — OWASP and application security requirements

**Level 03** · API and application security · Week 18–19

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-08-Lesson-05-Project-7-Compare-identity-providers.md) · [Next lesson](IAM-Phase-09-Lesson-02-Browser-and-input-protections.md)

## How it works

The OWASP Top 10 summarizes major web risks. The API Security Top 10 highlights API-specific concerns. ASVS provides verification requirements. Broken object level authorization (BOLA) occurs when an operation lacks a proper check on the target object. An insecure direct object reference (IDOR) is a common expression of this problem.

**Flow**

> Risk → security requirement → control → automated test → evidence

## Reading

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)

## Practice

Map payroll disclosure, excessive profile fields and unauthorized role changes to object, property and function-level checks. Choose an ASVS requirement for each. Write local tests with synthetic users and assert no unauthorized data is returned.

## Interview rehearsal

**Does a random record ID solve object authorization?**

No. The backend must verify access to the selected object regardless of the identifier format.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
