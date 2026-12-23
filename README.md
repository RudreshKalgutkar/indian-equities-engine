# 📈 Indian Equities: Fundamentals, Financial Health & Valuation Engine (NSE/BSE)

**Interactive Dashboard:** [Download Indian_Equities_Engine.pbix](https://github.com/RudreshKalgutkar/indian-equities-engine/raw/main/Indian_Equities_Engine.pbix) (Power BI Desktop) | **ETL & Audit Pipeline:** [Data_Audit_and_ETL_Pipeline.ipynb](Data_Audit_and_ETL_Pipeline.ipynb)

## 📌 Project Overview

An end-to-end Python and Power BI financial analytics engine examining **4,664 NSE/BSE listed Indian corporate entities** across market structure, data hygiene, operational profitability, relative valuation, balance-sheet risk, and observed T0–T1 price outcomes. This project transitions from raw multi-file discovery, anomaly auditing, and curated ETL in Jupyter to a modeled, interactive 5-page executive report in Power BI Desktop.

Developed through a rigorous, multi-phase lifecycle—spanning schema auditing, accounting identity validation, population governance, star-schema modeling, and pixel-aligned UI engineering—the final engine consolidates 11 curated datasets into a 6-table hub-and-spoke model powering executive-grade visuals, custom DAX measures, and native AI driver analysis.

---

## 🎯 Strategic Objectives

The primary objective is to evaluate the Indian corporate equity universe through a cohesive 5-page analytical workflow, answering core financial questions:

- **Market Structure:** How are total market capitalization, corporate revenue, earnings, and systemic debt distributed across industries and capitalization tiers?
- **Population Governance:** Which subsets of the 4,664-company universe are mathematically eligible for profitability, valuation, historical growth, and T0–T1 outcome analyses without distorting aggregate benchmarks?
- **Profitability & Efficiency:** How effectively do sectors and capitalization tiers convert top-line revenue into operating profit, net earnings, and returns on capital (ROE / ROIC)?
- **Valuation & Multiples:** How does the market price Indian equities across P/E and P/B multiples, and where do valuation clusters intersect with underlying Return on Equity?
- **Risk & Price Outcomes:** How do balance-sheet leverage (D/E), multi-horizon sales momentum (3Y–10Y), and fundamental efficiency relate to observed T0–T1 price performance?

---

## 📊 Data Architecture, Audit & Modeling

The foundation of the engine is built on an auditable Python ETL pipeline (`Data_Audit_and_ETL_Pipeline.ipynb`) that validates 11 raw NSE/BSE financial CSVs (4,668 rows each) and exports 11 model-ready curated CSVs (4,664 aligned entities) into `data/`, preserving all original source files:

- **Targeted Entity Exclusion:** Audited and removed exactly **4 incomplete core records** (`Tata Motors-DVR`, `Future Ent. DVR`, `Jain Irrigat-DVR`, `Supreme Engg.`) lacking core P&L metrics uniformly across all 11 files (**4,668 → 4,664**), guaranteeing 100% 1:1 row and key alignment.
- **Defective Historical Column Purge:** Quantified a scraping/duplication bug across 40 historical column pairs where `" last year"` fields duplicated current-year figures in **97.4%–98.2%** of rows. Dropped all **25 defective `" last year"` columns** while retaining **71 validated historical columns** (`preceding year`, `preceding quarter`, and `3Y/5Y/7Y/10Y back`).
- **Dead & Redundant Field Removal:** Removed `Credit rating` (100% null across all rows) and `Total Assets` (verified 100% identical to `Balance sheet total`), and verified exact value equivalence (`4,664 / 4,664`) for the duplicate quarterly metric `Operating profit preceding quarter` prior to Power Query deduplication.
- **Sentinel & Scaling Verification:** Documented exchange-code sentinel placeholders (`__NA__` in 2,314 NSE codes; `-1.0` in 463 BSE codes), confirmed monetary values in **₹ Crores**, and verified whole-number percentage scaling (`OPM` formula match rate: **99.18%**).
- **6-Table Hub-and-Spoke Power BI Model:** Consolidated the 11 curated CSVs in Power Query into a strict 1-to-1 star architecture centered on `Dim_Company` (`join_key`), radiating out to `Fact_Annual_PL`, `Fact_Quarterly_PL`, `Fact_BalanceSheet_CashFlow`, `Fact_Ratios_Metrics`, and `Fact_Target_T1`, alongside a centralized `_Measures` table and a disconnected `Dim_WaterfallSteps` helper table.
- **Independent Control-Total Reconciliation:** Reconciled Python aggregations directly against Power BI DAX outputs—confirming Total Sales (**₹17,147,348.11 Cr**), Total PAT (**₹1,509,519.49 Cr**), Total Balance Sheet (**₹55,337,561.98 Cr**), Total Debt (**₹30,505,126.49 Cr**), Median ROE (**8.20%**), and Median ROIC (**8.95%**).

### Analytical Population Eligibility Gates

Rather than silently dropping edge-case firms, explicit DAX eligibility gates govern each analytical layer:

| Population Cohort | Entity Count | % of Master | Analytical Purpose |
| :--- | :---: | :---: | :--- |
| **Master Curated Universe** | **4,664** | 100.0% | Market structure, capitalization tiers & coverage audit |
| **T0–T1 Price Eligible** | **4,663** | 99.98% | Observed price outcomes & Key Influencers analysis |
| **Financial Health Eligible** | **4,651** | 99.72% | Balance-sheet & leverage ratios (`BS Total` & `Debt` non-null) |
| **Positive Sales Universe (`Sales > 0`)** | **4,365** | 93.59% | Profitability margins without zero-denominator distortion |
| **P/E Valuation Eligible (`P/E > 0`)** | **3,626** | 77.74% | Valuation multiples & P/E–ROE density clustering |

### Data Model Schema (Power BI Model View)

![6-Table Hub-and-Spoke Data Model](images/07_data_model_schema.png)

---

## 📈 Dashboard Architecture

Designed on a standardized **1920×1080px** canvas (20px outer margins, 10px internal gutters, 8px rounded containers with unified elevation shadows, and semantic color encoding), the report pairs a persistent executive header and KPI strip with a **globally synced Pop-Out Filter Panel** (`Industry`, `Name`, `Market Cap Tier`, and `Reset Filters`). Managed via page-specific bookmarks with the **Data** property unchecked, user filter selections persist seamlessly across all five analytical pages:

1. **Executive Market Overview:** Establishes macro market scale (**4,664 companies**, **₹17.1M Cr Sales**, **₹1.5M Cr PAT**, **₹30.5M Cr Debt**), sector wealth rankings, Mega-to-Micro market-cap decomposition, systemic debt concentration, revenue-versus-margin curves, and 3Y–10Y industry growth metrics.
2. **Data Hygiene & Population Coverage:** Audits analytical population coverage side-by-side, visualizes capitalization tier weight, tracks longitudinal historical sales attrition (**86.9% at 3Y → 63.0% at 10Y**), provides entity-level NSE/BSE auditability, and walks down exact entity exclusions via a waterfall chart (**4,664 → 3,626**).
3. **Profitability & Operational Efficiency:** Tracks full income-statement conversion (**Sales → Operating Profit → EBIT → PAT**), maps industry scale against operating margins, quantifies median net margin across company size tiers, benchmarks industry ROE/ROIC via a conditional scorecard, and plots Top-50 Pareto earnings concentration.
4. **Valuation & Multiples:** Profiles market pricing (**Median P/E 33.7x**, **Median P/B 2.6x**, **Median EPS ₹2.70**), exposes P/E right-skewness, cross-tabulates **3,474 entities** in a neutral-indigo P/E × ROE Density Matrix, classifies sectors in a dynamic median-quadrant scatter plot, and unpacks valuation drivers via a decomposition tree.
5. **Risk, Leverage & T0–T1 Outcomes:** Maps industry leverage (**Median D/E 0.22x**) against observed T0–T1 returns (**-0.9% Median**), contrasts 3Y–10Y growth stability across the Top 5 sectors, and deploys Power BI's native **Key Influencers** visual to surface statistical drivers of positive T1 price outcomes.

### Global Pop-Out Filter Panel

<img src="images/06_filter_panel.png" alt="Global Pop-Out Filter Panel" width="150"/>

---

## 💡 Key Analytical Insights

- **Extreme Pareto Wealth & Earnings Concentration:** Out of **₹44.5M Cr** in total market capitalization across 4,664 firms, the **Top 100 Mega Caps alone control ~62.4%** (₹27.8M Cr). On the bottom line, just the **Top 50 companies (~1% of the universe) generate over 60%** of total corporate Profit After Tax.
- **Sectoral Debt Context:** While aggregate corporate debt reaches **₹30.5M Cr**, **Public Sector Banks (₹14.0M Cr)** and **Private Sector Banks (₹7.5M Cr)** account for nearly **70%** of the total—whereas the typical non-financial Indian corporate maintains a conservative **Median Debt-to-Equity ratio of 0.22x**.
- **Monotonic Economies of Scale:** Median Net Profit Margin declines steadily down the market-cap ladder—from **13.15% in Mega Caps**, **11.51% in Large Caps**, **10.44% in Mid Caps**, and **8.06% in Small Caps** to **4.05% in Micro Caps**—highlighting structural pricing power among larger leaders.
- **Valuation Skew & Quality-Value Pockets:** The P/E distribution exhibits a heavy speculative tail (**~565 firms trading above 100x**), proving why Median P/E (**33.7x**) is essential over arithmetic averages. Within the P/E × ROE Density Matrix, **181 companies** sit in a high-efficiency value pocket delivering **20–40% ROE below 20x P/E**.
- **Structural vs. Cyclical Growth:** Comparing 3Y–10Y horizons exposes sharp lifecycle differences—**Computers - Software - Large** maintains consistent **12.5%–15.8%** median sales growth across all four windows, whereas **Refineries** spikes to **26.9% (3Y)** from a **5.1% (10Y)** structural baseline.
- **Exploratory T0–T1 Return Attribution:** Against a selective market baseline where **~46.1%** of companies posted positive T0–T1 returns (`45.93%` excluding selected), Power BI's Key Influencers analysis identifies **`ROE Category: 80–100%`** as associated with a **2.01x lift** (>90% positive outcomes), alongside **`ROE 20–40%`** (**1.77x lift**) and **10-year sales stability (`> -0.06%`)** (**1.77x lift**).

---

## 🛠️ Technical Stack & Methodologies

**Languages, Tools & Engines:**
- **Python 3.x (`Pandas`, `NumPy`):** Multi-file ingestion, schema auditing, anomaly isolation, curated ETL, and control-total reconciliation.
- **Power BI Desktop:** Enterprise interactive dashboard design, bookmark-driven UX, and native AI visuals (Key Influencers, Decomposition Tree).
- **Power Query (M):** Thematic consolidation of 11 curated CSVs into a 6-table relational model.
- **DAX (Data Analysis Expressions):** Population eligibility gates, median aggregations, dynamic Pareto cumulative curves, valuation/ROE banding, and T0–T1 return classification.

**Methodologies & Architecture:**
- Exploratory Data Discovery & Data Hygiene Auditing via Jupyter Notebooks.
- Non-destructive ETL curation preserving raw source integrity.
- 1-to-1 Hub-and-Spoke Star Schema modeling with centralized `_Measures` governance.
- Git-based version control and reproducible portfolio documentation.

---

## 📁 Repository Structure

```text
Indian-Equities-Engine/
│
├── data/                                    # 11 Python-curated CSVs (4,664 aligned entities)
│   ├── Annual_P_L_1_curated.csv
│   ├── Annual_P_L_2_curated.csv
│   ├── Balance_Sheet_curated.csv
│   ├── cash_flow_statments_curated.csv
│   ├── other_metrics_curated.csv
│   ├── price_curated.csv
│   ├── Quarter_P_L_1_curated.csv
│   ├── Quarter_P_L_2_curated.csv
│   ├── ratios_1_curated.csv
│   ├── ratios_2_curated.csv
│   └── t1_prices_curated.csv
│
├── images/                                  # High-resolution report snapshots & architecture assets
│   ├── 01_executive_overview.jpg            # Page 1: Executive Market Overview
│   ├── 02_data_hygiene.jpg                  # Page 2: Data Hygiene & Population Coverage
│   ├── 03_profitability_efficiency.jpg      # Page 3: Profitability & Operational Efficiency
│   ├── 04_valuation_multiples.jpg           # Page 4: Valuation & Multiples
│   ├── 05_risk_leverage_outcomes.jpg        # Page 5: Risk, Leverage & T0–T1 Outcomes
│   ├── 06_filter_panel.png                  # Global Bookmark-Driven Pop-Out Filter Panel
│   └── 07_data_model_schema.png             # Power BI 6-Table Hub-and-Spoke Schema
│
├── Data_Audit_and_ETL_Pipeline.ipynb        # End-to-end Python audit, curation & reconciliation notebook
├── Indian_Equities_Engine.pbix              # Interactive 5-page Power BI Desktop report (10 MB)
└── README.md
```

---

## 📊 Visual Portfolio

### 1. Executive Market Overview
*Top 100 Mega Caps control ~62.4% of ₹44.5M Cr in total market wealth, while banking sectors account for ~70% of reported systemic debt.*

![Page 1 - Executive Market Overview](images/01_executive_overview.jpg)

### 2. Data Hygiene & Population Coverage
*Explicit eligibility gates walk the 4,664 master universe down to 4,365 active operating firms (`Sales > 0`) and 3,626 P/E-eligible entities while quantifying 3Y–10Y historical attrition.*

![Page 2 - Data Hygiene and Population Coverage](images/02_data_hygiene.jpg)

### 3. Profitability & Operational Efficiency
*Median net profit margin declines steadily from 13.15% in Mega Caps to 4.05% in Micro Caps, while the Top 50 firms generate over 60% of aggregate corporate PAT.*

![Page 3 - Profitability and Operational Efficiency](images/03_profitability_efficiency.jpg)

### 4. Valuation & Multiples
*Right-skewed P/E multiples (Median 33.7x) paired with a 3,474-company P/E × ROE density matrix isolate high-efficiency value pockets below 20x earnings.*

![Page 4 - Valuation and Multiples](images/04_valuation_multiples.jpg)

### 5. Risk, Leverage & T0–T1 Outcomes
*Connects conservative corporate leverage (Median D/E 0.22x) and 3Y–10Y sector growth trajectories to observed T0–T1 returns, highlighting `ROE 80–100%` at a 2.01x positive-return lift.*

![Page 5 - Risk, Leverage and T0-T1 Outcomes](images/05_risk_leverage_outcomes.jpg)

---

## 🚀 How to Explore Locally

To interact with the full dashboard, synced filter drawer, and DAX measures on your machine:

1. **Clone or download** this repository to your local machine.
2. Install **Microsoft Power BI Desktop** (Windows, free).
3. Open **`Indian_Equities_Engine.pbix`** directly—all 11 curated datasets are already imported and modeled inside the file for instant offline exploration.
4. *(Optional)* To refresh queries against the local CSVs in `data/`, go to **Transform data → Data source settings → Change source** and point to your local `data/` directory.
5. *(Optional)* Open **`Data_Audit_and_ETL_Pipeline.ipynb`** in Jupyter Notebook to review the full Python data audit, anomaly checks, and Power BI control-total reconciliation.

---

## ⚠️ Analytical Scope & Disclaimer

All T0–T1 price comparisons and Key Influencers lift multipliers reflect **exploratory statistical associations** within the observed dataset—not causal proof or a validated forecasting model. Because the calendar interval between T0 and T1 is undocumented in the source files, observed returns are intentionally not annualized. This project is built as an exploratory financial analytics and decision-support system, not a recommendation to buy or sell securities.

---

© 2026 Rudresh Kalgutkar. All Rights Reserved.
