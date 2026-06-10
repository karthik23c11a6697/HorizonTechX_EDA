# Task 3 - Data Analysis and EDA
## Horizon TechX Internship

I did this analysis on the Titanic dataset. I chose it because it has real missing values,
a mix of column types, and a meaningful target variable (Survived).

## Dataset
Titanic passenger data — 891 rows, 12 columns originally.
Source: https://github.com/datasciencedojo/datasets/blob/master/titanic.csv

## Files
- `EDA.ipynb` — main notebook with all code, graphs, and observations
- `dataset.csv` — the Titanic dataset
- `EDA_Report.pdf` — written report with graphs and conclusions
- `graph1.png` to `graph5.png` — individual graph exports

## How to run

```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook EDA.ipynb
```

## What I found
- Only 38.4% of passengers survived overall
- Female survival rate (74.2%) was almost 4x higher than male (18.9%)
- 1st Class passengers survived at 63% vs 24.2% for 3rd Class
- Age was less important than I expected — gender and class were the main factors

## Tools used
Python, Pandas, NumPy, Matplotlib, Seaborn
