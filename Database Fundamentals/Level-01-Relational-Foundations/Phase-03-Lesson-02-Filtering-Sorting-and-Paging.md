# 01.03.02 · Filtering Sorting and Paging

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-03-Lesson-01-CRUD-and-Safe-Changes.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-03-Lesson-03-Project-01-Sales-Register.md)

**⬜ Not Started** · 1 h · Beginner · Interview priority **High**

**Prerequisite** — CRUD and Safe Changes  
**Phase** — Writing and reading SQL

## The question to answer

**Why can two pages show the same order?**

SQL results have no guaranteed order without ORDER BY. A stable tie breaker makes the order total for a fixed dataset.

## Learning objectives

- Explain how to resolve ties deterministically.
- Demonstrate the result below and defend your answer to “Can keyset pagination miss a row?”

## How it works

FROM supplies rows, WHERE filters, SELECT projects columns and ORDER BY sorts the result logically. A physical plan may rearrange equivalent work. Offset pagination counts earlier rows again. A cursor can resume after the last ordered key.

## Guided lab

### Starting data

Use a fresh, private practice database for this exercise. Run this once if the tables are absent. For repeat practice use a fresh copy. Shared-session experiments need both connections pointing to the **same committed tables**. One row represents one order in a single currency.

```sql
CREATE TABLE customers_lab(id int PRIMARY KEY);
CREATE TABLE orders_lab(
 id int PRIMARY KEY,
 customer_id int NOT NULL REFERENCES customers_lab(id),
 amount decimal(12,2) NOT NULL CHECK(amount>=0),
 state varchar(12) NOT NULL,
 placed date NOT NULL
);
INSERT INTO customers_lab(id) VALUES (1),(2),(3);
INSERT INTO orders_lab(id,customer_id,amount,state,placed) VALUES
 (1,1,40,'paid','20260101'),
 (2,1,40,'pending','20260102'),
 (3,2,80,'paid','20260103'),
 (4,2,20,'cancelled','20260104');
```

Predict the outcome before execution.

```sql
SELECT id,amount FROM orders_lab WHERE amount>=40 ORDER BY amount DESC,id ASC;
```

### Check your prediction

Expect IDs 3, 1, 2. For the next page after (40,1) use amount<40 OR (amount=40 AND id>1) within the original filter. Only 2 follows.

### Failure modes and trade-offs

TOP without ORDER BY can select arbitrary rows. PostgreSQL uses LIMIT. SQL Server also supports OFFSET and FETCH with ordering. A changing sort key can still move a row.

## Interview practice

### 30 seconds · Why can two pages show the same order?

SQL results have no guaranteed order without ORDER BY. A stable tie breaker makes the order total for a fixed dataset.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Can keyset pagination miss a row?**

Yes. A mutable sort key can move an unseen row behind the cursor. Use an immutable ordering key or a consistent snapshot when exporting a fixed population.

### Five minutes · Design review

**Scenario** — Produce a reproducible sales register with safe edits and deterministic output.

**Sample design answer** — My report contracts specify order date, inclusive start, exclusive end and currency. To investigate a mismatch I would first compare included IDs, then amounts. A second report based on settlement date could disagree legitimately.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. TOP without ORDER BY can select arbitrary rows. |
| 3–4 min | Compare a second approach using what you learned about ordering and offsets. |
| 4–5 min | Say how you would predict the selected subset and identify one result that would change your decision. |

## Independent assignment

Return the top two orders in each dialect. Insert an equal amount and explain which ID wins.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

PostgreSQL appends `LIMIT 2` after ORDER BY. SQL Server starts with `SELECT TOP (2) id,amount`. Both choose 3 and 1 on the original seed. A new ID 5 worth 40 still follows 1 and 2.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 7.5. Sorting Rows (ORDER BY)](https://www.postgresql.org/docs/current/queries-order.html) · 8 min

Focus on **multiple sort expressions**. For interviews, be ready to resolve ties deterministically.

### 🟡 Recommended Reading

[PostgreSQL 19: 7.6. LIMIT and OFFSET](https://www.postgresql.org/docs/current/queries-limit.html) · 12 min

Focus on **ordering and offsets**. For interviews, be ready to explain unstable pages.

### 🟢 Advanced and Optional Reading

[TOP (Transact-SQL) - SQL Server](https://learn.microsoft.com/en-us/sql/t-sql/queries/top-transact-sql) · 18 min

Focus on **ORDER BY and ties**. For interviews, be ready to predict the selected subset.

## Revision and progress

**Recall cue** — Can keyset pagination miss a row?  
**Key point** — Yes.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-03-Lesson-01-CRUD-and-Safe-Changes.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-03-Lesson-03-Project-01-Sales-Register.md)
