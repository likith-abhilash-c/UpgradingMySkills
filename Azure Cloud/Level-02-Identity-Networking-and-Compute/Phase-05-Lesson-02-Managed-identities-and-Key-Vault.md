[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-05-Lesson-01-Entra-identities-and-Azure-RBAC.md) · [Next lesson →](Phase-06-Lesson-01-Virtual-networks-subnets-and-routes.md)

# 10 · Managed identities and Key Vault

Level 02 · Phase 05 · Identity and authorization  
⬜ Not started · 3 hours including practice · Foundational to intermediate · Interview priority **Essential**

**Before starting** — [Entra identities and Azure RBAC](Phase-05-Lesson-01-Entra-identities-and-Azure-RBAC.md)

## Engineering problem

How does a web app fetch a vendor key without another password in configuration?

**Learning objective** — Select an identity lifecycle for a replaceable workload. Demonstrate your answer with the exercise below.

## How it works

A managed identity gives an Azure workload an Entra service principal whose credentials Azure manages. The platform token endpoint issues a token for the requested resource. Key Vault checks network reachability and authorization before returning a secret value.

```mermaid
flowchart TD
    0["App"]
    0 --> 1["managed identity endpoint"]
    1 --> 2["vault token"]
    2 --> 3["vault data API"]
    3 --> 4["secret in memory"]
```

**Trace in words** — App → managed identity endpoint → vault token → vault data API → secret in memory

## Decision and trade-offs

System-assigned identity follows one resource lifecycle. User-assigned identity can survive replacement and be attached to multiple resources. Sharing reduces assignment churn but expands the impact of compromise. Use direct identity access when a dependency supports it.



## Practical assignment

Draw a vault using the RBAC model. Assign Key Vault Secrets User to the runtime identity at a dedicated practice vault. Predict results for a deployment identity with Reader only. Design a rotation drill with two secret versions and an expiring cache.

```python
# Install azure-identity and azure-keyvault-secrets.
# Set VAULT_URL to your own practice vault. Run on an identity-enabled host.
import os
from azure.identity import ManagedIdentityCredential
from azure.keyvault.secrets import SecretClient
client = SecretClient(vault_url=os.environ["VAULT_URL"],
                      credential=ManagedIdentityCredential())
print(client.get_secret("practice").properties.version)
```

<details>
<summary>Check your result and explain any difference</summary>

Runtime reads succeed given a reachable endpoint and valid token. Reader alone cannot fetch secret values. Refresh after a bounded interval and prove the new version works before retiring the old credential. Record version identifiers only.

</details>

## Interview practice

### 30 seconds · Does a managed identity remove all secrets?

It removes the workload credential my code would otherwise manage for supported services. A third-party key may still exist. I restrict vault access to the runtime and test rotation and identity replacement.

### Two minutes · A replacement web app gets 403. What changed?

Compare principal IDs after recreation, token audience, role scope and vault firewall diagnostics. Reuse SDK clients and bound retries. Never log the returned value.

**Expand the answer.** System-assigned identity follows one resource lifecycle. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — It removes the workload credential my code would otherwise manage for supported services.
- **Minutes 2–3** — Walk from **App** to **secret in memory**. Pause at **vault token** and describe the effect of its failure or omission.
- **Minute 4** — Runtime reads succeed given a reachable endpoint and valid token.
- **Minute 5** — Never log the returned value. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[What is managed identities for Azure resources?](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) · 15 min for selected material

Focus on **Differences between system-assigned and user-assigned managed identities**. Interview goal — Select an identity lifecycle for a replaceable workload.

### 🟡 Recommended reading

[Azure Key Vault basic concepts](https://learn.microsoft.com/en-us/azure/key-vault/general/basic-concepts) · 12 min for selected material

Focus on **Authentication**. Interview goal — Differentiate vault authentication and secret permissions.

### 🟢 Advanced and optional reading

[What is Azure role-based access control (Azure RBAC)?](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview) · 20 min for selected material

Focus on **How Azure RBAC works**. Interview goal — Explain principal, role and scope with one access decision.

## Revision and evidence

**Recall without notes** — Does a managed identity remove all secrets? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-05-Lesson-01-Entra-identities-and-Azure-RBAC.md) · [Next lesson →](Phase-06-Lesson-01-Virtual-networks-subnets-and-routes.md)
