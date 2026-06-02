# P&L Dashboard — Crestview Capital Partners (2021–2023)

## Overview
A financial performance analysis and executive dashboard for a fictional 
private equity firm, Crestview Capital Partners, covering 36 months of 
P&L data (2021–2023). Analysis includes revenue trend, EBITDA margin 
expansion, revenue mix breakdown, and variance analysis against budget.

## Business Questions
- Is the firm growing revenue and improving profitability over time?
- How dependent is the firm on volatile performance fees vs. stable 
  management fees?
- How does actual performance compare to budget, and is the gap 
  narrowing or widening?

## Dataset
- **Source:** Simulated P&L data generated in Python using numpy
- **Period:** January 2021 – December 2023 (36 months)
- **Company type:** Private equity / alternative asset management firm
- **Revenue streams:** Management fees (AUM-based) + Performance fees 
  (carried interest)

## Key Findings

**1. Revenue grew 17.5% over 3 years with expanding margins.**
Total revenue grew from $31.3M (2021) to $36.8M (2023). More 
importantly, EBITDA margin expanded from 45.7% to 49.1% — indicating 
the firm is scaling efficiently and controlling costs as it grows.

**2. The firm beat budget every year by 14–16%.**
Actual revenue consistently outperformed budget by $3.5–4.8M annually, 
driven primarily by stronger-than-expected performance fees. EBITDA beat 
budget by 25–31% in each year, amplified by expense discipline. This 
raises a strategic question: is the budgeting process too conservative, 
or are performance fees genuinely hard to forecast?

**3. Revenue is heavily seasonal due to performance fee timing.**
Management fees provide a stable $2–2.5M/month baseline. Performance 
fees spike sharply in Q4 (October–December), reflecting year-end 
carried interest distributions. This creates meaningful intra-year 
cash flow variability that operations and finance teams must plan for.

**4. The budget variance is narrowing — a sign of maturing forecasting.**
Revenue outperformance dropped slightly from 16.0% (2022) to 13.7% 
(2023), suggesting the budgeting process is becoming more accurate as 
the firm matures. Continued tightening toward 5–8% variance would 
indicate best-in-class FP&A discipline.

## Executive Summary
*(Written as if presented to firm leadership)*

Crestview Capital Partners delivered strong financial performance across 
2021–2023, with revenue growing from $31.3M to $36.8M and EBITDA 
margins expanding to nearly 50%. The firm beat budget in all three 
years, driven by robust performance fee activity in Q4. 

Key priorities for 2024: (1) improve performance fee forecasting 
accuracy to tighten budget variance below 10%, (2) monitor compensation 
ratio as AUM grows to protect margin expansion, and (3) build a cash 
reserve strategy to manage Q1 liquidity dips following Q4 performance 
fee distributions.

## Tools Used
- Python 3, Jupyter Notebook
- pandas, numpy, matplotlib, seaborn

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook pl_dashboard.ipynb
```

## Project Structure
```
project-4-pl-dashboard/
├── README.md
├── pl_dashboard.ipynb
├── requirements.txt
└── charts/
    ├── revenue_vs_budget.png
    ├── ebitda_margin.png
    ├── revenue_mix.png
    └── variance_analysis.png
```