# 01.04 — Stateful and stateless applications

**Level 01** · IAM fundamentals · Week 1

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-01-Lesson-03-Principals-and-resource-decisions.md) · [Next lesson](IAM-Phase-02-Lesson-01-Registration-and-verification.md)

## How it works

A stateful login often stores a session on the server and gives the browser a random reference. A self-contained token can let an API validate a request locally. Both systems still keep business data and configuration. The trade-off is how quickly an old decision can change.

**Flow**

> Browser → session lookup or token validation → current access policy → data

## Reading

- [OWASP session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [RFC 8725 · JWT best practices](https://www.rfc-editor.org/rfc/rfc8725.html)

## Practice

Draw both designs for the college portal. Remove a teacher from a class halfway through a login. Identify which component notices the change and what stale information could remain.

## Interview rehearsal

**Does stateless authentication eliminate all server state?**

No. Keys, account records and policy remain. Immediate access removal can require a fresh lookup or another invalidation mechanism.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
