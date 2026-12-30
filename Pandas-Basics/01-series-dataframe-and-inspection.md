# Pandas Basics 01 — Series, DataFrame, and Data Inspection

## 1. What is Pandas?

Pandas is a Python library used to load, inspect, clean, transform, and analyse tabular data. In machine learning, it is commonly used to understand a dataset and prepare its columns before passing data to a model.

```python
import pandas as pd
```

## 2. Series

A Series is a one-dimensional labelled collection of values.

```python
marks = pd.Series([78, 85, 92], index=["Asha", "Ravi", "Mina"])
print(marks)
print(marks["Ravi"])
```

Important properties and methods:

- `marks.index`
- `marks.values`
- `marks.dtype`
- `marks.mean()`
- `marks.describe()`

## 3. DataFrame

A DataFrame is a two-dimensional table with rows and named columns.

```python
data = {
    "name": ["Asha", "Ravi", "Mina"],
    "age": [20, 21, 20],
    "score": [78, 85, 92]
}
df = pd.DataFrame(data)
print(df)
```

## 4. Inspect a dataset

```python
df.head()          # first five rows
df.tail(3)         # last three rows
df.shape           # (rows, columns)
df.columns         # column names
df.index           # row labels
df.dtypes          # data type of each column
df.info()          # structure and non-null counts
df.describe()      # numeric summary statistics
df.sample(2)       # random rows
```

Why this matters for ML: before training a model, inspect the number of rows and features, data types, missing values, and value ranges. This helps catch unsuitable columns and data-quality issues early.

## Practice

1. Create a DataFrame with 5 students, their ages, and marks.
2. Display its shape, columns, data types, and first three rows.
3. Use `describe()` and explain what the mean and standard deviation tell you.
4. Find the data type of each column and identify which columns are numeric.

## Key takeaway

A Series represents one labelled column; a DataFrame represents a complete table. Inspection is the first step in understanding an ML dataset.
