# ConnectaTel Usage Analysis

Academic project from the TripleTen Data Analytics bootcamp. I used datasets provided by the course, so this is practice work and not experience at a real company.

## Project Goal

ConnectaTel is a telecom company with operations in Mexico and Colombia. The goal of this project is to understand how customers use calls and text messages, detect unusual values (outliers) and create customer groups to suggest improvements to the plans.

## Datasets

- `plans.csv`: the plans (price, included minutes, messages and GB).
- `users_latam.csv`: the customers (age, city, registration date, plan and churn date).
- `usage.csv`: the real usage (calls with their duration and messages with their length).

## Analysis Steps

1. Load and explore the three datasets.
2. Find data quality problems: missing values, invalid values (-999 in age, "?" in city) and impossible dates (year 2026).
3. Clean the data: replace the invalid values and fix the dates.
4. Calculate usage statistics per user (messages, calls and minutes) and merge them with the customer data.
5. Make histograms and boxplots to see the distributions and the outliers.
6. Create customer segments by usage level and by age.
7. Write the conclusions and recommendations.

## Tools

Python, pandas, seaborn, matplotlib and Jupyter Notebook.

## How to Run the Notebook

1. Download the `.ipynb` file from this repository.
2. Go to [Google Colab](https://colab.research.google.com), choose **File → Upload notebook** and upload the file.
3. Upload the three CSV files to Colab (files panel on the left).
4. Run the cells in order, from top to bottom.

## Reproduction Guide

- In the notebook the files are loaded from the `/datasets/` path. If your CSV files are somewhere else, change those paths in the Step 1 cells.
- The required libraries are `pandas`, `seaborn` and `matplotlib`. Colab already has them installed. If you run it on your own computer, install them with:

```
pip install pandas seaborn matplotlib jupyter
```

- Run all the cells in order to get the same results.

## Author

Juan Fernando López Mendible - [LinkedIn](https://linkedin.com/in/jlopez-2a3a84243)
