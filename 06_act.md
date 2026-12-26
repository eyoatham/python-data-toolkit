# 06 · Act

**Goal:** turn findings into decisions and actions. Like Ask, this phase is mostly writing and talking to the client. Python helps to **track results after the action** and to **re-run the analysis** easily.

---

## 1. Write the recommendations (markdown cell)

Each recommendation = **action + evidence + expected result**.

```markdown
## Act
**Recommendations:**
1. **Action:** ... · **Because:** (finding + number) · **Expected result:** ...
2. ...

**Next steps:** who does what, by when
**Limitations:** what the data could not show
**Further analysis:** what to look at next
```

**Tips**
- 3–5 recommendations, the most important first
- Each one linked to a finding from Analyze
- Specific: "Add a free-delivery offer from 100" beats "Improve delivery"

---

## 2. Turn recommendations into a table (for the client)

```python
recs = pd.DataFrame({
    "recommendation": ["Action 1", "Action 2", "Action 3"],
    "evidence": ["Finding + number", "Finding + number", "Finding + number"],
    "priority": ["High", "Medium", "Low"],
    "owner": ["Team A", "Team B", "Team C"]
})

recs.to_excel("outputs/recommendations.xlsx", index=False)
```

| Command | What it does |
|---|---|
| `pd.DataFrame({...})` | builds a table from a dictionary: each key = a column, each list = its values |
| `to_excel()` | saves it so the client can track the actions |

---

## 3. Measure the result after the action (before vs after)

```python
from scipy import stats

before = df[df["date"] < "2027-03-01"]["sales"]
after = df[df["date"] >= "2027-03-01"]["sales"]

print(before.median(), after.median())
change = (after.median() - before.median()) / before.median() * 100
print(f"Change: {change:.1f}%")

stats.mannwhitneyu(before, after).pvalue
```

| Command | What it does |
|---|---|
| `df[df["date"] < "..."]` | rows before the action date |
| `.median()` | typical value in each period |
| `(after - before) / before * 100` | % change |
| `f"{change:.1f}%"` | formats with 1 decimal and a % sign |
| `mannwhitneyu(before, after)` | checks the change is real (p < 0.05), not chance |

---

## 4. Track a KPI over time

```python
kpi = df.groupby(df["date"].dt.to_period("M"))["sales"].sum()

plt.figure(figsize=(9, 4))
plt.plot(kpi.index.astype(str), kpi.values, marker="o")
plt.axvline(x="2027-03", color="red", linestyle="--", label="Action started")
plt.legend()
plt.title("Monthly sales before and after the action")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```

| Command | What it does |
|---|---|
| `kpi` | a key number tracked each month |
| `plt.axvline(x=...)` | draws a vertical line (marks when the action started) |
| `linestyle="--"` | dashed line |
| `plt.legend()` | shows the label of the line |

---

## 5. Re-run the whole analysis on new data

Put the steps in a function, so new data takes seconds instead of hours:

```python
def run_analysis(path):
    df = pd.read_csv(path)
    df = df.drop_duplicates()
    summary = df.groupby("region")["sales"].median()
    summary.to_csv("outputs/summary.csv")
    return summary

run_analysis("data/raw/new_month.csv")
```

| Command | What it does |
|---|---|
| `def name(input):` | creates a reusable function |
| indented lines | the steps the function runs |
| `return value` | sends the result back |
| `run_analysis("file")` | runs all the steps on a new file |

---

## Checklist

- [ ] 3–5 recommendations, each linked to a finding
- [ ] Next steps: who, what, when
- [ ] Limitations stated
- [ ] A KPI to measure success
- [ ] Plan to check results after the action
