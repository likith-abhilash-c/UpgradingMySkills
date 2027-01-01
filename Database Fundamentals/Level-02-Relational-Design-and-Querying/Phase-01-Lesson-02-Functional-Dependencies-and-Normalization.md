# 02.01.02 · Functional Dependencies and Normalization

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-01-Lesson-01-ER-Models-and-Cardinality.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-01-Lesson-03-Schema-Migrations-and-Defaults.md)

**⬜ Not Started** · 1.5 h · Intermediate · Interview priority **High**

**Prerequisite** — ER Models and Cardinality  
**Phase** — Modeling and schema evolution

## The question to answer

**Why split customer and product facts out of a sales sheet?**

X determines Y when equal X values require equal Y values across every legal state. A candidate key is a minimal determinant of every attribute. Dependencies expose insert, update and delete anomalies.

## Learning objectives

- Explain how to remove update anomalies.
- Demonstrate the result below and defend your answer to “Can a table satisfy third normal form but violate BCNF?”

## How it works

For Sale(order_id,sku,order_date,buyer_id,buyer_city,qty) assume each SKU appears once per order. First normal form removes repeating groups. Second removes partial dependencies such as order_id determining order_date. Third addresses transitive non-key dependencies such as buyer_id determining current city. BCNF requires each nontrivial determinant to be a superkey.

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
SELECT customer_id,COUNT(DISTINCT state) AS states FROM orders_lab GROUP BY customer_id HAVING COUNT(DISTINCT state)>1;
```

### Check your prediction

Both customers 1 and 2 have two states each. This refutes customer_id determining order state. Finding no counterexample in a sample cannot prove a rule.

### Failure modes and trade-offs

Current city and delivery address at checkout have different time semantics. Copying a historical fact can preserve correctness. Verify lossless joins by checking keys and reconstructed values.

## Interview practice

### 30 seconds · Why split customer and product facts out of a sales sheet?

X determines Y when equal X values require equal Y values across every legal state. A candidate key is a minimal determinant of every attribute.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Can a table satisfy third normal form but violate BCNF?**

Yes. For R(A,B,C) with AB determining C and C determining B, AB and AC are candidate keys. C is not a superkey, yet B is prime, so the latter dependency passes 3NF and fails BCNF.

### Five minutes · Design review

**Scenario** — Draw a conceptual model, annotate optionality and migrate one attribute safely.

**Sample design answer** — I would preserve the agreed price on each line while referencing the product catalog for its current description. During a schema change I would compare reconstructed receipts across old and new reads before retiring the old column.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Current city and delivery address at checkout have different time semantics. |
| 3–4 min | Compare a second approach using what you learned about check, unique, primary and foreign keys. |
| 4–5 min | Say how you would trace unmatched rows and identify one result that would change your decision. |

## Independent assignment

Decompose Sale into Buyer, Header and Line. Write each key, rebuild one receipt and prove that changing current city touches one row.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Buyer(buyer_id,city), Header(order_id,order_date,buyer_id) and Line(order_id,sku,qty) use buyer_id, order_id and (order_id,sku) as respective keys. Joining each child to one parent cannot multiply a line. Require references to avoid losing lines on inner joins.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[Database normalization description](https://learn.microsoft.com/en-us/troubleshoot/microsoft-365-apps/access/database-normalization-description) · 8 min

Focus on **first through third normal forms**. For interviews, be ready to remove update anomalies.

### 🟡 Recommended Reading

[PostgreSQL 19: 5.5. Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) · 12 min

Focus on **check, unique, primary and foreign keys**. For interviews, be ready to choose a constraint for each invariant.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 2.6. Joins Between Tables](https://www.postgresql.org/docs/current/tutorial-join.html) · 18 min

Focus on **outer and self joins**. For interviews, be ready to trace unmatched rows.

## Revision and progress

**Recall cue** — Can a table satisfy third normal form but violate BCNF?  
**Key point** — Yes.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-02-Relational-Design-and-Querying/Phase-01-Lesson-01-ER-Models-and-Cardinality.md) · [Next Lesson](../Level-02-Relational-Design-and-Querying/Phase-01-Lesson-03-Schema-Migrations-and-Defaults.md)
