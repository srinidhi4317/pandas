# Day 2 — Exploratory Data Analysis (EDA) with Pandas

Exploratory Data Analysis means examining a dataset before modelling. The goal is to understand its structure, quality, distributions, and relationships.

## 1. Build a small dataset

```python
import pandas as pd

df = pd.DataFrame({
    "hours_studied": [1, 2, 3, 4, 5, 6, 7, 8],
    "attendance": [55, 60, 65, 70, 75, 80, 90, 95],
    "score": [35, 40, 48, 52, 60, 68, 82, 90],
    "course": ["A", "A", "B", "B", "A", "B", "A", "B"]
})
```

## 2. Understand the dataset

```python
print(df.head())
print(df.shape)
print(df.info())
print(df.describe())
print(df.nunique())
```

These help answer: how many rows and columns exist, what data types are present, what are the numeric ranges, and how many unique values does each column contain?

## 3. Study one variable (univariate analysis)

Univariate analysis examines one column at a time.

```python
print(df["score"].mean())
print(df["score"].median())
print(df["score"].std())
print(df["score"].value_counts())
print(df["score"].quantile([0.25, 0.5, 0.75]))
```

For categorical data, use `value_counts()`. For numeric data, examine central tendency, spread, and quantiles. A histogram or box plot can help visualise the distribution (Pandas can plot directly using `df["score"].plot(kind="hist")`).

## 4. Study relationships (bivariate analysis)

Bivariate analysis examines two variables together.

```python
print(df[["hours_studied", "score"]].corr())
print(df.groupby("course")["score"].mean())
print(df.groupby("course")[["hours_studied", "attendance", "score"]].mean())
```

Correlation measures the strength and direction of a linear relationship between numeric columns. It does not prove that one variable causes another.

## 5. Compare groups

```python
summary = df.groupby("course").agg(
    average_score=("score", "mean"),
    highest_score=("score", "max"),
    students=("score", "count")
)
print(summary)
```

This helps compare groups using several statistics at once.

## 6. Look for data-quality issues

```python
print(df.isna().sum())
print(df.duplicated().sum())
print(df.dtypes)
```

Check missing values, duplicate rows, unexpected categories, impossible values, and incorrect data types. Do not remove unusual observations automatically; first investigate whether they are errors or genuine rare cases.

## Why this matters in ML

EDA helps you understand feature distributions, identify data-quality problems, detect possible relationships with the target, and form hypotheses before training a model. Use domain knowledge as well as statistics.

## Practice

1. Add a missing score and inspect the missing-value count.
2. Add one extreme score and compare mean with median.
3. Calculate the average attendance for each course.
4. Find the correlation between hours studied and score.
5. Plot the score distribution with `df["score"].plot(kind="hist")`.

## Key takeaway

EDA is not just generating statistics. It is asking meaningful questions about the data and checking whether the answers make sense.