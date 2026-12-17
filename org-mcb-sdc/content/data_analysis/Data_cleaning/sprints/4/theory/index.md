+++
title = "Theory"
menu_level = ["sprint"]
weight = 1
time = 90
+++

# Week 8: Validating Cleaned Data

This week, you will learn how to check that a cleaning process produced the result you expected.

## 1. Python Assertions

**Official Python documentation:** [The `assert` statement](https://docs.python.org/3/reference/simple_stmts.html#the-assert-statement)

### Focus on:
- Writing `assert condition, "clear error message"`.
- Understanding that a false condition raises an `AssertionError`.
- Using assertions after cleaning to check important expectations.
- Remembering that an assertion checks data; it does not clean or change it.

## 2. Checking Uniqueness and Duplicates

**pandas references:**
- [`Series.is_unique`](https://pandas.pydata.org/docs/reference/api/pandas.Series.is_unique.html)
- [`DataFrame.duplicated()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.duplicated.html)

### Focus on:
- Checking whether an ID column contains unique values.
- Finding exact duplicate rows.
- Checking duplicates using selected columns with `subset`.
- Using `keep=False` to inspect every row involved in a duplicate.

## 3. Using `.all()` and `.any()`

**pandas references:**
- [`Series.all()`](https://pandas.pydata.org/docs/reference/api/pandas.Series.all.html)
- [`Series.any()`](https://pandas.pydata.org/docs/reference/api/pandas.Series.any.html)

### Focus on:
- `.all()` is `True` only when every value is `True`.
- `.any()` is `True` when at least one value is `True`.
- Using `.all()` when every row must meet a rule.
- Using `.any()` to check whether at least one problem exists.

### Examples:

```python
assert df["attendees"].notna().all(), "attendees contains missing values"

assert not df.duplicated().any(), "duplicate rows remain"
```

## 4. Checking Data Types After Cleaning

**pandas references:**
- [`DataFrame.dtypes`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.dtypes.html)
- [`DataFrame.info()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.info.html)

**pandas type checks:**
- [`is_numeric_dtype()`](https://pandas.pydata.org/docs/reference/api/pandas.api.types.is_numeric_dtype.html)
- [`is_datetime64_any_dtype()`](https://pandas.pydata.org/docs/reference/api/pandas.api.types.is_datetime64_any_dtype.html)

### Focus on:
- Using `df.info()` and `df.dtypes` to inspect column types.
- Checking types again after conversions.
- Confirming that numeric and date conversions worked.
- Using pandas type-checking functions inside assertions.

## 5. Recommended Workflow

1. Inspect the original data.
2. Clean invalid values and duplicates.
3. Inspect the cleaned result.
4. Use assertions to validate the most important expectations.
5. If an assertion fails, investigate the data and correct the cleaning step.

### Important Reminder

Check an exact row count only when the expected number of rows is known.

For an unfamiliar real-world dataset, use checks that match what you genuinely know about the data.

**Goal:** Learn how to validate cleaned datasets, detect duplicates, check missing values, verify data types, and use assertions to ensure that cleaning operations produced the expected results.