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

### Telco Customer Churn
- Overall churn rate: **approximately 26.54%**.
- Overall retained-customer rate: **approximately 73.46%**.
- Contract type, payment method, senior-citizen status, and tenure are explored as churn segmentation dimensions.
- Month-to-month contracts and electronic-check payment users are important groups for further investigation.

These are observed associations, not evidence that an individual attribute causes churn.

### Online Retail II
Monthly cohorts are defined using each customer's first observed purchase month. Retention is calculated relative to that cohort's own first month, so each valid cohort starts at 100%. The heatmap compares repeat purchasing across cohorts and months since first purchase.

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
