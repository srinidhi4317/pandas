# Day 2 — Merging, Joining, and Concatenating DataFrames

Combining datasets is common in data analysis and machine learning. A customer table may contain customer details while an orders table contains purchases. Pandas lets us combine them using a common key.

## 1. Create two example DataFrames

```python
import pandas as pd

customers = pd.DataFrame({
    "customer_id": [1, 2, 3, 4],
    "name": ["Asha", "Ravi", "Meera", "John"],
    "city": ["Delhi", "Mumbai", "Pune", "Chennai"]
})

orders = pd.DataFrame({
    "order_id": [101, 102, 103, 104],
    "customer_id": [1, 2, 2, 5],
    "amount": [500, 800, 250, 900]
})
```

## 2. merge()

Use `merge()` when two DataFrames share a key column.

```python
result = pd.merge(customers, orders, on="customer_id", how="inner")
print(result)
```

The `on` argument identifies the matching column. The `how` argument chooses the join type.

- `inner`: keep only keys present in both DataFrames.
- `left`: keep every row from the left DataFrame and matching right-side rows.
- `right`: keep every row from the right DataFrame and matching left-side rows.
- `outer`: keep keys from both DataFrames; unmatched values become missing.

```python
left_result = customers.merge(orders, on="customer_id", how="left")
outer_result = customers.merge(orders, on="customer_id", how="outer")
```

## 3. Different key-column names

```python
# If the key is named customer_id in one table and buyer_id in another:
# customers.merge(purchases, left_on="customer_id", right_on="buyer_id")
```

## 4. join()

`join()` commonly combines DataFrames using their index.

```python
customer_indexed = customers.set_index("customer_id")
orders_indexed = orders.set_index("customer_id")

joined = customer_indexed.join(orders_indexed, how="left", rsuffix="_order")
print(joined)
```

## 5. concat()

Use `concat()` to stack DataFrames vertically or place them side by side.

```python
jan = pd.DataFrame({"sales": [100, 200]})
feb = pd.DataFrame({"sales": [150, 250]})

all_sales = pd.concat([jan, feb], ignore_index=True)
print(all_sales)
```

Vertical concatenation is useful when multiple files have the same columns. For horizontal concatenation, use `axis=1` and check that the indexes align.

## 6. Important checks after combining data

```python
print(result.shape)
print(result.isna().sum())
print(result.duplicated().sum())
```

A merge can unexpectedly multiply rows when a key appears multiple times on both sides. Check key uniqueness and consider `validate="one_to_one"`, `"one_to_many"`, or `"many_to_one"` in `merge()` when appropriate.

## Why this matters in ML

Combining a target column, customer information, transaction history, or external lookup table can create a richer dataset. Incorrect joins can duplicate observations or attach incorrect labels, so verify keys and row counts before modelling.

## Practice

1. Run inner, left, right, and outer merges on the example tables.
2. Find which customer IDs have no matching order and which orders have no matching customer.
3. Concatenate two monthly sales DataFrames.
4. Create a duplicate customer ID and observe how a merge affects the number of rows.
5. Try `validate="one_to_one"` and explain why it may raise an error for the example data.

## Key takeaway

Use `merge()` for key-based relational joins, `join()` for index-based combinations, and `concat()` for stacking or aligning DataFrames.