[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-07-Lesson-02-Load-balancing-and-edge-routing.md) · [Next lesson →](Phase-08-Lesson-02-Project-2-Deploy-a-health-API.md)

# 15 · Virtual machines and managed hosting

Level 02 · Phase 08 · Compute and first deployment  
⬜ Not started · 3 hours including practice · Foundational to intermediate · Interview priority **High**

**Before starting** — [Load balancing and edge routing](Phase-07-Lesson-02-Load-balancing-and-edge-routing.md)

## Engineering problem

A vendor requires a custom Windows service. Is a managed web host suitable?

**Learning objective** — Size a host and identify its maintenance obligations. Demonstrate your answer with the exercise below.

## How it works

A VM provides a guest OS, network interface and disks. The image seeds the guest. Persistent managed disks and temporary local storage have different lifecycles. A scale set manages a fleet from a common model. A web platform expects a supported application hosting model.

```mermaid
flowchart TD
    0["Image"]
    0 --> 1["VM provisioning"]
    1 --> 2["startup configuration"]
    2 --> 3["health probe"]
    3 --> 4["traffic"]
```

**Trace in words** — Image → VM provisioning → startup configuration → health probe → traffic

## Decision and trade-offs

A VM permits system services but introduces patching, image updates and recovery work. A managed host simplifies ordinary HTTP workloads. Guest shutdown can leave compute allocated. Deallocation can still leave disk and network charges.



## Practical assignment

Inventory an installer that writes to the registry, starts a service and stores invoices on a temporary drive. Redesign for replacement. Specify an image version, durable invoice destination, identity and a startup smoke test.



<details>
<summary>Check your result and explain any difference</summary>

Move invoices to durable storage. Recreate the host from a versioned image and repeatable configuration. Verify a replacement can retrieve an old invoice with its own authorized identity. Keep management ports private.

</details>

## Interview practice

### 30 seconds · When would you accept VM operations?

When the application genuinely needs OS-level features unavailable on a managed host. I include image maintenance, recovery tests and patch windows in the choice and keep durable data outside disposable compute.

### Two minutes · CPU is low but users wait. What should you inspect?

Check disk latency, throughput limits, memory pressure, connection counts and dependency timing. Compare the VM and disk limits before resizing. A faster processor cannot remove an I/O bottleneck.

**Expand the answer.** A VM permits system services but introduces patching, image updates and recovery work. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — When the application genuinely needs OS-level features unavailable on a managed host.
- **Minutes 2–3** — Walk from **Image** to **traffic**. Pause at **startup configuration** and describe the effect of its failure or omission.
- **Minute 4** — Move invoices to durable storage.
- **Minute 5** — A faster processor cannot remove an I/O bottleneck. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Virtual machines in Azure](https://learn.microsoft.com/en-us/azure/virtual-machines/overview) · 15 min for selected material

Focus on **What do I need to think about before creating a virtual machine?**. Interview goal — Size a host and identify its maintenance obligations.

### 🟡 Recommended reading

[Choose an Azure compute service](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree) · 12 min for selected material

Focus on **Architecture**. Interview goal — Eliminate unsuitable hosts using runtime and network constraints.

### 🟢 Advanced and optional reading

[App Service overview](https://learn.microsoft.com/en-us/azure/app-service/overview) · 20 min for selected material

Focus on **Why Use Azure App Service?**. Interview goal — Explain when managed HTTP hosting fits.

## Revision and evidence

**Recall without notes** — When would you accept VM operations? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-07-Lesson-02-Load-balancing-and-edge-routing.md) · [Next lesson →](Phase-08-Lesson-02-Project-2-Deploy-a-health-API.md)
