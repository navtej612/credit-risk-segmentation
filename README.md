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
```

---

## Methodology & Workflow

### 1. Data Cleaning & Feature Engineering (Python / Pandas)
* **Outlier Removal:** Removed 7 records with impossible demographic values (`person_age > 100` or `person_emp_length > 60`), leaving **32,574 valid loans**.
* **Missing Value Imputation:** Created an `emp_length_missing` indicator flag to preserve missingness signal before median-imputing `person_emp_length` (`4.0` years), and imputed missing `loan_int_rate` values using grade-level group means.
* **Risk Banding:** Engineered `dti_band` (`<15%`, `15–29%`, `30–44%`, `45%+`) and `policy_decision` (`Approved` vs. `Rejected`) features for downstream BI slicing.

### 2. Exploratory Data Analysis & Statistical Validation (SciPy / Seaborn)
* **Credit Grade Cliff:** Default rates climb steadily from Grade A (**9.96%**) to Grade C (**20.74%**), then jump nearly 3x at Grade D (**59.03%**), reaching **98.44%** in Grade G.
* **Debt-to-Income Tipping Point:** Borrowers with `<30%` loan-to-income default at **12.13%–19.17%**, whereas crossing `30%` triggers a sharp jump to **63.81%** (`30–44%`) and **74.62%** (`45%+`).
* **Compound Behavioral Risk:** Renters with a prior default on file default at **~46.8%**, and high-risk loan intents (`DEBTCONSOLIDATION` at **28.59%**, `MEDICAL` at **26.70%**) amplify losses in lower credit grades.
* **Hypothesis Testing:** Chi-square tests of independence (`loan_grade`, `dti_band`, `loan_intent` vs. `loan_status`) and Welch's t-test (`loan_percent_income` and `loan_int_rate` across default status) confirmed statistically significant separation ($p < 0.001$).

### 3. Executive Workbook & Cross-Tab Heatmap (Excel / Google Sheets)
* Built a three-tab workbook (`Executive_Summary`, `Grade_x_Purpose_Pivot`, `Clean_Data`) featuring a conditional-formatting color-scale matrix crossing `loan_grade` (`A–G`) against `loan_intent` to isolate high-loss intersections.

### 4. Interactive 3-Page Dashboard (Power BI & DAX)
* **Page 1 (`Overview`):** Dynamic KPI cards (`Total Loans`, `Default Rate %`, `Avg Loan Amount`, `Defaulted Principal`), Grade A–G default rate bar chart, and interactive slicers (`loan_grade`, `loan_intent`, `person_home_ownership`).
* **Page 2 (`Risk Segments`):** Multi-dimensional breakdown across `dti_band`, `loan_intent`, and `person_home_ownership` segmented by `cb_person_default_on_file`.
* **Page 3 (`Policy Simulation`):** Before-vs-after comparisons of default rate and defaulted principal, approval split donut chart, and a 4-cell policy confusion matrix.

---

## Business Trade-Offs & Limitations

* **False-Rejection Opportunity Cost:** Rejecting 8,282 high-risk applications blocks **5,068 defaults** ($63.21M principal) at the cost of turning away **3,214 loans that would have repaid** ($44.03M principal, representing ~$5.78M in estimated 1-year simple interest foregone).
* **Next Steps for Production:** Replace hard binary cutoffs with a calibrated Logistic Regression / Gradient Boosted scorecard and risk-based pricing tiers so borderline applicants (`Grade D` with `<20%` DTI) can be priced for risk rather than declined outright.

---

## How to Reproduce

1. Clone this repository and open `notebooks/credit_risk_analysis.ipynb` in Google Colab or Jupyter to run the cleaning, statistical tests, and CSV export pipeline.
2. Open `excel/Credit_Risk_Analysis.xlsx` in Excel or Google Sheets to inspect the `Executive_Summary` and `Grade_x_Purpose_Pivot` heatmap.
3. Open `powerbi/Credit_Risk_Dashboard.pbix` in **Power BI Desktop** (free on Windows) to interact with all three dashboard pages.
