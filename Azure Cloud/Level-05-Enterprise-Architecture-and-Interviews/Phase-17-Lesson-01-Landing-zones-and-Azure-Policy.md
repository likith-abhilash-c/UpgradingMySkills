[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](../Level-04-Deployment-and-Operations/Phase-16-Lesson-02-Project-4-Release-and-incident-drill.md) · [Next lesson →](Phase-17-Lesson-02-Multitenancy-and-isolation-boundaries.md)

# 33 · Landing zones and Azure Policy

Level 05 · Phase 17 · Enterprise governance  
⬜ Not started · 5 hours including practice · Advanced design · Interview priority **High**

**Before starting** — [Project 4 Release and incident drill](../Level-04-Deployment-and-Operations/Phase-16-Lesson-02-Project-4-Release-and-incident-drill.md)

## Engineering problem

Several product teams need subscriptions with common controls. How do you delegate without reviewing every deployment by hand?

**Learning objective** — Assign shared platform and workload responsibilities. Demonstrate your answer with the exercise below.

## How it works

A landing zone establishes reusable identity, connectivity, governance and operations decisions. Platform subscriptions can host shared capabilities. Application subscriptions isolate workload ownership. Management groups distribute inherited policy and access assignments. Subscription vending automates creating a governed starting environment.

```mermaid
flowchart TD
    0["Tenant"]
    0 --> 1["management groups"]
    1 --> 2["platform and application subscriptions"]
    2 --> 3["workload groups"]
```

**Trace in words** — Tenant → management groups → platform and application subscriptions → workload groups

## Decision and trade-offs

RBAC checks who can perform an action. Policy evaluates resource properties against rules. Audit surfaces noncompliance. Deny blocks applicable changes. Existing violations can require separate remediation. An initiative groups policy definitions.



## Practical assignment

Draw a platform branch and production and sandbox branches. Specify approved locations, diagnostic requirements and an exception with expiry. Start in audit mode. Evaluate an authorized deployment in a forbidden region and a forbidden caller in an allowed region.



<details>
<summary>Check your result and explain any difference</summary>

The first can pass RBAC and fail a deny policy. The second fails authorization regardless of policy compliance. Review existing violations and global resources before enforcement. Record exception owner and evidence of remediation.

</details>

## Interview practice

### 30 seconds · How does governance scale beyond one team?

I inherit common policies from management groups, delegate application rights at narrower scopes and provide repeatable subscriptions. I audit potential violations before enforcing new restrictions.

### Two minutes · Why might compliance appear delayed?

Evaluation and reporting can be asynchronous. Inspect assignment scope, exclusions and resource aliases. Measure deployment impact and audit volume. Restrict exemptions and separate platform administration from application delivery.

**Expand the answer.** RBAC checks who can perform an action. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — I inherit common policies from management groups, delegate application rights at narrower scopes and provide repeatable subscriptions.
- **Minutes 2–3** — Walk from **Tenant** to **workload groups**. Pause at **platform and application subscriptions** and describe the effect of its failure or omission.
- **Minute 4** — The first can pass RBAC and fail a deny policy.
- **Minute 5** — Restrict exemptions and separate platform administration from application delivery. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[What is an Azure landing zone?](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/) · 15 min for selected material

Focus on **Azure landing zone architecture**. Interview goal — Assign shared platform and workload responsibilities.

### 🟡 Recommended reading

[What is Azure Policy?](https://learn.microsoft.com/en-us/azure/governance/policy/overview) · 12 min for selected material

Focus on **Control the response to an evaluation**. Interview goal — Differentiate evaluation, enforcement and remediation.

### 🟢 Advanced and optional reading

[Understand scope for Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview) · 20 min for selected material

Focus on **Scope levels**. Interview goal — Identify a parent grant in a resource ID.

## Revision and evidence

**Recall without notes** — How does governance scale beyond one team? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](../Level-04-Deployment-and-Operations/Phase-16-Lesson-02-Project-4-Release-and-incident-drill.md) · [Next lesson →](Phase-17-Lesson-02-Multitenancy-and-isolation-boundaries.md)
