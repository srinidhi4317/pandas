# Day 1 — Lesson 2: Advanced GroupBy Patterns

## Goal

Choose correctly between `agg()`, `transform()`, `filter()`, and `apply()` when working with groups.

## Sample data

```python
import pandas as pd

df = pd.DataFrame({
    "team": ["A", "A", "A", "B", "B", "B"],
    "employee": ["Ana", "Ben", "Cara", "Dev", "Eli", "Fay"],
    "sales": [80, 120, 100, 90, 150, 60],
    "hours": [8, 10, 9, 8, 12, 6],
})
```

## 1. Named aggregation with `agg()`

Use named aggregation to control output column names and calculate several summaries at once.

```python
team_summary = (
    df.groupby("team")
      .agg(
          total_sales=("sales", "sum"),
          average_sales=("sales", "mean"),
          highest_sales=("sales", "max"),
          employee_count=("employee", "nunique"),
      )
      .reset_index()
)

print(team_summary)
```

The output has one row per team.

## 2. `transform()`: return a group result aligned to original rows

Use `transform()` when you need a group-level statistic on every original row.

```python
df["team_average"] = df.groupby("team")["sales"].transform("mean")
df["above_team_average"] = df["sales"] > df["team_average"]

print(df)
```

Unlike a normal aggregation, the result from this transform has the same number of rows as the original DataFrame and aligns with its index.

### Group-relative feature example

```python
df["sales_vs_team_mean"] = (
    df["sales"] / df.groupby("team")["sales"].transform("mean")
)
```

This creates a relative performance feature that may be useful during exploratory analysis or feature engineering.

## 3. `filter()`: keep or remove entire groups

A group is kept when the condition returns `True`.

```python
large_teams = df.groupby("team").filter(
    lambda group: group["employee"].nunique() >= 3
)

print(large_teams)
```

This keeps all rows belonging to teams with at least three distinct employees. It does not keep only individual rows that satisfy a condition.

## 4. `apply()`: custom group-level logic

`apply()` is flexible, but often slower and less predictable in output shape than specialised methods. Prefer `agg()`, `transform()`, or `filter()` when they express the task.

```python
top_two_per_team = (
    df.groupby("team", group_keys=False)
      .apply(lambda group: group.nlargest(2, "sales"))
)

print(top_two_per_team)
```

For this particular task, a sort plus group-wise head is another clear option:

```python
top_two_per_team = (
    df.sort_values(["team", "sales"], ascending=[True, False])
      .groupby("team")
      .head(2)
)
```

## 5. Which method should you choose?

| Method | Typical output | Use it when |
|---|---|---|
| `agg()` | One or more rows per group | You need a summary |
| `transform()` | Same row count as input | You need a group statistic on each original row |
| `filter()` | Original rows from selected groups | You need to keep or remove whole groups |
| `apply()` | Flexible | The task cannot be expressed clearly with the specialised methods |

## Common mistake

Do not use `agg()` when you need a value aligned to every original row. For example, to compare each employee's sales with their team's average, use `transform("mean")`, not a grouped summary merged back unnecessarily.

## Exercises

1. Calculate each team's median sales and total working hours using named aggregation.
2. Add each employee's team's maximum sales as a new column using `transform("max")`.
3. Keep only teams whose total sales are at least 250.
4. Find the top two employees by sales in each team without using `apply()`.
5. Explain in your own words why `transform()` preserves the original row count.

## Connection to AI/ML

Group-based transformations can create features such as a transaction's deviation from a customer's average, or a student's score relative to their class average. Be careful: if a group statistic uses information that would not be available at prediction time, it can cause data leakage.
