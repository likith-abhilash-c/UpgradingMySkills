# 03.01.03 · Recursive Queries and Hierarchies

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-01-Lesson-02-Window-Frames-and-LAG.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-02-Lesson-01-ACID-Transactions-and-Savepoints.md)

**⬜ Not Started** · 2 h · Intermediate to advanced · Interview priority **High**

**Prerequisite** — Window Frames and LAG  
**Phase** — Analytical SQL

## The question to answer

**How do you traverse a category tree of unknown depth?**

A recursive CTE combines an anchor with repeated expansions of the previous frontier. The frontier is the set reached in the latest iteration.

## Learning objectives

- Explain how to distinguish evaluation from naming.
- Demonstrate the result below and defend your answer to “Why does a diamond graph visit one node twice?”

## How it works

Start at the root. Join children to current IDs and emit their depth plus one. Stop when an iteration has no children. Track visited IDs per path for graphs with cycles. A depth ceiling only bounds work.

## Guided lab

Predict the outcome before execution.

```sql
-- PostgreSQL
WITH RECURSIVE edges(parent,child) AS (VALUES(1,2),(1,3),(2,4)), tree(id,depth) AS (SELECT 1,0 UNION ALL SELECT e.child,t.depth+1 FROM tree t JOIN edges e ON e.parent=t.id WHERE t.depth<5) SELECT * FROM tree ORDER BY depth,id;
```

### Check your prediction

Expect (1,0),(2,1),(3,1),(4,2). Add edge (4,1) with the guard in place and see the root again.

### Failure modes and trade-offs

UNION removes duplicate whole rows. Changing depth makes a repeated ID distinct. SQL Server omits RECURSIVE and supports MAXRECURSION on the outer statement.

## Interview practice

### 30 seconds · How do you traverse a category tree of unknown depth?

A recursive CTE combines an anchor with repeated expansions of the previous frontier. The frontier is the set reached in the latest iteration.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Why does a diamond graph visit one node twice?**

Two different paths reach the same endpoint. Path-local cycle checks preserve both. For unique reachability deduplicate on node identity.

### Five minutes · Design review

**Scenario** — Produce ranked order histories and prove the behavior of ties.

**Sample design answer** — I would ask whether ties are valuable business information. For a leaderboard I would preserve shared positions, while a resume cursor needs a unique order. I would test both on equal amounts and on an account with no purchases.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. UNION removes duplicate whole rows. |
| 3–4 min | Compare a second approach using what you learned about ALL and duplicate removal. |
| 4–5 min | Say how you would explain alias visibility and identify one result that would change your decision. |

## Independent assignment

Design a visited-path check and distinguish counting paths from counting unique descendants.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

In PostgreSQL carry ARRAY[1] as the initial path, append the new child with array_append(path,e.child), and recurse only where NOT (e.child=ANY(path)). That prevents revisiting an ancestor on one path while retaining separate paths to the same descendant.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 7.8. WITH Queries (Common Table Expressions)](https://www.postgresql.org/docs/current/queries-with.html) · 8 min

Focus on **recursion and materialization**. For interviews, be ready to distinguish evaluation from naming.

### 🟡 Recommended Reading

[PostgreSQL 19: 7.4. Combining Queries (UNION, INTERSECT, EXCEPT)](https://www.postgresql.org/docs/current/queries-union.html) · 12 min

Focus on **ALL and duplicate removal**. For interviews, be ready to predict set multiplicity.

### 🟢 Advanced and Optional Reading

[SELECT (Transact-SQL) - SQL Server](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql) · 18 min

Focus on **logical processing order**. For interviews, be ready to explain alias visibility.

## Revision and progress

**Recall cue** — Why does a diamond graph visit one node twice?  
**Key point** — Two different paths reach the same endpoint.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-01-Lesson-02-Window-Frames-and-LAG.md) · [Next Lesson](../Level-03-Advanced-SQL-and-Transactions/Phase-02-Lesson-01-ACID-Transactions-and-Savepoints.md)
