# 🏦 Bank Loan Analysis Dashboard

An end-to-end analysis of a bank's loan portfolio — covering applications, funding, repayment performance, and the key factors that drive default risk. Built as a 3-page executive dashboard (Power BI) with supporting Python/pandas pipeline.

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Made with](https://img.shields.io/badge/made%20with-Power%20BI%20%7C%20Python%20%7C%20Pandas-blue)

---

## 📊 Overview

This project analyzes **38,576 loan records (Jan–Dec 2021)** to answer three core business questions:

1. How healthy is the loan portfolio overall?
2. What are the applications, funding, and repayment trends over time and by segment?
3. Which borrower and loan characteristics are the strongest predictors of default?

The dashboard is organized into 3 pages:

| Page | Focus |
|------|-------|
| **1. Executive Summary** | Applications, funding, repayment KPIs, monthly trend, regional & purpose breakdown |
| **2. Risk Factors** | Default rate by loan grade, DTI band, income, interest rate, verification status, home ownership |
| **3. Customer & Segment Analysis** | Employment length, application type, loan purpose, income vs. loan amount |

---

## 🔑 Key Insights

- **Portfolio quality is healthy:** 85.2% of loans are Good (Fully Paid / Current) vs. 14.8% Bad (Charged Off).
- **Grade is the strongest predictor of default:** Grade A defaults at 4.2% vs. Grade G at 66.8%.
- **Interest rate correlates strongly with default:** loans priced 25–29% default at 69.5% vs. 5.6% for 5–10% loans — confirming risk-based pricing is working as intended.
- **DTI risk step-up above 20%:** default rates jump from ~12–15% to ~16% once debt-to-income crosses that threshold.
- **Debt consolidation dominates volume:** 18,030 applications (~47% of total) — the primary focus area for underwriting policy.
- **Individual applications (86%)** vastly outnumber joint applications (14%); **CA, TX, and NY** are the top three states by volume.
- **36-month terms** make up 73% of applications; 60-month terms carry materially higher balances and repayment risk.
- **Verification status matters less than expected:** Verified applicants default at 14.1% vs. 15.3% for Source-Verified — a modest but consistent gap.

---

## 📈 Top-Line KPIs

| Metric | Value |
|---|---|
| Total Applications | 38,576 |
| Total Funded Amount | $564.0M |
| Total Amount Received | $514.1M |
| Avg. Interest Rate / DTI | 12.21% / 18.5 |
| Good Loan Rate | 85.2% |

---

## 🗂️ KPI Definitions

- **Total Applications** — Count of all loan applications received in the period.
- **Total Funded Amount** — Sum of the principal amount disbursed to borrowers.
- **Total Amount Received** — Sum of all payments collected to date across all loans.
- **Good Loan** — Loan status is 'Fully Paid' or 'Current' (performing as expected).
- **Bad Loan** — Loan status is 'Charged Off' (borrower defaulted).
- **DTI** — Debt-to-Income ratio: total monthly debt payments ÷ gross monthly income.

---

## 🛠️ Methodology

1. Ingest loan-level application, funding, and repayment data.
2. Calculate summary KPIs (applications, funded amount, amount received, MTD/PMTD comparisons).
3. Classify loans into **Good vs. Bad** using `loan_status`.
4. Analyze trends over time, by U.S. state, and by customer segment.
5. Identify the factors most associated with default — grade, interest rate, DTI, income, verification status, home ownership — to support underwriting decisions.

> **Note on data:** The dataset used to build this dashboard (38,576 records) was synthetically generated to match the schema and statistical patterns of a standard reference bank-loan dataset, since no source file was supplied. Swap in a real CSV/Excel export and re-run the same pipeline to reproduce this report on live data.

---

## 🧱 Suggested Power BI Build Steps

1. Load the dataset into Power BI (`Get Data → Excel/CSV/SQL`) and set correct data types (dates, currency, %).
2. Create DAX measures: `Total Applications`, `Total Funded Amount`, `Total Amount Received`, plus MTD/PMTD variants using `CALCULATE` + `DATESMTD`/date filters.
3. Add a calculated column:
   ```dax
   Loan Category = IF(loan_status IN {"Fully Paid", "Current"}, "Good Loan", "Bad Loan")
   ```
4. Build visuals: KPI cards, a donut chart (Good vs Bad), a bar chart (Loan Status), a line/column combo (monthly trend), a filled map (state), and bar charts for purpose, term, employment length, and home ownership.
5. Add slicers for date range, state, grade, purpose, and term for drill-down.
6. Publish to the Power BI Service and schedule a refresh against the source system.

---

## 📁 Repository Structure

```
bank-loan-analysis-dashboard/
├── README.md
├── Bank_Loan_Analysis_Dashboard.pdf     # Exported 3-page dashboard
├── data/
│   └── loan_data.csv                    # Source dataset (add your own / real export)
├── scripts/
│   └── loan_analysis.py                 # Pandas KPI + segmentation pipeline
└── powerbi/
    └── Bank_Loan_Analysis.pbix          # Power BI source file (if available)
```

---

## 🚀 How to Reproduce

1. Clone this repo:
   ```bash
   git clone https://github.com/<your-username>/bank-loan-analysis-dashboard.git
   ```
2. Place your loan dataset (CSV/Excel) in the `data/` folder.
3. Run the pandas pipeline to regenerate KPIs and segments:
   ```bash
   python scripts/loan_analysis.py
   ```
4. Open the `.pbix` file in Power BI Desktop and refresh the data source, or follow the build steps above to recreate the dashboard from scratch.

---

## 📌 Tech Stack

- **Power BI** — dashboard & visualization
- **Python / pandas** — data cleaning, KPI calculation, segmentation
- **DAX** — measures and calculated columns

---

## 📄 License

This project is open for educational and portfolio purposes. Feel free to fork and adapt.
