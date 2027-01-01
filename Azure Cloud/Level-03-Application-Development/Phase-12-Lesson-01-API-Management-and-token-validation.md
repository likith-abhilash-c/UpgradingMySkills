[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-11-Lesson-02-Service-Bus-delivery-and-dead-letters.md) · [Next lesson →](Phase-12-Lesson-02-Project-3-Reliable-receipt-worker.md)

# 23 · API Management and token validation

Level 03 · Phase 12 · API integration  
⬜ Not started · 4 hours including practice · Intermediate · Interview priority **Essential**

**Before starting** — [Service Bus delivery and dead letters](Phase-11-Lesson-02-Service-Bus-delivery-and-dead-letters.md)

## Engineering problem

A client presents a valid token issued for a different API. Should the gateway accept it?

**Learning objective** — Separate gateway policy from backend business checks. Demonstrate your answer with the exercise below.

## How it works

API Management exposes an API contract and applies policies before forwarding to a backend. An access token targets a resource. For a JWT your API accepts, use supported middleware to validate signature, issuer, audience and lifetime before relying on claims. Then enforce required scopes or application roles.

```mermaid
flowchart TD
    0["Client"]
    0 --> 1["gateway policy"]
    1 --> 2["authenticated API"]
    2 --> 3["object authorization"]
    3 --> 4["order"]
```

**Trace in words** — Client → gateway policy → authenticated API → object authorization → order

## Decision and trade-offs

An ID token describes a sign-in to a client. A subscription key identifies an API subscription for management purposes. Neither substitutes for checking a caller's entitlement to a specific order. Keep backend access controlled even when the gateway validates tokens.



## Practical assignment

Create a test matrix for missing credentials, wrong audience, valid identity without permission and valid permission on another tenant's order. Add a successful owner read. Map where each decision occurs and what sanitized telemetry appears.



<details>
<summary>Check your result and explain any difference</summary>

Reject missing or invalid credentials with 401. Use 403 for insufficient authorization or a consistent concealment policy for foreign objects. Only the permitted owner path returns the object. Exclude bearer tokens from logs.

</details>

## Interview practice

### 30 seconds · Does a valid JWT grant access to an order?

No. The API verifies the token is valid for it, then checks permissions and the caller's relationship to the specific order. I test a second tenant using the same order number.

### Two minutes · How do you limit a noisy customer?

Apply quotas or rate policies keyed by a validated identity and return useful retry guidance. Monitor backend saturation and gateway time separately. Verify direct backend paths enforce equivalent trust boundaries.

**Expand the answer.** An ID token describes a sign-in to a client. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — No.
- **Minutes 2–3** — Walk from **Client** to **order**. Pause at **authenticated API** and describe the effect of its failure or omission.
- **Minute 4** — Reject missing or invalid credentials with 401.
- **Minute 5** — Verify direct backend paths enforce equivalent trust boundaries. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[What is Azure API Management?](https://learn.microsoft.com/en-us/azure/api-management/api-management-key-concepts) · 15 min for selected material

Focus on **Scenarios**. Interview goal — Separate gateway policy from backend business checks.

### 🟡 Recommended reading

[Access tokens in the Microsoft identity platform](https://learn.microsoft.com/en-us/entra/identity-platform/access-tokens) · 12 min for selected material

Focus on **Validate tokens**. Interview goal — Identify which resource must validate an access token.

### 🟢 Advanced and optional reading

[What is managed identities for Azure resources?](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) · 20 min for selected material

Focus on **Differences between system-assigned and user-assigned managed identities**. Interview goal — Select an identity lifecycle for a replaceable workload.

## Revision and evidence

**Recall without notes** — Does a valid JWT grant access to an order? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-11-Lesson-02-Service-Bus-delivery-and-dead-letters.md) · [Next lesson →](Phase-12-Lesson-02-Project-3-Reliable-receipt-worker.md)
