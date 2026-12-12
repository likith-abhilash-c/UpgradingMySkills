# 49 · Contract tests and performance budgets

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-01-Lesson-03-Transactional-ingestion-and-replay.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-02-Lesson-02-Pipeline-integration-and-staged-deployment.md)

**Level 06 · Phase 02 · Verification and delivery**  
⬜ Not Started · 120 minutes · Advanced · Interview importance **Very high**

**Prerequisites** — Complete [48 · Transactional ingestion and replay](Phase-01-Lesson-03-Transactional-ingestion-and-replay.md).

## Learning objective

Be ready to answer **Would a passing p95 prove production readiness?** Demonstrate your reasoning in the context of *Release Ledger, a service for tracing tested artifacts*.

## How it works

Unit tests isolate validation. Integration tests verify SQL constraints and rollback. Contract tests pin externally meaningful responses. Performance tests need a declared data set and percentile definition. Measure reads and writes separately to avoid hiding contention behind averages.

```text
fixture → known request sequence → assertions → timing distribution → report
```

### Benchmark and rollback check

Save as bench.py in a new lab directory alongside ledger.py and schema.sql. Run once with a fresh ledger.db. The simple fixture treats source and digest strings as synthetic identifiers. The benchmark measures local warm reads and excludes HTTP and authentication.

```python
from pathlib import Path
import sqlite3, time
from ledger import record
db = sqlite3.connect("ledger.db")
db.executescript(Path("schema.sql").read_text())
for n in range(1000):
    record(db, str(n), 7, f"{n:040x}", f"{n:064x}", "pass")
try:
    record(db, "bad", 7, "z"*40, "z"*64, "unknown")
except sqlite3.IntegrityError:
    assert db.execute("SELECT count(*) FROM artifact WHERE digest=?", ("z"*64,)).fetchone()[0] == 0
else:
    raise AssertionError("Unexpected result accepted")
times = []
for n in range(220):
    start = time.perf_counter()
    rows = db.execute("SELECT result FROM observation WHERE repo=? AND sha=?", (7, f"{n:040x}")).fetchall()
    elapsed = (time.perf_counter() - start) * 1000
    assert rows == [("pass",)]
    if n >= 20:
        times.append(elapsed)
print("p95 milliseconds", sorted(times)[189])
db.close()
```

## Worked example

```python
# test_ledger.py
import sqlite3, unittest
from pathlib import Path
from ledger import record

class LedgerTests(unittest.TestCase):
    def test_replay(self):
        db = sqlite3.connect(":memory:")
        self.addCleanup(db.close)
        db.executescript(Path("schema.sql").read_text())
        args = ("d1", 7, "a"*40, "b"*64, "pass")
        self.assertEqual(record(db, *args), "recorded")
        self.assertEqual(record(db, *args), "duplicate")
        self.assertEqual(record(db, *args[:-1], "fail"), "conflict")
        self.assertEqual(db.execute("SELECT count(*) FROM observation").fetchone()[0], 1)
```

### Hands-on assignment

Run python -m unittest -v. Add an invalid result with a new digest and assert the new artifact rolled back. Load 1000 synthetic records into a file database. Time 200 parameterized lookups via time.perf_counter, sort milliseconds and take element 189 for nearest-rank p95. Record warmup policy.

### Troubleshooting

An in-memory test omits filesystem costs. A successful query returning no rows may look fast. Assert expected cardinality for each measured lookup and distinguish warm-cache from cold-start results.

## Interview practice

**30 seconds · Would a passing p95 prove production readiness?**

It demonstrates a result for the measured workload only. I would add concurrent writers, realistic disk latency, authorization, network cost and tail behavior during retries before setting a production objective.

**Two minutes · Your 190th sorted lookup is 80 ms and the slowest is 900 ms. Did you pass?**

Try the question before expanding the answer.

<details>
<summary>Worked answer and reasoning</summary>

For 200 measurements nearest-rank p95 is the 190th, so the stated p95 target passes. Report the 900 ms tail separately and investigate pauses. A percentile target does not constrain the worst case.

</details>

**Five minutes · Design follow-up**

Demonstrate a recovery rehearsal in which the latest build is unusable. Distinguish the code rollback from data recovery and verification.

Draw the flow above in the context of *Release Ledger, a service for tracing tested artifacts*. Spend one minute on assumptions, two on the mechanism and one on the failure case. Finish with a verification step and a limitation. Use the [project acceptance criteria](00-Level-Guide.md) to anchor your answer.

## Official reading

- **🔴 Mandatory reading** · [unittest — Unit testing framework — Python 3.15.3 documentation](https://docs.python.org/3/library/unittest.html) · 10 min
  - Focus on Basic example and Command-Line Interface. Use the documented behavior to answer “Would a passing p95 prove production readiness?”
- **🟡 Recommended reading** · [time — Time access and conversions — Python 3.15.3 documentation](https://docs.python.org/3/library/time.html) · 8 min
  - Focus on perf_counter. Identify the assumption in this case that the reference helps test — Your 190th sorted lookup is 80 ms and the slowest is 900 ms. Did you pass?
- **🟢 Advanced and optional reading** · [EXPLAIN QUERY PLAN](https://sqlite.org/eqp.html) · 12 min
  - Focus on table and index scans. Find one limit or prerequisite relevant to Contract tests and performance budgets and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [Continuous integration](https://docs.github.com/en/actions/get-started/continuous-integration) · 12 min
  - Focus on About continuous integration and About continuous integration using GitHub Actions. Find one limit or prerequisite relevant to Contract tests and performance budgets and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [Workflow artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts) · 12 min
  - Focus on About workflow artifacts and Artifacts versus dependency caching. Find one limit or prerequisite relevant to Contract tests and performance budgets and explain how it changes the lab.
- **🟢 Advanced and optional reading** · [Prompt engineering for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering) · 12 min
  - Focus on Start general, then get specific and Give examples. Find one limit or prerequisite relevant to Contract tests and performance budgets and explain how it changes the lab.

## Revision and progress

- [ ] Explain the mechanism from memory and answer the opening question.
- [ ] Complete the lab and retain the observed result or label the simulation.
- [ ] Solve the follow-up before comparing with the worked answer.
- [ ] Lesson complete after the agreed chat confirmation.

**Revision cue** — It demonstrates a result for the measured workload only.

**Personal notes** — Record what you expected, what you observed and which evidence changed your understanding. Keep credentials and employer data out of these notes.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-01-Lesson-03-Transactional-ingestion-and-replay.md) · [Next Lesson](../Level-06-Capstone-and-Interview-Preparation/Phase-02-Lesson-02-Pipeline-integration-and-staged-deployment.md)
