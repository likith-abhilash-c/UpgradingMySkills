# 05.01 — Roles, permissions and groups

**Level 02** · Authorization and access control · Week 8–9

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-04-Lesson-04-Project-3-Refresh-and-revocation.md) · [Next lesson](IAM-Phase-05-Lesson-02-Attributes-relationships-and-ownership.md)

## How it works

Role-based access control (RBAC) assigns permissions through job roles. Groups organize people. Many-to-many tables let one employee hold multiple roles. Hierarchies can simplify assignment but obscure inherited permissions. Separate approval powers when combining roles creates conflicts.

**Flow**

> Users → UserRoles → Roles → RolePermissions → Permissions

## Reading

- [OWASP authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

## Practice

Create Employee, Manager, HR and Admin roles. Map five operations and check the effective permissions of an employee with two roles. Prevent self-approval even when the employee also manages a team.

## Interview rehearsal

**Does a manager role permit approving any leave request?**

Only within the scope defined by policy. The reporting relationship and identity of the requester still matter.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
