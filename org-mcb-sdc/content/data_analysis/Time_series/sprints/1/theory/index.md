+++
title = "Theory"
menu_level = ["sprint"]
weight = 1
time = 90
+++

# Exploring Time Series Data

Time-series data records a value over time, for example daily sales, monthly temperatures, or hourly website visits.

This week focuses on exploring data over time: preparing a time index, changing the time frequency, comparing periods, and using charts to identify patterns. We are not learning forecasting yet.

## What You Will Learn

By the end of this week, you should be able to:

- Work with a date column or datetime index.
- Summarise data by week or month.
- Compare a value with an earlier period.
- Use rolling averages to see the overall pattern.
- Identify trend, seasonality, unusual values, and gaps in a time series.
- Choose and interpret a clear time-series chart.

## 1. Time-Series Basics in pandas

**Read:**

- [Time Series Basics](https://wesmckinney.com/book/time-series#time-series-basics)
- [Indexing, Selection, Subsetting](https://wesmckinney.com/book/time-series#indexing-selection-subsetting)

**Learn:**

- Why a time series is usually organised by date.
- What a `DatetimeIndex` is.
- How to select a particular year, month, or date range.

You already know how to convert a text column with `pd.to_datetime()`. Review this only if needed:

- [Converting Between String and Datetime](https://wesmckinney.com/book/time-series#converting-between-string-and-datetime)

## 2. Time Frequency and Resampling

Data may be recorded hourly, daily, weekly, or monthly. Resampling lets us change the level of detail, for example from daily sales to monthly sales.

**Read:**

- [Date Ranges, Frequencies, and Shifting](https://wesmckinney.com/book/time-series#date-ranges-frequencies-and-shifting)
- [Downsampling](https://wesmckinney.com/book/time-series#downsampling)

**Learn:**

- What daily, weekly, and monthly frequency means.
- How to use `.resample()`.
- When to use `sum()`, `mean()`, or `count()`.

For example:

```python
monthly_sales = daily_sales.resample("ME").sum()
```

## 3. Comparing Periods and Rolling Averages

**Read:**

- [Shifting — Leading and Lagging Data](https://wesmckinney.com/book/time-series#shifting-leading-and-lagging-data)
- [Moving Window Functions](https://wesmckinney.com/book/time-series#moving-window-functions)

**Learn:**

- How to compare a value with the previous day, week, or month.
- What a lagged value is.
- What a rolling average is and why it can make a noisy pattern easier to see.

For example:

```python
df["previous_value"] = df["value"].shift(1)

df["seven_day_average"] = df["value"].rolling(7).mean()
```

Focus on `.shift()`, `.rolling().mean()`, and `.rolling().std()`.

Skip exponentially weighted and custom window functions.

## 4. Recognising Time-Series Patterns

Look for these patterns when you explore a time series:

- **Trend:** A long-term increase or decrease.
- **Seasonality:** A pattern that repeats at a regular interval, such as higher sales each weekend.
- **Outliers:** Unusually high or low observations.
- **Gaps:** Periods where data is missing or was not collected.

Study these Python notebooks:

- [Trend](https://www.kaggle.com/code/ryanholbrook/trend)
- [Seasonality](https://www.kaggle.com/code/ryanholbrook/seasonality)

Focus on the introductory explanations and charts. Do not study the forecasting or machine-learning parts yet.

## 5. Visualising Time-Series Data

The starting point for almost every time-series analysis is a line chart.

**Read:**

- [Seaborn: Line Plots](https://seaborn.pydata.org/tutorial/relational.html#line-plots)
- [Seaborn: Aggregation and Representing Uncertainty](https://seaborn.pydata.org/tutorial/relational.html#aggregation-and-representing-uncertainty)

**Learn:**

- When a line chart is appropriate.
- How Seaborn treats multiple observations for the same time value.
- How to compare a small number of groups over time using `hue`.
- Why charts should have clear titles, labels, and a sensible time range.

Use a line chart to show change over time. Add a rolling-average line when you want to make the overall trend easier to see.

## Outside the Scope of This Week

Forecasting, ARIMA, decomposition, stationarity tests, and machine-learning models are outside the scope of this week.