# Healthcare Forecasting & Analytics

A collection of forecasting and statistical analysis projects focused on healthcare demand and operational metrics. Models are built in Excel using time-series and regression techniques, with performance evaluated through standard error and accuracy measures.

## Overview

- Built forecasting models using **Moving Average**, **Exponential Smoothing**, and **Regression** techniques to predict healthcare demand and operational metrics.
- Evaluated model performance using **MAD**, **MSE**, and forecast accuracy measures to identify optimal forecasting approaches.
- Developed machine learning and statistical analysis projects using **Python**, **R**, and healthcare datasets to support predictive decision-making.

## Project Files

| File | Description |
|------|-------------|
| [`Forecasting 1.xlsx`](Forecasting%201.xlsx) | Excel workbook containing time-series and regression forecasting analyses |

## Excel Workbook Contents

### Sheet 1: Time Series

Forecasts weekly **heart attack patient admissions** to the emergency department using multiple methods:

| Method | Description |
|--------|-------------|
| Arithmetic Mean | Simple average-based forecast |
| LPV (Last Period Value) | Forecast using the most recent observed value |
| MA (4) | 4-period Moving Average |
| ES (0.1) | Exponential Smoothing with α = 0.1 |
| ES (0.3) | Exponential Smoothing with α = 0.3 |

Each method includes forecast errors, absolute errors, and squared errors. Summary metrics (**Bias**, **MAD**, **MSE**) are calculated to compare model performance.

### Sheet 2: Regression

Uses **linear regression** to forecast **sales (cases)** based on **time (days)**:

- Regression equation: `Y = a + bX` → `Y = 4.8 + 1.0X`
- Includes forecasted values, absolute errors, and **MAD** / **MAD-II** accuracy measures
- Full regression output: Multiple R, R², Adjusted R², ANOVA, coefficients, and residual analysis

## Forecasting Methods

### Time-Series Techniques

- **Moving Average (MA)** — Smooths short-term fluctuations by averaging recent observations
- **Exponential Smoothing (ES)** — Applies weighted averages with greater emphasis on recent data
- **Last Period Value (LPV)** — Naive forecast using the previous period as the next forecast

### Regression

- **Simple Linear Regression** — Models the relationship between an independent variable (time) and a dependent variable (sales/demand)

## Performance Metrics

| Metric | Description |
|--------|-------------|
| **MAD** (Mean Absolute Deviation) | Average absolute forecast error |
| **MSE** (Mean Squared Error) | Average squared forecast error |
| **Bias** | Systematic over- or under-forecasting tendency |
| **R²** | Proportion of variance explained by the regression model |

## Technologies

- **Excel** — Forecasting models, error calculations, and regression analysis
- **Python** — Statistical analysis and machine learning
- **R** — Statistical computing and healthcare data analysis

## Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/Healthcare-Forecasting-and-Analytics.git
   ```
2. Open `Forecasting 1.xlsx` in Microsoft Excel or a compatible spreadsheet application.
3. Review the **time series** sheet for demand forecasting comparisons and the **regression** sheet for sales forecasting analysis.

## License

This project is for educational and analytical purposes.
