[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](../Level-01-Cloud-Fundamentals/Phase-04-Lesson-02-Project-1-Capacity-and-cost-proposal.md) · [Next lesson →](Phase-05-Lesson-02-Managed-identities-and-Key-Vault.md)

# 09 · Entra identities and Azure RBAC

Level 02 · Phase 05 · Identity and authorization  
⬜ Not started · 3 hours including practice · Foundational to intermediate · Interview priority **Essential**

**Before starting** — [Project 1 Capacity and cost proposal](../Level-01-Cloud-Fundamentals/Phase-04-Lesson-02-Project-1-Capacity-and-cost-proposal.md)

## Engineering problem

A developer needs deployment access to one test app. Should they own the subscription?

**Learning objective** — Explain principal, role and scope with one access decision. Demonstrate your answer with the exercise below.

## How it works

Authentication establishes the caller. Authorization evaluates the requested operation. A role assignment connects a principal, a role definition and a scope. Group membership and parent assignments contribute effective grants. A deny assignment can override a grant.

```mermaid
flowchart TD
    0["User or service principal"]
    0 --> 1["token"]
    1 --> 2["action and scope check"]
    2 --> 3["resource"]
```

**Trace in words** — User or service principal → token → action and scope check → resource

## Decision and trade-offs

An application registration describes an application. A service principal represents it in a tenant. Entra directory roles administer directory objects while Azure roles govern Azure resources. Contributor generally cannot grant Azure roles.



## Practical assignment

Sketch a parent Reader assignment and a test-group Contributor assignment. Predict read and update access in test and production assuming no other grants or denies. Then replace Contributor with a role limited to website operations at one site.



<details>
<summary>Check your result and explain any difference</summary>

Both groups remain readable. Updates initially work only in test. Site scope narrows the resource boundary but deployment may require separate plan permissions. Verify each required action and audit the assignment.

</details>

## Interview practice

### 30 seconds · What does least privilege mean for deployment?

Grant a deployment identity only the operations it needs at the narrowest workable scope. I verify both successful deployment and rejection outside the target. I also inspect inherited grants.

### Two minutes · Can a narrower Reader assignment undo a broader Contributor grant?

Grants normally accumulate. Remove or narrow the broad assignment at its source. Check group membership, propagation delays and explicit denies before changing permissions.

**Expand the answer.** An application registration describes an application. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — Grant a deployment identity only the operations it needs at the narrowest workable scope.
- **Minutes 2–3** — Walk from **User or service principal** to **resource**. Pause at **action and scope check** and describe the effect of its failure or omission.
- **Minute 4** — Both groups remain readable.
- **Minute 5** — Check group membership, propagation delays and explicit denies before changing permissions. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[What is Azure role-based access control (Azure RBAC)?](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview) · 15 min for selected material

Focus on **How Azure RBAC works**. Interview goal — Explain principal, role and scope with one access decision.

### 🟡 Recommended reading

[Understand scope for Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview) · 12 min for selected material

Focus on **Scope levels**. Interview goal — Identify a parent grant in a resource ID.

### 🟢 Advanced and optional reading

[What is Microsoft Entra?](https://learn.microsoft.com/en-us/entra/fundamentals/what-is-entra) · 20 min for selected material

Focus on **Secure access for employees**. Interview goal — Separate workforce and customer identity needs.

## Revision and evidence

**Recall without notes** — What does least privilege mean for deployment? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](../Level-01-Cloud-Fundamentals/Phase-04-Lesson-02-Project-1-Capacity-and-cost-proposal.md) · [Next lesson →](Phase-05-Lesson-02-Managed-identities-and-Key-Vault.md)
