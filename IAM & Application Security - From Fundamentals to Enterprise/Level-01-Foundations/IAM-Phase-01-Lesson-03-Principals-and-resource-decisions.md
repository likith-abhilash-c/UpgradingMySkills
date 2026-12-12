# 01.03 — Principals and resource decisions

**Level 01** · IAM fundamentals · Week 1

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-01-Lesson-02-HTTP-HTTPS-and-trust-boundaries.md) · [Next lesson](IAM-Phase-01-Lesson-04-Stateful-and-stateless-applications.md)

## How it works

Describe each decision as a subject, action, resource and context. The principal is the recognized caller. A subject can be a person represented by an application. A nightly job can operate under its own identity. A trust boundary occurs where data crosses between different levels of control.

**Flow**

> Caller → validated principal → rule for action and record → allow or deny → audit

## Reading

- [OWASP authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP threat modeling](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)

## Practice

For a college portal, list a student reading their own grade, a teacher updating an assigned class and an administrator managing accounts. Add a denied case for each. Record who acted and whose data changed.

## Interview rehearsal

**Should a platform administrator automatically see grades?**

Only if the business explicitly grants that access. Managing accounts and reading academic records are separate operations.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
