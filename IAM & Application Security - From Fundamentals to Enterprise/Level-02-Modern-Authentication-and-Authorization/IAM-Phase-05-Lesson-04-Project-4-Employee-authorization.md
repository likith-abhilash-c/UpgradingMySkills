# 05.04 — Project 4 - Employee authorization

**Level 02** · Authorization and access control · Week 8–9

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-05-Lesson-03-Claims-scopes-and-policy-enforcement.md) · [Next lesson](IAM-Phase-06-Lesson-01-OAuth-roles-and-delegated-access.md)

## How it works

Use explicit permissions for operations and trusted record relationships for scope. Apply the same checks to list, read, edit and export paths. A filtered list alone cannot secure a separate record endpoint.

**Flow**

> Request → authenticated employee → action and ownership checks → filtered result

## Reading

- [OWASP authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)

## Practice

Implement an employee and leave API with framework policies. Deliver an authorization matrix, role tables and tests for own profile, colleague profile, team approval, self-approval, HR update and admin role assignment. Check both allowed and denied cases.

## Interview rehearsal

**How would you prove the policy works?**

Map each business rule to positive and negative automated tests and review decision logs when a test fails.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
