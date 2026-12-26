# 03 · Process

**Goal:** fix the problems found in Prepare, so the data is clean and trustworthy. Never change the raw file: work on a copy and save a new clean file.

---

## 1. Work on a copy

```python
df_clean = df.copy()
```

| Command | What it does |
|---|---|
| `df.copy()` | makes an independent copy, so the original stays untouched |

---

## 2. Fix column names

```python
df_clean.columns = df_clean.columns.str.strip().str.lower().str.replace(" ", "_")
df_clean = df_clean.rename(columns={"old_name": "new_name"})
```

| Command | What it does |
|---|---|
| `.columns.str.strip()` | removes spaces at the start/end of names |
| `.str.lower()` | makes names lowercase |
| `.str.replace(" ", "_")` | replaces spaces with `_` (easier to type) |
| `.rename(columns={...})` | renames specific columns |

---

## 3. Fix data types

```python
df_clean["price"] = pd.to_numeric(df_clean["price"], errors="coerce")
df_clean["date"] = pd.to_datetime(df_clean["date"], errors="coerce")
df_clean["category"] = df_clean["category"].astype("category")
df_clean["price"] = df_clean["price"].astype(str).str.replace(",", "").astype(float)
```

| Command | What it does |
|---|---|
| `pd.to_numeric(col)` | text → number |
| `pd.to_datetime(col)` | text → date |
| `errors="coerce"` | values that can't convert become empty (`NaN`) instead of an error |
| `.astype(type)` | changes the type (`int`, `float`, `str`, `"category"`) |
| `.str.replace(",", "")` | removes commas before converting `"3,579"` → `3579` |

---

## 4. Clean text

```python
df_clean["name"] = df_clean["name"].str.strip()
df_clean["name"] = df_clean["name"].str.title()
df_clean["name"].unique()
```

| Command | What it does |
|---|---|
| `.str.strip()` | removes extra spaces (`" London "` → `"London"`) |
| `.str.lower()` / `.str.upper()` / `.str.title()` | lowercase / UPPERCASE / Title Case |
| `.unique()` | shows every different value, to spot typos |

---

## 5. Fix values

```python
df_clean["category"] = df_clean["category"].replace("old_value", "new_value")
df_clean["category"] = df_clean["category"].replace({"old1": "new1", "old2": "new2"})
df_clean.loc[df_clean["id"] == 101, "category"] = "new_value"
```

| Command | What it does |
|---|---|
| `.replace("old", "new")` | replaces one value everywhere in the column |
| `.replace({...})` | replaces several values at once |
| `df.loc[condition, "col"] = value` | changes cells only in rows that match the condition |

---

## 6. Handle missing values

```python
import numpy as np

df_clean.isnull().sum()
df_clean["price"] = df_clean["price"].replace(0, np.nan)
df_clean = df_clean.dropna(subset=["price"])
df_clean["score"] = df_clean["score"].fillna(df_clean["score"].median())
```

| Command | What it does |
|---|---|
| `.isnull().sum()` | counts empty cells per column |
| `np.nan` | Python's "empty" value (skipped in averages and medians) |
| `.replace(0, np.nan)` | turns a fake 0 (meaning "no data") into empty |
| `.dropna(subset=["col"])` | removes rows that are empty in that column |
| `.fillna(value)` | fills empty cells with a value (e.g. the median) |

**Rule:** only fill or drop when you can explain why. Otherwise leave it empty and note it.

---

## 7. Remove duplicates

```python
df_clean.duplicated().sum()
df_clean = df_clean.drop_duplicates()
df_clean = df_clean.drop_duplicates(subset="id")
```

| Command | What it does |
|---|---|
| `.duplicated().sum()` | counts fully repeated rows |
| `.drop_duplicates()` | removes repeated rows |
| `subset="id"` | treats rows as duplicates when this column repeats |

---

## 8. Remove or filter rows

```python
df_clean = df_clean[df_clean["status"] == "active"]
df_clean = df_clean[df_clean["price"] > 0]
df_clean = df_clean[~df_clean["name"].isin(["value_a", "value_b"])]
```

| Command | What it does |
|---|---|
| `df[condition]` | keeps only rows where the condition is True |
| `.isin([...])` | True if the value is in the list |
| `~` | means NOT (reverses the condition) |

---

## 9. Create new columns

```python
df_clean["total"] = df_clean["price"] * df_clean["quantity"]
df_clean["is_high"] = np.where(df_clean["price"] > 100, "Yes", "No")
df_clean["price_group"] = pd.cut(df_clean["price"], bins=[0, 50, 200, 10000],
                                 labels=["Low", "Medium", "High"])
df_clean["month"] = df_clean["date"].dt.month
```

| Command | What it does |
|---|---|
| `df["new"] = col1 * col2` | calculates a new column from others |
| `np.where(condition, a, b)` | `a` if the condition is True, otherwise `b` (like IF in Excel) |
| `pd.cut(col, bins, labels)` | puts numbers into groups (ranges) |
| `.dt.month` / `.dt.year` / `.dt.day_name()` | pulls parts out of a date |

---

## 10. Check the result

```python
df_clean.info()
df_clean.isnull().sum()
df_clean.duplicated().sum()
df_clean.describe().round(1).T
```

Same checks as Prepare: the issues you noted should now be fixed.

---

## 11. Save the clean data

```python
df_clean.to_csv("data/clean/project_clean.csv", index=False)
df_clean.to_excel("data/clean/project_clean.xlsx", index=False)
```

| Command | What it does |
|---|---|
| `.to_csv("file")` | saves as CSV |
| `.to_excel("file")` | saves as Excel |
| `index=False` | doesn't save the row numbers as an extra column |

---

## Document it (markdown cell)

```markdown
## Process
**Tools:** Python (pandas)
**Checks:** types, missing values, duplicates, label consistency
**Fixes:** ...
**Removed:** ... (and why)
**Output:** data/clean/project_clean.csv (raw data unchanged)
```
