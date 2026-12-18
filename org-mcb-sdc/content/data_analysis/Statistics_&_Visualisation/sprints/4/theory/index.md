+++
title = "Theory"
menu_level = ["sprint"]
weight = 1
time = 90
+++

# Business Metrics, Multivariate Analysis & Interactive Visualization

## 1. Metric Engineering

Raw transactional records provide operational logs, not business answers. Analysts transform raw columns into standardized Key Performance Indicators (KPIs) to evaluate performance across disparate segments.

- **Absolute vs. Relative Metrics:** Raw freight value in Brazilian Real (BRL) measures absolute expenditure, but a R$20 shipping fee on a R$10 item represents an inefficient transaction compared to R$20 on a R$1,000 item.

- **Derived Ratio Metrics:** Creating proportional indicators standardizes comparison.

  **Freight-to-Price Ratio:**

  \[
  \text{Freight-to-Price Ratio} = \frac{\text{freight\_value}}{\text{price}}
  \]

  A ratio greater than 0.5 flags items where logistics expenses account for more than half of the product price.

- **Volumetric Metrics:** Calculating product volume (`length × height × width / 1000`) to identify dimensional weight constraints that impact carrier pricing.

## 2. Multivariate Visualizations (Seaborn & Plotly)

Analyzing more than two variables requires encoding additional dimensions through color, size, or interactivity.

- **Categorical Aggregations (`sns.barplot`):** Aggregates continuous metrics across discrete categorical groups. Seaborn automatically calculates point estimates (mean) and visualizes uncertainty using error bars.

- **Grouped Scatter Plots (`sns.scatterplot` with `hue`):** Compares two continuous variables (e.g., product weight vs. price) while encoding a categorical third variable using the `hue` parameter. This applies distinct colors to different groups, allowing you to see if correlations hold across all categories or just specific ones.

- **Interactive Visualizations (`plotly.express`):** Static charts are sometimes insufficient for dense data. Plotly allows you to generate interactive charts (`px.scatter`, `px.bar`) where users can hover over individual data points to read specific row values, zoom into dense clusters, and toggle categories on/off in the legend.

## 3. Correlation Analysis & Heatmaps

Multivariate analysis measures statistical association across multiple numerical features simultaneously.

- **Pearson Correlation Coefficient (r):** Measures the linear relationship between two continuous variables, bounded between -1 and +1.
- **Correlation Matrices (`df.corr()`):** Computes pairwise correlations between all numeric features in a DataFrame.
- **Heatmaps (`sns.heatmap`):** Visualizes the correlation matrix using color gradients, allowing rapid detection of collinear or redundant variables.

## Recommended Reading

- **Seaborn Categorical Plotting Guide**  
  https://seaborn.pydata.org/tutorial/categorical.html

- **Plotly Express Documentation**  
  https://plotly.com/python/plotly-express/

- **Real Python: Python Correlation Analysis**  
  https://realpython.com/numpy-scipy-pandas-correlation-python/