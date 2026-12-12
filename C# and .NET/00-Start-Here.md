# C# and .NET · Engineering and interview roadmap

**Resume** — [From source to a running program](Level-01-CSharp-Fundamentals/Phase-01-Lesson-01-From-source-to-a-running-program.md) · Level 01 · Phase 01 · Lesson 01 · 🟡 In Progress

C# expresses program behavior. The .NET SDK builds applications, the runtime executes managed code and the libraries provide reusable types and services. ASP.NET Core hosts HTTP applications. EF Core maps application data to relational storage. This path focuses on backend engineering from a first console program to operating a distributed workload.

## Goals and study rhythm

Build and explain working software, test assumptions, investigate failures and defend architecture decisions. Start with the first lesson and follow the Next Lesson links in order. Each pair forms a phase. Each eighth lesson integrates the preceding work. Treat project briefs as incremental extensions of the same retail system.

**Estimated effort** — 273 hours including 105 project hours, about 27.3 weeks at ten hours a week. Reserve extra time for revision, environment setup and mock interviews. Reading estimates cover selected sections.

## Progress

⬜ Not Started · 🟡 In Progress · ✅ Completed · 🔄 Revision Required

**0/48 complete (0%)** · 48 pending including 1 active · 0/48 assignments · 0/6 projects · Interview readiness unassessed · No revision topics flagged.

| Level | Status | Lessons | Assignments | Projects | Interview |
|---|---|---|---|---|---|
| 01 | 🟡 In Progress | 0/8 | 0/8 | 0/1 | Unassessed |
| 02 | ⬜ Not Started | 0/8 | 0/8 | 0/1 | Unassessed |
| 03 | ⬜ Not Started | 0/8 | 0/8 | 0/1 | Unassessed |
| 04 | ⬜ Not Started | 0/8 | 0/8 | 0/1 | Unassessed |
| 05 | ⬜ Not Started | 0/8 | 0/8 | 0/1 | Unassessed |
| 06 | ⬜ Not Started | 0/8 | 0/8 | 0/1 | Unassessed |

The level guides hold the lesson checkboxes. Each lesson holds its own evidence checklist. Assignment counts include the six project briefs. Update the resume link, totals, guide and lesson when advancing. Record practical work and interview scores separately when demonstrated. Markdown counters are maintained manually in this chat.

Advance only on this exact message

> I am done with the current step and completed understanding it, please proceed to next step

For doubts, extend the existing lesson and preserve personal notes. Mark uncertain topics 🔄 and revisit after one day, one week and one month.

## Tools and prerequisites

- Start with basic file navigation, a terminal, VS Code with C# tooling or Visual Studio, and Git. Keep practice repositories outside this reading folder. Use dotnet --info to record the SDK and runtime.
- Baseline on 12 December 2026 — .NET 11 STS and C# 15. .NET 10 LTS pairs with C# 14. Use the default language version for the target and the latest supported servicing patch. See [support lifecycle](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) and [language version mapping](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-versioning).
- Recognize legacy Windows-only .NET Framework, System.Web and EF6 in maintenance interviews. These labs use modern .NET, ASP.NET Core and EF Core. Check project targets and dependency compatibility before proposing migration.
- Add xUnit and the .NET test runner in Level 02. Use a standalone console project for each independent snippet. Web samples use dotnet new web. Integration fragments require the surrounding services.
- Level 04 adds SQL Server Developer or an isolated test instance, EF Core 11, SQL tooling, curl and an HTTP client. Learn SELECT, FROM, WHERE and GROUP BY with the relational lab. Use synthetic data and a local test identity provider.
- Levels 05–06 add a durable queue, OpenTelemetry, a Linux container engine and a CI runner. Use local environments for fault experiments. No paid cloud account is required.

## Portfolio milestones

- [ ] [Project 1 Order quote CLI](Level-01-CSharp-Fundamentals/Phase-04-Lesson-02-Project-1-Order-quote-CLI.md) · 5 hours — Deliver a console project with a README, sample inputs and a JSON receipt in a new test directory.
- [ ] [Project 2 Pricing library](Level-02-Object-Design-and-Testing/Phase-04-Lesson-02-Project-2-Pricing-library.md) · 8 hours — Deliver a class library, CLI adapter and xUnit suite.
- [ ] [Project 3 Bounded import worker](Level-03-Runtime-and-Concurrency/Phase-04-Lesson-02-Project-3-Bounded-import-worker.md) · 12 hours — Ship a worker with configurable capacity and structured logs.
- [ ] [Project 4 Tenant order API](Level-04-Web-APIs-and-Data/Phase-04-Lesson-02-Project-4-Tenant-order-API.md) · 18 hours — Deliver POST and GET endpoints with OpenAPI, migrations and WebApplicationFactory tests on isolated SQL Server.
- [ ] [Project 5 Reliable fulfilment](Level-05-Enterprise-Architecture/Phase-04-Lesson-02-Project-5-Reliable-fulfilment.md) · 22 hours — Extend Project 4 with a durable broker or SQL queue, relay and idempotent consumer.
- [ ] [Project 6 Dispatch capstone](Level-06-Delivery-and-Interviews/Phase-04-Lesson-02-Project-6-Dispatch-capstone.md) · 40 hours — Submit the repository, reproducible setup, architecture decisions, API contract, migrations, tests, traces, runbook and a five-minute demo.

## Interview strategy

Start each session by predicting output. Finish with a short answer, a mechanism walkthrough and a design defense. Every week solve one timed problem, review one failure and revisit one past project decision. For employment examples, distinguish the team's goal from your own contribution. Name the evidence you actually saw. Say “I built this in a practice project” for lab work. If you lack production metrics, describe how you would measure success.

For a five-minute response budget 30 seconds for context, 90 for mechanism, 60 for the example, 60 for failure and mitigation and 60 for evidence and alternatives. Use the level assessments to choose the next mock topic.

## Complete sequence

## [Level 01 · CSharp Fundamentals](Level-01-CSharp-Fundamentals/00-Level-Guide.md) · 19 h

Trace source to execution, reason about copied values and reject invalid input before saving a quote.

### Phase 01 · Build and execution

[From source to a running program](Level-01-CSharp-Fundamentals/Phase-01-Lesson-01-From-source-to-a-running-program.md) · [Values references and equality](Level-01-CSharp-Fundamentals/Phase-01-Lesson-02-Values-references-and-equality.md)

### Phase 02 · Types and control flow

[Money conversions and strings](Level-01-CSharp-Fundamentals/Phase-02-Lesson-01-Money-conversions-and-strings.md) · [Decisions loops and arrays](Level-01-CSharp-Fundamentals/Phase-02-Lesson-02-Decisions-loops-and-arrays.md)

### Phase 03 · Method contracts

[Methods and parameter passing](Level-01-CSharp-Fundamentals/Phase-03-Lesson-01-Methods-and-parameter-passing.md) · [Nullability and failure contracts](Level-01-CSharp-Fundamentals/Phase-03-Lesson-02-Nullability-and-failure-contracts.md)

### Phase 04 · Persistence and CLI

[Files disposal and JSON](Level-01-CSharp-Fundamentals/Phase-04-Lesson-01-Files-disposal-and-JSON.md) · [Project 1 Order quote CLI](Level-01-CSharp-Fundamentals/Phase-04-Lesson-02-Project-1-Order-quote-CLI.md)

## [Level 02 · Object Design and Testing](Level-02-Object-Design-and-Testing/00-Level-Guide.md) · 29 h

Express business rules through small contracts, choose data structures, predict query execution and prove pricing behavior.

### Phase 01 · Objects and polymorphism

[Encapsulation and invariants](Level-02-Object-Design-and-Testing/Phase-01-Lesson-01-Encapsulation-and-invariants.md) · [Interfaces inheritance and dispatch](Level-02-Object-Design-and-Testing/Phase-01-Lesson-02-Interfaces-inheritance-and-dispatch.md)

### Phase 02 · Equality and collections

[Records immutability and keys](Level-02-Object-Design-and-Testing/Phase-02-Lesson-01-Records-immutability-and-keys.md) · [Generics collections and complexity](Level-02-Object-Design-and-Testing/Phase-02-Lesson-02-Generics-collections-and-complexity.md)

### Phase 03 · Functional CSharp

[Delegates lambdas and events](Level-02-Object-Design-and-Testing/Phase-03-Lesson-01-Delegates-lambdas-and-events.md) · [LINQ execution and grouping](Level-02-Object-Design-and-Testing/Phase-03-Lesson-02-LINQ-execution-and-grouping.md)

### Phase 04 · Testing and pricing

[Unit tests and test doubles](Level-02-Object-Design-and-Testing/Phase-04-Lesson-01-Unit-tests-and-test-doubles.md) · [Project 2 Pricing library](Level-02-Object-Design-and-Testing/Phase-04-Lesson-02-Project-2-Pricing-library.md)

## [Level 03 · Runtime and Concurrency](Level-03-Runtime-and-Concurrency/00-Level-Guide.md) · 40 h

Explain resource ownership, coordinate asynchronous work and diagnose failure under pressure.

### Phase 01 · Runtime and tasks

[Managed memory and resource ownership](Level-03-Runtime-and-Concurrency/Phase-01-Lesson-01-Managed-memory-and-resource-ownership.md) · [Async await and continuations](Level-03-Runtime-and-Concurrency/Phase-01-Lesson-02-Async-await-and-continuations.md)

### Phase 02 · Coordination and races

[Cancellation deadlines and fan out](Level-03-Runtime-and-Concurrency/Phase-02-Lesson-01-Cancellation-deadlines-and-fan-out.md) · [Races locks and bounded parallelism](Level-03-Runtime-and-Concurrency/Phase-02-Lesson-02-Races-locks-and-bounded-parallelism.md)

### Phase 03 · Service lifetimes and queues

[Dependency injection and lifetimes](Level-03-Runtime-and-Concurrency/Phase-03-Lesson-01-Dependency-injection-and-lifetimes.md) · [Worker queues and backpressure](Level-03-Runtime-and-Concurrency/Phase-03-Lesson-02-Worker-queues-and-backpressure.md)

### Phase 04 · Diagnosis and import

[Diagnostics CPU and retained memory](Level-03-Runtime-and-Concurrency/Phase-04-Lesson-01-Diagnostics-CPU-and-retained-memory.md) · [Project 3 Bounded import worker](Level-03-Runtime-and-Concurrency/Phase-04-Lesson-02-Project-3-Bounded-import-worker.md)

## [Level 04 · Web APIs and Data](Level-04-Web-APIs-and-Data/00-Level-Guide.md) · 53 h

Trace an authenticated request through SQL, inspect queries and protect a write from concurrent retries.

### Phase 01 · HTTP request pipeline

[HTTP routing and middleware](Level-04-Web-APIs-and-Data/Phase-01-Lesson-01-HTTP-routing-and-middleware.md) · [Contracts validation and OpenAPI](Level-04-Web-APIs-and-Data/Phase-01-Lesson-02-Contracts-validation-and-OpenAPI.md)

### Phase 02 · Identity and relational data

[Identity policies and resource access](Level-04-Web-APIs-and-Data/Phase-02-Lesson-01-Identity-policies-and-resource-access.md) · [Relational modelling and joins](Level-04-Web-APIs-and-Data/Phase-02-Lesson-02-Relational-modelling-and-joins.md)

### Phase 03 · Persistence and performance

[EF Core mapping and migrations](Level-04-Web-APIs-and-Data/Phase-03-Lesson-01-EF-Core-mapping-and-migrations.md) · [Query plans indexes and pagination](Level-04-Web-APIs-and-Data/Phase-03-Lesson-02-Query-plans-indexes-and-pagination.md)

### Phase 04 · Consistency and API delivery

[Transactions and optimistic concurrency](Level-04-Web-APIs-and-Data/Phase-04-Lesson-01-Transactions-and-optimistic-concurrency.md) · [Project 4 Tenant order API](Level-04-Web-APIs-and-Data/Phase-04-Lesson-02-Project-4-Tenant-order-API.md)

## [Level 05 · Enterprise Architecture](Level-05-Enterprise-Architecture/00-Level-Guide.md) · 57 h

Defend service boundaries, reason about partial failure and recover asynchronous work without duplicate effects.

### Phase 01 · Boundaries and domain design

[SOLID and modular boundaries](Level-05-Enterprise-Architecture/Phase-01-Lesson-01-SOLID-and-modular-boundaries.md) · [Domain models aggregates and CQRS](Level-05-Enterprise-Architecture/Phase-01-Lesson-02-Domain-models-aggregates-and-CQRS.md)

### Phase 02 · Resilience and caching

[HTTP clients timeouts and retries](Level-05-Enterprise-Architecture/Phase-02-Lesson-01-HTTP-clients-timeouts-and-retries.md) · [Caching and overload control](Level-05-Enterprise-Architecture/Phase-02-Lesson-02-Caching-and-overload-control.md)

### Phase 03 · Distributed consistency

[Durable messages outbox and deduplication](Level-05-Enterprise-Architecture/Phase-03-Lesson-01-Durable-messages-outbox-and-deduplication.md) · [Sagas and compensation](Level-05-Enterprise-Architecture/Phase-03-Lesson-02-Sagas-and-compensation.md)

### Phase 04 · Telemetry and fulfilment

[Observability and incident diagnosis](Level-05-Enterprise-Architecture/Phase-04-Lesson-01-Observability-and-incident-diagnosis.md) · [Project 5 Reliable fulfilment](Level-05-Enterprise-Architecture/Phase-04-Lesson-02-Project-5-Reliable-fulfilment.md)

## [Level 06 · Delivery and Interviews](Level-06-Delivery-and-Interviews/00-Level-Guide.md) · 75 h

Deliver a measurable system, rehearse failure and communicate coding, operations and design decisions under interview conditions.

### Phase 01 · Configuration and hosting

[Configuration and secret handling](Level-06-Delivery-and-Interviews/Phase-01-Lesson-01-Configuration-and-secret-handling.md) · [Containers publishing and health probes](Level-06-Delivery-and-Interviews/Phase-01-Lesson-02-Containers-publishing-and-health-probes.md)

### Phase 02 · Delivery and capacity

[CI delivery and safe migrations](Level-06-Delivery-and-Interviews/Phase-02-Lesson-01-CI-delivery-and-safe-migrations.md) · [Capacity planning and reliability objectives](Level-06-Delivery-and-Interviews/Phase-02-Lesson-02-Capacity-planning-and-reliability-objectives.md)

### Phase 03 · Coding and incident rounds

[Coding round algorithms and tradeoffs](Level-06-Delivery-and-Interviews/Phase-03-Lesson-01-Coding-round-algorithms-and-tradeoffs.md) · [Production incident interview](Level-06-Delivery-and-Interviews/Phase-03-Lesson-02-Production-incident-interview.md)

### Phase 04 · System design and capstone

[System design and experience interview](Level-06-Delivery-and-Interviews/Phase-04-Lesson-01-System-design-and-experience-interview.md) · [Project 6 Dispatch capstone](Level-06-Delivery-and-Interviews/Phase-04-Lesson-02-Project-6-Dispatch-capstone.md)
