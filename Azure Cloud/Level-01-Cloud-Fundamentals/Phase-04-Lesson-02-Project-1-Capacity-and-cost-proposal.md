[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-04-Lesson-01-Budgets-meters-and-cost-analysis.md) · [Next lesson →](../Level-02-Identity-Networking-and-Compute/Phase-05-Lesson-01-Entra-identities-and-Azure-RBAC.md)

# 08 · Project 1 Capacity and cost proposal

Level 01 · Phase 04 · Economics and first project  
⬜ Not started · 4 hours including practice · Beginner · Interview priority **High**

**Before starting** — [Budgets meters and cost analysis](Phase-04-Lesson-01-Budgets-meters-and-cost-analysis.md)

## Engineering problem

A small shop needs a sale-day order API. Deliver a one-page hosting proposal that a finance lead and engineer can both review.

**Learning objective** — Eliminate unsuitable hosts using runtime and network constraints. Demonstrate your answer with the exercise below.

## How it works

A design starts with demand, acceptable delay and ownership. Translate business hours into a load profile and map each failure to a responsible team. An estimate is testable when it states units, assumptions and excluded costs.

```mermaid
flowchart TD
    0["Shopper"]
    0 --> 1["hosted API"]
    1 --> 2["order store"]
    2 --> 3["daily cost review"]
```

**Trace in words** — Shopper → hosted API → order store → daily cost review

## Decision and trade-offs

A managed platform reduces host maintenance. A VM offers OS control at the cost of patching and recovery work. Compare both using the same throughput assumption. Keep fixed hosting charges separate from incremental usage.



## Practical assignment

Assume 30 days, 22 ordinary hours and two sale hours each day. Use two instances normally and six during sales at 0.12 units per instance hour. Compare six running continuously. Draw the placement, choose a service model and assign owners for patches, data access and alerts. Submit a cost sheet and two failure tests.

```python
for base, peak in [(2,6),(6,6)]:
    hours = 30 * (22*base + 2*peak)
    print(hours, round(hours*.12,2))
```

<details>
<summary>Check your result and explain any difference</summary>

The variable plan uses 1680 instance hours or 201.60 units. Fixed capacity uses 4320 or 518.40. Accept the proposal only if it covers startup delay, a failed instance, database costs excluded from the figure and an alert owner. No deployment is necessary.

</details>

## Interview practice

### 30 seconds · How do you defend an estimate?

I show demand, capacity per worker, billed hours and a sensitivity case. My estimate separates measured inputs from hypothetical rates and identifies excluded storage, network and monitoring costs.

### Two minutes · What could erase the apparent savings?

Minimum billed capacity, slow scale-in or a different service tier can change the result. Validate against measured throughput and current prices. Record whether five surviving instances meet peak load before claiming resilience.

**Expand the answer.** A managed platform reduces host maintenance. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — I show demand, capacity per worker, billed hours and a sensitivity case.
- **Minutes 2–3** — Walk from **Shopper** to **daily cost review**. Pause at **order store** and describe the effect of its failure or omission.
- **Minute 4** — The variable plan uses 1680 instance hours or 201.60 units.
- **Minute 5** — Record whether five surviving instances meet peak load before claiming resilience. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Choose an Azure compute service](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree) · 15 min for selected material

Focus on **Architecture**. Interview goal — Eliminate unsuitable hosts using runtime and network constraints.

### 🟡 Recommended reading

[Shared responsibility in the cloud](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility) · 12 min for selected material

Focus on **Division of responsibility**. Interview goal — Assign responsibility for data access, patches and physical security.

### 🟢 Advanced and optional reading

[Tutorial: Create and manage budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets) · 20 min for selected material

Focus on **Create a budget in the Azure portal**. Interview goal — Distinguish forecast alerts from actual spend notifications.

## Revision and evidence

**Recall without notes** — How do you defend an estimate? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-04-Lesson-01-Budgets-meters-and-cost-analysis.md) · [Next lesson →](../Level-02-Identity-Networking-and-Compute/Phase-05-Lesson-01-Entra-identities-and-Azure-RBAC.md)
