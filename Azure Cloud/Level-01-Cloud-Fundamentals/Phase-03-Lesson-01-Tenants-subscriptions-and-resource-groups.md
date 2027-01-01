[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-02-Lesson-02-Availability-zones-and-redundancy.md) · [Next lesson →](Phase-03-Lesson-02-Azure-CLI-and-control-plane-diagnostics.md)

# 05 · Tenants subscriptions and resource groups

Level 01 · Phase 03 · Resource management  
⬜ Not started · 2 hours including practice · Beginner · Interview priority **High**

**Before starting** — [Availability zones and redundancy](Phase-02-Lesson-02-Availability-zones-and-redundancy.md)

## Engineering problem

Development and production share a billing owner. How can they have different operators?

**Learning objective** — Trace a management request to a resource provider. Demonstrate your answer with the exercise below.

## How it works

A Microsoft Entra tenant supplies an identity directory. A subscription trusts a directory and groups resource consumption, access scopes and many quotas. Management groups organize subscriptions. A resource group collects resources managed together. A resource belongs to one resource group at a time when it is a group-scoped resource.

```mermaid
flowchart TD
    0["Management group"]
    0 --> 1["subscription"]
    1 --> 2["resource group"]
    2 --> 3["resource"]
```

**Trace in words** — Management group → subscription → resource group → resource

## Decision and trade-offs

Azure Resource Manager accepts control requests and dispatches them to resource providers. Reading an object inside a storage account uses the storage data plane. Management permissions and data permissions can differ. A tag labels resources for accounting but does not isolate access.



## Practical assignment

Draw separate test and production subscriptions. Put a shared network and a disposable API in different groups. Write the resource ID for the test API using subscription s1, group test and site shop. Mark the impact of removing the test group on dependencies.



<details>
<summary>Check your result and explain any difference</summary>

The ID is /subscriptions/s1/resourceGroups/test/providers/Microsoft.Web/sites/shop. The shared network survives a test group deletion. References from surviving consumers can still break. Use lifecycle boundaries before organizing by service type.

</details>

## Interview practice

### 30 seconds · Is a resource group a billing boundary?

It is primarily a management and lifecycle scope. I can analyze its costs, but a subscription is the broader usage boundary. Shared infrastructure often needs a separate allocation rule.

### Two minutes · Why can an operator see a storage account but fail to list blobs?

Inspect effective data roles, network access and credential type. A control-plane read alone grants no blob read. Review inherited roles before widening access.

**Expand the answer.** Azure Resource Manager accepts control requests and dispatches them to resource providers. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — It is primarily a management and lifecycle scope.
- **Minutes 2–3** — Walk from **Management group** to **resource**. Pause at **resource group** and describe the effect of its failure or omission.
- **Minute 4** — The ID is /subscriptions/s1/resourceGroups/test/providers/Microsoft.Web/sites/shop.
- **Minute 5** — Review inherited roles before widening access. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[What is Azure Resource Manager?](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview) · 15 min for selected material

Focus on **Understand scope**. Interview goal — Trace a management request to a resource provider.

### 🟡 Recommended reading

[Understand scope for Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview) · 12 min for selected material

Focus on **Scope levels**. Interview goal — Identify a parent grant in a resource ID.

### 🟢 Advanced and optional reading

[Manage Azure resource groups by using Azure CLI](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-cli) · 20 min for selected material

Focus on **List resource groups**. Interview goal — Relate a resource group to the lifecycle of its contents.

## Revision and evidence

**Recall without notes** — Is a resource group a billing boundary? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-02-Lesson-02-Availability-zones-and-redundancy.md) · [Next lesson →](Phase-03-Lesson-02-Azure-CLI-and-control-plane-diagnostics.md)
