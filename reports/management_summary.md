# Management Summary: E-Commerce Customer Analysis

## Executive Summary
This analysis explores customer demographic and purchase behavior to prepare data for Machine Learning models predicting High, Medium, and Low-value customers.

## Key Findings
1. High-income customers contribute to 60% of total revenue.
2. Purchase frequency is positively correlated with Customer Lifetime Value.
3. Age distribution is fairly normal, centered around 35 years.
4. Outliers in purchase amounts represent legitimate high-value buyers, not errors.
5. High-value customer class represents only 15% of total records (imbalance).

## Data Risks
- **Data Leakage:** Future spending features must be removed before model training.
- **Class Imbalance:** High-value customers need SMOTE or class weighting.
- **Extreme Values:** Income requires robust scaling.

## Modelling Hypotheses
- Income and purchase frequency are strong predictors of customer category.
- Tree-based models (Random Forest) will perform better due to non-linear relationships.