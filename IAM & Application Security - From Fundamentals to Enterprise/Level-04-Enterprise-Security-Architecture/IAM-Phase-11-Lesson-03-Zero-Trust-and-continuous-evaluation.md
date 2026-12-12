# 11.03 — Zero Trust and continuous evaluation

**Level 04** · Enterprise IAM and Zero Trust · Week 22–23

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Previous lesson](IAM-Phase-11-Lesson-02-IGA-PAM-and-access-certification.md) · [Next lesson](IAM-Phase-11-Lesson-04-Threat-modeling-and-identity-resilience.md)

## How it works

Zero Trust avoids granting implicit trust solely from network location. Evaluate identity, device posture, resource sensitivity and context. A policy decision can be revisited when risk changes. Segmentation limits exposure. Continuous enforcement depends on the signals and response mechanisms actually supported.

**Flow**

> Access request plus posture signals → policy decision → enforcement → telemetry → reassessment

## Reading

- [NIST Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [NIST authentication and authenticator management](https://pages.nist.gov/800-63-4/sp800-63b.html)

## Practice

Compare an employee on a managed device, a vendor on an unknown device and a high-risk administrator. Decide allow, deny or step-up for each resource. Define what should happen if device compliance changes mid-session.

## Interview rehearsal

**Does a corporate VPN prove access should be allowed?**

Network location contributes context. The system still evaluates the subject, device and requested resource.

## Discussion notes

<!-- Add dated clarifications and examples here. -->
