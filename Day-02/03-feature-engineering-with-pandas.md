# Day 2 — Feature Engineering with Pandas

Feature engineering means creating or transforming input columns so that they represent useful information for a machine-learning model.

A feature is an input variable (`X`). The target is the value the model is trying to predict (`y`).

## 1. Create a sample dataset

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["Asha", "Ravi", "Meera", "John"],
    "study_hours": [2, 5, 4, 7],
    "attendance_percent": [60, 85, 75, 95],
    "marks": [40, 78, 65, 90]
})
```

## 2. Create a feature from existing columns

```python
df["study_hours_per_attendance_point"] = (
    df["study_hours"] / df["attendance_percent"]
)
```

This illustrates combining information, though whether this particular ratio is useful must be tested and justified.

## 3. Apply conditional logic with np.where

```python
import numpy as np

df["attendance_status"] = np.where(
    df["attendance_percent"] >= 75,
    "Good",
    "Needs improvement"
)
```

Conditional features can turn a numeric measurement into meaningful groups. Choose thresholds based on domain knowledge, not merely because they make the sample look neat.

## 4. Use cut() to create bins

```python
df["marks_band"] = pd.cut(
    df["marks"],
    bins=[0, 50, 70, 100],
    labels=["Low", "Medium", "High"],
    include_lowest=True
)
print(df[["marks", "marks_band"]])
```

Binning converts a continuous variable into intervals. It can simplify interpretation, but it also loses detail.

## 5. Extract date features

```python
dates = pd.DataFrame({
    "signup_date": pd.to_datetime([
        "2026-01-05", "2026-02-14", "2026-03-20"
    ])
})

dates["signup_month"] = dates["signup_date"].dt.month
dates["signup_day"] = dates["signup_date"].dt.day
dates["signup_weekday"] = dates["signup_date"].dt.day_name()
```

Date parts can be useful when behaviour changes by month, weekday, or season.

## 6. Transform numeric columns

```python
df["marks_squared"] = df["marks"] ** 2
df["marks_log"] = np.log1p(df["marks"])
```

Transformations can represent nonlinear patterns or reduce right skew. Inspect the distribution and consider whether the transformation makes sense for the problem.

## 7. Separate features and target

```python
X = df[["study_hours", "attendance_percent"]]
y = df["marks"]
```

Here, `X` contains the input features and `y` is the target. In a real prediction task, do not include information that would only be known after the target event.

## 8. Avoid data leakage

Do not create features using future information or information derived from the target in a way that would not be available at prediction time. Also, fit learned preprocessing steps (such as imputation and scaling) on training data only, then apply them to validation/test data.

## Why this matters in ML

Good features can make patterns easier for a model to learn. Feature engineering should be guided by the real-world meaning of columns and validated on held-out data.

## Practice

1. Create a feature called `study_category` using study-hour thresholds.
2. Extract year and month from a date column.
3. Create a ratio feature from two sensible numeric columns.
4. Separate `X` and `y` for a prediction task.
5. Explain one example of a feature that would cause data leakage.

## Key takeaway

Feature engineering turns raw columns into useful model inputs. Every new feature should be meaningful, available at prediction time, and evaluated carefully.