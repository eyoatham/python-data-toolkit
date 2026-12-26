# 02 · Prepare

**Goal:** get the data, load it, and understand its structure. Don't fix anything yet: just **note** problems for Process.

---

## 1. Load the data

```python
import pandas as pd

df = pd.read_csv("data/raw/file.csv")
df = pd.read_excel("data/raw/file.xlsx", sheet_name="Sheet1")
df = pd.read_json("data/raw/file.json")
```

| Command | What it does |
|---|---|
| `pd.read_csv("file.csv")` | opens a CSV file as a table |
| `pd.read_excel("file.xlsx")` | opens an Excel file |
| `sheet_name="Sheet1"` | picks which Excel tab to load |
| `pd.read_json("file.json")` | opens a JSON file |

**File paths**

| File is... | Write |
|---|---|
| Same folder as the notebook | `"file.csv"` |
| In a sub-folder | `"data/raw/file.csv"` |
| Full Windows path | `r"C:\Users\me\file.csv"` (the `r` stops `\` errors) |

VS Code tip: right-click the file → **Copy Relative Path**.

---

## 2. Load options (prevent problems early)

```python
df = pd.read_csv(
    "data/raw/file.csv",
    thousands=",",
    keep_default_na=False,
    na_values=[""],
    parse_dates=["Date"]
)
```

| Option | What it does |
|---|---|
| `thousands=","` | reads `"3,579"` as the number 3579 |
| `keep_default_na=False` | keeps words like `"None"` / `"NA"` as text, not empty |
| `na_values=[""]` | only truly empty cells count as missing |
| `parse_dates=["Date"]` | reads the column as real dates |

---

## 3. Combine several files

```python
df = pd.concat([df_jan, df_feb, df_mar], ignore_index=True)

df = pd.merge(orders, customers, on="customer_id", how="left")
```

| Command | What it does |
|---|---|
| `pd.concat([...])` | stacks tables **on top of each other** (same columns, e.g. monthly files) |
| `ignore_index=True` | renumbers the rows 0, 1, 2… |
| `pd.merge(a, b, on="id")` | joins tables **side by side** using a shared column (like VLOOKUP) |
| `how="left"` | keeps all rows of the first table |

---

## 4. First look

```python
df.head()
df.tail()
df.sample(5)
df.shape
df.columns
```

| Command | What it does |
|---|---|
| `df.head()` | first 5 rows |
| `df.tail()` | last 5 rows |
| `df.sample(5)` | 5 random rows (better picture than only the top) |
| `df.shape` | (number of rows, number of columns) |
| `df.columns` | list of column names |

---

## 5. Understand the structure

```python
df.info()
df.describe().round(1).T
df.describe(include="object")
df.nunique()
df.isnull().sum()
```

| Command | What it does |
|---|---|
| `df.info()` | each column's type and how many cells are filled |
| `df.describe()` | count, mean, min, max, quartiles of number columns |
| `.round(1)` | rounds to 1 decimal |
| `.T` | flips the table (columns become rows, easier to read) |
| `describe(include="object")` | summary of text columns (most common value, how many unique) |
| `df.nunique()` | how many different values each column has |
| `df.isnull().sum()` | how many empty cells each column has |

**Data types**

| Dtype | Meaning |
|---|---|
| `int64` | whole numbers |
| `float64` | decimal numbers (or numbers with empty cells) |
| `object` / `str` | text |
| `datetime64` | dates |
| `bool` | True / False |

---

## 6. Note problems for Process

Look for:
- Number columns shown as text (`object` / `str`)
- Empty cells (`isnull` > 0)
- Strange min / max values (0, negative, impossible)
- Dates read as text

Write them in a markdown cell:

```markdown
## Prepare
**Source:** where the data comes from (primary / secondary)
**Collected:** when and how
**Size:** rows × columns
**ROCCC:** Reliable · Original · Comprehensive · Current · Cited
**Issues to fix:** ...
```
