# Day 1 — Lesson 1: Advanced DataFrame Operations

## Goal

Use method chaining to build readable, repeatable transformations without creating many temporary variables.

This lesson assumes familiarity with DataFrames, selecting columns, filtering rows, and basic aggregation.

## 1. `assign()`: create or update columns

`assign()` returns a new DataFrame with the requested columns. It is especially useful inside a method chain.

```python
import pandas as pd

sales = pd.DataFrame({
    "product": ["Laptop", "Phone", "Tablet", "Laptop"],
    "units": [2, 5, 3, 1],
    "unit_price": [60000, 20000, 15000, 60000],
})

result = (
    sales
    .assign(revenue=lambda df: df["units"] * df["unit_price"])
    .assign(high_value=lambda df: df["revenue"] >= 100000)
)

print(result)
```

Why use a lambda? The lambda receives the DataFrame at that point in the chain, so the new column can use columns created earlier in the same chain.

## 2. `pipe()`: pass a DataFrame into a custom function

Use `pipe()` when a transformation is clearer as a named function.

```python
def add_profit_margin(df):
    return df.assign(
        profit_margin=df["profit"] / df["revenue"]
    )

financials = pd.DataFrame({
    "revenue": [1000, 2500, 1800],
    "profit": [200, 500, 270],
})

result = (
    financials
    .pipe(add_profit_margin)
    .assign(margin_percent=lambda df: df["profit_margin"] * 100)
)

print(result)
```

A named function is easier to test and reuse than a long inline expression.

## 3. `query()`: readable row filtering

```python
minimum_revenue = 50000

filtered = sales.query("units >= 2 and unit_price >= @minimum_revenue")
print(filtered)
```

The `@` symbol lets a query refer to a Python variable outside the DataFrame.

Use ordinary boolean indexing when a condition is complicated or when it is easier to read that way. Avoid using `query()` with untrusted text supplied by users.

## 4. `eval()`: express column calculations

```python
sales_with_revenue = sales.eval("revenue = units * unit_price")
print(sales_with_revenue)
```

`eval()` can make multi-column expressions concise. It is not automatically faster for every small DataFrame; measure performance on your actual workload.

## 5. Put the ideas together

```python
summary = (
    sales
    .assign(revenue=lambda df: df["units"] * df["unit_price"])
    .query("units >= 2")
    .groupby("product", as_index=False)
    .agg(total_revenue=("revenue", "sum"))
    .sort_values("total_revenue", ascending=False)
)

print(summary)
```

This pipeline reads as a sequence: create revenue, filter, aggregate, then sort.

## Important points

- Most DataFrame methods return a new object; assign the result if you need to keep it.
- Method chaining can improve readability, but split a chain when it becomes difficult to debug.
- Prefer clear named functions for transformations reused in multiple places.
- Do not assume `eval()` or `query()` is always faster.

## Exercises

1. Add a `total_cost` column using `units * unit_price * 0.7`.
2. Use `assign()` to add a Boolean column named `is_bulk` for rows with at least 3 units.
3. Filter rows where `unit_price` is above a Python variable using `query()`.
4. Write a function that adds a 10% tax column, then apply it with `pipe()`.
5. Build one readable chain that calculates revenue, filters positive revenue, and sorts from highest to lowest.

## Connection to AI/ML

Data preparation often consists of multiple repeatable transformations. Chaining and reusable functions help keep feature-generation steps organised and easier to test. For production ML workflows, these transformations should also be designed to avoid data leakage and to behave consistently on training and inference data.
