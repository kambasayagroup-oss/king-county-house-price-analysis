# King County House Price Analysis

## Overview
What influences house prices, and how well can we estimate them? This IBM Data Analyst Professional Certificate project, rebuilt in Google Colab, uses a course scenario involving a Real Estate Investment Trust.

## Data
21,613 home sales in King County, USA (May 2014 to May 2015), from the Kaggle dataset "House Sales in King County, USA".

## Steps
1. Removed the ID column and 17 records with implausible bedroom or bathroom values
2. Explored the data with statistics and charts
3. Compared regression models using an 80/20 train-test split

## Key Findings
- Living area, grade and above-ground area had the strongest correlations with price
- Waterfront homes (under 1% of sales) had a median price about 3x that of other homes
- Larger homes tended to cost more, but prices varied widely

## Model Results (test data)
| Model | R² |
|---|---|
| Linear Regression | 0.652 |
| Ridge Regression | 0.652 |
| Polynomial + Ridge | 0.727 |

## Tools
Python, Pandas, Matplotlib, Seaborn, Scikit-learn
