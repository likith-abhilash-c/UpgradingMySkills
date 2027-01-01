[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-01-Lesson-01-Cloud-computing-and-elasticity.md) · [Next lesson →](Phase-02-Lesson-01-Regions-and-data-residency.md)

# 02 · Service models and shared responsibility

Level 01 · Phase 01 · Cloud economics and ownership  
⬜ Not started · 2 hours including practice · Beginner · Interview priority **Essential**

**Before starting** — [Cloud computing and elasticity](Phase-01-Lesson-01-Cloud-computing-and-elasticity.md)

## Engineering problem

A payroll team wants to stop patching operating systems. Can it also stop reviewing access?

**Learning objective** — Assign responsibility for data access, patches and physical security. Demonstrate your answer with the exercise below.

## How it works

Infrastructure as a service supplies virtual hardware and leaves guest administration to you. Platform as a service runs the hosting stack while you deliver code and configuration. Software as a service delivers a finished application. Each step transfers operational work and gives up some control. The provider maintains physical facilities across all three.

```mermaid
flowchart TD
    0["Provider hardware"]
    0 --> 1["guest system"]
    1 --> 2["runtime"]
    2 --> 3["business code"]
    3 --> 4["customer data"]
```

**Trace in words** — Provider hardware → guest system → runtime → business code → customer data

## Decision and trade-offs

A VM suits a custom kernel dependency. App Service suits an ordinary HTTP API. A hosted payroll product suits standard workflows. Buying software still leaves tenant configuration, lawful use and user access with the organization.



## Practical assignment

Make a three-column ownership matrix for a VM, a hosted web API and a payroll subscription. Assign an owner for hardware failure, OS patches, vulnerable business libraries, terminated users and exported reports. Add evidence each owner would provide.



<details>
<summary>Check your result and explain any difference</summary>

The VM team patches the guest. The platform provider patches its managed OS. The SaaS vendor maintains product code. The customer revokes leavers and controls exports in every column. Document the runtime support boundary separately.

</details>

## Interview practice

### 30 seconds · Who patches a managed web application?

The provider maintains the managed hosting platform. My team still updates our code and dependencies, chooses supported runtime versions and tests the release. I would name an owner for each component.

### Two minutes · A managed service leaks a report through an anonymous link. Who acts first?

The data owner disables the link, preserves access records and scopes exposure. Check sharing configuration before assuming infrastructure failure. A service uptime commitment says little about your permissions or application latency.

**Expand the answer.** A VM suits a custom kernel dependency. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — The provider maintains the managed hosting platform.
- **Minutes 2–3** — Walk from **Provider hardware** to **customer data**. Pause at **runtime** and describe the effect of its failure or omission.
- **Minute 4** — The VM team patches the guest.
- **Minute 5** — A service uptime commitment says little about your permissions or application latency. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[Shared responsibility in the cloud](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility) · 15 min for selected material

Focus on **Division of responsibility**. Interview goal — Assign responsibility for data access, patches and physical security.

### 🟡 Recommended reading

[Describe cloud service types](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/) · 12 min for selected material

Focus on **Learning objectives and the linked module units**. Interview goal — Decide which stack layers each service model leaves with your team.

### 🟢 Advanced and optional reading

[Choose an Azure compute service](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree) · 20 min for selected material

Focus on **Architecture**. Interview goal — Eliminate unsuitable hosts using runtime and network constraints.

## Revision and evidence

**Recall without notes** — Who patches a managed web application? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-01-Lesson-01-Cloud-computing-and-elasticity.md) · [Next lesson →](Phase-02-Lesson-01-Regions-and-data-residency.md)
