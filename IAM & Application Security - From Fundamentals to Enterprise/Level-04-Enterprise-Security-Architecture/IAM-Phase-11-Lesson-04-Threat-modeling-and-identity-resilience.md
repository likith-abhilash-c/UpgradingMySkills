# 11.04 — Threat modeling and identity resilience

**Level 04** · Enterprise IAM and Zero Trust · Week 22–23

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-11-Lesson-03-Zero-Trust-and-continuous-evaluation.md) · [Next lesson](IAM-Phase-11-Lesson-05-Architecture-review-for-100-applications.md)

## How it works

STRIDE prompts review of spoofing, tampering, repudiation, information disclosure, denial of service and elevation of privilege. Map mitigations to trust boundaries. Plan separate responses for IdP outage, signing key compromise and ordinary certificate rotation.

**Flow**

> Diagram → boundaries → threats → controls → recovery exercise → residual risk

## Reading

- [OWASP threat modeling](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)
- [OWASP secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [NIST Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)

## Practice

Model an IdP outage. Separate new logins from existing sessions. Define safe behavior for sensitive operations, alert ownership, recovery time and acceptable data loss. Add an incident runbook for key replacement, evidence preservation and post-recovery checks.

## Interview rehearsal

**Why not allow every request during an outage?**

The outage does not establish authority. Preserve only explicitly permitted access whose validity can still be established.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
