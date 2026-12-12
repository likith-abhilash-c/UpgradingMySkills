# 11.05 — Architecture review for 100 applications

**Level 04** · Enterprise IAM and Zero Trust · Week 22–23

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-11-Lesson-04-Threat-modeling-and-identity-resilience.md) · [Next lesson](IAM-Phase-12-Lesson-01-Capstone-design-and-decisions.md)

## How it works

A large program needs an authoritative identity source, ownership for each application, centralized authentication, resource-specific enforcement and evidence of removal. Group applications by integration capability and risk before migration.

**Flow**

> HR and vendors → hybrid directory → IdP and provisioning → apps → audit and governance

## Reading

- [NIST Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [RFC 7644 · SCIM](https://www.rfc-editor.org/rfc/rfc7644.html)
- [OWASP threat modeling](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)

## Practice

Design for 10,000 employees, 100 apps, contractors, remote work, privileged users and on-premises systems. Deliver a migration plan with pilot, rollback, legacy exceptions, access reviews, recovery and metrics such as verified offboarding delay.

## Interview rehearsal

**Which systems would you migrate first?**

Choose a representative low-impact pilot with a clear owner. Use its results to prioritize higher-risk apps and resolve legacy dependencies.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
