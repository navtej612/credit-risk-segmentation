# credit-risk-segmentation
# Bank Loan Default & Credit Risk Segmentation Analysis

An end-to-end credit risk analytics and underwriting policy simulation project built with **Python**, **SQL / DAX**, **Excel / Google Sheets**, and **Power BI Desktop**. Using a 32,574-loan retail credit portfolio ($312.32M total principal), this analysis identifies primary drivers of loan default and evaluates a rule-based credit policy designed to reduce bad debt exposure while quantifying approval trade-offs.

---

## Executive Summary & Business Impact

Across **32,574 loans** ($312,320,100 total principal), the baseline portfolio experiences a **21.82% default rate** ($77,090,375 in defaulted principal). By analyzing credit grade cliffs, debt-to-income (DTI) thresholds, loan purpose, and prior default history, this project proposes and backtests a two-rule underwriting filter:

> **Proposed Underwriting Rule:** Reject applications where **`loan_percent_income >= 0.30`** OR **`loan_grade` is in `{D, E, F, G}`**.

| Portfolio Metric | Before Policy (Baseline) | After Policy (Proposed Rule) | Net Change / Impact |
| :--- | :---: | :---: | :---: |
| **Loans Approved** | 32,574 | 24,292 | -8,282 applications (-25.43%) |
| **Approval Rate** | 100.00% | 74.57% | -25.43 percentage points |
| **Portfolio Default Rate** | 21.82% | 8.39% | **-13.43 pp (-61.5% relative reduction)** |
| **Defaulted Principal** | $77,090,375 | $13,879,925 | **$63,210,450 bad debt blocked (82.0%)** |

---

## Dashboard & Exploratory Visuals

### Power BI Page 1: Executive Overview
![Power BI Overview](images/pbi_page1_overview.png)

### Power BI Page 2: Risk Segments
![Power BI Risk Segments](images/pbi_page2_segments.png)

### Power BI Page 3: Policy Simulation
![Power BI Policy Simulation](images/pbi_page3_simulation.png)

### Python Exploratory Data Analysis
![Python EDA Charts](images/eda_risk_charts.png)

---

## Repository Structure

```text
credit-risk-segmentation/
├── data/
│   ├── loans_clean.csv                 # Cleaned 32,574-row dataset with DTI bands & policy flags
│   ├── risk_by_grade.csv               # Aggregated default metrics by credit grade (A-G)
│   ├── risk_by_dti_band.csv            # Aggregated default metrics by loan-to-income tier
│   ├── risk_by_purpose.csv             # Aggregated default metrics by loan intent
│   └── policy_before_after.csv         # Portfolio simulation summary table
├── notebooks/
│   └── credit_risk_analysis.ipynb      # Data cleaning, EDA, statistical tests & policy simulation
├── excel/
│   └── Credit_Risk_Analysis.xlsx       # Executive Summary, Grade x Purpose Pivot Heatmap & Clean Data
├── powerbi/
│   └── Credit_Risk_Dashboard.pbix      # 3-page interactive Power BI dashboard
├── images/
│   ├── eda_risk_charts.png             # 2x2 Python Seaborn EDA chart grid
│   ├── pbi_page1_overview.png          # Power BI Page 1: Executive Overview
│   ├── pbi_page2_segments.png          # Power BI Page 2: Risk Segments
│   └── pbi_page3_simulation.png        # Power BI Page 3: Policy Simulation
└── README.md
