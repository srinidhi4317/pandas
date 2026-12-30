# Pandas Basics 03 — Missing Values, Duplicates, and Summary Statistics

## 1. Detect missing values

```python
import pandas as pd

df = pd.DataFrame({
    "age": [20, None, 22, 21],
    "score": [80, 75, None, 90]
})

df.isna()
df.isna().sum()
df.notna().sum()
```

## 2. Handle missing values

```python
df.dropna()                         # remove rows containing missing values
df["age"] = df["age"].fillna(df["age"].median())
df["score"] = df["score"].fillna(df["score"].mean())
```

Do not automatically fill every column with its mean. Choose a strategy based on the column meaning, distribution, and missingness. For ML, calculate imputation values from the training data only; do not use test-set information.

## 3. Detect and remove duplicates

```python
df.duplicated()
df.duplicated().sum()
df = df.drop_duplicates()
```

Before deleting duplicates, check whether repeated rows are genuine repeated events or accidental copies.

## 4. Summary statistics

```python
df["age"].mean()
df["age"].median()
df["age"].min()
df["age"].max()
df["age"].std()
df.describe()
```

These help you understand central tendency, spread, and possible unusual values. They do not by themselves prove that an observation is an error or an outlier.

## 5. Count values

```python
df["category"].value_counts()
df["category"].nunique()
df["category"].unique()
```

These are useful for understanding categorical features and checking unexpected labels.

## Why this matters for ML

Models generally cannot train directly on missing or inconsistent input values. Data cleaning helps make features usable, but every cleaning decision should be learned from the training set where applicable to avoid data leakage.

## Practice

1. Create a DataFrame with missing values in numeric and categorical columns.
2. Count missing values per column.
3. Fill a numeric column using its median.
4. Find and remove duplicate rows.
5. Use `value_counts()` to inspect a categorical feature.

## Key takeaway

Detect first, understand the cause, then choose a cleaning strategy. Avoid blindly deleting or filling data.
