# Pandas Basics 02 — Selecting, Filtering, and Sorting

Use this sample dataset:

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["Asha", "Ravi", "Mina", "John"],
    "age": [20, 22, 19, 21],
    "marks": [78, 65, 92, 85]
})
```

## 1. Select columns

```python
df["marks"]                 # one column as a Series
df[["name", "marks"]]       # multiple columns as a DataFrame
```

## 2. Select rows with loc and iloc

- `loc` selects using row/column labels.
- `iloc` selects using integer positions.

```python
df.loc[0, "name"]
df.loc[0:2, ["name", "marks"]]
df.iloc[0, 1]
df.iloc[0:3, 0:2]
```

Remember: label-based slicing with `loc` includes the ending label; positional slicing with `iloc` excludes the ending position.

## 3. Filter rows

```python
df[df["marks"] >= 80]
df[(df["age"] >= 20) & (df["marks"] > 70)]
df[df["name"].isin(["Asha", "Mina"])]
```

Use `&` for AND and `|` for OR. Put each condition in parentheses.

## 4. Sort data

```python
df.sort_values("marks")
df.sort_values("marks", ascending=False)
df.sort_values(["age", "marks"], ascending=[True, False])
```

## Why this matters for ML

You often need to select feature columns, separate a target column, filter invalid records, and inspect subsets of data. Filtering must be done carefully: do not remove rows just because they are unusual without understanding whether they are valid observations.

## Practice

1. Select only the `name` and `marks` columns.
2. Display students scoring at least 80.
3. Display students aged 20 or above who scored more than 70.
4. Sort students from highest to lowest marks.
5. Select the first two rows using both `loc` and `iloc`.

## Key takeaway

Column selection, row selection, boolean filtering, and sorting are everyday operations when exploring and preparing datasets.
