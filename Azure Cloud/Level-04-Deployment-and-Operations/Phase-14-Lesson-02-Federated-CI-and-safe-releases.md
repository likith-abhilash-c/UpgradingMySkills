[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-14-Lesson-01-Bicep-and-Terraform-change-review.md) · [Next lesson →](Phase-15-Lesson-01-Azure-Monitor-tracing-and-KQL.md)

# 28 · Federated CI and safe releases

Level 04 · Phase 14 · Repeatable deployment  
⬜ Not started · 4 hours including practice · Advanced · Interview priority **High**

**Before starting** — [Bicep and Terraform change review](Phase-14-Lesson-01-Bicep-and-Terraform-change-review.md)

## Engineering problem

A pipeline needs Azure access without storing a long-lived client secret. How is trust established?

**Learning objective** — Trace workload federation without a stored application password. Demonstrate your answer with the exercise below.

## How it works

A GitHub Actions job requests a short-lived OIDC token. An Entra federated identity credential matches issuer, subject and audience. Azure Login exchanges the assertion for Azure access. RBAC independently limits what the resulting principal can deploy.

```mermaid
flowchart TD
    0["Protected environment"]
    0 --> 1["OIDC assertion"]
    1 --> 2["Entra exchange"]
    2 --> 3["scoped deployment"]
    3 --> 4["smoke test"]
```

**Trace in words** — Protected environment → OIDC assertion → Entra exchange → scoped deployment → smoke test

## Decision and trade-offs

A staging slot warms a candidate before swapping production traffic on supported plans. Slot-specific settings stay with a slot. A swap cannot reverse data changes. An environment approval and an Azure role solve different problems.



## Practical assignment

Review the workflow fragment. Match the production environment subject to the federated credential. Predict what happens for an untrusted branch without environment access. Plan a staging test, swap and reverse swap with a backward-compatible schema.

```yaml
# Job fragment under jobs. Configure environment variables in GitHub.
preview:
  runs-on: ubuntu-latest
  environment: production
  permissions:
    id-token: write
    contents: read
  steps:
    - uses: azure/login@v2
      with:
        client-id: ${{ vars.AZURE_CLIENT_ID }}
        tenant-id: ${{ vars.AZURE_TENANT_ID }}
        subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
    - run: az account show --query name
```

<details>
<summary>Check your result and explain any difference</summary>

An untrusted job should fail before receiving production credentials. The authorized identity should have only target permissions. Test the candidate with synthetic requests, compare failures and latency against baseline and halt on regression.

</details>

## Interview practice

### 30 seconds · How does a secretless pipeline work?

The CI platform issues a signed job assertion. Entra accepts only configured claims and issues short-lived access for a workload principal. Scoped Azure roles limit the resulting actions.

### Two minutes · Login works but deployment returns forbidden. Why?

Token exchange proves trust. Check the effective principal, subscription, target slot and required resource actions. Inspect action logs without exposing tokens. Pin reviewed workflow dependencies to immutable commits for production.

**Expand the answer.** A staging slot warms a candidate before swapping production traffic on supported plans. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — The CI platform issues a signed job assertion.
- **Minutes 2–3** — Walk from **Protected environment** to **smoke test**. Pause at **Entra exchange** and describe the effect of its failure or omission.
- **Minute 4** — An untrusted job should fail before receiving production credentials.
- **Minute 5** — Pin reviewed workflow dependencies to immutable commits for production. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Use the Azure Login action with OpenID Connect](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect) · 15 min for selected material

Focus on **Set up Azure Login action with OpenID Connect in GitHub Actions workflows**. Interview goal — Trace workload federation without a stored application password.

### 🟡 Recommended reading

[Architecture strategies for safe deployment practices](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments) · 12 min for selected material

Focus on **Ensure safety and consistency of deployments**. Interview goal — Select release gates and evidence for a rollback.

### 🟢 Advanced and optional reading

[Set up staging environments in Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots) · 20 min for selected material

Focus on **Understand what happens during a swap**. Interview goal — Identify settings that move in a swap and plan rollback.

## Revision and evidence

**Recall without notes** — How does a secretless pipeline work? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-14-Lesson-01-Bicep-and-Terraform-change-review.md) · [Next lesson →](Phase-15-Lesson-01-Azure-Monitor-tracing-and-KQL.md)
