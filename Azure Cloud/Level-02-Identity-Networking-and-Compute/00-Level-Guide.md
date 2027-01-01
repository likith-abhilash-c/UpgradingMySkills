[Master index](../00-Start-Here.md)

# Level 02 · Identity Networking and Compute

Foundational to intermediate · 28 hours · 0/8 completed

**Outcome** — Restrict workload access, trace a network request and deploy a health API.

**Prerequisites** — Complete the capacity proposal. Learn IP prefix notation in Phase 06.

## Sequence and objectives

### Phase 05 · Identity and authorization

- [ ] ⬜ 09 · [Entra identities and Azure RBAC](Phase-05-Lesson-01-Entra-identities-and-Azure-RBAC.md) · 3 h
- [ ] ⬜ 10 · [Managed identities and Key Vault](Phase-05-Lesson-02-Managed-identities-and-Key-Vault.md) · 3 h

Explain principal, role and scope with one access decision. Select an identity lifecycle for a replaceable workload.

### Phase 06 · Network paths

- [ ] ⬜ 11 · [Virtual networks subnets and routes](Phase-06-Lesson-01-Virtual-networks-subnets-and-routes.md) · 3 h
- [ ] ⬜ 12 · [Network security groups and packet flow](Phase-06-Lesson-02-Network-security-groups-and-packet-flow.md) · 3 h

Map private connectivity across workload boundaries. Decide which rule wins for a new connection.

### Phase 07 · Private and public access

- [ ] ⬜ 13 · [Private Link and private DNS](Phase-07-Lesson-01-Private-Link-and-private-DNS.md) · 3 h
- [ ] ⬜ 14 · [Load balancing and edge routing](Phase-07-Lesson-02-Load-balancing-and-edge-routing.md) · 3 h

Explain private IP placement and connection approval. Choose routing layer and geographic scope.

### Phase 08 · Compute and first deployment

- [ ] ⬜ 15 · [Virtual machines and managed hosting](Phase-08-Lesson-01-Virtual-machines-and-managed-hosting.md) · 3 h
- [ ] ⬜ 16 · [Project 2 Deploy a health API](Phase-08-Lesson-02-Project-2-Deploy-a-health-API.md) · 7 h

Size a host and identify its maintenance obligations. Explain when managed HTTP hosting fits.

## Practical evidence

- [ ] [Entra identities and Azure RBAC](Phase-05-Lesson-01-Entra-identities-and-Azure-RBAC.md) — Both groups remain readable.
- [ ] [Managed identities and Key Vault](Phase-05-Lesson-02-Managed-identities-and-Key-Vault.md) — Runtime reads succeed given a reachable endpoint and valid token.
- [ ] [Virtual networks subnets and routes](Phase-06-Lesson-01-Virtual-networks-subnets-and-routes.md) — The halves start at .0 and .128 with 123 usable addresses each.
- [ ] [Network security groups and packet flow](Phase-06-Lesson-02-Network-security-groups-and-packet-flow.md) — Initially the 100 deny wins.
- [ ] [Private Link and private DNS](Phase-07-Lesson-01-Private-Link-and-private-DNS.md) — Both intended clients should resolve the original hostname to the endpoint IP.
- [ ] [Load balancing and edge routing](Phase-07-Lesson-02-Load-balancing-and-edge-routing.md) — A regional HTTP gateway can split paths.
- [ ] [Virtual machines and managed hosting](Phase-08-Lesson-01-Virtual-machines-and-managed-hosting.md) — Move invoices to durable storage.
- [ ] [Project 2 Deploy a health API](Phase-08-Lesson-02-Project-2-Deploy-a-health-API.md) — Accept a 200 JSON response on /health and 404 on /missing.

## Interview readiness · unassessed

Answer without notes. Score each 0 for missing, 1 for prompted and 2 for independent with evidence. Revisit any zero. Target 7/8.

- [ ] Can a narrower Reader assignment undo a broader Contributor grant? [Review answer](Phase-05-Lesson-01-Entra-identities-and-Azure-RBAC.md)
- [ ] Why might a spoke reach a hub but miss another spoke? [Review answer](Phase-06-Lesson-01-Virtual-networks-subnets-and-routes.md)
- [ ] Why avoid hard-coding the endpoint IP? [Review answer](Phase-07-Lesson-01-Private-Link-and-private-DNS.md)
- [ ] CPU is low but users wait. What should you inspect? [Review answer](Phase-08-Lesson-01-Virtual-machines-and-managed-hosting.md)
