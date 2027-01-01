# Day 3 — Missing Values and Imputation

## Why missing values matter
Real datasets contain blanks when information was not collected or recorded. Inspect missingness before choosing a treatment.

    import pandas as pd
    import numpy as np

    df = pd.DataFrame({
        "age": [21, 25, np.nan, 30, 28],
        "salary": [25000, 40000, 35000, np.nan, 45000],
        "city": ["Pune", "Delhi", "Pune", None, "Mumbai"]
    })

## Detect missing values

    df.isna()
    df.isna().sum()
    df.isna().mean() * 100
    df.info()

The first two commands show locations and counts. The third calculates the percentage missing in each column.

## Remove missing rows or columns

    df.dropna()
    df.dropna(subset=["age"])
    df.dropna(axis=1, how="all")

Dropping data can lose useful information. Inspect the pattern and reason before removing anything.

## Fill missing values

    df["age"] = df["age"].fillna(df["age"].median())
    df["salary"] = df["salary"].fillna(df["salary"].median())
    df["city"] = df["city"].fillna(df["city"].mode()[0])

For numeric columns, the mean may work when values are fairly symmetric and not dominated by outliers; the median is more robust to skew and outliers. For categorical columns, the mode or an explicit Unknown category may be suitable.

## Verify

    print(df.isna().sum())
    print(df)

## Important ML rule: avoid data leakage
Calculate imputation values from the training data only. Do not calculate a median using the full dataset before splitting. In ML projects, use a scikit-learn Pipeline with SimpleImputer where appropriate.

## Practice
1. Create numeric and categorical columns with missing values.
2. Display missing counts and percentages.
3. Fill one numeric column with its median and one categorical column with its mode.
4. Compare the DataFrame before and after treatment.
5. Explain why computing the median before the train/test split can cause leakage.

## Key takeaway
Detect first, understand the missingness, choose a justified strategy, and fit preprocessing only on training data.