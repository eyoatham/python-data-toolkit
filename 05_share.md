# 05 · Share

**Goal:** show the findings so anyone understands them at a glance. **One chart = one finding**, and the title says the finding.

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

| Command | What it does |
|---|---|
| `import matplotlib.pyplot as plt` | the main chart library |
| `import seaborn as sns` | nicer charts with less code (install once: `pip install seaborn`) |

---

## 1. Choose the right chart

| You want to show | Chart |
|---|---|
| Compare values between groups | Bar |
| A ranking (long names) | Horizontal bar, sorted |
| Change over time | Line |
| Parts of a whole (2–4 parts) | Pie / donut |
| Relationship between two numbers | Scatter |
| Distribution (shape) of one number | Histogram / boxplot |
| Many values in a grid (e.g. correlation) | Heatmap |

---

## 2. Basic chart structure

Every matplotlib chart follows the same pattern:

```python
plt.figure(figsize=(8, 4))
plt.bar(x, y)
plt.title("The finding as a sentence")
plt.xlabel("X label")
plt.ylabel("Y label")
plt.tight_layout()
plt.show()
```

| Command | What it does |
|---|---|
| `plt.figure(figsize=(w, h))` | starts a new chart with a size in inches |
| `plt.title("...")` | chart title (write the finding, not just the topic) |
| `plt.xlabel()` / `plt.ylabel()` | axis labels |
| `plt.tight_layout()` | stops labels being cut off |
| `plt.show()` | displays the chart |

---

## 3. Bar chart

```python
data = df.groupby("region")["sales"].median().sort_values(ascending=False)

plt.figure(figsize=(8, 4))
plt.bar(data.index, data.values, color="#0F6E6E")
for i, v in enumerate(data.values):
    plt.text(i, v, f"{v:,.0f}", ha="center", va="bottom")
plt.title("Region A has the highest median sales")
plt.tight_layout()
plt.show()
```

| Command | What it does |
|---|---|
| `plt.bar(x, y)` | vertical bars |
| `data.index` / `data.values` | the group names / the numbers |
| `color="#0F6E6E"` | bar colour (hex code) |
| `for i, v in enumerate(...)` | loops through each bar with its position `i` and value `v` |
| `plt.text(x, y, "label")` | writes text on the chart (value labels) |
| `f"{v:,.0f}"` | formats the number: thousands comma, 0 decimals |
| `ha="center"`, `va="bottom"` | text alignment (horizontal / vertical) |

---

## 4. Horizontal bar (ranking)

```python
top = df.nlargest(10, "sales").sort_values("sales")

plt.figure(figsize=(8, 5))
plt.barh(top["name"], top["sales"])
plt.title("Top 10 products by sales")
plt.tight_layout()
plt.show()
```

| Command | What it does |
|---|---|
| `plt.barh(y, x)` | horizontal bars (good for long names) |
| `.sort_values("sales")` | sorts so the biggest ends up on top |

---

## 5. Line chart (trend)

```python
monthly = df.groupby(df["date"].dt.to_period("M"))["sales"].sum()

plt.figure(figsize=(9, 4))
plt.plot(monthly.index.astype(str), monthly.values, marker="o")
plt.title("Sales grew every month")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```

| Command | What it does |
|---|---|
| `plt.plot(x, y)` | line chart |
| `marker="o"` | dot on each data point |
| `.astype(str)` | turns periods into text so they display as labels |
| `plt.xticks(rotation=45)` | tilts the x labels so they don't overlap |

---

## 6. Pie / donut (parts of a whole)

```python
counts = df["category"].value_counts()

plt.figure(figsize=(5, 5))
plt.pie(counts.values, labels=counts.index, autopct="%1.0f%%",
        wedgeprops={"width": 0.4})
plt.title("Half of the customers are in category A")
plt.show()
```

| Command | What it does |
|---|---|
| `plt.pie(values, labels=...)` | pie chart |
| `autopct="%1.0f%%"` | shows % on each slice (0 decimals) |
| `wedgeprops={"width": 0.4}` | cuts a hole in the middle → donut |

Use only with 2–4 parts that add up to 100%.

---

## 7. Scatter plot (relationship)

```python
plt.figure(figsize=(7, 5))
plt.scatter(df["price"], df["sales"], alpha=0.7)
for _, row in df.iterrows():
    plt.annotate(row["name"], (row["price"], row["sales"]), fontsize=8)
plt.title("Cheaper products sell more")
plt.xlabel("Price")
plt.ylabel("Sales")
plt.show()
```

| Command | What it does |
|---|---|
| `plt.scatter(x, y)` | one dot per row |
| `alpha=0.7` | transparency (see overlapping dots) |
| `df.iterrows()` | loops through each row |
| `plt.annotate("text", (x, y))` | labels a dot |
| `plt.xscale("log")` | log scale when a few values are much bigger than the rest |

---

## 8. Histogram and boxplot (distribution)

```python
df["price"].plot(kind="hist", bins=20, title="Most prices are under 100")
plt.show()

sns.boxplot(data=df, x="region", y="price")
plt.show()
```

| Command | What it does |
|---|---|
| `plot(kind="hist", bins=20)` | histogram with 20 bars |
| `sns.boxplot(data, x, y)` | one boxplot per group |

---

## 9. Heatmap

```python
corr = df[["price", "sales", "score"]].corr(method="spearman")

plt.figure(figsize=(6, 5))
sns.heatmap(corr, annot=True, fmt=".2f", cmap="RdYlGn", vmin=-1, vmax=1)
plt.title("Price and sales are strongly linked")
plt.show()
```

| Command | What it does |
|---|---|
| `sns.heatmap(table)` | colours each cell by its value |
| `annot=True` | writes the number in each cell |
| `fmt=".2f"` | 2 decimals |
| `cmap="RdYlGn"` | colour scale (red → yellow → green) |
| `vmin`, `vmax` | fixes the colour range |

---

## 10. Make it look professional

```python
plt.gca().spines[["top", "right"]].set_visible(False)
plt.grid(axis="y", alpha=0.3)
plt.ylim(0, data.max() * 1.15)
```

| Command | What it does |
|---|---|
| `plt.gca().spines[...]` | removes the top and right chart borders |
| `plt.grid(axis="y", alpha=0.3)` | light horizontal grid lines |
| `plt.ylim(0, max)` | sets the y range (extra room for labels) |

**Rules:** few colours, used with meaning · same colour = same group on every chart · title = the finding · label the values · no 3D.

---

## 11. Save charts and data

```python
plt.savefig("outputs/chart_name.png", dpi=200, bbox_inches="tight")

df.to_csv("outputs/for_tableau.csv", index=False)
df.to_excel("outputs/for_client.xlsx", index=False)
```

| Command | What it does |
|---|---|
| `plt.savefig("file.png")` | saves the chart as an image (call it **before** `plt.show()`) |
| `dpi=200` | sharp image quality |
| `bbox_inches="tight"` | no cut-off edges |
| `to_csv()` / `to_excel()` | exports data for Tableau, Excel or the client |

---

## 12. Dashboard (Tableau) and report

**Dashboard**
- 3–5 charts + 3–4 key numbers at the top
- Titles = findings, subtitles = what is measured
- One colour per group, the same on every chart
- Filters or "use as filter" for interactivity

**Report (1 page)**
- Summary (2–3 sentences)
- Key findings (what + number + why it matters)
- Recommendations
- Limitations

```markdown
## Share
**Dashboard:** link or image
**Charts:** ...
**Report:** summary, findings, recommendations, limitations
```
