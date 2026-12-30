# Day 1 — Lesson 3: MultiIndex and Hierarchical Indexing

## Goal

Understand how a Pandas index can contain multiple levels, how to select data from it, and when to reshape it.

## 1. Create a MultiIndex with `set_index()`

```python
import pandas as pd

sales = pd.DataFrame({
    "region": ["North", "North", "South", "South"],
    "year": [2024, 2025, 2024, 2025],
    "revenue": [100, 130, 90, 120],
})

indexed = sales.set_index(["region", "year"])
print(indexed)
```

The index now has two levels: `region` and `year`. Each row is identified by the pair of values.

## 2. Select rows with `.loc[]`

```python
# All years for North
print(indexed.loc["North"])

# One exact region-year pair
print(indexed.loc[("South", 2025)])
```

For more complex slicing, sort the MultiIndex first:

```python
indexed = indexed.sort_index()
print(indexed.loc[("North", 2024):("South", 2024)])
```

## 3. Work with index levels

```python
print(indexed.index.names)
print(indexed.index.get_level_values("region"))
```

Swap the order of levels:

```python
swapped = indexed.swaplevel("region", "year").sort_index()
print(swapped)
```

Use `reset_index()` to turn index levels back into ordinary columns:

```python
flat = indexed.reset_index()
print(flat)
```

## 4. Create a MultiIndex with groupby

```python
grouped = (
    sales.groupby(["region", "year"])["revenue"]
         .sum()
)

print(grouped)
```

A grouped Series commonly has a MultiIndex when grouping by more than one key.

## 5. Reshape with `unstack()` and `stack()`

`unstack()` moves an index level into columns:

```python
wide = grouped.unstack("year")
print(wide)
```

The result is a region-by-year table.

`stack()` moves a column level back into the row index:

```python
long = wide.stack()
print(long)
```

Depending on your Pandas version and missing-value settings, stacking may omit missing combinations. Check the resulting index and values rather than assuming every combination remains.

## 6. When is MultiIndex useful?

- Representing data grouped by multiple dimensions, such as region and year.
- Working with panel-like data, such as company and reporting period.
- Reshaping grouped results between long and wide formats.
- Keeping hierarchical labels without inventing one combined string column.

A MultiIndex is not always necessary. If it makes selection or downstream code harder to understand, keeping the keys as ordinary columns may be simpler.

## Exercises

1. Set both `region` and `year` as the index of the sample DataFrame.
2. Select all records for the North region.
3. Swap the index levels and sort the result.
4. Reset the index and confirm that both keys return as columns.
5. Group by region and year, unstack the year level, and then stack it again.

## Connection to AI/ML

MultiIndex can help inspect datasets with multiple entities and time periods, such as customers across months or devices across days. Before passing data into an ML estimator, you will often reset the index or deliberately choose which index levels should become model features.
