[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-02-Lesson-01-HTTP-clients-timeouts-and-retries.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-03-Lesson-01-Durable-messages-outbox-and-deduplication.md)

# 36 · Caching and overload control

**Level 05 / Phase 02 / Lesson 02** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | HTTP clients timeouts and retries |
| Time including practice | 5 hours |
| Difficulty | Advanced |
| Interview importance | High |

## Learning objective

**Why does a hot key overload SQL at expiry?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

Cache-aside reads from the cache first and fills it on a miss. TTL bounds an entry’s lifetime, while eviction may remove it earlier. Rate limits constrain arrivals. Concurrency limits cap simultaneous work.

## How it works

Build tenant-specific key → lookup → load authoritative value on miss → cache with expiry → return. Concurrent misses can trigger duplicate loads. A per-key shared operation can coalesce work.


## Prediction and implementation

Integration fragment. Supply the surrounding application services, model and imports described here. Predict the outcome before reading the explanation.

```csharp
var key = $"catalog:{tenantId}:{productId}";
var price = await cache.GetOrCreateAsync(key, async entry =>
{
    entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(1);
    return await catalog.ReadPriceAsync(tenantId, productId, ct);
});
```

**Expected behavior** — With IMemoryCache a second sequential hit can avoid the catalogue call. Simultaneous misses may invoke the factory repeatedly. Each replica has its own local cache.

## Production scenario and troubleshooting

Omitting the tenant in a key risks data leakage. A late fill can overwrite invalidation with stale data. Validate price at checkout and use versioned keys where correctness requires it. Bound key cardinality.

## Practical assignment

Simulate 50 simultaneous cold reads. Count origin calls before and after coalescing. Test a tenant change, an expired price and a 429 response under overload. Compare local and distributed storage.

## Interview rehearsal and assessment

**Opening question** — Why does a hot key overload SQL at expiry?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Can a longer TTL solve a cache stampede?

**Sample answer** — It reduces expiry frequency but may synchronize misses and lengthen staleness. Spread expirations with jitter and combine requests per key. Measure origin traffic during cold starts.

## Reading plan

### 🔴 Mandatory Reading

[Caching in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/caching) · 12 min for selected material

Focus on **Distributed caching**. Use the terminology to answer in an interview — Why does a hot key overload SQL at expiry?

### 🟡 Recommended Reading

[Cache-Aside pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) · 10 min for selected material

Focus on **Context and problem**. Connect the reading to this follow-up in an interview — Can a longer TTL solve a cache stampede?

### 🟢 Advanced and Optional Reading

[Rate limiting middleware in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/performance/rate-limit?view=aspnetcore-11.0) · 15 min for selected material

Focus on **Why use rate limiting**. Use the source to evaluate this design concern in an interview — Omitting the tenant in a key risks data leakage.

## Quick revision

- Cache-aside reads from the cache first and fills it on a miss.
- With IMemoryCache a second sequential hit can avoid the catalogue call.
- Omitting the tenant in a key risks data leakage.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-05-Enterprise-Architecture/Phase-02-Lesson-01-HTTP-clients-timeouts-and-retries.md) · [Next Lesson →](../Level-05-Enterprise-Architecture/Phase-03-Lesson-01-Durable-messages-outbox-and-deduplication.md)
