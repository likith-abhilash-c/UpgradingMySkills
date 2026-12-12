[Master Index](../00-Start-Here.md) · [First lesson](Phase-01-Lesson-01-From-source-to-a-running-program.md) · [Project](Phase-04-Lesson-02-Project-1-Order-quote-CLI.md)

# Level 01 · CSharp Fundamentals

Trace source to execution, reason about copied values and reject invalid input before saving a quote.

**Prerequisite** — No programming background required. Have the .NET 11 SDK and a writable lab directory.

**Plan** — Beginner · 19 hours including 5 project hours · 0/8 lessons · 0/8 assignments · 0/1 projects

### Phase 01 · Build and execution

- [ ] 🟡 In Progress [01 · From source to a running program](Phase-01-Lesson-01-From-source-to-a-running-program.md) · 2 h
- [ ] ⬜ Not Started [02 · Values references and equality](Phase-01-Lesson-02-Values-references-and-equality.md) · 2 h

**Practice checkpoint** — Repeat with two int variables and then with b = (int[])a.Clone() before incrementing. Predict 4 for the original in both variants and explain the nested-array exception.

### Phase 02 · Types and control flow

- [ ] ⬜ Not Started [03 · Money conversions and strings](Phase-02-Lesson-01-Money-conversions-and-strings.md) · 2 h
- [ ] ⬜ Not Started [04 · Decisions loops and arrays](Phase-02-Lesson-02-Decisions-loops-and-arrays.md) · 2 h

**Practice checkpoint** — Implement a switch with arms for negative, zero and positive quantities. Report two accepted and two rejected rows. Test an empty array and use checked arithmetic for overflow.

### Phase 03 · Method contracts

- [ ] ⬜ Not Started [05 · Methods and parameter passing](Phase-03-Lesson-01-Methods-and-parameter-passing.md) · 2 h
- [ ] ⬜ Not Started [06 · Nullability and failure contracts](Phase-03-Lesson-02-Nullability-and-failure-contracts.md) · 2 h

**Practice checkpoint** — Write a label formatter that rejects null or whitespace but trims a valid name. Compare a guard with name!.Length on null and locate the failure in the stack trace.

### Phase 04 · Persistence and CLI

- [ ] ⬜ Not Started [07 · Files disposal and JSON](Phase-04-Lesson-01-Files-disposal-and-JSON.md) · 2 h
- [ ] ⬜ Not Started [08 · Project 1 Order quote CLI](Phase-04-Lesson-02-Project-1-Order-quote-CLI.md) · 5 h

**Practice checkpoint** — Deliver a console project with a README, sample inputs and a JSON receipt in a new test directory. Prove 1 and 100 pass, 0 and 101 fail, bad input leaves no receipt and the same valid input produces identical totals.

## Interview readiness assessment

Explain stale output after a build, predict integer division and demonstrate a rejected quote without a partial receipt.

- [ ] Explain the decision in 30 seconds using your own words.
- [ ] Trace the mechanism in two minutes and predict a changed input.
- [ ] Defend a trade-off for five minutes using test evidence.
- [ ] Demonstrate the project and reproduce one failure safely.

Score one point per demonstrated skill. At 0–1 revisit the examples, at 2–3 repeat the missing drills, at 4 schedule a delayed mock. Unassessed until attempted.
