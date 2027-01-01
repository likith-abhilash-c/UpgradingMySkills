[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-05-Lesson-02-Managed-identities-and-Key-Vault.md) · [Next lesson →](Phase-06-Lesson-02-Network-security-groups-and-packet-flow.md)

# 11 · Virtual networks subnets and routes

Level 02 · Phase 06 · Network paths  
⬜ Not started · 3 hours including practice · Foundational to intermediate · Interview priority **High**

**Before starting** — [Managed identities and Key Vault](Phase-05-Lesson-02-Managed-identities-and-Key-Vault.md)

## Engineering problem

Why can two applications with valid private addresses fail to communicate?

**Learning objective** — Map private connectivity across workload boundaries. Demonstrate your answer with the exercise below.

## How it works

A virtual network defines an address space. Subnets divide it into prefixes. Packets follow the most specific applicable route to a next hop. Peering connects nonoverlapping networks and is not automatically transitive. DNS translates names before routing starts.

```mermaid
flowchart TD
    0["Host name"]
    0 --> 1["destination IP"]
    1 --> 2["effective route"]
    2 --> 3["next hop"]
    3 --> 4["return route"]
```

**Trace in words** — Host name → destination IP → effective route → next hop → return route

## Decision and trade-offs

A /24 IPv4 prefix leaves eight address bits. Azure reserves five addresses in a typical subnet. A route chooses a path while security rules decide whether traffic may use it.



## Practical assignment

Split 10.40.0.0/24 into two /25 subnets. Locate 10.40.0.180. Compare routes to 0.0.0.0/0 via a firewall and 10.40.0.0/24 via the local network. Draw both directions and reserve room for growth.

```python
from ipaddress import ip_network, ip_address
for net in ip_network("10.40.0.0/24").subnets():
    print(net, net.num_addresses-5, ip_address("10.40.0.180") in net)
```

<details>
<summary>Check your result and explain any difference</summary>

The halves start at .0 and .128 with 123 usable addresses each. The destination is in the second half and the /24 wins. A default route alone does not force local traffic through inspection.

</details>

## Interview practice

### 30 seconds · What is a subnet for?

It allocates a contiguous part of a network address space and provides a place to associate routing and filtering controls. I size it for peak scale and check the return path before assuming two hosts can communicate.

### Two minutes · Why might a spoke reach a hub but miss another spoke?

Confirm forwarding, peer settings, destination and return routes. Inspect effective routes before changing rules. Plan explicit outbound connectivity and avoid overlapping ranges with corporate networks.

**Expand the answer.** A /24 IPv4 prefix leaves eight address bits. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — It allocates a contiguous part of a network address space and provides a place to associate routing and filtering controls.
- **Minutes 2–3** — Walk from **Host name** to **return route**. Pause at **effective route** and describe the effect of its failure or omission.
- **Minute 4** — The halves start at .0 and .128 with 123 usable addresses each.
- **Minute 5** — Plan explicit outbound connectivity and avoid overlapping ranges with corporate networks. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[What is Azure Virtual Network?](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview) · 15 min for selected material

Focus on **Why use an Azure virtual network?**. Interview goal — Map private connectivity across workload boundaries.

### 🟡 Recommended reading

[Azure virtual network traffic routing](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview) · 12 min for selected material

Focus on **Custom routes**. Interview goal — Identify the next hop for a destination prefix.

### 🟢 Advanced and optional reading

[Azure network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview) · 20 min for selected material

Focus on **Security rules**. Interview goal — Decide which rule wins for a new connection.

## Revision and evidence

**Recall without notes** — What is a subnet for? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-05-Lesson-02-Managed-identities-and-Key-Vault.md) · [Next lesson →](Phase-06-Lesson-02-Network-security-groups-and-packet-flow.md)
