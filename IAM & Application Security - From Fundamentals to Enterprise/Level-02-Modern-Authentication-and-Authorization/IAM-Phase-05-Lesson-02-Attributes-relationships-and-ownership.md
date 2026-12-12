# 05.02 — Attributes, relationships and ownership

**Level 02** · Authorization and access control · Week 8–9

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-05-Lesson-01-Roles-permissions-and-groups.md) · [Next lesson](IAM-Phase-05-Lesson-03-Claims-scopes-and-policy-enforcement.md)

## How it works

ABAC evaluates attributes of subject, resource, action and environment. ReBAC evaluates relationships such as manages or owns. Discretionary access control lets an owner delegate within limits. Mandatory access control uses centrally enforced rules such as classifications and clearances.

**Flow**

> Principal plus record plus context → policy → decision

## Reading

- [OWASP authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP multi-tenant security](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html)

## Practice

Model payslip access for an owner, another employee and a payroll officer. Compare a department attribute with a direct reporting relationship. Add a missing-attribute case and require denial.

## Interview rehearsal

**When would roles alone become hard to maintain?**

When each department, project and record needs different permissions. Relationships or trusted attributes can express scope without multiplying roles.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
