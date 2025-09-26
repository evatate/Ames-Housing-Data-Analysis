# CS70 Portfolio Project: Linear Regression

**Recreated project based on Dartmouth CS70 coursework**

## Overview
This project demonstrates applied data modeling concepts (linear regression, residual analysis, prediction) similar to other assignments I completed in CS70.  
The goal is to predict housing prices using linear regression and evaluate model performance.

## Tech Stack
- Python
- pandas, NumPy
- scikit-learn
- matplotlib / seaborn

## Features
- Load housing dataset
- Train/test split
- Fit linear regression model
- Visualize residuals
- Evaluate model with RMSE and R² score

## Key Results

### Top Price Predictors
- Garage construction year (negative impact)
- Garage presence (positive impact)
- Above ground living area (positive impact)

### Model Validation
- No overfitting (train-test gap: -0.119)
- Residuals normally distributed
- 95.4% predictions within the acceptable range

## How to Run
1. Install requirements:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```
