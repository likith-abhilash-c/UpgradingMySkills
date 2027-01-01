[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-06-Lesson-02-Network-security-groups-and-packet-flow.md) · [Next lesson →](Phase-07-Lesson-02-Load-balancing-and-edge-routing.md)

# 13 · Private Link and private DNS

Level 02 · Phase 07 · Private and public access  
⬜ Not started · 3 hours including practice · Foundational to intermediate · Interview priority **High**

**Before starting** — [Network security groups and packet flow](Phase-06-Lesson-02-Network-security-groups-and-packet-flow.md)

## Engineering problem

A storage endpoint works from one subnet and resolves to a public IP from another. What is missing?

**Learning objective** — Explain private IP placement and connection approval. Demonstrate your answer with the exercise below.

## How it works

A private endpoint exposes a specific service subresource through a private IP in your network. Clients normally keep using the service hostname. DNS resolution must reach the matching private zone and record. Approval establishes the connection to the target.

```mermaid
flowchart TD
    0["Application hostname"]
    0 --> 1["DNS alias"]
    1 --> 2["private zone record"]
    2 --> 3["endpoint IP"]
    3 --> 4["storage service"]
```

**Trace in words** — Application hostname → DNS alias → private zone record → endpoint IP → storage service

## Decision and trade-offs

Service endpoints extend subnet identity to supported services using their public service endpoint. Private endpoints allocate private addresses. Adding a private endpoint alone does not close the public path or grant data access.



## Practical assignment

Draw two client VNets with connectivity to one blob endpoint. Link the private zone to only one resolver path. Compare DNS answers, TCP reachability and authenticated reads. Add the missing link or conditional forwarding path and repeat.

```powershell
# Replace the placeholder with your practice storage account name.
$name = "<account>.blob.core.windows.net"
Resolve-DnsName $name
Test-NetConnection $name -Port 443
```

<details>
<summary>Check your result and explain any difference</summary>

Both intended clients should resolve the original hostname to the endpoint IP. Validate private access before restricting public access. Confirm an outside client fails afterward. Blob and file endpoints need distinct checks.

</details>

## Interview practice

### 30 seconds · What exactly does Private Link change?

It gives the client a private network path to a service through a private endpoint. I still need correct DNS, data authorization and an explicit decision about public network access.

### Two minutes · Why avoid hard-coding the endpoint IP?

TLS validation and service routing rely on the hostname. Check stale DNS caches and custom resolvers when results differ. Track lookup time separately from service latency.

**Expand the answer.** Service endpoints extend subnet identity to supported services using their public service endpoint. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — It gives the client a private network path to a service through a private endpoint.
- **Minutes 2–3** — Walk from **Application hostname** to **storage service**. Pause at **private zone record** and describe the effect of its failure or omission.
- **Minute 4** — Both intended clients should resolve the original hostname to the endpoint IP.
- **Minute 5** — Track lookup time separately from service latency. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[What is a private endpoint?](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview) · 15 min for selected material

Focus on **Network security of private endpoints**. Interview goal — Explain private IP placement and connection approval.

### 🟡 Recommended reading

[Azure Private Endpoint DNS integration Scenarios](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns-integration) · 12 min for selected material

Focus on **Virtual network workloads without Azure Private Resolver**. Interview goal — Trace resolution from a linked or peered client network.

### 🟢 Advanced and optional reading

[Azure network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview) · 20 min for selected material

Focus on **Security rules**. Interview goal — Decide which rule wins for a new connection.

## Revision and evidence

**Recall without notes** — What exactly does Private Link change? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-06-Lesson-02-Network-security-groups-and-packet-flow.md) · [Next lesson →](Phase-07-Lesson-02-Load-balancing-and-edge-routing.md)
