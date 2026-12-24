# Customer Shopping Behavior Analysis

## Overview
An exploratory data analysis (EDA) of 50,000 e-commerce customers, aimed at understanding spending behavior and identifying customers at risk of churn.

## Objectives
- Describe the main customer characteristics.
- Identify the factors related to customer spending.
- Explore the factors associated with churn risk.
- Provide data-driven business recommendations.

## Dataset
50,000 customers and 53 features, including demographics, purchase history, loyalty tier, satisfaction and complaints.
Source: [E-Commerce Customer Segmentation (Kaggle)](https://www.kaggle.com/datasets/datascikhan/e-commerce-customer-segmentation-2026)

## Methodology
1. **Data cleaning:** handled missing values, checked duplicates and data types, and dropped a column with more than 50% missing values.
2. **Univariate analysis:** explored the distribution of individual features.
3. **Bivariate analysis:** examined relationships between pairs of features.
4. **Multivariate analysis:** studied combined effects using a correlation heatmap and grouped charts.

## Key Findings
- Diamond-tier customers (41%) account for 76% of total spending.
- The average churn risk score rises from about 22 to 46 after 90 days without a purchase.
- Dissatisfied customers with many complaints have the highest churn risk.
- Age, gender and income show little or no relationship with spending.
  
  ![Total spending by loyalty tier](loyalty_spending.png)

  ![Churn risk by time since last purchase](churn_risk.png)

  ![Churn risk by satisfaction and complaints](satisfaction_churn.png)


## Recommendations
- Contact customers before they reach 90 days of inactivity.
- Prioritize retaining Diamond-tier customers.
- Resolve complaints quickly, especially for dissatisfied customers.

## Limitations
The data appears to be synthetic, so the results may not reflect real customer behavior. It has no season or subscription columns.

## Tools
Python, Pandas, Matplotlib, Seaborn, Google Colab

## Files
- `analysis.ipynb`: the full analysis with code, charts and insights.





