# 01.02.01 · Rows Types and Precision

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-01-Lesson-03-Local-Lab-and-SQL-Dialects.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-02-Lesson-02-Keys-Constraints-and-Relationships.md)

**⬜ Not Started** · 1 h · Beginner · Interview priority **High**

**Prerequisite** — Local Lab and SQL Dialects  
**Phase** — Tables and integrity

## The question to answer

**How should an order total be stored?**

A type constrains representation and permitted operations. Exact decimals suit fixed-scale prices. A timestamp represents a different fact from a calendar date.

## Learning objectives

- Explain how to predict rounding and overflow.
- Demonstrate the result below and defend your answer to “Why avoid storing numeric IDs for postal codes?”

## How it works

Precision counts significant decimal positions and scale counts fractional positions. DECIMAL(6,2) has room for four integer positions. Rounding at each line can differ from rounding once on a total. An instant also needs a time-zone policy for display.

## Guided lab

Predict the outcome before execution.

```sql
SELECT CAST(12.345 AS decimal(6,2)) AS rounded, CAST('2026-01-31' AS date) AS placed;
```

### Check your prediction

Expect 12.35 and January 31. Try 10000 in the same decimal type and explain overflow. Compare two rounded 0.005 values with one rounded 0.010.

### Failure modes and trade-offs

Floating point approximates many decimal fractions. Currency still needs a code and rounding rule. PostgreSQL timestamptz preserves an instant, not the original zone name.

## Interview practice

### 30 seconds · How should an order total be stored?

A type constrains representation and permitted operations. Exact decimals suit fixed-scale prices.

### Two minutes · Explain the result

Use the mechanism above as your opening. Walk through the input and point to the line that determines the result. Cover the following follow-up without reading the answer first.

**Why avoid storing numeric IDs for postal codes?**

Leading zeros are meaningful, arithmetic is irrelevant and some valid codes contain letters. A bounded string with jurisdiction-specific validation preserves the identifier.

### Five minutes · Design review

**Scenario** — Model customers and orders including a rejected orphan and a missing value.

**Sample design answer** — I would accept an order only for an existing buyer and record price in an exact type. A missing price and a zero price need different treatment. My negative tests would use an orphan buyer and an omitted price, then check that neither left a partial order.

| Time | Evidence to present |
|---|---|
| 0–1 min | State the requirement in your own words and name the assumption behind it. |
| 1–2 min | Trace the example using the actual identifiers or operations from the lab. |
| 2–3 min | Explain the failure case. Floating point approximates many decimal fractions. |
| 3–4 min | Compare a second approach using what you learned about exact numerics and character data. |
| 4–5 min | Say how you would distinguish an instant from a local time and identify one result that would change your decision. |

## Independent assignment

Choose types for SKU 0012, quantity, price and delivery deadline. Explain how the leading zeros survive.

<details>
<summary>Worked answer and review criteria · open after attempting</summary>

Use varchar for 0012, an integer constrained above zero for quantity, decimal(12,2) for a two-decimal currency and a timestamp with an agreed time basis for the deadline. In SQL Server use datetimeoffset for an offset-aware timestamp. Its timestamp type means rowversion.

</details>

**Self-check** — Cover the worked result and reproduce it. Change one input or condition, predict the difference and check it. Keep the prediction, actual observation and any correction together.

## Reading path

### 🔴 Mandatory Reading

[PostgreSQL 19: 8.1. Numeric Types](https://www.postgresql.org/docs/current/datatype-numeric.html) · 8 min

Focus on **precision and scale**. For interviews, be ready to predict rounding and overflow.

### 🟡 Recommended Reading

[Data types (Transact-SQL) - SQL Server](https://learn.microsoft.com/en-us/sql/t-sql/data-types/data-types-transact-sql) · 12 min

Focus on **exact numerics and character data**. For interviews, be ready to choose portable types.

### 🟢 Advanced and Optional Reading

[PostgreSQL 19: 8.5. Date/Time Types](https://www.postgresql.org/docs/current/datatype-datetime.html) · 18 min

Focus on **timestamps with and without zones**. For interviews, be ready to distinguish an instant from a local time.

## Revision and progress

**Recall cue** — Why avoid storing numeric IDs for postal codes?  
**Key point** — Leading zeros are meaningful, arithmetic is irrelevant and some valid codes contain letters.

- [ ] Explain the central idea without notes.
- [ ] Verify the example and one edge case.
- [ ] Finish the independent assignment and record evidence.
- [ ] Answer the interview follow-up in your own words.
- [ ] Complete this lesson using the agreed chat prompt.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [Previous Lesson](../Level-01-Relational-Foundations/Phase-01-Lesson-03-Local-Lab-and-SQL-Dialects.md) · [Next Lesson](../Level-01-Relational-Foundations/Phase-02-Lesson-02-Keys-Constraints-and-Relationships.md)
