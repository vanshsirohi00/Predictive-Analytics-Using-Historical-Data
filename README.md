# Predictive Analytics Dashboard

> A browser-based predictive analytics tool using linear regression and time-series forecasting — built by **Vansh Sirohi**

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chart.js&logoColor=white)
![No Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)

---

## Overview

This project demonstrates predictive modeling concepts using a fully client-side HTML/JS dashboard. It forecasts future trends from historical data using **ordinary least squares (OLS) linear regression**, computes model accuracy metrics, and visualizes everything interactively.

No server, no backend, no build step — just open `index.html` in a browser.

---

## Features

- **Three built-in datasets** — Monthly Sales Revenue, Global Temperature Anomaly, App User Growth
- **Adjustable forecast horizon** — 6, 12, or 24 months ahead
- **Linear regression model** fitted using OLS (closed-form solution)
- **95% confidence interval** bands on the forecast
- **Four accuracy metrics** — R², RMSE, MAE, MAPE
- **Residuals plot** to diagnose model fit
- **Actual vs Predicted scatter plot** with perfect-fit diagonal
- Fully responsive — works on mobile and desktop

---

## Screenshots

| Historical Trend | Forecast with CI |
|---|---|
| Fitted regression over observed data | Predicted values ± confidence interval |

---

## Getting Started

### Option 1 — Open directly

```bash
# Clone the repo
git clone https://github.com/vanshsirohi/predictive-analytics-dashboard.git

# Open in browser
open index.html
# or just double-click index.html
```

### Option 2 — GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Visit `https://vanshsirohi.github.io/predictive-analytics-dashboard`

---

## How It Works

### Linear Regression (OLS)

Given `n` observations `(x₁, y₁) … (xₙ, yₙ)`, the slope and intercept are:

```
m = (n·Σxy − Σx·Σy) / (n·Σx² − (Σx)²)
b = (Σy − m·Σx) / n
```

Predictions: `ŷ = m·x + b`

### Confidence Interval

The 95% prediction interval for a future point at time `x*`:

```
CI = ŷ ± 1.96 · σ · √(1 + 1/n + (x* − x̄)² / Σ(xᵢ − x̄)²)
```

### Accuracy Metrics

| Metric | Formula | Interpretation |
|--------|---------|----------------|
| R² | `1 − SS_res/SS_tot` | Proportion of variance explained (1.0 = perfect) |
| RMSE | `√(Σ(yᵢ − ŷᵢ)²/n)` | Error in original units, penalises outliers |
| MAE | `Σ|yᵢ − ŷᵢ|/n` | Average absolute error |
| MAPE | `Σ|yᵢ − ŷᵢ|/yᵢ / n × 100` | Percentage error, scale-independent |

---

## Project Structure

```
predictive-analytics-dashboard/
├── index.html      # Complete dashboard (single file)
└── README.md       # This file
```

---

## Concepts Covered

- **Predictive modeling** — fitting a model to historical data
- **Trend analysis** — extracting directional signals from noisy data
- **Data-driven forecasting** — projecting future values with uncertainty quantification
- **Model evaluation** — interpreting R², RMSE, MAE, MAPE
- **Residual analysis** — diagnosing overfitting and systematic bias
- **Data preprocessing** — handling monthly time-series indexing and labelling

---

## Extending This Project

Ideas to take it further:

- [ ] Add **polynomial regression** (degree 2/3) for curved datasets
- [ ] Implement **moving average** smoothing
- [ ] Add **ARIMA** model via a Python backend (Flask/FastAPI)
- [ ] Allow **CSV upload** for custom datasets
- [ ] Export forecast table as CSV
- [ ] Add seasonal decomposition (trend + seasonality + residual)

---

## Author

**Vansh Sirohi**

---

## License

MIT — free to use, modify, and distribute.
