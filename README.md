# Forecasting CTA Rail Ridership with Time Series Models

Final group project for **ADSP 31006 — Time Series Analysis and Forecasting** at the University of Chicago (Winter 2026).

We forecast monthly Chicago Transit Authority (CTA) rail boardings from 25 years of daily ridership data (Jan 2001 – Nov 2025) and compare a seasonal naive baseline, regression models, exponential smoothing (ETS), and SARIMA. A central theme is the COVID-19 structural break: average monthly rail boardings fell about 46% after 2020, so a single model fit to the full history forecasts poorly.

## Team

| Member | Part |
|---|---|
| Lucy Lu | Data cleaning (Python) |
| Vicky Chen | Seasonal naive baseline, exponential smoothing (ETS) |
| Lin Xi | Regression models (MLR, GLS, regression with ARIMA errors) |
| Ginger Zhou | SARIMA |

## Data

- **Source:** [CTA – Ridership – Daily Boarding Totals](https://data.cityofchicago.org/Transportation/CTA-Ridership-Daily-Boarding-Totals/6iiy-9s97/about_data), City of Chicago Data Portal (downloaded 2026-02-19)
- **Raw:** `data/CTA_-_Ridership_-_Daily_Boarding_Totals_20260219.csv` — daily bus, rail, and total boardings by day type
- **Cleaned:** `data/cleaned_CTA_ridership.csv` — output of `01_data_cleaning/Data_Cleaning.ipynb` (parsed dates, numeric columns, readable day types, sorted by date)

All models use **monthly total rail boardings** (daily values summed by month).

## Approach

- **Structural break:** the series is split into pre-COVID (Jan 2001 – Feb 2020) and post-COVID (Jan 2021 onward), with 2020 treated as a transition period. The ETS, SARIMA, and seasonal naive forecasts are fit on post-COVID data; the regression models use the full series with a post-COVID indicator and a trend interaction.
- **Holdout test:** the last 12 months (Dec 2024 – Nov 2025).
- **Cross-validation:** rolling-origin (time series) cross-validation to check that results hold across different forecast start dates.

## Results

Test-set and cross-validation results as reported in the final presentation ([slides](docs/Time_Series_Group1_slides.pdf)):

| Model | Test RMSE | Test MAE | Test MAPE | CV avg. MAPE |
|---|---:|---:|---:|---:|
| Seasonal naive (baseline) | 774,561 | 717,746 | 6.27% | 8.38% |
| Regression + ARIMA errors | 823,567 | 687,401 | 6.47% | 7.48% |
| Regression on lags (lag 1 + lag 12)\* | 513,263 | 455,801 | 3.99% | 4.88% |
| ETS(A,Ad,A) | 482,380 | 416,063 | 3.67% | 4.19% |
| **SARIMA: ARIMA(0,1,1)(1,1,0)[12], Box-Cox λ ≈ 0.831** | **407,956** | **327,650** | **3.10%** | 4.47% |

\* The lag-regression variant appears in the slides; its code is not included in this repository.

**Final model:** ARIMA(0,1,1)(1,1,0)[12] with a Box-Cox transformation, which had the lowest holdout error and stable performance across rolling origins. Its 12-month forecast points to peak ridership in August–October (13M+ boardings per month) and a winter low under 10M, which led to recommendations to scale up service in the fall and schedule heavy maintenance in December–February.

## Repository structure

```
├── data/                          # raw and cleaned CSVs
├── 01_data_cleaning/              # Python notebook: raw CSV -> cleaned CSV
├── 02_seasonal_naive_ets/         # seasonal naive baseline and ETS models
├── 03_regression/                 # linear regression, GLS, regression with ARIMA errors
├── 04_sarima/                     # SARIMA models + eacf.R helper
├── docs/                          # project proposal and final slides
└── cta-ridership-forecasting.Rproj
```

Each analysis folder has an R Markdown source (`.Rmd`) and its knitted report (`.html`). GitHub displays `.html` files as source code, so download a report and open it in a browser to see the rendered output and plots.

## How to run

**R analyses** (R 4.x, RStudio recommended)

1. Install the packages:
   ```r
   install.packages(c("tidyverse", "lubridate", "forecast", "tseries", "zoo", "Metrics", "MuMIn", "nlme"))
   ```
2. Open `cta-ridership-forecasting.Rproj` in RStudio.
3. Open any `.Rmd` file and click **Knit**. Each file reads `../data/cleaned_CTA_ridership.csv` relative to its own folder.

**Data cleaning** (Python 3 + pandas): run `01_data_cleaning/Data_Cleaning.ipynb` from inside its folder. It reads the raw CSV and writes `data/cleaned_CTA_ridership.csv`.

## Acknowledgements

- Data: City of Chicago Data Portal.
- `04_sarima/eacf.R` is the extended sample ACF function by K.S. Chan, from the `TSA` R package (Cryer & Chan, *Time Series Analysis with Applications in R*).
