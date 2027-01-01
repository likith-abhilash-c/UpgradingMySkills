# 01.02.02 · Keys Constraints and Relationships

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-02-Lesson-01-Rows-Types-and-Precision.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-02-Lesson-03-NULL-and-Three-Valued-Logic.md)

**⬜ Not Started** · 1 h · Beginner · Interview priority **High**

**Prerequisite** — Rows Types and Precision  
**Phase** — Tables and integrity

## The question to answer

**Can an order reference a customer that does not exist?**

A primary key identifies one row. A foreign key requires a matching referenced key for a non-null value. A unique business key can coexist with a generated ID.

## Learning objectives

- Explain how to choose a constraint for each invariant.
- Demonstrate the result below and defend your answer to “Can I delete the parent first?”

## How it works

A customer can have many orders because customer_id may repeat on the referencing side. A composite key can identify a line by order and position. Each write pays the cost of validating applicable constraints.

## Guided lab

Predict the outcome before execution.

```sql
CREATE TABLE buyer(id int PRIMARY KEY);
CREATE TABLE purchase(id int PRIMARY KEY, buyer_id int NOT NULL REFERENCES buyer(id), amount decimal(9,2) NOT NULL CHECK(amount>=0));
INSERT INTO buyer VALUES(1);
INSERT INTO purchase VALUES(10,1,20);
```

### Check your prediction

Try a second purchase with ID 11 and buyer 2. Expect rejection. Change buyer to 1 and confirm two rows. Run invalid statements separately.

### Failure modes and trade-offs

CHECK alone can admit UNKNOWN. Pair it with NOT NULL when absence is forbidden. A foreign key need not automatically index the referencing column.

## Interview practice

### 30 seconds · Can an order reference a customer that does not exist?

A primary key identifies one row. A foreign key requires a matching referenced key for a non-null value.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Can I delete the parent first?**

An immediate restrictive reference rejects the delete while children exist. Cascading deletion can be appropriate for owned details, but customer deletion should preserve legally required sales records.

### Five minutes · Design review

**Scenario** — Model customers and orders including a rejected orphan and a missing value.

**Sample design answer** — I would accept an order only for an existing buyer and record price in an exact type. A missing price and a zero price need different treatment. My negative tests would use an orphan buyer and an omitted price, then check that neither left a partial order.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. CHECK alone can admit UNKNOWN. |
| 3–4 min | Compare a second approach using what you learned about foreign keys and referential integrity. |
| 4–5 min | Say how you would translate a record into columns and identify one result that would change your decision. |

## Independent assignment

Add a purchase_line table with a composite key. Demonstrate duplicate line rejection and two different lines per purchase.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

A minimal solution is `CREATE TABLE purchase_line(purchase_id int REFERENCES purchase(id), pos int, PRIMARY KEY(purchase_id,pos));` Pair (10,1) can appear once, (10,2) is independent and (999,1) needs parent 999.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 5.5. Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) · 8 min

Focus on **check, unique, primary and foreign keys**. For interviews, be ready to choose a constraint for each invariant.

### 🟡 Recommended Reading

[Primary and foreign key constraints - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/tables/primary-and-foreign-key-constraints) · 12 min

Focus on **foreign keys and referential integrity**. For interviews, be ready to predict orphan rejection.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 2.3. Creating a New Table](https://www.postgresql.org/docs/current/tutorial-table.html) · 18 min

Focus on **CREATE TABLE examples**. For interviews, be ready to translate a record into columns.

## Revision and progress

**Recall cue** — Can I delete the parent first?  
**Key point** — An immediate restrictive reference rejects the delete while children exist.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-02-Lesson-01-Rows-Types-and-Precision.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-02-Lesson-03-NULL-and-Three-Valued-Logic.md)
