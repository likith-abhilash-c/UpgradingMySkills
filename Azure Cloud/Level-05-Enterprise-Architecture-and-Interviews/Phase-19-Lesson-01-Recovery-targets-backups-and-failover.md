[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-18-Lesson-02-Saga-design-and-compensation.md) · [Next lesson →](Phase-19-Lesson-02-Well-Architected-design-review.md)

# 37 · Recovery targets backups and failover

Level 05 · Phase 19 · Continuity and design review  
⬜ Not started · 5 hours including practice · Advanced design · Interview priority **Essential**

**Before starting** — [Saga design and compensation](Phase-18-Lesson-02-Saga-design-and-compensation.md)

## Engineering problem

A corrupted order batch replicated successfully to another region. Can failover restore yesterday's data?

**Learning objective** — Define recovery thresholds and activation criteria. Demonstrate your answer with the exercise below.

## How it works

Recovery point objective limits tolerable data loss measured in time. Recovery time objective bounds time to restore an agreed service level. Replication can maintain availability during infrastructure failure. Historical backups or point-in-time restore let you recover a state before logical corruption.

```mermaid
flowchart TD
    0["Detect"]
    0 --> 1["isolate writes"]
    1 --> 2["select recovery point"]
    2 --> 3["restore separately"]
    3 --> 4["reconcile"]
    4 --> 5["cut over"]
```

**Trace in words** — Detect → isolate writes → select recovery point → restore separately → reconcile → cut over

## Decision and trade-offs

Active-active reduces some failover delays but complicates conflicts. A warm standby costs capacity while idle. Backup-only recovery may take longer. Include identities, secrets, DNS and queue offsets in the recovery plan.



## Practical assignment

Set RPO to 15 minutes and RTO to 60. Failure begins 10:00. Last usable point is 09:40. Detection takes 8 minutes, decision 7, restoration 32 and verification 18. Draw a second run that meets both objectives and blocks writes to the former primary.

```python
for loss, restore in [(20,32),(10,25)]:
    duration = 8+7+restore+18
    print(loss, duration, loss<=15 and duration<=60)
```

<details>
<summary>Check your result and explain any difference</summary>

Loss is 20 minutes and elapsed recovery is 65. Both fail. A 09:50 recovery point and 25-minute restoration would yield 10 and 58. Verify business totals and replay valid later events before reopening writes.

</details>

## Interview practice

### 30 seconds · How do RPO and RTO differ?

RPO asks how much history can be lost. RTO asks how long the agreed service can remain unavailable. I validate both with a timed restore that includes verification and cutover.

### Two minutes · What evidence proves a backup is useful?

Restore into an isolated environment, check referential integrity and key business transactions and record timings. Test access to encryption keys independently. Measure failback too and prevent split-brain writes.

**Expand the answer.** Active-active reduces some failover delays but complicates conflicts. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — RPO asks how much history can be lost.
- **Minutes 2–3** — Walk from **Detect** to **cut over**. Pause at **restore separately** and describe the effect of its failure or omission.
- **Minute 4** — Loss is 20 minutes and elapsed recovery is 65.
- **Minute 5** — Measure failback too and prevent split-brain writes. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Architecture strategies for disaster recovery](https://learn.microsoft.com/en-us/azure/well-architected/reliability/disaster-recovery) · 15 min for selected material

Focus on **Prioritize by business impact**. Interview goal — Define recovery thresholds and activation criteria.

### 🟡 Recommended reading

[What is the Azure Backup service?](https://learn.microsoft.com/en-us/azure/backup/backup-overview) · 12 min for selected material

Focus on **When to use Azure Backup**. Interview goal — Choose recovery coverage by workload type.

### 🟢 Advanced and optional reading

[Azure Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy) · 20 min for selected material

Focus on **Zone-redundant storage**. Interview goal — State which copy survives a zone or regional loss.

## Revision and evidence

**Recall without notes** — How do RPO and RTO differ? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-18-Lesson-02-Saga-design-and-compensation.md) · [Next lesson →](Phase-19-Lesson-02-Well-Architected-design-review.md)
