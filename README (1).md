# Python Data Toolkit

A reusable Python reference for data analysis, organised by the six phases of the data analysis process: **Ask → Prepare → Process → Analyze → Share → Act**.

Each file explains the steps of one phase, with copy-paste code and a short description of every command, so it works for any project and any dataset.

---

## Contents

| # | Phase | What it covers |
|---|---|---|
| 01 | [Ask](01_ask.md) | Project setup, checking that the data can answer the questions, writing the business task |
| 02 | [Prepare](02_prepare.md) | Loading data (CSV, Excel, JSON), combining files, first look, understanding the structure |
| 03 | [Process](03_process.md) | Fixing types, cleaning text, missing values, duplicates, new columns, saving clean data |
| 04 | [Analyze](04_analyze.md) | Descriptive stats, group comparisons, outliers, trends, correlation, statistical tests, findings |
| 05 | [Share](05_share.md) | Choosing the right chart, bar/line/pie/scatter/heatmap, saving charts, dashboard and report tips |
| 06 | [Act](06_act.md) | Recommendations, measuring results before and after, tracking KPIs, re-running the analysis |

---

## How to use it

1. Start a new project and follow the files **in order**, from 01 to 06
2. Copy the code blocks you need into your notebook
3. Replace the example column names (`sales`, `price`, `region`) with your own
4. Use only the steps your data needs: not every project needs every command

Every file follows the same layout:

```
Goal of the phase
  → Code block
  → Table: Command | What it does
```

---

## Tools

| Tool | Used for |
|---|---|
| Python 3 | programming language |
| pandas | loading, cleaning and analysing tables |
| NumPy | maths and missing values |
| Matplotlib / Seaborn | charts |
| SciPy | statistical tests |
| Jupyter (VS Code) | running the code in notebooks |
| Tableau Public | dashboards |

Install the libraries once:

```bash
pip install pandas numpy matplotlib seaborn scipy openpyxl
```

---

## Suggested project structure

```
project_name/
├── data/
│   ├── raw/          ← original data (never edited)
│   └── clean/        ← cleaned data
├── outputs/          ← charts, exports, reports
├── analysis.ipynb    ← the notebook
└── README.md         ← project documentation
```

---

## About

Built by **Eyoatham Shiferaw**, data analyst ([Google Data Analytics Certificate](https://www.coursera.org/professional-certificates/google-data-analytics)), as a personal reference from real projects. Updated as I learn new methods.

[GitHub](https://github.com/eyoatham) · [LinkedIn](https://www.linkedin.com/in/your-profile)
