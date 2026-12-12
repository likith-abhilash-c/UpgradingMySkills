[Master Index](../00-Start-Here.md) · [First lesson](Phase-01-Lesson-01-Encapsulation-and-invariants.md) · [Project](Phase-04-Lesson-02-Project-2-Pricing-library.md)

# Level 02 · Object Design and Testing

Express business rules through small contracts, choose data structures, predict query execution and prove pricing behavior.

**Prerequisite** — [Project 1 Order quote CLI](../Level-01-CSharp-Fundamentals/Phase-04-Lesson-02-Project-1-Order-quote-CLI.md)

**Plan** — Developing · 29 hours including 8 project hours · 0/8 lessons · 0/8 assignments · 0/1 projects

### Phase 01 · Objects and polymorphism

- [ ] ⬜ Not Started [09 · Encapsulation and invariants](Phase-01-Lesson-01-Encapsulation-and-invariants.md) · 3 h
- [ ] ⬜ Not Started [10 · Interfaces inheritance and dispatch](Phase-01-Lesson-02-Interfaces-inheritance-and-dispatch.md) · 3 h

**Practice checkpoint** — Implement PerItem charging 2 per unit. Run both implementations against the same positive-input contract and explain why a caller should never need a type check.

### Phase 02 · Equality and collections

- [ ] ⬜ Not Started [11 · Records immutability and keys](Phase-02-Lesson-01-Records-immutability-and-keys.md) · 3 h
- [ ] ⬜ Not Started [12 · Generics collections and complexity](Phase-02-Lesson-02-Generics-collections-and-complexity.md) · 3 h

**Practice checkpoint** — Return the earliest repeated SKU and its second index. Test empty, unique and mixed-case data. Extend to a frequency table with TryGetValue. Explain the memory bound for an unbounded stream.

### Phase 03 · Functional CSharp

- [ ] ⬜ Not Started [13 · Delegates lambdas and events](Phase-03-Lesson-01-Delegates-lambdas-and-events.md) · 3 h
- [ ] ⬜ Not Started [14 · LINQ execution and grouping](Phase-03-Lesson-02-LINQ-execution-and-grouping.md) · 3 h

**Practice checkpoint** — Group lines by SKU, sum quantities and sort by total descending with SKU as a tie-breaker. Check A2, B1, A3 yields A5 then B1. Instrument a predicate to count executions.

### Phase 04 · Testing and pricing

- [ ] ⬜ Not Started [15 · Unit tests and test doubles](Phase-04-Lesson-01-Unit-tests-and-test-doubles.md) · 3 h
- [ ] ⬜ Not Started [16 · Project 2 Pricing library](Phase-04-Lesson-02-Project-2-Pricing-library.md) · 8 h

**Practice checkpoint** — Deliver a class library, CLI adapter and xUnit suite. Require regular 25, member 22.50, a zero basket and rejection of an excessive discount. Add a third policy without modifying Net. Include a policy comparison table.

## Interview readiness assessment

Replace a pricing policy live, explain the hash equality contract and break then restore a boundary test.

- [ ] Explain the decision in 30 seconds using your own words.
- [ ] Trace the mechanism in two minutes and predict a changed input.
- [ ] Defend a trade-off for five minutes using test evidence.
- [ ] Demonstrate the project and reproduce one failure safely.

Score one point per demonstrated skill. At 0–1 revisit the examples, at 2–3 repeat the missing drills, at 4 schedule a delayed mock. Unassessed until attempted.
