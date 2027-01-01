[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-19-Lesson-01-Recovery-targets-backups-and-failover.md) · [Next lesson →](Phase-20-Lesson-01-Project-5-Resilient-order-platform.md)

# 38 · Well Architected design review

Level 05 · Phase 19 · Continuity and design review  
⬜ Not started · 5 hours including practice · Advanced design · Interview priority **High**

**Before starting** — [Recovery targets backups and failover](Phase-19-Lesson-01-Recovery-targets-backups-and-failover.md)

## Engineering problem

A review board asks why the team needs a second region. What evidence justifies its cost?

**Learning objective** — Expose a tension between cost and reliability. Demonstrate your answer with the exercise below.

## How it works

The Azure Well-Architected Framework examines reliability, security, cost optimization, operational excellence and performance efficiency. Review a critical user journey across all five pillars. Start with business impact and measurable quality requirements before selecting components.

```mermaid
flowchart TD
    0["Business objective"]
    0 --> 1["critical flow"]
    1 --> 2["failure and trust boundaries"]
    2 --> 3["options"]
    3 --> 4["decision record"]
    4 --> 5["validation"]
```

**Trace in words** — Business objective → critical flow → failure and trust boundaries → options → decision record → validation

## Decision and trade-offs

A zone-redundant regional design can meet zone failure goals with less operational complexity. Multi-region adds recovery choices but increases replication, observability and coordination work. More components can lower availability when every component must succeed.



## Practical assignment

Compare two serial independent dependencies each available 99.9 percent with a 99.9 percent end-to-end goal. Write a decision record with context, constraints, alternatives, chosen design, residual risk and a review trigger. Add a cost owner and a security test.



<details>
<summary>Check your result and explain any difference</summary>

The simplified product is 99.8001 percent. Shared failures and real traffic make this an estimate. Reduce mandatory dependencies or improve component objectives. Evaluate graceful degradation for receipt generation while protecting order durability.

</details>

## Interview practice

### 30 seconds · How would you decide on multi-region deployment?

I compare the business loss from regional downtime with tested recovery time, replication limits and operational cost. If the simpler design meets objectives I record what would trigger reconsideration.

### Two minutes · What would change your recommendation?

A measured recovery drill exceeding business tolerance or a new residency constraint should reopen the decision. Present evidence and uncertainty. Include staffing for operating each design and test p95 latency after failover.

**Expand the answer.** A zone-redundant regional design can meet zone failure goals with less operational complexity. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — I compare the business loss from regional downtime with tested recovery time, replication limits and operational cost.
- **Minutes 2–3** — Walk from **Business objective** to **validation**. Pause at **options** and describe the effect of its failure or omission.
- **Minute 4** — The simplified product is 99.8001 percent.
- **Minute 5** — Include staffing for operating each design and test p95 latency after failover. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Microsoft Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) · 15 min for selected material

Focus on **Assessment review tool**. Interview goal — Expose a tension between cost and reliability.

### 🟡 Recommended reading

[Baseline highly available zone-redundant web application](https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/baseline-zone-redundant) · 12 min for selected material

Focus on **Architecture**. Interview goal — Identify private paths and redundancy in a production web design.

### 🟢 Advanced and optional reading

[Architecture strategies for performance testing](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/performance-test) · 20 min for selected material

Focus on **Set measurable goals for your performance tests**. Interview goal — Select representative workloads and stop conditions.

## Revision and evidence

**Recall without notes** — How would you decide on multi-region deployment? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-19-Lesson-01-Recovery-targets-backups-and-failover.md) · [Next lesson →](Phase-20-Lesson-01-Project-5-Resilient-order-platform.md)
