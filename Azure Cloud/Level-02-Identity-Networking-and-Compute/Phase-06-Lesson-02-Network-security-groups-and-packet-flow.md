[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-06-Lesson-01-Virtual-networks-subnets-and-routes.md) · [Next lesson →](Phase-07-Lesson-01-Private-Link-and-private-DNS.md)

# 12 · Network security groups and packet flow

Level 02 · Phase 06 · Network paths  
⬜ Not started · 3 hours including practice · Foundational to intermediate · Interview priority **Essential**

**Before starting** — [Virtual networks subnets and routes](Phase-06-Lesson-01-Virtual-networks-subnets-and-routes.md)

## Engineering problem

A database connection times out after a subnet change. Did the database reject the password?

**Learning objective** — Decide which rule wins for a new connection. Demonstrate your answer with the exercise below.

## How it works

A network security group evaluates direction, protocol, source and destination addresses and ports. Lower numerical priority wins at the first match. State tracking allows replies for permitted flows. New rules may leave established connections alive.

```mermaid
flowchart TD
    0["Client outbound filters"]
    0 --> 1["route"]
    1 --> 2["destination subnet filter"]
    2 --> 3["NIC filter"]
    3 --> 4["listener"]
```

**Trace in words** — Client outbound filters → route → destination subnet filter → NIC filter → listener

## Decision and trade-offs

For inbound traffic both subnet and interface rules must permit the flow where both apply. An allow on one cannot cancel a deny on the other. A timeout can precede authentication entirely.



## Practical assignment

Evaluate a new TCP flow from 10.40.0.8 to 10.40.0.180 port 1433. Subnet priority 100 denies the client prefix and 200 allows SQL. The NIC allows SQL. Insert a narrowly scoped allow at 90 and retest with a new connection.



<details>
<summary>Check your result and explain any difference</summary>

Initially the 100 deny wins. The 90 exception permits the intended source and port if all other filters allow. Test an unrelated host as a negative control. A successful TCP handshake alone does not prove SQL authorization.

</details>

## Interview practice

### 30 seconds · Are security groups stateless firewalls?

Azure NSGs track flows, so replies to allowed connections can pass without an independent mirrored rule. I test a new connection after changes because an existing flow can keep working.

### Two minutes · How do you isolate a sporadic failure?

Compare new and pooled connections. Check effective rules, routes and listener health. Measure connection time separately from query time. Avoid broad internet exceptions during diagnosis.

**Expand the answer.** For inbound traffic both subnet and interface rules must permit the flow where both apply. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — Azure NSGs track flows, so replies to allowed connections can pass without an independent mirrored rule.
- **Minutes 2–3** — Walk from **Client outbound filters** to **listener**. Pause at **destination subnet filter** and describe the effect of its failure or omission.
- **Minute 4** — Initially the 100 deny wins.
- **Minute 5** — Avoid broad internet exceptions during diagnosis. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Azure network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview) · 15 min for selected material

Focus on **Security rules**. Interview goal — Decide which rule wins for a new connection.

### 🟡 Recommended reading

[Azure virtual network traffic routing](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview) · 12 min for selected material

Focus on **Custom routes**. Interview goal — Identify the next hop for a destination prefix.

### 🟢 Advanced and optional reading

[What is Azure Virtual Network?](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview) · 20 min for selected material

Focus on **Why use an Azure virtual network?**. Interview goal — Map private connectivity across workload boundaries.

## Revision and evidence

**Recall without notes** — Are security groups stateless firewalls? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-06-Lesson-01-Virtual-networks-subnets-and-routes.md) · [Next lesson →](Phase-07-Lesson-01-Private-Link-and-private-DNS.md)
