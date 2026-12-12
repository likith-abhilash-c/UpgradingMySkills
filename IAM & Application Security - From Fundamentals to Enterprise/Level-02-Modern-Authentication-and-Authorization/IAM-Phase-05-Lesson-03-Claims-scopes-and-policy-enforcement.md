# 05.03 — Claims, scopes and policy enforcement

**Level 02** · Authorization and access control · Week 8–9

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-05-Lesson-02-Attributes-relationships-and-ownership.md) · [Next lesson](IAM-Phase-05-Lesson-04-Project-4-Employee-authorization.md)

## How it works

A claim states something about a subject. A scope expresses an access grant in a particular API context. A policy decision point (PDP) evaluates rules. A policy enforcement point (PEP) applies the result. Middleware can check broad permission while the service checks the actual record.

**Flow**

> API middleware → load trusted record context → PDP → PEP → response

## Reading

- [OWASP authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP REST security](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)

## Practice

Write a rule requiring leave.approve, the manager relationship and different requester and approver. Compare a policy engine such as Open Policy Agent with a relationship system such as OpenFGA. Decide what the API does when no decision is available.

## Interview rehearsal

**Does an approval scope prove the target is a direct report?**

No. The service must evaluate the relationship for that specific record before approval.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
