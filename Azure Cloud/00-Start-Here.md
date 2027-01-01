# Azure Cloud — From Fundamentals to Architecture

Azure supplies compute, networking, storage, identity and managed services through programmable interfaces. You will follow an order from a browser through an authorized API to durable storage and a background receipt worker. Then you will operate, recover and defend the design in an interview.

## Resume

🟡 Level 01 · Phase 01 · [Cloud computing and elasticity](Level-01-Cloud-Fundamentals/Phase-01-Lesson-01-Cloud-computing-and-elasticity.md)  
**0/40 completed · 40 pending · 0%**  
Assignments 0/40 · Projects 0/5 · Interview readiness unassessed · Revision queue empty

⬜ Not started · 🟡 In progress · ✅ Completed · 🔄 Revision required

Study one lesson at a time. Reading ahead does not change completion. In this chat advance only on the exact message below.

> I am done with the current step and completed understanding it, please proceed to next step

On completion reconcile lesson status, guide and index, update totals and move the current pointer. Track assignment evidence independently. Preserve personal notes. Integrate useful follow-up questions and corrections beside the relevant explanation.

## Preparation and pace

Start with basic arithmetic and a Markdown reader. No subscription is needed for the first lesson. Budget **198 hours** including projects, about 24.8 weeks at eight hours per week. Allow extra time for language prerequisites, optional reading and repeated interviews. Follow global lesson numbers in order. Phase numbers continue across levels and lesson filenames restart within a phase.

- Use VS Code Markdown preview and Mermaid support. Read the text flow if diagrams are unavailable.
- Start with Azure portal and Azure CLI. Add Git, Python 3 in a virtual environment, Flask, SQL, Functions Core Tools, Azurite, Docker, Bicep and GitHub Actions as introduced. Terraform and Kubernetes provide comparison paths. The architecture transfers to other backend languages.
- Use supported stable releases and check region, tier and runtime availability before creating resources. Examples with pinned API versions or action tags illustrate a contract. Verify them for the target before release. Azure Active Directory is the former name of Microsoft Entra ID. Prefer managed identity over embedded keys.
- Work only in an authorized sandbox. Review pricing, set budget alerts, use synthetic data and exclude secrets from Git. Monitor charges for compute, networking, logs and retained backups. Verify the exact resource list and ownership before cleaning up lab resources. Budgets do not stop spending. A diagram or simulation is design practice, not evidence of a live deployment.

## Portfolio milestones

- [ ] [Project 1 Capacity and cost proposal](Level-01-Cloud-Fundamentals/Phase-04-Lesson-02-Project-1-Capacity-and-cost-proposal.md) · 4 h · Estimate sale-day capacity and cost, explain ownership and trace an Azure resource ID.
- [ ] [Project 2 Deploy a health API](Level-02-Identity-Networking-and-Compute/Phase-08-Lesson-02-Project-2-Deploy-a-health-API.md) · 7 h · Restrict workload access, trace a network request and deploy a health API.
- [ ] [Project 3 Reliable receipt worker](Level-03-Application-Development/Phase-12-Lesson-02-Project-3-Reliable-receipt-worker.md) · 12 h · Build an asynchronous application with durable state and safe retries.
- [ ] [Project 4 Release and incident drill](Level-04-Deployment-and-Operations/Phase-16-Lesson-02-Project-4-Release-and-incident-drill.md) · 10 h · Review infrastructure changes, measure service health and recover a failed release.
- [ ] [Project 5 Resilient order platform](Level-05-Enterprise-Architecture-and-Interviews/Phase-20-Lesson-01-Project-5-Resilient-order-platform.md) · 36 h · Defend a multitenant architecture, demonstrate recovery and present a measured portfolio.

## Interview routine

Explain the idea in 30 seconds, give a two-minute example, then spend five minutes on the diagram, trade-offs and failure evidence. The longer prompts are speaking outlines. Use your own words. Revisit weak answers after one day and one week. For work stories identify your role, constraint, action and observed result. Never claim a hypothetical design as past work.

## Complete roadmap and progress

### [Level 01 · Cloud Fundamentals](Level-01-Cloud-Fundamentals/00-Level-Guide.md) · 18 h · 0/8

Estimate sale-day capacity and cost, explain ownership and trace an Azure resource ID.

#### Phase 01 · Cloud economics and ownership

- [ ] 🟡 01 · [Cloud computing and elasticity](Level-01-Cloud-Fundamentals/Phase-01-Lesson-01-Cloud-computing-and-elasticity.md) · 2 h
- [ ] ⬜ 02 · [Service models and shared responsibility](Level-01-Cloud-Fundamentals/Phase-01-Lesson-02-Service-models-and-shared-responsibility.md) · 2 h

#### Phase 02 · Placement and failure domains

- [ ] ⬜ 03 · [Regions and data residency](Level-01-Cloud-Fundamentals/Phase-02-Lesson-01-Regions-and-data-residency.md) · 2 h
- [ ] ⬜ 04 · [Availability zones and redundancy](Level-01-Cloud-Fundamentals/Phase-02-Lesson-02-Availability-zones-and-redundancy.md) · 2 h

#### Phase 03 · Resource management

- [ ] ⬜ 05 · [Tenants subscriptions and resource groups](Level-01-Cloud-Fundamentals/Phase-03-Lesson-01-Tenants-subscriptions-and-resource-groups.md) · 2 h
- [ ] ⬜ 06 · [Azure CLI and control plane diagnostics](Level-01-Cloud-Fundamentals/Phase-03-Lesson-02-Azure-CLI-and-control-plane-diagnostics.md) · 2 h

#### Phase 04 · Economics and first project

- [ ] ⬜ 07 · [Budgets meters and cost analysis](Level-01-Cloud-Fundamentals/Phase-04-Lesson-01-Budgets-meters-and-cost-analysis.md) · 2 h
- [ ] ⬜ 08 · [Project 1 Capacity and cost proposal](Level-01-Cloud-Fundamentals/Phase-04-Lesson-02-Project-1-Capacity-and-cost-proposal.md) · 4 h

### [Level 02 · Identity Networking and Compute](Level-02-Identity-Networking-and-Compute/00-Level-Guide.md) · 28 h · 0/8

Restrict workload access, trace a network request and deploy a health API.

#### Phase 05 · Identity and authorization

- [ ] ⬜ 09 · [Entra identities and Azure RBAC](Level-02-Identity-Networking-and-Compute/Phase-05-Lesson-01-Entra-identities-and-Azure-RBAC.md) · 3 h
- [ ] ⬜ 10 · [Managed identities and Key Vault](Level-02-Identity-Networking-and-Compute/Phase-05-Lesson-02-Managed-identities-and-Key-Vault.md) · 3 h

#### Phase 06 · Network paths

- [ ] ⬜ 11 · [Virtual networks subnets and routes](Level-02-Identity-Networking-and-Compute/Phase-06-Lesson-01-Virtual-networks-subnets-and-routes.md) · 3 h
- [ ] ⬜ 12 · [Network security groups and packet flow](Level-02-Identity-Networking-and-Compute/Phase-06-Lesson-02-Network-security-groups-and-packet-flow.md) · 3 h

#### Phase 07 · Private and public access

- [ ] ⬜ 13 · [Private Link and private DNS](Level-02-Identity-Networking-and-Compute/Phase-07-Lesson-01-Private-Link-and-private-DNS.md) · 3 h
- [ ] ⬜ 14 · [Load balancing and edge routing](Level-02-Identity-Networking-and-Compute/Phase-07-Lesson-02-Load-balancing-and-edge-routing.md) · 3 h

#### Phase 08 · Compute and first deployment

- [ ] ⬜ 15 · [Virtual machines and managed hosting](Level-02-Identity-Networking-and-Compute/Phase-08-Lesson-01-Virtual-machines-and-managed-hosting.md) · 3 h
- [ ] ⬜ 16 · [Project 2 Deploy a health API](Level-02-Identity-Networking-and-Compute/Phase-08-Lesson-02-Project-2-Deploy-a-health-API.md) · 7 h

### [Level 03 · Application Development](Level-03-Application-Development/00-Level-Guide.md) · 40 h · 0/8

Build an asynchronous application with durable state and safe retries.

#### Phase 09 · Durable storage

- [ ] ⬜ 17 · [Blob Storage and object lifecycles](Level-03-Application-Development/Phase-09-Lesson-01-Blob-Storage-and-object-lifecycles.md) · 4 h
- [ ] ⬜ 18 · [Azure SQL and transactional integrity](Level-03-Application-Development/Phase-09-Lesson-02-Azure-SQL-and-transactional-integrity.md) · 4 h

#### Phase 10 · Distributed data

- [ ] ⬜ 19 · [Cosmos DB partitioning and consistency](Level-03-Application-Development/Phase-10-Lesson-01-Cosmos-DB-partitioning-and-consistency.md) · 4 h
- [ ] ⬜ 20 · [Cache aside and invalidation](Level-03-Application-Development/Phase-10-Lesson-02-Cache-aside-and-invalidation.md) · 4 h

#### Phase 11 · Events and background work

- [ ] ⬜ 21 · [Functions triggers and bindings](Level-03-Application-Development/Phase-11-Lesson-01-Functions-triggers-and-bindings.md) · 4 h
- [ ] ⬜ 22 · [Service Bus delivery and dead letters](Level-03-Application-Development/Phase-11-Lesson-02-Service-Bus-delivery-and-dead-letters.md) · 4 h

#### Phase 12 · API integration

- [ ] ⬜ 23 · [API Management and token validation](Level-03-Application-Development/Phase-12-Lesson-01-API-Management-and-token-validation.md) · 4 h
- [ ] ⬜ 24 · [Project 3 Reliable receipt worker](Level-03-Application-Development/Phase-12-Lesson-02-Project-3-Reliable-receipt-worker.md) · 12 h

### [Level 04 · Deployment and Operations](Level-04-Deployment-and-Operations/00-Level-Guide.md) · 38 h · 0/8

Review infrastructure changes, measure service health and recover a failed release.

#### Phase 13 · Containers and orchestration

- [ ] ⬜ 25 · [Container Apps and revisions](Level-04-Deployment-and-Operations/Phase-13-Lesson-01-Container-Apps-and-revisions.md) · 4 h
- [ ] ⬜ 26 · [AKS workloads and service discovery](Level-04-Deployment-and-Operations/Phase-13-Lesson-02-AKS-workloads-and-service-discovery.md) · 4 h

#### Phase 14 · Repeatable deployment

- [ ] ⬜ 27 · [Bicep and Terraform change review](Level-04-Deployment-and-Operations/Phase-14-Lesson-01-Bicep-and-Terraform-change-review.md) · 4 h
- [ ] ⬜ 28 · [Federated CI and safe releases](Level-04-Deployment-and-Operations/Phase-14-Lesson-02-Federated-CI-and-safe-releases.md) · 4 h

#### Phase 15 · Observability and reliability

- [ ] ⬜ 29 · [Azure Monitor tracing and KQL](Level-04-Deployment-and-Operations/Phase-15-Lesson-01-Azure-Monitor-tracing-and-KQL.md) · 4 h
- [ ] ⬜ 30 · [Reliability targets and load testing](Level-04-Deployment-and-Operations/Phase-15-Lesson-02-Reliability-targets-and-load-testing.md) · 4 h

#### Phase 16 · Failure containment

- [ ] ⬜ 31 · [Retries timeouts and circuit breakers](Level-04-Deployment-and-Operations/Phase-16-Lesson-01-Retries-timeouts-and-circuit-breakers.md) · 4 h
- [ ] ⬜ 32 · [Project 4 Release and incident drill](Level-04-Deployment-and-Operations/Phase-16-Lesson-02-Project-4-Release-and-incident-drill.md) · 10 h

### [Level 05 · Enterprise Architecture and Interviews](Level-05-Enterprise-Architecture-and-Interviews/00-Level-Guide.md) · 74 h · 0/8

Defend a multitenant architecture, demonstrate recovery and present a measured portfolio.

#### Phase 17 · Enterprise governance

- [ ] ⬜ 33 · [Landing zones and Azure Policy](Level-05-Enterprise-Architecture-and-Interviews/Phase-17-Lesson-01-Landing-zones-and-Azure-Policy.md) · 5 h
- [ ] ⬜ 34 · [Multitenancy and isolation boundaries](Level-05-Enterprise-Architecture-and-Interviews/Phase-17-Lesson-02-Multitenancy-and-isolation-boundaries.md) · 5 h

#### Phase 18 · Distributed business workflows

- [ ] ⬜ 35 · [Transactional outbox and replay](Level-05-Enterprise-Architecture-and-Interviews/Phase-18-Lesson-01-Transactional-outbox-and-replay.md) · 5 h
- [ ] ⬜ 36 · [Saga design and compensation](Level-05-Enterprise-Architecture-and-Interviews/Phase-18-Lesson-02-Saga-design-and-compensation.md) · 5 h

#### Phase 19 · Continuity and design review

- [ ] ⬜ 37 · [Recovery targets backups and failover](Level-05-Enterprise-Architecture-and-Interviews/Phase-19-Lesson-01-Recovery-targets-backups-and-failover.md) · 5 h
- [ ] ⬜ 38 · [Well Architected design review](Level-05-Enterprise-Architecture-and-Interviews/Phase-19-Lesson-02-Well-Architected-design-review.md) · 5 h

#### Phase 20 · Portfolio and interviews

- [ ] ⬜ 39 · [Project 5 Resilient order platform](Level-05-Enterprise-Architecture-and-Interviews/Phase-20-Lesson-01-Project-5-Resilient-order-platform.md) · 36 h
- [ ] ⬜ 40 · [System design and mock interviews](Level-05-Enterprise-Architecture-and-Interviews/Phase-20-Lesson-02-System-design-and-mock-interviews.md) · 8 h
