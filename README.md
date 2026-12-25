# Retail Store Analysis

A Python notebook compares store size, item availability, customer counts, and recorded sales across retail locations.

## Question
How do store area and product availability relate to customer counts and sales?

## Data
`Stores.csv` contains 896 stores and 5 fields: store ID, area, items available, daily customer count, and sales. The dataset source is not cited, and the sales unit is not specified.

## Method
The notebook checks missing values and outliers, groups stores by area-derived size, and compares the numeric fields and their correlations.

## Results
The saved notebook reports mean store area of 1,485.4, mean item availability of 1,782, mean daily customer count of 786.4, and mean sales of 59,351.3. Median sales are 58,605.0. Medium is the largest derived size group, with 419 of 896 stores.

## Tools
Python, pandas, Matplotlib, Seaborn, Jupyter Notebook.

## Files and run instructions
- [Notebook](sales-analysis.ipynb)
- [Dataset](Stores.csv)

Open the notebook in Jupyter and point its input cell to `Stores.csv`. The repository contains charts in the notebook, not a separate Power BI dashboard.
