# FMCG Stockout Risk Prediction — project notes

**Industry context:** PND (Pak National Distributors), Multan.

A stockout occurs when available inventory cannot meet demand. The proposed system aims to identify products with elevated stockout risk early enough for a human planner to review replenishment.

## Proposed features
Recent daily/weekly sales, average demand, current stock, days of inventory cover, supplier lead time, promotion activity and seasonal indicators.

## Why Random Forest?
A Random Forest trains multiple decision trees on bootstrap samples and random feature subsets. Classification aggregates tree votes. It can represent nonlinear patterns and feature interactions. It is a reasonable candidate for tabular inventory data, but should be compared with simpler baselines and evaluated on unseen data.

## Pipeline
Problem definition → authorized data acquisition → exploratory analysis → cleaning → time-aware train/validation/test split → feature engineering → Random Forest training → precision/recall/F1 and confusion matrix → interpretation → decision-support artifact.

## Data limitation
No PND operational data was supplied. The bundled CSV is synthetic and only illustrates a schema. Do not claim it represents PND or report synthetic-demo metrics as business results.

## Intended value
Inventory analysts and replenishment planners could use a validated risk score to prioritize review. It should support, not automatically replace, human decisions.

## Risks
Demand shifts, promotions, supplier delays, inaccurate stock records, class imbalance and data leakage can degrade performance. Use authorized records, access controls and ongoing monitoring.
