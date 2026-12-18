+++
title = "Theory"
menu_level = ["sprint"]
weight = 1
time = 90
+++

# Descriptive Statistics & Distributions

Before building predictive models or dashboards, analysts must understand the baseline characteristics of their dataset. This process is called Exploratory Data Analysis (EDA). This week focuses on univariate (single variable) and bivariate (two variable) statistical analysis using Python.

## 1. Central Tendency

Central tendency describes the center point or typical value of a dataset.

- **Mean (Average):** The sum of all values divided by the number of values. It is highly sensitive to extreme outliers.
- **Median (50th Percentile):** The exact middle value when the data is sorted. It is robust against outliers. Comparing the mean to the median reveals the skewness of your data. If the mean is significantly higher than the median, the data is right-skewed.
- **Mode:** The most frequently occurring value in the dataset.

## 2. Dispersion and Spread

Dispersion measures how tightly the data points are clustered around the central tendency.

- **Standard Deviation:** Measures the average distance of data points from the mean. A low standard deviation indicates data points are close to the mean; a high one indicates high volatility.
- **Quartiles & IQR:** Quartiles divide sorted data into four equal parts.
  - **Q1:** 25th percentile.
  - **Q2:** 50th percentile / Median.
  - **Q3:** 75th percentile.
  - **Interquartile Range (IQR):** The distance between Q1 and Q3. This range contains the middle 50% of the data and is used to mathematically identify outliers.

## 3. Distributions and Visualizations

A **distribution** describes how the values of a variable are spread across the dataset, indicating the frequency of each value or range of values. Visualizing distributions provides immediate context that summary statistics often obscure.

Python utilizes two primary libraries for this:

- **Matplotlib:** The foundational plotting library in Python. It provides fine-grained control over every element of a figure but requires more code. It is typically used for basic visualizations or modifying plot elements (like titles and labels).
- **Seaborn:** Built on top of Matplotlib, Seaborn provides a high-level interface for drawing attractive, rich, and complex statistical graphics with minimal code.

### Key Chart Types

- **Histograms (`sns.histplot`):** Groups numerical data into continuous bins to show the frequency of values. Use histograms to spot bimodal distributions (two peaks) or severe skewness.
- **Boxplots (`sns.boxplot`):** A standardized visualization based on the five-number summary (minimum, Q1, median, Q3, maximum). The "box" represents the IQR. Data points outside the whiskers are plotted as individual markers, visually flagging them as outliers.
- **Scatter Plots (`sns.scatterplot`):** Maps two continuous numerical variables on an X and Y axis. Used to visually identify clusters or linear relationships.

## Additional Material

- **A Gentle Introduction to Exploratory Data Analysis (EDA)**  
  https://www.google.com/search?q=https://towardsdatascience.com/exploratory-data-analysis-8fc1cb20fd15  
  A highly practical walkthrough of what EDA actually looks like in a business context, explaining why we check for nulls, distributions, and outliers before doing anything else.

- **Seaborn Official Tutorial: Visualizing Distributions**  
  https://seaborn.pydata.org/tutorial/distributions.html  
  The official documentation is incredibly visual. It shows exactly how to use `histplot` and tweak parameters like bins and KDE (Kernel Density Estimation) for better readability.

- **Understanding Boxplots**  
  https://towardsdatascience.com/understanding-boxplots-5e2df7bcbd51  
  A visual breakdown mapping the five-number summary (min, Q1, median, Q3, max) to the actual visual elements of a boxplot.
