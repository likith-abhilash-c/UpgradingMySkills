[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-20-Lesson-01-Project-5-Resilient-order-platform.md) · Next lesson — course end

# 40 · System design and mock interviews

Level 05 · Phase 20 · Portfolio and interviews  
⬜ Not started · 8 hours including practice · Advanced design · Interview priority **Essential**

**Before starting** — [Project 5 Resilient order platform](Phase-20-Lesson-01-Project-5-Resilient-order-platform.md)

## Engineering problem

Design checkout for a tenfold seasonal spike in 45 minutes. What should you ask before drawing services?

**Learning objective** — Trace ingress, processing and storage in a basic application. Demonstrate your answer with the exercise below.

## How it works

Clarify who submits orders, acceptable loss, duplicate semantics, read freshness and location constraints. Estimate peak request rate, item size and retention. Draw the simplest working path. Mark where identity is checked, state commits and work can be replayed. Explain a rejected alternative with a measurable reason.

```mermaid
flowchart TD
    0["Clarify"]
    0 --> 1["estimate"]
    1 --> 2["draw"]
    2 --> 3["trace failure"]
    3 --> 4["compare"]
    4 --> 5["defend"]
    5 --> 6["revise"]
```

**Trace in words** — Clarify → estimate → draw → trace failure → compare → defend → revise

## Decision and trade-offs

A concept interview tests mechanism. A design interview tests judgment under changing constraints. An experience interview tests your personal contribution. Keep job evidence, lab measurements and hypothetical proposals explicitly separate.

### Interview scoring

Score explanation, sizing, implementation, failure handling and communication from 0 to 2 each. Zero means missing, one means correct with prompting and two means independent with evidence. Below 8/10, repeat the lowest-scoring area. Never count a fabricated experience as evidence.

**Coding round.** Implement a function that accepts a list of tenant, request key and payload hash triples. Return one accepted result per new pair, replay for identical content and conflict for a different hash. Use a dictionary keyed by the pair for expected linear time and space proportional to unique pairs. Test empty input, repeated keys across tenants and a changed hash. Explain why two web workers need a shared atomic constraint.

**Experience round.** Use this wording only with your own facts. “My responsibility was __. I observed __ using __. I changed __ and measured __. The remaining risk was __.” If the example came from this course, introduce it as a portfolio lab.

## Practical assignment

Spend 5 minutes on requirements, 5 on sizing, 10 on API and schema, 10 on the architecture, 10 on failure drills and 5 on review. Assume 200 orders per second for 15 minutes at 2 KB each and a worker capacity of 150 per second. Then remove one dependency.

```python
seconds=15*60
backlog=(200-150)*seconds
print(200*seconds,backlog,backlog/(150-50))
```

<details>
<summary>Check your result and explain any difference</summary>

Expect 180000 orders, about 360 MB raw before indexes and 45000 queued jobs from an empty queue. At 50 per second after peak with unchanged workers the backlog drains in 450 seconds. Include replication and retention in a production estimate.

</details>

## Interview practice

### 30 seconds · How do you present a lab honestly?

I name the environment and my personal contribution, show what I measured and separate simulated incidents from observed behavior. Then I describe what would need validation at production scale.

### Two minutes · Tell me about a production incident you resolved. What if you have never handled one?

State your actual role and an incident you observed if appropriate. Otherwise describe a lab failure, evidence, intervention and result, explicitly labelled as a lab. Explain what additional telemetry and approval a production change would require.

**Expand the answer.** A concept interview tests mechanism. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — I name the environment and my personal contribution, show what I measured and separate simulated incidents from observed behavior.
- **Minutes 2–3** — Walk from **Clarify** to **revise**. Pause at **trace failure** and describe the effect of its failure or omission.
- **Minute 4** — Expect 180000 orders, about 360 MB raw before indexes and 45000 queued jobs from an empty queue.
- **Minute 5** — Explain what additional telemetry and approval a production change would require. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Basic web application](https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app) · 15 min for selected material

Focus on **Architecture**. Interview goal — Trace ingress, processing and storage in a basic application.

### 🟡 Recommended reading

[Microsoft Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) · 12 min for selected material

Focus on **Assessment review tool**. Interview goal — Expose a tension between cost and reliability.

### 🟢 Advanced and optional reading

[Architecture strategies for defining reliability targets](https://learn.microsoft.com/en-us/azure/well-architected/reliability/metrics) · 20 min for selected material

Focus on **Set availability objectives**. Interview goal — Define the denominator and window for a customer target.

## Revision and evidence

**Recall without notes** — How do you present a lab honestly? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-20-Lesson-01-Project-5-Resilient-order-platform.md) · Next lesson — course end
