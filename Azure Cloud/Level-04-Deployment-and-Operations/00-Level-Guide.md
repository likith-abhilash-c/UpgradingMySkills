[Master index](../00-Start-Here.md)

# Level 04 · Deployment and Operations

Advanced · 38 hours · 0/8 completed

**Outcome** — Review infrastructure changes, measure service health and recover a failed release.

**Prerequisites** — Bring a working health app, Git basics, YAML indentation and the receipt workflow.

## Sequence and objectives

### Phase 13 · Containers and orchestration

- [ ] ⬜ 25 · [Container Apps and revisions](Phase-13-Lesson-01-Container-Apps-and-revisions.md) · 4 h
- [ ] ⬜ 26 · [AKS workloads and service discovery](Phase-13-Lesson-02-AKS-workloads-and-service-discovery.md) · 4 h

Distinguish a provisioned revision from a healthy running version. Trace control plane, node and workload responsibilities.

### Phase 14 · Repeatable deployment

- [ ] ⬜ 27 · [Bicep and Terraform change review](Phase-14-Lesson-01-Bicep-and-Terraform-change-review.md) · 4 h
- [ ] ⬜ 28 · [Federated CI and safe releases](Phase-14-Lesson-02-Federated-CI-and-safe-releases.md) · 4 h

Read declarations and infer resource dependencies. Trace workload federation without a stored application password.

### Phase 15 · Observability and reliability

- [ ] ⬜ 29 · [Azure Monitor tracing and KQL](Phase-15-Lesson-01-Azure-Monitor-tracing-and-KQL.md) · 4 h
- [ ] ⬜ 30 · [Reliability targets and load testing](Phase-15-Lesson-02-Reliability-targets-and-load-testing.md) · 4 h

Connect a failed request to a downstream operation. Define the denominator and window for a customer target.

### Phase 16 · Failure containment

- [ ] ⬜ 31 · [Retries timeouts and circuit breakers](Phase-16-Lesson-01-Retries-timeouts-and-circuit-breakers.md) · 4 h
- [ ] ⬜ 32 · [Project 4 Release and incident drill](Phase-16-Lesson-02-Project-4-Release-and-incident-drill.md) · 10 h

Set retry limits that fit the caller deadline. Select release gates and evidence for a rollback.

## Practical evidence

- [ ] [Container Apps and revisions](Phase-13-Lesson-01-Container-Apps-and-revisions.md) — Expect roughly 200 candidate requests.
- [ ] [AKS workloads and service discovery](Phase-13-Lesson-02-AKS-workloads-and-service-discovery.md) — The mismatched Service selects no matching API pods.
- [ ] [Bicep and Terraform change review](Phase-14-Lesson-01-Bicep-and-Terraform-change-review.md) — Compilation produces a template.
- [ ] [Federated CI and safe releases](Phase-14-Lesson-02-Federated-CI-and-safe-releases.md) — An untrusted job should fail before receiving production credentials.
- [ ] [Azure Monitor tracing and KQL](Phase-15-Lesson-01-Azure-Monitor-tracing-and-KQL.md) — The synthetic set has three calls, one failure and a maximum of 8000 ms.
- [ ] [Reliability targets and load testing](Phase-15-Lesson-02-Reliability-targets-and-load-testing.md) — There are 190 distinct bad events and 200 allowed.
- [ ] [Retries timeouts and circuit breakers](Phase-16-Lesson-01-Retries-timeouts-and-circuit-breakers.md) — Nested retries can cause 81 leaf attempts.
- [ ] [Project 4 Release and incident drill](Phase-16-Lesson-02-Project-4-Release-and-incident-drill.md) — Stable is 0.2 percent and candidate 3 percent.

## Interview readiness · unassessed

Answer without notes. Score each 0 for missing, 1 for prompted and 2 for independent with evidence. Revisit any zero. Target 7/8.

- [ ] What makes rollback unsafe even with an old image? [Review answer](Phase-13-Lesson-01-Container-Apps-and-revisions.md)
- [ ] Does removing a declaration guarantee resource deletion? [Review answer](Phase-14-Lesson-01-Bicep-and-Terraform-change-review.md)
- [ ] Why would expected telemetry be missing? [Review answer](Phase-15-Lesson-01-Azure-Monitor-tracing-and-KQL.md)
- [ ] Would you retry a timed-out payment? [Review answer](Phase-16-Lesson-01-Retries-timeouts-and-circuit-breakers.md)
