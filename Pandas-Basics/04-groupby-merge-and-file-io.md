# Pandas Basics 04 — GroupBy, Merge, and Reading/Writing Files

## 1. GroupBy

GroupBy follows the split–apply–combine idea: split rows into groups, calculate something for each group, and combine the results.

```python
import pandas as pd

df = pd.DataFrame({
    "department": ["IT", "HR", "IT", "HR"],
    "salary": [50000, 40000, 60000, 45000]
})

df.groupby("department")["salary"].mean()
df.groupby("department")["salary"].agg(["mean", "min", "max", "count"])
```

## 2. Merge two DataFrames

```python
employees = pd.DataFrame({
    "employee_id": [1, 2, 3],
    "name": ["Asha", "Ravi", "Mina"]
})

scores = pd.DataFrame({
    "employee_id": [1, 2, 3],
    "score": [88, 76, 94]
})

combined = pd.merge(employees, scores, on="employee_id", how="inner")
print(combined)
```

Common join types:

- `inner`: keep matching keys from both tables.
- `left`: keep all keys from the left table.
- `right`: keep all keys from the right table.
- `outer`: keep keys from both tables.

Always check whether join keys are unique when you expect one row per entity. A many-to-many merge can unexpectedly multiply rows.

## 3. Read and write CSV files

```python
df = pd.read_csv("data.csv")
df.head()

df.to_csv("cleaned_data.csv", index=False)
```

Other common formats:

```python
df = pd.read_excel("data.xlsx")
df.to_excel("cleaned_data.xlsx", index=False)
```

## 4. A simple dataset workflow

```python
df = pd.read_csv("data.csv")
print(df.shape)
print(df.info())
print(df.isna().sum())

# Inspect before deciding how to clean or transform.
print(df.describe(include="all"))
```

## Why this matters for ML

Real ML datasets may be split across multiple files. You need to load them, combine related information, calculate group summaries, and export prepared data when needed.

## Practice

1. Group a dataset by a category and calculate the mean of a numeric column.
2. Merge two DataFrames using a shared ID.
3. Load a CSV and inspect its shape and data types.
4. Save a cleaned copy without writing the DataFrame index.
5. Check the row count before and after a merge and explain any change.

## Key takeaway

GroupBy summarises data, merge combines related tables, and file I/O lets you bring datasets into Pandas and save results.
