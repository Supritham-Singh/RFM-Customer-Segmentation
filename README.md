# Customer Segmentation using RFM Analysis & K-Means

## Overview
This project performs customer segmentation using transactional retail data. 
It applies RFM (Recency, Frequency, Monetary) analysis, K-Means clustering, 
and a baseline regression model to understand and predict customer value.

## Dataset
- Source: Online Retail Dataset
- Level: Transaction-level data
- Size: ~500K transactions

## Key Steps
1. Data cleaning and preprocessing
2. RFM feature engineering
3. Quantile-based RFM scoring
4. Customer segmentation using K-Means (Elbow Method)
5. Segment interpretation and business insights
6. Baseline regression model to predict monetary value

## Results
- Identified 4 customer segments:
  - Champions
  - Potential Loyalists
  - At Risk
  - Lost Customers
- Regression model explains ~50% of variance in customer spending using Recency and Frequency.

## Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib

## Key Learnings
- Handling skewed transactional data
- Avoiding data leakage in predictive modeling
- Interpretable customer segmentation
- Translating analytics into business actions
