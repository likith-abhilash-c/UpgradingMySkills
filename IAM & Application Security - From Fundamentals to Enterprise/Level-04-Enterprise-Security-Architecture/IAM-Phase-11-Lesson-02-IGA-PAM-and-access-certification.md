# 11.02 — IGA, PAM and access certification

**Level 04** · Enterprise IAM and Zero Trust · Week 22–23

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-11-Lesson-01-Directories-hybrid-identity-and-SCIM.md) · [Next lesson](IAM-Phase-11-Lesson-03-Zero-Trust-and-continuous-evaluation.md)

## How it works

Identity governance defines who approves access, how it is reviewed and how exceptions expire. PAM controls elevated operations. Time-limited privilege activation differs from creating a user at first sign-in. Separate request, approval, activation and review.

**Flow**

> Request → independent approval → limited activation → logged use → expiry → review

## Reading

- [NIST Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [OWASP authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

## Practice

Design a quarterly contractor review and a temporary database administrator workflow. Include owners, evidence, expiry, emergency access and what happens if the reviewer leaves.

## Interview rehearsal

**How do you show that an access review worked?**

Trace a rejected assignment through removal to a verified downstream result. An approval report alone does not prove enforcement.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
