[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · Previous lesson — course start · [Next lesson →](Phase-01-Lesson-02-Service-models-and-shared-responsibility.md)

# 01 · Cloud computing and elasticity

Level 01 · Phase 01 · Cloud economics and ownership  
🟡 In progress · 2 hours including practice · Beginner · Interview priority **Essential**

**Before starting** — No cloud experience. Basic arithmetic and a text editor suffice.

## Engineering problem

A ticket store gets 600 requests per second for ten minutes and 60 otherwise. Should it buy ten servers?

**Learning objective** — Compare demand, provisioning and measured usage across deployment models. Demonstrate your answer with the exercise below.

## How it works

Cloud computing gives you computing power, storage and network services on demand through a provider. Provisioning means requesting capacity. Metering records consumption in units such as instance hours or gigabytes. A cloud can still waste money if a fixed allocation sits idle. Public cloud describes who offers the infrastructure, not who can see your data. Private cloud dedicates an environment to one organization. Hybrid connects environments so workloads or data can cross the boundary.

```mermaid
flowchart TD
    0["Demand rises"]
    0 --> 1["metric crosses threshold"]
    1 --> 2["instances start"]
    2 --> 3["traffic spreads"]
    3 --> 4["idle capacity retires"]
```

**Trace in words** — Demand rises → metric crosses threshold → instances start → traffic spreads → idle capacity retires

## Decision and trade-offs

Scalability is the ability to handle more work. Elasticity adjusts capacity as demand changes. Scaling up buys a larger machine. Scaling out adds machines and requires distributing work. Think of checkout lanes opening during a rush. Opening more lanes cannot speed up one shared payment terminal.

### Start with a familiar request

Suppose you run a shop on your laptop. Closing the lid takes the store offline. Renting a remote machine moves that risk to a different place. Now imagine that software can request another machine, check that it is ready and send it some customers. The important shift is that capacity becomes a resource your team can request through an interface. A provider operates the physical infrastructure and accounts for usage.

| Term | In the shop | How to observe it |
|---|---|---|
| Compute | Code calculates an order total | Requests handled per second |
| Storage | Orders persist after a restart | Bytes retained and successful reads |
| Network | A browser reaches the store | Round-trip time and errors |
| Latency | Waiting for checkout | Time per request |
| Throughput | Orders processed | Completions per second |

A store could run on premises and still automate provisioning. Virtualization lets isolated machines share a host. Cloud adds a service model around pooled capacity, self-service, provisioning and measurement. A single rented machine can still be a single point of failure.

**Worked warm-up.** One worker completes 20 requests each second. With 30 arrivals per second the queue grows by 10 each second. After a minute there are 600 waiting if nothing times out. Two workers can drain 10 extra per second while arrivals continue. That takes another minute. This assumes independent workers and a downstream store that can keep up.

## Practical assignment

Assume each instance handles 100 requests per second and target utilization is 75%. Divide demand by 75 and round up. Calculate baseline and peak counts. Draw the first two minutes if new instances need 90 seconds to start. Compare a scheduled increase with reactive scaling.



<details>
<summary>Check your result and explain any difference</summary>

One instance carries baseline and eight carry peak at target utilization. During startup one can serve only 100 per second, leaving up to 45000 requests waiting or lost over 90 seconds. Prewarm for a known sale and bound the queue for surprises.

</details>

## Interview practice

### 30 seconds · Does using Azure automatically make an app elastic?

No. A fixed VM is still cloud compute. Elasticity needs a signal, permission to change capacity and a workload that can use it. I would measure time to add healthy capacity against the length of the spike.

### Two minutes · Why might eight healthy instances still miss the latency target?

Check database waits and connection limits before adding more compute. If all lanes wait on the same dependency, adding callers can make the queue longer. Keep state outside replaceable workers and restrict who can change capacity.

**Expand the answer.** Scalability is the ability to handle more work. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — No.
- **Minutes 2–3** — Walk from **Demand rises** to **idle capacity retires**. Pause at **instances start** and describe the effect of its failure or omission.
- **Minute 4** — One instance carries baseline and eight carry peak at target utilization.
- **Minute 5** — Keep state outside replaceable workers and restrict who can change capacity. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Describe cloud computing](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/) · 15 min for selected material

Focus on **Learning objectives and the linked module units**. Interview goal — Compare demand, provisioning and measured usage across deployment models.

### 🟡 Recommended reading

[Describe cloud service types](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/) · 12 min for selected material

Focus on **Learning objectives and the linked module units**. Interview goal — Decide which stack layers each service model leaves with your team.

### 🟢 Advanced and optional reading

[Tutorial: Create and manage budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets) · 20 min for selected material

Focus on **Create a budget in the Azure portal**. Interview goal — Distinguish forecast alerts from actual spend notifications.

## Revision and evidence

**Recall without notes** — Does using Azure automatically make an app elastic? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · Previous lesson — course start · [Next lesson →](Phase-01-Lesson-02-Service-models-and-shared-responsibility.md)
