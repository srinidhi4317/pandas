# Pandas for Machine Learning

A practical, lesson-by-lesson Pandas reference focused on the skills needed to explore datasets, clean data, create features, and prepare reliable inputs for machine-learning models.

The Pandas foundations section is included as a reference. The main learning path prioritises ML-relevant skills instead of trying to cover every advanced Pandas feature.

## Part 1 — Pandas Basics (reference)

These are foundational topics. They are included so the repository contains a complete reference, but they do not need to be studied again if already understood.

1. [Series, DataFrame, and data inspection](Pandas-Basics/01-series-dataframe-and-inspection.md)
2. [Selection, filtering, and sorting](Pandas-Basics/02-selection-filtering-and-sorting.md)
3. [Missing values, duplicates, and summary statistics](Pandas-Basics/03-cleaning-and-summary-statistics.md)
4. [GroupBy, merge, and file input/output](Pandas-Basics/04-groupby-merge-and-file-io.md)

## Part 2 — Essential Pandas for ML

| Stage | Topics | Priority | Status |
|---|---|---|---|
| 1 | Core DataFrame operations and useful GroupBy patterns | Essential | Materials added |
| 2 | Merging, joining, concatenation, and practical reshaping | Essential | Materials added |
| 3 | Missing values, duplicates, inconsistent data, and outlier handling | Essential | Materials added |
| 4 | Exploratory data analysis with Pandas: distributions, relationships, and group comparisons | Essential | Materials added |
| 5 | Feature engineering: creating, transforming, and selecting useful columns | Essential | Materials added |
| 6 | Categorical encoding, scaling concepts, and preprocessing with scikit-learn | Essential | Planned |
| 7 | Train/test preparation, pipelines, and preventing data leakage | Essential | Planned |
| 8 | Practical ML dataset preparation project | Essential | Planned |

### Optional — learn when a project needs it

- MultiIndex and complex hierarchical indexing.
- Detailed time-series operations and rolling windows (important for time-dependent datasets).
- Advanced Pandas performance and memory optimisation.
- Complex custom apply() patterns.

## Day 3 materials

1. [Missing values and imputation](Day-03/01-missing-values-and-imputation.md)
2. [Duplicates and inconsistent data](Day-03/02-duplicates-and-inconsistent-data.md)

## Day 2 materials

1. [Merging, joining, and concatenation](Day-02/01-merging-joining-and-concatenation.md)
2. [Exploratory data analysis with Pandas](Day-02/02-exploratory-data-analysis-with-pandas.md)
3. [Feature engineering with Pandas](Day-02/03-feature-engineering-with-pandas.md)

## Existing Day 1 materials

1. [Advanced DataFrame operations](Day-01/01-advanced-dataframe-operations.md)
2. [Advanced GroupBy patterns](Day-01/02-advanced-groupby.md)
3. [MultiIndex: hierarchical indexing](Day-01/03-multiindex.md) — optional reference topic.

## How this connects to the ML journey

Use Pandas to load and inspect a dataset, understand numeric and categorical columns, investigate distributions and relationships, clean missing or invalid values, engineer features, and prepare the feature matrix and target for an ML workflow.

Important: split data before fitting preprocessing steps. Learn imputation values, scaling parameters, and other transformations from the training data only. Use a scikit-learn Pipeline where appropriate to reduce data leakage.

## Suggested setup

    python -m pip install pandas scikit-learn matplotlib seaborn

## Study and progress rules

1. Read the concept and understand why it is useful for ML.
2. Run every example and modify the data yourself.
3. Complete the exercises before checking solutions.
4. Mark a stage completed only after studying it and completing its exercises.
5. Materials being present in GitHub does not mean the stage is completed.

The examples use small datasets so the concepts can be practised without downloading a dataset.
