# 📊 Securitisation Risk Dashboard.

A comprehensive Power BI dashboard built to analyse credit risk and performance 
of a securitised auto loan pool — simulating real-world investor reporting and 
IFRS 9 provisioning workflows used by banks and NBFCs.

## 🎯 Overview

This project analyses a pool of 500 securitised auto loans using loan-level data, 
monthly DPD (Days Past Due) snapshots, dynamic pool loss data, and static pool 
vintage curves. Advanced DAX is used to compute IFRS 9 Expected Credit Loss (ECL), 
delinquency and roll-rate metrics, cashflow waterfalls, and vintage-based loss curves.

Built as part of a Data Analyst Securitisation project, using Power BI, Power Query, 
and Power Pivot with assumed bank data resembling SAP/ERP outputs covering auto loans.

## 🗂️ Dashboard Pages

### 1. Executive Summary
Pool-level KPIs (total balance, loan count, WAC, delinquency rate, ECL provision, 
ECL coverage), DPD bucket distribution, IFRS9 stage-wise balance composition, and 
delinquency trend over time.

![Executive Summary](executive-summary.png)

### 2. Credit Risk & IFRS9
Stage-wise ECL breakdown (Stage 1/2/3), weighted average PD & LGD, default rate, 
and a Stage 1/2/3 balance & ECL summary table.

![Credit Risk & IFRS9](credit-risk-ifrs9.png)

### 3. DPD & Roll Rates
DPD bucket composition over time (stacked chart), cure rate, and total overdue 
amount trend across the reporting period.

![DPD & Roll Rates](dpd-roll-rates.png)

### 4. Cashflow Waterfall
Monthly net loss rate waterfall, CPR (annualised prepayment rate), collection 
efficiency, and excess spread.

![Cashflow Waterfall](cashflow-waterfall.png)

### 5. Vintage Analysis
Cumulative net loss rate curves by origination vintage (2021-Q1 to 2024-Q3), 
average pool factor, and cumulative loss trends by months-on-book.

![Vintage Analysis](vintage-analysis.png)

## 🧮 Key DAX Techniques Used

- `CALCULATE` with stage/status filters for IFRS9 stage-wise ECL and balances
- `SUMX` for weighted-average PD, LGD, and coupon rate (WAC)
- Custom Date table with time-intelligence columns (Year, Month, Quarter, YearMonth)
- `DIVIDE`-based ratio measures (Delinquency Rate %, ECL Coverage Ratio %, Cure Rate %)
- Waterfall and vintage-curve visualisations for investor-style reporting

## 📁 Data Sources

| File | Description |
|------|-------------|
| [`auto_loan_securitisation_data.csv`](auto_loan_securitisation_data.csv) | Loan-level tape — 500 loans with balances, DPD, PD/LGD/EAD/ECL, vehicle & borrower details |
| [`dpd_snapshot_history.csv`](dpd_snapshot_history.csv) | Monthly DPD snapshot history — 6,000 records tracking bucket migration |
| [`dynamic_loss_monthly.csv`](dynamic_loss_monthly.csv) | Pool-level monthly cashflow, collections, and loss data |
| [`static_pool_vintage_data.csv`](static_pool_vintage_data.csv) | Vintage-wise cumulative loss and pool factor performance |

## 🛠️ Tools Used

- Power BI Desktop
- DAX (Data Analysis Expressions)
- Power Query
- Power Pivot

## 📥 Dashboard File

The full Power BI dashboard is available here: 
[`securitisation-risk-dashboard.pbix`](securitisation-risk-dashboard.pbix)

## 👤 Author

Samruddhi Patil

---
*Project 1A: Data Analyst Securit
