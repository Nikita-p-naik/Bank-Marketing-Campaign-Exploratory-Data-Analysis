# 🏦 Bank Marketing Campaign — Exploratory Data Analysis

A 10-phase EDA on a Portuguese bank's telemarketing campaign data — uncovering what drives clients to subscribe to a term deposit, from hidden missing values to engineered predictive features.

## 📊 Overview

This project performs a deep, structured exploratory data analysis on the **Bank Marketing dataset** (41,188 client records, 21 columns), where the goal of the original campaign was to get clients to subscribe to a **term deposit** (target column `y`). Built entirely in **Python with Pandas, NumPy, Matplotlib, and Seaborn**, the notebook goes well beyond a basic EDA — surfacing disguised missing values, data-leakage risks, and actionable business patterns.

## 🔍 Phases Covered

1. **Data Collection & Loading** — Import libraries and load the raw dataset
2. **Data Understanding** — Shape, dtypes, column categories, target balance, summary stats
3. **Data Quality Assessment** — Hidden `'unknown'` placeholders, duplicate rows, the suspicious `pdays = 999` placeholder, outlier screening
4. **Data Cleaning** — Remove duplicates, split `pdays` into a flag + clean numeric column, handle `'unknown'` categories, fix data types, cap outliers
5. **Univariate Analysis** — Distributions of age, call duration, job, education, marital status, contact method, and previous campaign outcome
6. **Bivariate/Multivariate Analysis** — Subscription rate by job, education, age, call duration, marital status, contact method, and month
7. **Feature Relationships & Correlation** — Correlation heatmaps, redundancy between economic indicators, combined-feature effects
8. **Outlier & Anomaly Detection** — Deep dive into clients called 20+ times and very long calls, and what they mean for subscription rates
9. **Feature Engineering** — `age_group`, `total_contacts`, `high_value_lead` flag, and one-hot encoding for ML-readiness
10. **Summary & Conclusion** — Key insights, caveats, and suggested next steps for modeling

## 🔑 Key Insights

- The target is **imbalanced**: only ~11.3% of clients subscribed to a term deposit.
- No standard (NaN) missing values, but `'unknown'` is used as a hidden placeholder — worst in `default` (~21%).
- `pdays = 999` is a disguised placeholder for "never contacted before," not a real day count — split into a flag + clean column.
- **Call `duration` is the strongest predictor of subscription but is a classic data-leakage feature** — it's only known after the call happens, so it can't be used for real-world prediction.
- **Economic indicators** (`emp.var.rate`, `euribor3m`, `nr.employed`) are strongly negatively correlated with subscription — but also highly redundant with each other.
- **Students and retirees** subscribe at notably higher rates than working-age clients; **blue-collar** clients subscribe least.
- Clients with a **successful previous campaign outcome** combined with **cellular contact** form a "high-value lead" segment with a dramatically higher subscription rate.
- Clients called **20+ times** actually subscribe *less* — repeated calling doesn't help and may indicate wasted effort.
- Contact volume peaked in **May**, but May had one of the *lowest* subscription rates — quality/targeting mattered more than volume.

## 🛠️ Tools & Libraries

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📁 Repository Contents

| File | Description |
|------|--------------|
| `Bank_Marketing_EDA.ipynb` | Jupyter notebook containing the full 10-phase EDA |
| `bank-additional-full_data.csv` | Raw input dataset |
| `bank_marketing_cleaned.csv` | Cleaned dataset (post Phase 4) |
| `bank_marketing_eda_final.csv` | Final dataset with engineered features, ready for modeling |
| `README.md` | Project documentation (this file) |

## 🚀 How to Use

1. Clone or download this repository.
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook Bank_Marketing_EDA.ipynb
   ```
4. Run the cells in order — each phase includes markdown explanations, decisions, and insights alongside the code.

## ⚠️ Caveats

- This dataset reflects **one bank's campaign** in a specific time period — patterns (like the "May slump") may not generalize to other campaigns.
- `duration` must be dropped before building any model meant to predict outcomes *before* a call happens, to avoid data leakage.
- Some categories (e.g. `illiterate` education) are very small, so rates calculated for them should be treated with caution.

## 🔮 Suggested Next Steps

1. Build a predictive model (e.g. logistic regression or decision tree) using the engineered features — excluding `duration`.
2. Test the `high_value_lead` flag as a targeting rule for future campaigns.
3. Investigate the May contact spike further.
4. Apply feature selection to address redundancy among the economic indicators.

## 📄 License

This project is open for educational and portfolio use.
