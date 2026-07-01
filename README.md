# Mutual Fund Performance Dashboard

An interactive Power BI dashboard analyzing 600+ Indian mutual funds across key performance and risk metrics.

---

## Overview

This project visualizes comprehensive mutual fund data to enable multi-dimensional performance comparison across fund categories, risk levels, and return horizons. The dashboard is designed to surface actionable insights without manual configuration, using dynamic slicers and interactive visuals.

---

## Dataset

- **Source:** Kaggle — Comprehensive Mutual Funds India Dataset
- **Size:** 600+ Indian mutual fund schemes
- **Key Fields:** `scheme_name`, `category`, `sub_category`, `NAV`, `returns_1yr`, `returns_3yr`, `returns_5yr`, `expense_ratio`, `risk_level`, `fund_size_cr`, `sharpe`, `sortino`, `alpha`, `beta`, `sd`, `fund_manager`, `amc_name`

---

## Features

- Fund size comparison across schemes (bar chart)
- 1Y/3Y/5Y returns comparison by fund (clustered bar chart)
- Category breakdown — Equity vs Debt vs Hybrid (donut chart)
- Expense ratio vs. returns correlation (scatter plot)
- Risk and performance reference table with Sharpe/Sortino ratios
- KPI cards for average returns, expense ratio, and fund size
- Dynamic slicers for **category**, **risk level**, and **sub-category** filtering

---

## Tech Stack

- **Power BI Desktop** — dashboard development
- **Power Query** — data cleaning and type formatting
- **DAX** — aggregations and measures

---

## Key Insights

- Equity funds dominate the dataset (~40% of schemes)
- Higher expense ratio does not consistently correlate with better returns
- Risk levels vary significantly within the same fund category
- Sharpe and Sortino ratios provide a more reliable performance signal than raw returns alone

---

## How to Open

1. Download `MutualFundDashboard.pbix`
2. Open with [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Use the slicers on the left to filter by category, risk level, or sub-category
