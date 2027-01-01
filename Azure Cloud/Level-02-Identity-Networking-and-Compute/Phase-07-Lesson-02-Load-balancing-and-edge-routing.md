[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-07-Lesson-01-Private-Link-and-private-DNS.md) · [Next lesson →](Phase-08-Lesson-01-Virtual-machines-and-managed-hosting.md)

# 14 · Load balancing and edge routing

Level 02 · Phase 07 · Private and public access  
⬜ Not started · 3 hours including practice · Foundational to intermediate · Interview priority **Essential**

**Before starting** — [Private Link and private DNS](Phase-07-Lesson-01-Private-Link-and-private-DNS.md)

## Engineering problem

Which frontend can send /orders to one backend and /images to another?

**Learning objective** — Choose routing layer and geographic scope. Demonstrate your answer with the exercise below.

## How it works

Layer 4 balancing distributes transport flows by connection attributes. Layer 7 proxies can inspect HTTP paths when they terminate TLS. Azure Load Balancer handles transport flows, Application Gateway provides regional HTTP routing and Front Door provides a global HTTP entry point.

```mermaid
flowchart TD
    0["Client"]
    0 --> 1["edge or regional proxy"]
    1 --> 2["health-selected origin"]
    2 --> 3["backend"]
```

**Trace in words** — Client → edge or regional proxy → health-selected origin → backend

## Decision and trade-offs

Traffic Manager answers DNS queries and leaves the data path to clients. Cached DNS can delay failover. A proxy can route each new HTTP request but adds processing and requires trusted certificate configuration.



## Practical assignment

Design regional path rules for two backend pools. Add a second region for global failover. Remove one origin from health and predict behavior for new requests and long-lived connections. Define a readiness endpoint with no sensitive output.



<details>
<summary>Check your result and explain any difference</summary>

A regional HTTP gateway can split paths. Front Door can steer across available origins. Existing connections may break. Check origin host headers, certificate names and health responses if every backend appears down.

</details>

## Interview practice

### 30 seconds · What tells you a layer 7 proxy is needed?

When routing depends on the HTTP host or path, the routing component must understand the request. I choose regional or global scope separately and verify certificate and origin health behavior.

### Two minutes · Should every probe query every dependency?

Deep checks on every probe can overload dependencies and eject all origins during a shared outage. Keep readiness bounded and monitor real user transactions separately. Restrict origin access to intended paths.

**Expand the answer.** Traffic Manager answers DNS queries and leaves the data path to clients. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — When routing depends on the HTTP host or path, the routing component must understand the request.
- **Minutes 2–3** — Walk from **Client** to **backend**. Pause at **health-selected origin** and describe the effect of its failure or omission.
- **Minute 4** — A regional HTTP gateway can split paths.
- **Minute 5** — Restrict origin access to intended paths. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Load balancing options](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/load-balancing-overview) · 15 min for selected material

Focus on **Global versus regional**. Interview goal — Choose routing layer and geographic scope.

### 🟡 Recommended reading

[Baseline highly available zone-redundant web application](https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/baseline-zone-redundant) · 12 min for selected material

Focus on **Architecture**. Interview goal — Identify private paths and redundancy in a production web design.

### 🟢 Advanced and optional reading

[What are availability zones?](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview) · 20 min for selected material

Focus on **Datacenters and availability zones**. Interview goal — Distinguish zonal placement from zone redundancy.

## Revision and evidence

**Recall without notes** — What tells you a layer 7 proxy is needed? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-07-Lesson-01-Private-Link-and-private-DNS.md) · [Next lesson →](Phase-08-Lesson-01-Virtual-machines-and-managed-hosting.md)
