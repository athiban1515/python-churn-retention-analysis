# Customer Churn and Retention Analysis Using Python

## Project Overview

This project explores customer churn and repeat-purchase retention through two independent case studies using Python.

1. **Customer Churn Analysis — Telco Customer Churn:** examines customer-level churn patterns, compares churn across customer segments, and includes an introductory logistic-regression model.
2. **Customer Retention Analysis — Online Retail II (2010–2011):** uses transaction data to build monthly customer cohorts and measure repeat-purchase retention over time.

> **Note:** These datasets represent different businesses and different outcomes. Telco churn and retail repeat-purchase retention are analyzed separately and are not combined.

## Business Questions

### Case Study 1: Telco Customer Churn
- What is the overall churn and retention rate?
- How does churn vary by contract type and payment method?
- How do churn patterns differ across demographic groups and customer tenure?
- Which contract and payment-method combinations have higher observed churn?
- How can a basic model help prioritize customers for further review?

### Case Study 2: Online Retail II
- When did each customer's first observed purchase occur?
- How many customers returned in subsequent months?
- How does retention differ across monthly acquisition cohorts?
- What patterns can be identified in the cohort-retention heatmap?

## Tools and Libraries

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- OpenML
- Jupyter Notebook

## Project Workflow

1. Load and inspect both datasets.
2. Review data types, missing values, duplicates, and data quality.
3. Clean and prepare the data for each analysis.
4. Perform exploratory data analysis and customer segmentation.
5. Calculate churn and retention rates for the Telco dataset.
6. Build monthly customer cohorts and calculate repeat-purchase retention for Online Retail II.
7. Visualize findings with charts and a cohort heatmap.
8. Fit and evaluate an introductory logistic-regression model.
9. Summarize findings, recommendations, and limitations.

## Key Findings
## Customer Churn & Retention Analysis

This project provides a descriptive analytics workflow (without machine learning models) examining customer churn and repeat-purchase retention across two distinct datasets: **Telco Customer Churn** and **Online Retail (2010–2011)**. Because the two datasets represent different business models and retention definitions, they are cleaned and analyzed separately.

---

### Datasets & Scope

* **Telco Customer Churn:** OpenML dataset `42178` containing `7,043` rows and `20` columns focused on subscription churn (`Churn` = `"Yes"` / `"No"`).
* **Online Retail (2010–2011):** UCI Online Retail II Excel workbook (`541,910` raw transaction lines) used for monthly cohort repeat-purchase retention analysis across `13` analysis months (`2010-12` through `2011-12`).

---

### Key Findings

#### 1. Telco Customer Churn
* **Overall Churn Rate:** Out of `7,043` records, `5,174` (`73.46%`) were retained and `1,869` (`26.54%`) churned.
* **Contract Length:** Churn decreases sharply with longer contract terms:
  * **Month-to-month:** `42.7%` churn (`57.3%` retained)
  * **One year:** `11.3%` churn (`88.7%` retained)
  * **Two year:** `2.8%` churn (`97.2%` retained)
* **Demographics (Senior Citizen Status & Gender):** Senior citizens (`SeniorCitizen = 1`) churn at a much higher rate than non-seniors (`SeniorCitizen = 0`) across both genders, with only minor differences between female and male customers within each group:
  * **Female Senior Citizens:** `42.25%` churn (`0.423` proportion)
  * **Male Senior Citizens:** `41.11%` churn (`0.411` proportion)
  * **Female Non-Seniors:** `23.94%` churn (`0.239` proportion)
  * **Male Non-Seniors:** `23.28%` churn (`0.233` proportion)
* **Data Quality & Tenure Notes:** Coercing `TotalCharges` to numeric surfaced `11` missing values, all among customers with `tenure == 0` and `Churn == "No"`. The dataset also contains `22` duplicate rows and no customer ID column. Tenure is plotted month-by-month, while multi-feature breakdowns (such as payment method and internet/add-on services) and churn-by-tenure summary tables remain areas for further expansion.

#### 2. Online Retail Cohort Retention (2010–2011)
* **Filtering & Scope:** After dropping rows with missing `Customer ID` or `InvoiceDate`, removing cancelled invoices (starting with `"C"`), and retaining positive `Quantity` and `Price`, the working dataset comprises `397,885` purchase lines, `4,338` unique customers, and `13` analysis months (`2010-12` to `2011-12`).
* **Cohort Normalization Fix:** Earlier cohorts are normalized against each cohort's initial purchase-month size (`CohortIndex == 1`) rather than the first calendar-month column, resolving missing and distorted retention ratios.
* **Repeat-Purchase Behavior:**
  * Retention drops markedly from Month 1 (`CohortIndex = 1` at `1.0` / `100%`) to Month 2 (`CohortIndex = 2`), ranging from `0.111` (`11.1%`) for the `2011-11` cohort to `0.366` (`36.6%`) for the `2010-12` cohort.
  * Earlier cohorts (such as `2010-12` and `2011-01`) show stronger multi-month repeat activity over time (for example, `2010-12` reaches `0.503` at `CohortIndex = 12` and `0.266` at `CohortIndex = 13`), reflecting longer tracking windows and year-end/seasonal purchasing.
  * Later diagonal entries reflect partial or truncated period coverage (such as `2011-02` at `CohortIndex = 11` with `0.068` and `2011-04` at `CohortIndex = 9` with `0.073`).

---

### Business Recommendations

* **Encourage Longer Contract Commitments:** Offer targeted incentives (such as introductory discounts, waived fees, or bundled add-ons) to shift month-to-month subscribers (`42.7%` churn) toward one-year (`11.3%` churn) or two-year (`2.8%` churn) agreements.
* **Audit Senior-Citizen Experience:** With senior-citizen churn above `41%` for both men and women versus roughly `23–24%` for non-seniors, review billing clarity, pricing tiers, support touchpoints, and service bundles for older customers.
* **Improve Early Repeat-Purchase Conversion:** Because most retail cohorts lose a large share of initial buyers by `CohortIndex = 2`, introduce post-first-order retention touchpoints (such as replenishment reminders, onboarding follow-ups, or second-order incentives).
* **Expand Diagnostic Coverage:** Add breakdowns for `PaymentMethod`, `InternetService`, add-on services, and revenue/order metrics, and verify/deduplicate the `22` duplicate Telco rows before finalizing production recommendations.

## Repository Structure

```text
python-churn-retention-analysis/
├── README.md
├── notebooks/
│   └── Customer_Churn_and_Retention_Analysis.ipynb
├── data/
│   └── README.md
├── images/
│   └── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

1. Clone this repository.
2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Start Jupyter:

   ```bash
   jupyter notebook
   ```

4. Open `notebooks/Customer_Churn_and_Retention_Analysis.ipynb` and run the cells from top to bottom.

The notebook retrieves the datasets from their source repositories, so an internet connection is required.

## Data Sources

- **Telco Customer Churn:** OpenML dataset [42178](https://www.openml.org/d/42178).
- **Online Retail II:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii).

See [data/README.md](data/README.md) for dataset details.

## Limitations

- The Telco dataset provides a churn label but not a complete customer-event timeline for historical survival analysis.
- Retail cohorts use the first purchase observed in the available dataset period; customers may have purchased before the period begins.
- The logistic-regression model uses a limited set of numeric features and is an introductory baseline, not a production-ready churn model.
- The 70% risk threshold in the notebook is illustrative. A real intervention threshold should reflect business costs and the trade-off between missed churners and false alerts.
- The analysis identifies patterns and associations; recommendations require validation with additional business context.

## Conclusion

This project demonstrates practical Python data-analyst skills, including data loading, inspection, cleaning, transformation, exploratory analysis, customer segmentation, cohort analysis, visualization, and introductory predictive modeling.
