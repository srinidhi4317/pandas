# Day 3 — Duplicate and Inconsistent Data

Duplicate records and inconsistent labels can distort counts, summaries, and model behaviour.

## 1. Detect duplicate rows

    import pandas as pd

    df = pd.DataFrame({
        "name": ["Asha", "Ravi", "Asha", "Meera", "Ravi "],
        "city": ["Delhi", "Pune", "Delhi", "Mumbai", "Pune"],
        "score": [80, 75, 80, 92, 75]
    })

    df.duplicated()
    df.duplicated().sum()
    df[df.duplicated(keep=False)]

## 2. Remove duplicates

    clean_df = df.drop_duplicates()
    clean_df = df.drop_duplicates(subset=["name", "city"], keep="first")

Choose the columns that define a duplicate according to the meaning of the dataset. Similar-looking rows are not always duplicates.

## 3. Standardise text

    df["name"] = df["name"].str.strip()
    df["city"] = df["city"].str.strip().str.title()

Whitespace and casing can accidentally create separate categories such as Pune, pune, and Pune with a trailing space.

## 4. Standardise known category aliases

    df["city"] = df["city"].replace({
        "Bombay": "Mumbai",
        "New Delhi": "Delhi"
    })

Only combine labels when they truly refer to the same thing.

## 5. Validate data types and ranges

    df["score"] = pd.to_numeric(df["score"], errors="coerce")
    print(df.dtypes)
    print(df["score"].between(0, 100).all())

The coerce option turns unparseable values into missing values. Inspect them before deciding how to handle them.

## Practice
1. Add exact duplicate rows and detect them.
2. Remove duplicates using all columns, then using a subset.
3. Clean leading/trailing spaces and inconsistent casing.
4. Replace two known category aliases.
5. Identify scores outside the valid range 0–100.

## Key takeaway
Cleaning decisions must follow the meaning of the data: detect, inspect, standardise, validate, and document.