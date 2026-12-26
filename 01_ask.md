# 01 · Ask: understand the problem

Goal: know **exactly what the client needs** before touching any data. No code in this phase: it's thinking, asking and writing down.

---

## Steps

### 1. Understand the request
Ask the client:
- What decision do you want to make with this?
- What does a good result look like for you?
- Who will use the results?
- When do you need it? (deadline)

### 2. Write the business task
One sentence: **what** you will find out, **for whom**, and **why**.

> *Example:* Find which stores sell men's clothing and shoes mainly online in Dubai, and how they compare, so the client understands the market.

### 3. Identify the stakeholders
| Stakeholder | Role | What they need |
|---|---|---|
| Client | Decision maker | Clear findings and recommendations |
| You | Analyst | Clear scope and deadline |

### 4. Break the task into research questions
Use **SMART** questions: Specific · Measurable · Action-oriented · Relevant · Time-bound.

Question types to cover:
- **How many?** (counts, groups)
- **What is typical?** (median, average)
- **How do groups compare?**
- **What is related?**
- **What is missing?** (gaps, opportunities)

### 5. Set the scope
| Item | Decide |
|---|---|
| What is included | e.g. men's clothing + shoes |
| Where | e.g. Dubai / UAE |
| How much data | e.g. about 30 stores |
| Time period | e.g. one-day snapshot |
| What is excluded | e.g. marketplaces only labelled, brands with no webstore |

### 6. Plan the deliverables
- Clean dataset (spreadsheet)
- Dashboard (Tableau)
- Short report with findings and recommendations

### 7. Plan the metrics (optional, saves time later)
- **Metrics** = numbers to measure (price, delivery fee, rating)
- **Dimensions** = groups to compare by (store type, origin, price level)

---

## Ask phase template (copy into your README)

```markdown
## Ask

**Title:** ...

**Business task:** ...

**Stakeholders:** ...

**Research questions:**
1. ...
2. ...

**Scope:** ...

**Deliverables:** ...

**Deadline:** ...
```

---

## Can Python help in Ask?

Not much. Ask is about people and questions, not data. Two small exceptions:
- **A quick peek at sample data** (if the client already has some) to see what's possible:
  ```python
  import pandas as pd
  df = pd.read_csv("sample.csv")
  df.head()
  df.columns
  ```
- **Checking feasibility:** is there enough data to answer the questions?

Everything else (business task, questions, scope) is written in markdown.
