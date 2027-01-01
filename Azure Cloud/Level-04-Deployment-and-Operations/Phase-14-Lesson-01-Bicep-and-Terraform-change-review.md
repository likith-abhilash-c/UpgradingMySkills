[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-13-Lesson-02-AKS-workloads-and-service-discovery.md) · [Next lesson →](Phase-14-Lesson-02-Federated-CI-and-safe-releases.md)

# 27 · Bicep and Terraform change review

Level 04 · Phase 14 · Repeatable deployment  
⬜ Not started · 4 hours including practice · Advanced · Interview priority **High**

**Before starting** — [AKS workloads and service discovery](Phase-13-Lesson-02-AKS-workloads-and-service-discovery.md)

## Engineering problem

Two environments were built manually and now differ. How can a reviewer predict the next change?

**Learning objective** — Read declarations and infer resource dependencies. Demonstrate your answer with the exercise below.

## How it works

Bicep declares desired Azure resources and compiles to an ARM template. Resource references express dependencies. Parameters capture environment differences. A what-if operation compares proposed changes with existing resources. Deployment still depends on permissions, current state and provider validation.

```mermaid
flowchart TD
    0["Versioned declaration"]
    0 --> 1["parameter set"]
    1 --> 2["preview"]
    2 --> 3["approval"]
    3 --> 4["deployment"]
    4 --> 5["verification"]
```

**Trace in words** — Versioned declaration → parameter set → preview → approval → deployment → verification

## Decision and trade-offs

Terraform uses providers and state to associate declared addresses with remote objects. Protect remote state and coordinate writes. Bicep relies on Azure resource state. Neither tool automatically resolves two systems managing the same property.

Use `bicep build main.bicep` and `az deployment group what-if --resource-group <lab-group> --template-file main.bicep`. The explicit API version is an example contract. Check supported versions in the target cloud. Anonymous blob access is disabled here. The network endpoint still needs a separate access policy.

## Practical assignment

Save the Bicep example as main.bicep. Compile locally with Bicep CLI. With authorized access run a resource-group preview against a dedicated lab group. Change redundancy and compare predicted operations. Record any replacement or unsupported region warning.

```bicep
param location string = resourceGroup().location
resource lab 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'orders${uniqueString(resourceGroup().id)}'
  location: location
  kind: 'StorageV2'
  sku: { name: 'Standard_LRS' }
  properties: {
    allowBlobPublicAccess: false
    supportsHttpsTrafficOnly: true
    minimumTlsVersion: 'TLS1_2'
  }
}
```

<details>
<summary>Check your result and explain any difference</summary>

Compilation produces a template. Preview may show creation or modification depending on current state. A second unchanged preview should be reviewed for provider defaults and drift. No apply is required. Keep secrets out of outputs and state logs.

</details>

## Interview practice

### 30 seconds · What does declarative infrastructure buy you?

A reviewable desired configuration and repeatable environment creation. I still inspect the preview, verify provider behavior and protect state. Two controllers changing the same property create drift.

### Two minutes · Does removing a declaration guarantee resource deletion?

An ordinary incremental ARM deployment leaves omitted resources in place. Terraform can plan destruction for resources tracked in state. Review the actual change plan and data protection controls before applying.

**Expand the answer.** Terraform uses providers and state to associate declared addresses with remote objects. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — A reviewable desired configuration and repeatable environment creation.
- **Minutes 2–3** — Walk from **Versioned declaration** to **verification**. Pause at **approval** and describe the effect of its failure or omission.
- **Minute 4** — Compilation produces a template.
- **Minute 5** — Review the actual change plan and data protection controls before applying. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[What is Bicep?](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview) · 15 min for selected material

Focus on **Why Bicep?**. Interview goal — Read declarations and infer resource dependencies.

### 🟡 Recommended reading

[Bicep What-If: Preview Changes Before Deployment](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if) · 12 min for selected material

Focus on **Limitations**. Interview goal — Explain limits of deployment previews.

### 🟢 Advanced and optional reading

[Overview of Terraform on Azure - What is Terraform?](https://learn.microsoft.com/en-us/azure/developer/terraform/overview) · 20 min for selected material

Focus on **Terraform providers for Azure infrastructure**. Interview goal — Compare provider choices and infrastructure ownership.

## Revision and evidence

**Recall without notes** — What does declarative infrastructure buy you? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-13-Lesson-02-AKS-workloads-and-service-discovery.md) · [Next lesson →](Phase-14-Lesson-02-Federated-CI-and-safe-releases.md)
