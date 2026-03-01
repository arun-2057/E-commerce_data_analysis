# 🛒 E-Commerce Sales Analysis

**Dataset:** `ecommerce_sales_data.csv` — 3,500 orders | Jan 2022 – Dec 2024  
**Script:** `ecommerce_analysis.py`  
**Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`

---

## Table of Contents

1. [Setup & Data Loading](#1-setup--data-loading)
2. [Data Overview & Quality Check](#2-data-overview--quality-check)
3. [Key Business KPIs](#3-key-business-kpis)
4. [Revenue Trend Analysis](#4-revenue-trend-analysis)
5. [Category Analysis](#5-category-analysis)
6. [Regional Performance](#6-regional-performance)
7. [Product Performance](#7-product-performance)
8. [Profitability Analysis](#8-profitability-analysis)
9. [Year-over-Year Comparison](#9-year-over-year-comparison)
10. [Key Insights & Summary](#10-key-insights--summary)

---

## 1. Setup & Data Loading

All dependencies are imported at the top of the script with a unified dark theme applied via `plt.rcParams`. A shared color palette is defined as module-level constants for consistency across all charts.

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.ticker as mticker
import seaborn as sns
from matplotlib.patches import Patch

df = pd.read_csv('/kaggle/input/ecommerce-sales-data/ecommerce_sales_data.csv')
```

**Derived columns added after loading:**

| Column | Description |
|--------|-------------|
| `Year` | Extracted from `Order Date` |
| `Month` | Numeric month (1–12) |
| `MonthName` | Abbreviated month string (e.g. `Jan`) |
| `YearMonth` | Period for monthly grouping |
| `Quarter` | Q1–Q4 label |
| `Margin` | `Profit / Sales * 100` |

---

## 2. Data Overview & Quality Check

Prints a structured summary of the dataset before any analysis begins.

```python
print(f'Rows      : {len(df):,}')
print(f'Date Range: {df["Order Date"].min().date()} → {df["Order Date"].max().date()}')
print(df.isnull().sum())
print(df[['Sales', 'Profit', 'Quantity', 'Margin']].describe().round(2))
```

**Dataset summary:**

| Property | Value |
|----------|-------|
| Rows | 3,500 |
| Columns | 7 (+ 6 derived) |
| Date Range | 2022-01-01 → 2024-12-31 |
| Categories | Electronics, Accessories, Office |
| Regions | North, South, East, West |
| Unique Products | 10 |
| Missing Values | None |

---

## 3. Key Business KPIs

Renders an 8-metric KPI panel as a `2×4` grid of styled tiles, each with a color-coded bottom accent bar.

```python
kpis = {
    'Total Revenue'    : f"${df['Sales'].sum():,.0f}",
    'Total Profit'     : f"${df['Profit'].sum():,.0f}",
    'Total Orders'     : f"{len(df):,}",
    'Avg Order Value'  : f"${df['Sales'].mean():,.2f}",
    ...
}
```

**Output — `kpis.png`:**

| Metric | Value |
|--------|-------|
| Total Revenue | $10,667,881 |
| Total Profit | $1,844,665 |
| Total Orders | 3,500 |
| Avg Order Value | $3,047.97 |
| Avg Profit/Order | $527.05 |
| Profit Margin | 17.29% |
| Total Units Sold | 17,261 |
| Avg Units/Order | 4.93 |

---

## 4. Revenue Trend Analysis

### Monthly Revenue & Profit — `monthly_trend.png`

A dual-panel time-series chart with:
- Raw monthly revenue line + 3-month moving average
- Peak month annotated with an arrow
- Profit trend on a separate subplot
- Year separators (dashed vertical lines) at Jan 2023 and Jan 2024

```python
monthly['Sales_MA3'] = monthly['Sales'].rolling(3, center=True).mean()

ax.annotate(f"Peak\n${monthly.loc[peak_idx,'Sales']/1000:.0f}K", ...)
```

### Seasonal Heatmap — `heatmap.png`

A `Year × Month` heatmap using `seaborn` to reveal seasonal patterns across the 3-year period.

```python
pivot = df.groupby(['Year', 'Month'])['Sales'].sum().unstack()
sns.heatmap(pivot, cmap='YlOrRd', annot=True, fmt='.0f')
```

---

## 5. Category Analysis

### Aggregated Metrics

```python
cat = df.groupby('Category').agg(
    Sales=('Sales','sum'),
    Profit=('Profit','sum'),
    Orders=('Sales','count'),
    Avg_Order=('Sales','mean'),
    Avg_Margin=('Margin','mean')
).reset_index()
```

| Category | Revenue | Profit | Share |
|----------|---------|--------|-------|
| Electronics | $5,326,074 | $923,186 | 49.9% |
| Accessories | $4,247,591 | $736,085 | 39.8% |
| Office | $1,094,216 | $185,395 | 10.3% |

### Charts — `category.png`, `category_trend.png`

- **Donut chart** — revenue share with percentage labels
- **Grouped bar chart** — revenue vs. profit side-by-side per category
- **Horizontal bar chart** — average profit margin per category
- **Line chart** — monthly revenue trend per category over time

---

## 6. Regional Performance

### Aggregated Metrics

```python
region = df.groupby('Region').agg(
    Sales=('Sales','sum'),
    Profit=('Profit','sum'),
    Avg_Order=('Sales','mean'),
    Avg_Margin=('Margin','mean')
).reset_index().sort_values('Sales', ascending=False)
```

| Region | Revenue | Share | Avg Order |
|--------|---------|-------|-----------|
| West | $2,844,450 | 26.7% | ~$3,048 |
| East | $2,675,110 | 25.1% | ~$3,048 |
| South | $2,659,548 | 24.9% | ~$3,048 |
| North | $2,488,773 | 23.3% | ~$3,048 |

### Charts — `region.png`, `region_category.png`

- **Bar chart** — revenue by region with share % labels
- **Bar chart** — average profit margin by region
- **Horizontal bar** — average order value by region
- **Heatmap** — revenue breakdown by Region × Category ($K)

---

## 7. Product Performance

### Aggregated Metrics

```python
products = df.groupby(['Product Name', 'Category']).agg(
    Sales=('Sales','sum'),
    Profit=('Profit','sum'),
    Orders=('Sales','count'),
    Avg_Margin=('Margin','mean')
).reset_index().sort_values('Sales', ascending=False)
```

**Top 5 Products by Revenue:**

| Rank | Product | Revenue |
|------|---------|---------|
| #1 | Camera | $1,177,381 |
| #2 | Monitor | $1,160,048 |
| #3 | Printer | $1,094,216 |
| #4 | Mouse | $1,074,398 |
| #5 | Smartphone | $1,069,681 |

### Charts — `products.png`

- **Horizontal bar chart** — top 10 products by revenue, color-coded by category
- **Bubble scatter chart** — Revenue vs. Avg Margin, bubble size = order count

---

## 8. Profitability Analysis

Three-panel chart exploring margin behavior across the dataset — `profitability.png`:

- **Histogram** — profit margin distribution with mean and median reference lines
- **Scatter plot** — Sales vs. Profit per individual order, colored by category
- **Line chart** — monthly average profit margin trend over time

```python
ax.hist(df['Margin'], bins=40, color=ACCENT)
ax.axvline(df['Margin'].mean(),   linestyle='--', label=f"Mean: {df['Margin'].mean():.1f}%")
ax.axvline(df['Margin'].median(), linestyle='--', label=f"Median: {df['Margin'].median():.1f}%")
```

---

## 9. Year-over-Year Comparison

### Yearly Aggregation

```python
yearly = df.groupby('Year').agg(
    Sales=('Sales','sum'),
    Profit=('Profit','sum'),
    Orders=('Sales','count'),
    Avg_Order=('Sales','mean'),
    Avg_Margin=('Margin','mean')
).reset_index()

yearly['Sales_YoY']  = yearly['Sales'].pct_change() * 100
yearly['Profit_YoY'] = yearly['Profit'].pct_change() * 100
```

| Year | Revenue | Profit | YoY Growth |
|------|---------|--------|------------|
| 2022 | $3,255,970 | $572,857 | — |
| 2023 | $3,786,592 | $666,866 | +16.3% |
| 2024 | $3,625,319 | $604,942 | -4.3% |

### Charts — `yoy.png`, `monthly_yoy.png`

- **2×3 bar chart grid** — Revenue, Profit, Orders, Avg Order Value, Avg Margin per year
- **YoY growth bar** — green/red coloring based on positive/negative growth
- **Multi-line chart** — month-by-month revenue overlay across all 3 years

---

## 10. Key Insights & Summary

The script closes with a formatted console summary of all computed metrics and findings:

```
============================================================
  E-COMMERCE SALES ANALYSIS — KEY INSIGHTS
============================================================
  Total Revenue    :  $10,667,881
  Total Profit     :   $1,844,665
  Profit Margin    :       17.29%

  Best Year        : 2023  ($3,786,592)
  Best Category    : Electronics
  Best Region      : West
  Best Product     : Camera
  Peak Month       : Aug 2023  ($388,428)

  FINDINGS:
  ───────────────────────────────────────────────────
  ► Electronics drives ~50% of total revenue
  ► West region leads but all 4 regions are close (<4% gap)
  ► 2023 was the peak revenue year; 2024 slightly declined
  ► Camera, Monitor, Printer are the top 3 products
  ► Profit margin is consistent across categories (~17%)
  ► No strong seasonality signal — relatively stable monthly sales
============================================================
```

---

## Output Files

| File | Section | Description |
|------|---------|-------------|
| `kpis.png` | §3 | 8-metric KPI tile grid |
| `monthly_trend.png` | §4 | Revenue & profit time series |
| `heatmap.png` | §4 | Seasonal Year × Month heatmap |
| `category.png` | §5 | Donut, bar, margin charts |
| `category_trend.png` | §5 | Category revenue over time |
| `region.png` | §6 | Regional revenue, margin, avg order |
| `region_category.png` | §6 | Region × Category heatmap |
| `products.png` | §7 | Top 10 bar + bubble scatter |
| `profitability.png` | §8 | Margin distribution, scatter, trend |
| `yoy.png` | §9 | Year-over-year 6-panel comparison |
| `monthly_yoy.png` | §9 | Month-by-month year overlay |

---

## Requirements

```
pandas
numpy
matplotlib
seaborn
```

Install with:

```bash
pip install pandas numpy matplotlib seaborn
```

---

*Analysis covers Jan 2022 – Dec 2024 · 3,500 orders · ecommerce_sales_data.csv*
