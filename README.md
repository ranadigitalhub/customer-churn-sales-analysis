# Customer Churn & Sales Trend Analysis (E-commerce)

End-to-end analysis of an e-commerce sales dataset to find **revenue trends**, **top customer segments** and **customers at risk of churning**, using Python.

## Objective
Answer five business questions:
1. How does revenue change over time, and is there seasonality?
2. Which categories and countries bring the most revenue?
3. Who are the top customer segments (RFM analysis)?
4. How well do we retain customers (cohort analysis)?
5. Which customers are likely to churn, and why?

## Dataset
The notebook generates a **simulated e-commerce transaction dataset** (about 57,000 rows, 3,000 customers, 2024-2025, fixed random seed so results are reproducible). It has the same structure as real retail data: invoice, date, customer, country, category, quantity and unit price, plus a few duplicate and return rows to practise cleaning.

To use a real dataset (for example the UCI *Online Retail* CSV), set `USE_REAL_DATA = True` in the notebook and map the column names in `COLUMN_MAP`.

## What is inside the notebook
| Part | Content |
|------|---------|
| Cleaning and KPIs | duplicates, returns, revenue, orders, average order value |
| Sales trends | monthly revenue, moving average, MoM growth, seasonality, day/hour heatmap |
| Product and country analysis | category share, country revenue, category x country heatmap |
| RFM segmentation | 6 customer segments, Pareto analysis, top customers |
| Cohort analysis | monthly retention heatmap |
| Churn analysis | 90-day churn definition, churn by recency/frequency/segment |
| Churn prediction | Logistic Regression and Random Forest, ROC-AUC, confusion matrix, feature importance |
| Final dashboard | insights, recommendations and limitations |

## Key findings (default dataset)
- Revenue has a clear **Nov-Dec peak** in both years.
- **Electronics brings about 48%** of revenue.
- The **top 20% of customers generate about 60%** of revenue.
- **Champions are about 12% of customers but about 34% of revenue.**
- Only about **46% of customers return in the month after their first purchase**.
- About **61%** of customers churned in the 90 days after the cutoff date. **Recency** is the strongest churn signal.
- Both churn models reach an **ROC-AUC of about 0.92**.

## Recommendations
- Run win-back campaigns for "At Risk" customers before they pass 60-90 days of inactivity.
- Reward Champions with loyalty and referral offers.
- Offer a second-purchase incentive within 30 days of a customer's first order.
- Prepare stock and campaigns before the Nov-Dec peak.
- Use the churn model to rank customers and spend the retention budget on high-value, high-risk customers first.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook Customer_Churn_Sales_Analysis.ipynb
```
You can also upload the notebook to Google Colab and use **Runtime -> Run all**.

## Tech stack
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## Author
Rana Ranjeet Kumar Chaurasiya
