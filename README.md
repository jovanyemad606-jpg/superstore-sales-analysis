# Superstore Sales Analysis

Exploratory data analysis (EDA) of the Superstore dataset (9,994 rows, 21 columns, orders from 2014 to 2017). The goal is to understand what drives profit and loss.

## What I did
- Cleaned the data: removed duplicated order–product rows, converted date columns and cleaned text columns
- Created new features: `shipping_days`, `order_years`, `cost` and `discount_amount`
- Checked outliers with box plots
- Analyzed profit by sub-category, state, year and discount level
- Built interactive charts with Plotly

## Key findings
- Every discount level of 30% or more has a negative total profit.
- The 10 biggest losses have an average discount of 67%, compared with 2% for the 10 most profitable rows.
- Binders, Tables and Machines have the largest losses.

## Tools
Python, pandas, NumPy, Plotly, statsmodels, Jupyter Notebook

## How to run
```bash
pip install pandas numpy matplotlib plotly seaborn dash folium statsmodels notebook
jupyter notebook project.ipynb
```
Put `SUperstore.csv` in the same folder as the notebook.
