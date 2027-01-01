[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-15-Lesson-02-Reliability-targets-and-load-testing.md) · [Next lesson →](Phase-16-Lesson-02-Project-4-Release-and-incident-drill.md)

# 31 · Retries timeouts and circuit breakers

Level 04 · Phase 16 · Failure containment  
⬜ Not started · 4 hours including practice · Advanced · Interview priority **Essential**

**Before starting** — [Reliability targets and load testing](Phase-15-Lesson-02-Reliability-targets-and-load-testing.md)

## Engineering problem

Four services each retry a failing dependency. Why does an outage worsen?

**Learning objective** — Set retry limits that fit the caller deadline. Demonstrate your answer with the exercise below.

## How it works

A timeout bounds an attempt. A deadline bounds the entire operation. Retry transient errors only when repeats are safe. Exponential backoff increases delay and jitter spreads synchronized clients. A circuit breaker opens after a failure threshold, rejects calls quickly and later allows limited probes.

```mermaid
flowchart TD
    0["Closed and counting"]
    0 --> 1["open and failing fast"]
    1 --> 2["half-open trial"]
    2 --> 3["close or reopen"]
```

**Trace in words** — Closed and counting → open and failing fast → half-open trial → close or reopen

## Decision and trade-offs

A retry assumes a near-term recovery. A breaker protects capacity during persistent failure. A queue can defer noninteractive work. Isolation pools prevent one dependency consuming all available connections.



## Practical assignment

Calculate worst-case attempts for four layers each making three total tries. Then budget a single retry owner for three 200 ms attempts plus 100 and 200 ms waits under a one-second deadline. Predict the output of the simulation.

```python
for attempt, status in enumerate([503,503,200],1):
    print(attempt,status)
    if status not in (429,502,503,504):
        break
    print("simulated wait in ms",100 * 2**(attempt-1))
```

<details>
<summary>Check your result and explain any difference</summary>

Nested retries can cause 81 leaf attempts. The single owner uses up to 900 ms before overhead. The simulation stops at the third result. Respect server retry hints and stop when the remaining deadline is insufficient.

</details>

## Interview practice

### 30 seconds · Why use a breaker if the client retries?

Retries can recover transient faults but multiply traffic during prolonged ones. A breaker temporarily stops calls and probes for recovery. I still set deadlines and protect nonrepeatable operations.

### Two minutes · Would you retry a timed-out payment?

Only with a stable idempotency contract or after reconciling status. Treat authorization and validation failures separately. Track original calls and attempts separately so retries cannot hide a failing dependency.

**Expand the answer.** A retry assumes a near-term recovery. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — Retries can recover transient faults but multiply traffic during prolonged ones.
- **Minutes 2–3** — Walk from **Closed and counting** to **close or reopen**. Pause at **half-open trial** and describe the effect of its failure or omission.
- **Minute 4** — Nested retries can cause 81 leaf attempts.
- **Minute 5** — Track original calls and attempts separately so retries cannot hide a failing dependency. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Retry pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · 15 min for selected material

Focus on **Context and problem**. Interview goal — Set retry limits that fit the caller deadline.

### 🟡 Recommended reading

[Circuit Breaker pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker) · 12 min for selected material

Focus on **Context and problem**. Interview goal — Explain when and how to probe a recovering service.

### 🟢 Advanced and optional reading

[Queue-Based Load Leveling pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling) · 20 min for selected material

Focus on **Context and problem**. Interview goal — Explain how backlog absorbs a bounded traffic spike.

## Revision and evidence

**Recall without notes** — Why use a breaker if the client retries? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-15-Lesson-02-Reliability-targets-and-load-testing.md) · [Next lesson →](Phase-16-Lesson-02-Project-4-Release-and-incident-drill.md)
