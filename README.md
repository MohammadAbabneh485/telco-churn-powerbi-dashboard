# 📊 Telco Customer Churn — Power BI Dashboard

An interactive Power BI dashboard analyzing customer churn for a telecommunications company. The project covers exploratory data analysis (EDA), risk segmentation, service impact analysis, and AI-driven retention strategy recommendations — built with a custom professional design system ("Midnight Ocean").

---

## 🎯 Project Overview

Customer churn is one of the most costly problems for subscription-based businesses. This project analyzes a dataset of **7,043 customers** to identify who is churning, why, and what actions can reduce it.

**Key headline metrics:**
| Metric | Value |
|---|---|
| Total Customers | 7,043 |
| Overall Churn Rate | 26.54% |
| Total Churned Revenue | $2.86M |
| Lost Monthly Recurring Revenue | $139.13K |
| Avg Monthly Revenue | $64.76 |

---

## 🔍 Key Insights

- **Contract type is the strongest churn driver.** Month-to-month customers churn at **42.7%**, compared to just **2.8%** for two-year contracts — a **6.32x** increase in churn likelihood (identified via Power BI's Key Influencers AI visual).
- **Fiber optic customers churn more.** 41.9% churn rate vs. 19% for DSL customers.
- **Missing add-on services correlate with churn.** Customers without Online Security, Tech Support, Online Backup, or Device Protection all show churn rates around **39–42%**, well above the 26.54% overall average.
- **Early tenure is the highest-risk period.** Among churned Month-to-month customers, 380 out of 740 (51%) left within their very first month.
- **Payment method matters.** Electronic check users show a noticeably higher churn rate than customers using automatic bank transfer, credit card, or mailed check.
- **A 10% reduction in churn** among the highest-risk Month-to-month segment translates to an estimated **$286K** in potential revenue saved (via the dashboard's interactive what-if simulator).

---

## 📑 Dashboard Structure (3 Pages)

### 1. Overview
KPI summary cards, churn distribution by tenure group, churn rate by contract type, and a risk heatmap matrix combining tenure and monthly charges to instantly highlight the highest-risk customer segments.

### 2. Services & Payment Analysis
Deep dive into how internet service type, add-on services (Online Security, Tech Support, Online Backup, Device Protection), streaming subscriptions, and payment method relate to churn.

### 3. Retention Strategy
AI-powered Key Influencers and Top Segments analysis, an interactive "Churn Reduction" what-if simulator estimating potential revenue saved, a prioritized table of the highest-risk Month-to-month segments, and strategic recommendations for customer retention.

---

## 🎨 Design System — "Midnight Ocean"

A custom color system was built to make the dashboard's insights readable at a glance, replacing Power BI's default palette with semantic colors:

| Role | Color | Hex |
|---|---|---|
| Safe / No Churn | Teal | `#00A9A5` |
| Risk / Churn | Coral | `#FF6B6B` |
| Primary / Headers | Deep Navy | `#0B3D91` |
| Mid-risk (heatmap) | Amber | `#FFB020` |
| Body Text | Slate | `#1B2430` |
| Canvas Background | Light Gray | `#F5F7FA` |

The full theme is available as an importable Power BI theme file: [`powerbi/Midnight_Ocean_Theme.json`](powerbi/Midnight_Ocean_Theme.json).

---

## 🛠️ Tools & Methods

- **Python** (pandas, matplotlib, seaborn) — exploratory data analysis and data cleaning
- **Power BI Desktop** — data modeling, DAX measures, interactive visuals
- **DAX** — custom measures (Churn Rate %, Tenure Group, Charges Group, sort columns) and conditional-formatting heatmaps
- **Power BI Key Influencers & Top Segments (AI visuals)** — automated driver and segment analysis for churn

---

## 📂 Repository Structure

```
telco-churn-powerbi-dashboard/
│
├── README.md
├── data/
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.csv   (raw source data)
│   └── Telco_Customer_Churn_Cleaned.csv        (cleaned data used in the dashboard)
├── notebooks/
│   ├── telco-churn_EDA.ipynb   (Jupyter/Colab notebook — includes saved output charts & tables)
│   └── telco-churn_EDA.py     (plain-script version of the same analysis)
├── powerbi/
│   ├── telco-churn_Dashbords.pbix
│   └── Midnight_Ocean_Theme.json
└── screenshots/
    ├── page1_overview.png
    ├── page2_services.png
    └── page3_retention.png
```

---

## 📸 Screenshots

### Page 1 — Overview
![Overview](screenshots/page1_overview.png)

### Page 2 — Services & Payment Analysis
![Services Analysis](screenshots/page2_services.png)

### Page 3 — Retention Strategy
![Retention Strategy](screenshots/page3_retention.png)

---

## 🚀 How to Use

1. Clone this repository
2. Open `powerbi/telco-churn_Dashbords.pbix` in Power BI Desktop
3. (Optional) Import `powerbi/Midnight_Ocean_Theme.json` via **View → Themes → Browse for themes** to apply the custom color system
4. Explore the three report pages using the slicers on the right of each page

---

## 📌 Dataset & EDA Notes

- `data/WA_Fn-UseC_-Telco-Customer-Churn.csv` — the original raw dataset (source: [IBM Sample Data / Kaggle Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)), before cleaning.
- `data/Telco_Customer_Churn_Cleaned.csv` — the cleaned dataset used to build the dashboard (7,043 rows, 21 columns: demographics, account info, subscribed services, billing, and churn status). Produced by running the EDA script below on the raw file.
- `notebooks/telco-churn_EDA.ipynb` — the original Colab/Jupyter notebook with saved outputs (charts and tables rendered inline). **Recommended entry point** — GitHub renders this file directly with all outputs visible, no need to run anything.
- `notebooks/telco-churn_EDA.py` — the same analysis exported as a plain Python script, for anyone who prefers running it from the terminal.
- Both scripts convert `TotalCharges` to numeric, map `SeniorCitizen` to Yes/No, fill missing values, check for duplicates, and export the cleaned CSV above.
- **Note:** the `.py` version uses `display()`, which is a Jupyter/IPython function. If running it as a plain script outside Jupyter (e.g. via terminal), replace `display(...)` calls with `print(...)`.

---

## 🔮 Possible Next Steps

- Add page-to-page navigation buttons with transition animations
- Extend the retention simulator with per-segment revenue impact
- Automate the EDA script to run as part of a scheduled data-refresh pipeline
