# 12.03 — Interview rehearsal and portfolio review

**Level 04** · Capstone and interview preparation · Week 24–26

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-12-Lesson-02-Capstone-implementation-and-verification.md)

## How it works

Explain your system at three depths. Give a 30-second definition, a two-minute request walkthrough and a five-minute design defense. Separate first-company responsibilities from personal lab work. Use actual evidence and avoid invented production metrics.

**Flow**

> Business need → decision → implementation → verification → trade-off → improvement

## Reading

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [NIST Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)

## Practice

Prepare architecture decision records and a redacted demo. Practice three scenarios: access persists after termination, a legitimate employee receives 403, and a customer requests SSO. For each identify the first evidence to check, likely ownership and how to verify resolution. Score correctness, clarity, ownership and trade-offs from 1 to 5.

## Interview rehearsal

**What would you change before deploying this project?**

Name an untested assumption, its risk and a verification plan. For example, rehearse signing-key rollover across all API instances before claiming seamless rotation.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
