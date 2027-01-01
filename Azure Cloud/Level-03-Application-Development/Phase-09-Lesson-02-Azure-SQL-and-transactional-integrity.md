[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-09-Lesson-01-Blob-Storage-and-object-lifecycles.md) · [Next lesson →](Phase-10-Lesson-01-Cosmos-DB-partitioning-and-consistency.md)

# 18 · Azure SQL and transactional integrity

Level 03 · Phase 09 · Durable storage  
⬜ Not started · 4 hours including practice · Intermediate · Interview priority **Essential**

**Before starting** — [Blob Storage and object lifecycles](Phase-09-Lesson-01-Blob-Storage-and-object-lifecycles.md)

## Engineering problem

Two buyers try to reserve the last unit. Why can a read followed by an update oversell?

**Learning objective** — Compare purchasing and compute options with demand patterns. Demonstrate your answer with the exercise below.

## How it works

Azure SQL Database manages the database engine and underlying service operations. A transaction groups changes into a commit or rollback. A primary key enforces identity. A conditional update lets the engine arbitrate a race at the write instead of trusting an earlier application read.

```mermaid
flowchart TD
    0["Begin transaction"]
    0 --> 1["conditional decrement"]
    1 --> 2["verify row count"]
    2 --> 3["insert order"]
    3 --> 4["commit"]
```

**Trace in words** — Begin transaction → conditional decrement → verify row count → insert order → commit

## Decision and trade-offs

An index can reduce rows examined but adds write maintenance. A unique request key blocks duplicate inserts. Database atomicity does not include a call to a payment provider. Keep external waits outside the transaction.



## Practical assignment

Run the script in an isolated SQL practice database. Execute the transaction body a second time with a new request key. Check stock and order count. Then restore one unit and try an existing key with error handling enabled.

```sql
CREATE TABLE LabStock(sku int PRIMARY KEY, qty int CHECK(qty>=0) NOT NULL);
CREATE TABLE LabOrders(requestId varchar(40) PRIMARY KEY, sku int NOT NULL);
INSERT LabStock VALUES(1,1);
-- Repeat from here with a different request ID
SET XACT_ABORT ON;
BEGIN TRY
  BEGIN TRANSACTION;
  UPDATE LabStock SET qty=qty-1 WHERE sku=1 AND qty>0;
  IF @@ROWCOUNT<>1 THROW 50001, 'Unavailable', 1;
  INSERT LabOrders VALUES('r1',1);
  COMMIT;
END TRY
BEGIN CATCH
  IF XACT_STATE()<>0 ROLLBACK;
  THROW;
END CATCH;
SELECT * FROM LabStock;
```

<details>
<summary>Check your result and explain any difference</summary>

Only one order from the first two attempts succeeds. A duplicate insert must roll back its decrement. Inspect the actual execution plan for the stock key and use parameterized commands in application code.

</details>

## Interview practice

### 30 seconds · How do you stop overselling?

I condition the decrement on available stock, verify one affected row and commit it with a uniquely keyed order. If the response disappears, I look up that key before trying again.

### Two minutes · What if the connection drops during commit?

The outcome may be unknown. Reconnect and look up the original request key before retrying. Check blocking and deadlocks independently of service CPU. Never create a new business key for an ambiguous retry.

**Expand the answer.** An index can reduce rows examined but adds write maintenance. Connect that distinction to the first observation you would collect in this scenario.

### Five minutes · Architecture walkthrough

Start with the business problem, draw the flow from memory and defend the decision. Use this technical outline after your first attempt.

- **First minute** — I condition the decrement on available stock, verify one affected row and commit it with a uniquely keyed order.
- **Minutes 2–3** — Walk from **Begin transaction** to **commit**. Pause at **verify row count** and describe the effect of its failure or omission.
- **Minute 4** — Only one order from the first two attempts succeeds.
- **Minute 5** — Never create a new business key for an ambiguous retry. State what evidence could change the choice.

## Microsoft Learn study sequence

### 🔴 Mandatory reading

[What is Azure SQL Database?](https://learn.microsoft.com/en-us/azure/azure-sql/database/sql-database-paas-overview?view=azuresql) · 15 min for selected material

Focus on **Purchasing models**. Interview goal — Compare purchasing and compute options with demand patterns.

### 🟡 Recommended reading

[BEGIN TRANSACTION (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/begin-transaction-transact-sql?view=sql-server-ver17) · 12 min for selected material

Focus on **Syntax**. Interview goal — Trace transaction boundaries and rollback behavior.

### 🟢 Advanced and optional reading

[Retry pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · 20 min for selected material

Focus on **Context and problem**. Interview goal — Set retry limits that fit the caller deadline.

## Revision and evidence

**Recall without notes** — How do you stop overselling? Then answer the follow-up above. Compare with the sample answers only after speaking.

- [ ] Explain the diagram and one trade-off in my own words.
- [ ] Complete the assignment and compare observed and expected results.
- [ ] Answer the scenario and identify a limitation.
- [ ] Save evidence and mark any points for revision.

**Personal notes** — Record your result, what surprised you and the next question to investigate. Label workplace, lab and proposed designs separately.

[Master index](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [← Previous lesson](Phase-09-Lesson-01-Blob-Storage-and-object-lifecycles.md) · [Next lesson →](Phase-10-Lesson-01-Cosmos-DB-partitioning-and-consistency.md)
