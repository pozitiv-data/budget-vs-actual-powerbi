# Budget vs Actual Dashboard (Power BI)

An automated Power BI dashboard that compares a yearly budget with monthly actual spending by department and cost category. Drop next month's Excel file into a folder, press **Refresh**, and the whole report updates.

> **All data in this repository is invented demo data.** No real company figures are used.

![Budget vs Actual dashboard, full year view](images/01_overview_FY.png)

## The problem

Many teams still build their budget report by hand every month: copy the new actuals into a big spreadsheet, fix the formulas, rebuild the charts. It takes hours, mistakes slip in, and nobody can quickly see **which department or cost category is driving the overspend**.

## The solution

- Monthly actuals live as separate Excel files in one folder. Power Query combines all of them automatically.
- The budget comes from one Excel file and is joined to the actuals through a small data model (date table, department and cost category tables).
- DAX measures calculate budget, actual, variance, variance %, budget used % and running totals from the start of the year.
- The report page shows the answer at a glance: how far over or under budget the year is, when it happened, and where.

## Result

One page that answers in seconds what used to take a manual monthly report:

- **Year-end variance:** +$112K (+2.3%) over a $4.85M budget, with months over budget, worst month and best month.
- **Running overspend:** cumulative variance through the year, plus each month's result.
- **Six department cards:** actual vs plan, % variance and a 12-month mini chart for each department.
- **Cost categories:** share of actual spend and variance by category.

## Features

- Year selector (2026 / 2027) and period buttons (Q1, Q2, Q3, Q4, full year)
- Filters by department and cost category
- Custom visuals made with DAX measures that return SVG images (progress bars and mini charts inside cards)
- Dark graphite theme from a custom JSON theme file
- Folder auto-refresh: new monthly files are picked up without editing the model
- Handles a year with actuals but no budget yet (see the 2027 screenshot)

## Screenshots

| Q1 view | One department selected | 2027, no budget yet |
|---|---|---|
| ![Q1](images/02_Q1.png) | ![IT selected](images/03_IT_selected.png) | ![2027](images/04_2027_no_budget.png) |

A PDF export of the report is in [docs/Budget_vs_Actual.pdf](docs/Budget_vs_Actual.pdf). The original design mockup is in [images/mockup_graphite.png](images/mockup_graphite.png).

## How auto-refresh works

1. `data/Budget_2026.xlsx` holds the plan: Month, Department, Cost Category, Budget.
2. `data/actuals/` holds one file per month (`Actual_2026-01.xlsx`, `Actual_2026-02.xlsx`, ...), each with Month, Department, Cost Category, Actual.
3. Power Query reads **every file in the `actuals` folder** and stacks them into one table.
4. To add a new month, save the new file into `data/actuals/` and press **Refresh** in Power BI Desktop. Nothing else changes.

## Tech

- **Power BI Desktop**, saved as a Power BI Project (`.pbip`, text-based format)
- **Power Query (M):** folder connector, file combining, data cleaning, file path parameter
- **DAX:** variance measures, running totals, time intelligence, SVG measures
- **Data model:** star schema with a date table and dimension tables
- **Excel:** source files

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Download or clone this repository.
3. Open `powerbi/Budget_vs_Actual.pbip` in Power BI Desktop.
4. In Power BI Desktop go to **Transform data → Edit parameters**, set **DataFolder** to the full path of the `data` folder of this repository (no trailing backslash) and press **Refresh**.

## Repository structure

```
budget-vs-actual-powerbi/
├── data/
│   ├── Budget_2026.xlsx        # yearly budget (demo data)
│   └── actuals/                # one Excel file per month (demo data)
├── docs/
│   └── Budget_vs_Actual.pdf    # PDF export of the report
├── images/                     # screenshots and design mockup
├── powerbi/                    # Power BI project files (.pbip)
└── README.md
```

## About

Built by a Power BI and Excel automation specialist from Ukraine. I turn manual spreadsheet reports into dashboards that update themselves.
