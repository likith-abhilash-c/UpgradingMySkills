[Master index](../00-Start-Here.md)

# Level 01 · Cloud Fundamentals

Beginner · 18 hours · 0/8 completed

**Outcome** — Estimate sale-day capacity and cost, explain ownership and trace an Azure resource ID.

**Prerequisites** — No cloud experience. Basic arithmetic and a text editor suffice.

## Sequence and objectives

### Phase 01 · Cloud economics and ownership

- [ ] 🟡 01 · [Cloud computing and elasticity](Phase-01-Lesson-01-Cloud-computing-and-elasticity.md) · 2 h
- [ ] ⬜ 02 · [Service models and shared responsibility](Phase-01-Lesson-02-Service-models-and-shared-responsibility.md) · 2 h

Compare demand, provisioning and measured usage across deployment models. Assign responsibility for data access, patches and physical security.

### Phase 02 · Placement and failure domains

- [ ] ⬜ 03 · [Regions and data residency](Phase-02-Lesson-01-Regions-and-data-residency.md) · 2 h
- [ ] ⬜ 04 · [Availability zones and redundancy](Phase-02-Lesson-02-Availability-zones-and-redundancy.md) · 2 h

Justify a region using latency, geography and service support. Distinguish zonal placement from zone redundancy.

### Phase 03 · Resource management

- [ ] ⬜ 05 · [Tenants subscriptions and resource groups](Phase-03-Lesson-01-Tenants-subscriptions-and-resource-groups.md) · 2 h
- [ ] ⬜ 06 · [Azure CLI and control plane diagnostics](Phase-03-Lesson-02-Azure-CLI-and-control-plane-diagnostics.md) · 2 h

Trace a management request to a resource provider. Check the signed-in identity and subscription before a command.

### Phase 04 · Economics and first project

- [ ] ⬜ 07 · [Budgets meters and cost analysis](Phase-04-Lesson-01-Budgets-meters-and-cost-analysis.md) · 2 h
- [ ] ⬜ 08 · [Project 1 Capacity and cost proposal](Phase-04-Lesson-02-Project-1-Capacity-and-cost-proposal.md) · 4 h

Distinguish forecast alerts from actual spend notifications. Eliminate unsuitable hosts using runtime and network constraints.

## Practical evidence

- [ ] [Cloud computing and elasticity](Phase-01-Lesson-01-Cloud-computing-and-elasticity.md) — One instance carries baseline and eight carry peak at target utilization.
- [ ] [Service models and shared responsibility](Phase-01-Lesson-02-Service-models-and-shared-responsibility.md) — The VM team patches the guest.
- [ ] [Regions and data residency](Phase-02-Lesson-01-Regions-and-data-residency.md) — Network estimates are 35 and 375 ms before processing.
- [ ] [Availability zones and redundancy](Phase-02-Lesson-02-Availability-zones-and-redundancy.md) — Two survivors handle 160 and fall short by 20.
- [ ] [Tenants subscriptions and resource groups](Phase-03-Lesson-01-Tenants-subscriptions-and-resource-groups.md) — The ID is /subscriptions/s1/resourceGroups/test/providers/Microsoft.Web/sites/shop.
- [ ] [Azure CLI and control plane diagnostics](Phase-03-Lesson-02-Azure-CLI-and-control-plane-diagnostics.md) — The first result identifies context.
- [ ] [Budgets meters and cost analysis](Phase-04-Lesson-01-Budgets-meters-and-cost-analysis.md) — The estimate rises from 104 to 134 units.
- [ ] [Project 1 Capacity and cost proposal](Phase-04-Lesson-02-Project-1-Capacity-and-cost-proposal.md) — The variable plan uses 1680 instance hours or 201.60 units.

## Interview readiness · unassessed

Answer without notes. Score each 0 for missing, 1 for prompted and 2 for independent with evidence. Revisit any zero. Target 7/8.

- [ ] Why might eight healthy instances still miss the latency target? [Review answer](Phase-01-Lesson-01-Cloud-computing-and-elasticity.md)
- [ ] What if the nearest region lacks the required database tier? [Review answer](Phase-02-Lesson-01-Regions-and-data-residency.md)
- [ ] Why can an operator see a storage account but fail to list blobs? [Review answer](Phase-03-Lesson-01-Tenants-subscriptions-and-resource-groups.md)
- [ ] Would an 80 percent alert prevent overspend? [Review answer](Phase-04-Lesson-01-Budgets-meters-and-cost-analysis.md)
