[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-10-Lesson-01-Cosmos-DB-partitioning-and-consistency.md) · [Next lesson →](Phase-11-Lesson-01-Functions-triggers-and-bindings.md)

# 20 · Cache aside and invalidation

Level 03 · Phase 10 · Distributed data  
⬜ Not started · 4 hours including practice · Intermediate · Interview priority **High**

**Before starting** — [Cosmos DB partitioning and consistency](Phase-10-Lesson-01-Cosmos-DB-partitioning-and-consistency.md)

## Engineering problem

A product price remains stale after an update. Is a longer expiry safe?

**Learning objective** — Identify stale reads and cache fill races. Demonstrate your answer with the exercise below.

## How it works

A cache-aside reader checks a key, loads from the authoritative store on a miss and populates the cache for later reads. Writers commonly commit to the store then invalidate the key. A concurrent reader can still repopulate an old value after invalidation.

```mermaid
flowchart TD
    0["Read key"]
    0 --> 1["miss"]
    1 --> 2["database lookup"]
    2 --> 3["cache fill"]
    3 --> 4["response"]
```

**Trace in words** — Read key → miss → database lookup → cache fill → response

## Decision and trade-offs

A longer time to live raises potential hit rate and extends exposure to stale data. Write-through updates the cache during writes but adds failure paths. Keep final billing decisions on an authoritative version.



## Practical assignment

Trace the sample and predict both printed values. Then interleave a reader holding the old value with a writer that invalidates before the reader fills. Design a version check. Estimate database demand at 1000 reads per second with 95 percent hits and after total cache loss.

```python
db, cache = {"A:42":10}, {}
def read(k):
    if k not in cache:
        cache[k] = db[k]
    return cache[k]
print(read("A:42"))
db["A:42"] = 12
cache.pop("A:42",None)
print(read("A:42"))
```

<details>
<summary>Check your result and explain any difference</summary>

The simple example prints 10 then 12. The race can reintroduce 10. Normal demand is about 50 reads per second and loss can raise it to 1000. Use bounded concurrency and combine concurrent misses for the same key.

</details>

## Interview practice

### 30 seconds · Is a cache safe for checkout prices?

It can accelerate display, but I verify the authoritative price and version before accepting payment. I plan invalidation, tenant scoping and backend capacity for cache failure.

### Two minutes · What makes a shared cache a security risk?

A key missing tenant or permission context can return another customer's data. Include the required scope and avoid caching sensitive responses indiscriminately. Compare hit rate, evictions and backend latency together.

**Expand the answer.** A longer time to live raises potential hit rate and extends exposure to stale data. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — It can accelerate display, but I verify the authoritative price and version before accepting payment.
- **Minutes 2–3** — Walk from **Read key** to **response**. Pause at **database lookup** and describe the effect of its failure or omission.
- **Minute 4** — The simple example prints 10 then 12.
- **Minute 5** — Compare hit rate, evictions and backend latency together. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Cache-Aside pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) · 15 min for selected material

Focus on **Context and problem**. Interview goal — Identify stale reads and cache fill races.

### 🟡 Recommended reading

[Consistency levels in Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels) · 12 min for selected material

Focus on **Guarantees associated with consistency levels**. Interview goal — Explain what a reader may observe after a write.

### 🟢 Advanced and optional reading

[Architecture strategies for performance testing](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/performance-test) · 20 min for selected material

Focus on **Set measurable goals for your performance tests**. Interview goal — Select representative workloads and stop conditions.

## Revision and evidence

**Recall without notes** — Is a cache safe for checkout prices? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-10-Lesson-01-Cosmos-DB-partitioning-and-consistency.md) · [Next lesson →](Phase-11-Lesson-01-Functions-triggers-and-bindings.md)
