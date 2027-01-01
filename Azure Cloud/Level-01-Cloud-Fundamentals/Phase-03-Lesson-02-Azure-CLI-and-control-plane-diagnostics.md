[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-03-Lesson-01-Tenants-subscriptions-and-resource-groups.md) · [Next lesson →](Phase-04-Lesson-01-Budgets-meters-and-cost-analysis.md)

# 06 · Azure CLI and control plane diagnostics

Level 01 · Phase 03 · Resource management  
⬜ Not started · 2 hours including practice · Beginner · Interview priority **High**

**Before starting** — [Tenants subscriptions and resource groups](Phase-03-Lesson-01-Tenants-subscriptions-and-resource-groups.md)

## Engineering problem

A script returns an empty resource list while the portal shows five apps. Which context is it using?

**Learning objective** — Check the signed-in identity and subscription before a command. Demonstrate your answer with the exercise below.

## How it works

Azure CLI signs in a principal and records a selected subscription. Commands use that context unless explicitly overridden. Resource Manager authenticates the token, checks authorization and applicable controls, then invokes the resource provider. A successful submission can precede final provisioning.

```mermaid
flowchart TD
    0["CLI context"]
    0 --> 1["access token"]
    1 --> 2["Resource Manager"]
    2 --> 3["provider"]
    3 --> 4["provisioning state"]
```

**Trace in words** — CLI context → access token → Resource Manager → provider → provisioning state

## Decision and trade-offs

An output query filters the response locally. A provider filter limits what the service returns. An empty filtered list and an authorization failure need different investigations.



## Practical assignment

Run the read-only commands below in a practice account or trace them with two mock subscriptions, one empty. Compare tenant and subscription IDs against the portal. Remove the query and inspect the full result locally. Redact identifiers in screenshots.

```powershell
az login
az account show --query "{tenant:tenantId,subscription:id,name:name}"
az group list --query "[].{group:name,region:location}" --output table
```

<details>
<summary>Check your result and explain any difference</summary>

The first result identifies context. The second lists visible groups in that subscription. A valid empty array warrants checking scope and filters. A forbidden response warrants checking the caller and action.

</details>

## Interview practice

### 30 seconds · How do you make a CLI investigation reproducible?

I record the principal type, tenant, subscription, command and timestamp. I compare unfiltered results before narrowing them. I use the same scope as the portal and remove sensitive values before sharing output.

### Two minutes · How would you keep a deployment out of the wrong subscription?

Pass an explicit subscription ID and fail closed if the expected tenant or environment differs. Capture the correlation ID for failed operations. Avoid logging tokens and avoid polling the entire subscription when one resource ID suffices.

**Expand the answer.** An output query filters the response locally. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — I record the principal type, tenant, subscription, command and timestamp.
- **Minutes 2–3** — Walk from **CLI context** to **provisioning state**. Pause at **Resource Manager** and describe the effect of its failure or omission.
- **Minute 4** — The first result identifies context.
- **Minute 5** — Avoid logging tokens and avoid polling the entire subscription when one resource ID suffices. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Get started with Azure CLI](https://learn.microsoft.com/en-us/cli/azure/get-started-with-azure-cli?view=azure-cli-latest) · 15 min for selected material

Focus on **Install or run in Azure Cloud Shell**. Interview goal — Check the signed-in identity and subscription before a command.

### 🟡 Recommended reading

[Manage Azure resource groups by using Azure CLI](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-cli) · 12 min for selected material

Focus on **List resource groups**. Interview goal — Relate a resource group to the lifecycle of its contents.

### 🟢 Advanced and optional reading

[What is Azure Resource Manager?](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview) · 20 min for selected material

Focus on **Understand scope**. Interview goal — Trace a management request to a resource provider.

## Revision and evidence

**Recall without notes** — How do you make a CLI investigation reproducible? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-03-Lesson-01-Tenants-subscriptions-and-resource-groups.md) · [Next lesson →](Phase-04-Lesson-01-Budgets-meters-and-cost-analysis.md)
