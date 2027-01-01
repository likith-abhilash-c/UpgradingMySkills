# 04.03.02 · Parameterized queries and pagination

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-01-Schema-keys-joins-and-constraints.md) · [Next Lesson](Phase-03-Lesson-03-Transactions-concurrency-and-query-plans.md)

**⬜ Not Started** · Intermediate to advanced · 5 h including practice · High interview priority

**Prerequisite** — [Schema keys joins and constraints](Phase-03-Lesson-01-Schema-keys-joins-and-constraints.md)

## The problem

A large queue must load in predictable pages.

**Your goal** — Explain the behavior below, predict the example before running it and demonstrate a solution in **Ticket service**.

## How it works

A database pool reuses connections.

Values travel separately from SQL text in parameterized queries. Parameters represent data, so dynamic identifiers require a fixed allowlist. Keyset pagination seeks beyond a stable ordered cursor. OFFSET can scan discarded rows and shift under inserts. Composite sort orders need a unique tie-breaker.

## Worked example

Use a scratch Node.js .mjs file. Install any imported third-party package in the exercise project.

```js
import pg from 'pg';
const pool=new pg.Pool({connectionString:process.env.DATABASE_URL});
try {
 const result=await pool.query(
  'SELECT id,title FROM ticket WHERE id > $1 ORDER BY id LIMIT $2',[0,20]);
 console.log(result.rows);
} finally { await pool.end(); }
```

### Predict, then check

Install pg, configure a disposable database URL outside source control and run as .mjs. The first page contains up to 20 rows. Pass the last id for the next page. A long-running API closes the pool at shutdown instead of after each request.

## Troubleshooting drill

An unstable ORDER BY produces duplicate or missing rows. Capture cursor and ordering. Validate limit bounds and cursor type before calling the database. Avoid logging credentials.

## Practical assignment · Ticket service

Implement GET /tickets?after=0&limit=20. Fetch limit plus one to detect another page. Insert between reads and verify already returned IDs do not repeat. Add a parameterized INSERT RETURNING id for POST.

## Interview rehearsal

**What does a cursor fail to guarantee?**

**30 seconds** — It preserves a traversal position. It does not freeze changing data. Exports requiring a consistent snapshot need a separate consistency design.

**Two-minute answer outline** — I order by a stable key and use the last returned key as an exclusive lower bound. Parameters keep values separate from the SQL statement and a maximum page size bounds work.

Use the worked example to demonstrate that explanation. Predict the result before revealing it.

**Five-minute architecture outline** — I would add tenant scope to the predicate and index, examine plans on realistic distributions and document how concurrent inserts affect traversal. A compliance export might require a separate snapshot.

**Interviewer follow-up** — What would the cursor contain for a nonunique timestamp sort?

## Reading path

- **🔴 Mandatory reading** · [node-postgres queries](https://node-postgres.com/features/queries) · 15 min
  - Focus on parameters. For interviews, be ready to separate SQL from data.

- **🟡 Recommended reading** · [Querying a Table](https://www.postgresql.org/docs/current/tutorial-select.html) · 12 min
  - Focus on selection and ordering. For interviews, be ready to return stable rows.

- **🟢 Advanced and optional reading** · [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) · 20 min
  - Focus on scan types. For interviews, be ready to read a plan.

## Quick revision and self-check

> A database pool reuses connections. It preserves a traversal position. It does not freeze changing data. Exports requiring a consistent snapshot need a separate consistency design.

- [ ] Explain the mechanism without reading the example.
- [ ] Predict the outcome and account for any difference you observe.
- [ ] Complete the assignment and retain evidence of both success and failure.
- [ ] Answer the interview question in your own words and handle the follow-up.

**Revision note** — Record the first assumption you had to change and the evidence that changed it.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](Phase-03-Lesson-01-Schema-keys-joins-and-constraints.md) · [Next Lesson](Phase-03-Lesson-03-Transactions-concurrency-and-query-plans.md)
