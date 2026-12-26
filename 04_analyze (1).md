# 04 · Analyze

**Goal:** answer the research questions from Ask. The 10 steps are always the same; the tools change with the **type of question**.

```python
df = pd.read_csv("data/clean/project_clean.csv")
```

---

## Step 1. Go back to the business task

No code. Re-read the business task: what must the analysis answer?

---

## Step 2. List the research questions

No code. Copy the questions from Ask and note which columns answer each one.

| Question type | Example | Tool |
|---|---|---|
| How many? | How many customers per region? | `value_counts()` |
| What is typical? | Usual order value? | `median()`, `describe()` |
| Compare groups | Do regions differ in sales? | `groupby()` |
| Two categories | Region vs payment method? | `crosstab()` |
| Relationship | Price vs quantity sold? | `corr()`, scatter plot |
| Ranking | Top 5 products? | `nlargest()` |

---

## Step 3. Decide metrics and dimensions

No code. Test: *"I want to see* **[metric]** *by* **[dimension]**."

| | Meaning | Example |
|---|---|---|
| **Metric** | a number you measure | sales, price, score, count |
| **Dimension** | a category you group by | region, category, month |

---

## Step 4. Big picture (descriptive)

```python
df.describe().round(1).T

for col in ["category", "region"]:
    print(df[col].value_counts(), "\n")

df["category"].value_counts(normalize=True)
df["price"].median()
df["price"].mean()
```

| Command | What it does |
|---|---|
| `describe()` | count, mean, min, max, quartiles of every number column |
| `.T` | flips the table so it's easier to read |
| `value_counts()` | how many rows have each value (the top one = the mode) |
| `normalize=True` | shows percentages instead of counts |
| `.median()` | the middle value (not affected by outliers) |
| `.mean()` | the average (pulled up or down by outliers) |

**Mean much bigger than median** → outliers → report the median.

---

## Step 5. Compare groups (segmentation)

```python
segment = df[df["category"].isin(["A", "B"])]

df.groupby("region")["sales"].median()
df.groupby("region")[["sales", "price"]].agg(["median", "count"])

pd.crosstab(df["region"], df["category"])

df.groupby("region")["name"].apply(", ".join)

df[(df["price"] > 100) & (df["score"] >= 4)]
df.sort_values("sales", ascending=False)
```

| Command | What it does |
|---|---|
| `df[condition]` | keeps only the rows that match (filter) |
| `.isin([...])` | True if the value is in the list |
| `groupby("col")` | splits the data into groups |
| `.median()` / `.mean()` / `.sum()` / `.count()` | calculates per group |
| `.agg([...])` | several calculations at once |
| `pd.crosstab(a, b)` | counts rows for two categories (like a pivot table) |
| `.apply(", ".join)` | lists the names in each group on one line |
| `&` / `\|` | AND / OR between conditions (each in brackets) |
| `sort_values("col")` | sorts by a column (`ascending=False` = biggest first) |

---

## Step 6. Distribution and outliers

```python
import matplotlib.pyplot as plt

cols = ["price", "sales", "score"]

df[cols].plot(kind="box", subplots=True, layout=(1, 3), figsize=(12, 4))
plt.tight_layout()
plt.show()

df["price"].plot(kind="hist", bins=20)
plt.show()

df.nlargest(5, "price")[["name", "price"]]
df.nsmallest(5, "price")[["name", "price"]]

for col in cols:
    q1, q3 = df[col].quantile([0.25, 0.75])
    iqr = q3 - q1
    low, high = q1 - 1.5 * iqr, q3 + 1.5 * iqr
    print(col, df[(df[col] < low) | (df[col] > high)]["name"].tolist())

df["price"].skew()
```

| Command | What it does |
|---|---|
| `plot(kind="box")` | boxplot: box = middle 50%, line = median, dots = outliers |
| `subplots=True, layout=(r, c)` | one chart per column; rows × columns must be ≥ number of columns |
| `plot(kind="hist", bins=20)` | histogram: shows the shape of the data |
| `nlargest(5, "col")` / `nsmallest()` | the 5 highest / lowest rows |
| `.quantile([0.25, 0.75])` | Q1 and Q3 |
| IQR rule | outlier = below Q1 − 1.5×IQR or above Q3 + 1.5×IQR |
| `.skew()` | > 0 = long tail to the right, < 0 = to the left |

**Keep or remove?** Remove only **errors** (typos, wrong units). Real extreme values stay: use medians and note them.

---

## Step 7. Trends

```python
df.groupby(df["date"].dt.to_period("M"))["sales"].sum().plot()
plt.show()

df.groupby("level")["sales"].median().loc[["Low", "Medium", "High"]]
```

| Command | What it does |
|---|---|
| `.dt.to_period("M")` | groups dates by month (`"W"` week, `"Q"` quarter, `"Y"` year) |
| `.plot()` | line chart of the result |
| `.loc[[...]]` | puts groups in a chosen order to read a trend |

No dates (one-day snapshot)? Look for trends across **ordered groups** instead.

---

## Step 8. Relationships

```python
df[["price", "sales", "score"]].corr(method="spearman").round(2)

df.plot(kind="scatter", x="price", y="sales")
plt.show()

(pd.crosstab(df["region"], df["category"], normalize="index") * 100).round(0)

df.groupby("region")[["price", "sales"]].median()
```

| Command | What it does |
|---|---|
| `.corr()` | correlation from −1 to +1 between number columns |
| `method="spearman"` | works better with outliers and skewed data |
| `plot(kind="scatter")` | dots for two number columns: up = positive, down = negative |
| `normalize="index"` | crosstab in % per row (fair when groups differ in size) |
| `groupby().median()` | category vs number |

**Reading corr:** ~0.5+ strong · 0.3–0.5 moderate · < 0.3 weak. Ignore the 1.0 diagonal. Correlation ≠ causation.

---

## Step 9. Are the differences real? (statistical tests)

```python
from scipy import stats

a = df[df["group"] == "A"]["sales"]
b = df[df["group"] == "B"]["sales"]
stats.mannwhitneyu(a, b).pvalue

groups = [g["sales"].dropna() for _, g in df.groupby("region")]
stats.kruskal(*groups).pvalue

table = pd.crosstab(df["group"], df["bought"])
stats.chi2_contingency(table)[1]
stats.fisher_exact(table.values)[1]

stats.spearmanr(df["price"], df["sales"], nan_policy="omit")
```

| Comparing | Test | Command |
|---|---|---|
| 2 groups, a number | Mann-Whitney U | `stats.mannwhitneyu(a, b)` |
| 3+ groups, a number | Kruskal-Wallis | `stats.kruskal(*groups)` |
| 2 categories | Chi-square (big counts) / Fisher (small, 2×2) | `chi2_contingency()`, `fisher_exact()` |
| Number vs number | Spearman | `stats.spearmanr(x, y)` |

| Result | Meaning |
|---|---|
| **p < 0.05** | the difference is real (significant) |
| **p ≥ 0.05** | could be chance |

`*groups` passes each group separately · `[1]` takes the p-value from the result · `nan_policy="omit"` skips empty cells.

---

## Step 10. Turn numbers into findings

No code. Formula: **what you found + the number + why it matters**

- ❌ "Median sales in region A: 120."
- ✅ "Region A sells the most (median 120, vs 80 elsewhere), so it should get more stock."

Mark each finding: ✅ significant · ⚠️ pattern only.

```markdown
## Analyze
**Key findings:**
1. ...
2. ...
```
