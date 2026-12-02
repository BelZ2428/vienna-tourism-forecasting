# Vienna Tourism Forecasting

**Time Series Forecasting | Business Analytics | Power BI**

An end-to-end analytics project using official Austrian tourism statistics to analyze historical demand in Vienna, evaluate forecasting models, and translate a 12-month forecast into actionable business recommendations.

## Project Overview

The project addresses a practical business question: **How can historical tourism demand be used to support capacity planning, staffing, budgeting, and revenue management in Vienna?**

- Historical period: January 2010 – September 2026 (201 monthly observations)
- Forecast period: October 2026 – September 2027
- Target: monthly overnight stays
- Forecast uncertainty: 80% and 95% monthly prediction intervals

## Key Results

| Indicator | Result |
|---|---:|
| Overnight stays in 2025 | 20.09 million |
| Growth in 2025 vs. 2019 | +14.1% |
| Growth in Jan–Sep 2026 vs. Jan–Sep 2025 | +4.33% |
| Foreign overnight stays share in 2025 | 83.12% |
| Selected model backtesting WAPE | 5.44% |
| Relative WAPE reduction vs. Seasonal Naive | 24.8% |
| Forecast overnight stays (12 months) | 21.53 million |
| Expected growth vs. previous 12 months | +3.94% |

December replaced August as the month with the highest average share of annual overnight stays when comparing 2010–2019 with 2023–2025. The forecast indicates a December 2026 peak of 2.24 million overnight stays and a February 2027 low of 1.26 million.

## Power BI Dashboard

The two-page interactive report combines historical tourism KPIs with forward-looking demand indicators.

### Tourism Overview

Annual demand trends, year-over-year growth, arrivals, average length of stay, rolling 12-month demand, seasonality, and visitor origin.

![Tourism Overview](images/tourism_overview.png)

### Demand Forecast

Monthly point forecasts, 95% prediction intervals, expected growth, peak and low-demand months, historical forecast error, and planning priorities.

![Demand Forecast](images/demand_forecast.png)

[Power BI report (.pbix)](powerbi/tourism_forecasting.pbix)

## Data Source

- **Provider:** Statistik Austria (Statistics Austria)
- **Dataset:** [Monthly tourist arrivals and overnight stays](https://data.statistik.gv.at/web/meta.jsp?dataset=OGD_touextsai_Tour_HKL_1)
- **Dataset ID:** `OGD_touextsai_Tour_HKL_1`
- **Data snapshot:** downloaded on 11 November 2026
- **Attribution:** Datenquelle: Statistik Austria

The processed dataset contains monthly arrivals, overnight stays, domestic and foreign overnight stays, and average length of stay.

### Data License

The original dataset is provided by Statistik Austria under the Creative Commons Attribution 4.0 International (CC BY 4.0) license.

**Attribution:** Datenquelle: Statistik Austria — data.statistik.gv.at

**License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

The original data were filtered, cleaned, and aggregated to create a monthly tourism dataset for Vienna. Additional indicators and forecasts were generated as part of this project.

## Analytical Workflow

| Stage | Notebook | Scope |
|---|---|---|
| Data preparation | [01](notebooks/01_data_preparation.ipynb) | Filtering, aggregation, data quality checks, CSV export |
| Exploratory analysis | [02](notebooks/02_exploratory_analysis.ipynb) | Growth, seasonality, pandemic disruption, recovery and visitor origin |
| Modeling and backtesting | [03](notebooks/03_modeling_backtesting.ipynb) | Benchmarking, COVID treatment, rolling-origin evaluation and residual diagnostics |
| Final forecast | [04](notebooks/04_final_forecast.ipynb) | Model refitting, monthly forecasts, prediction intervals and export |
| Business insights | [05](notebooks/05_business_insights.ipynb) | Business recommendations, monitoring KPIs and limitations |

## Forecasting Methodology

The analysis compares Seasonal Naive, ETS, SARIMA and SARIMAX approaches, including alternative treatments of the pandemic disruption. Eleven model configurations are evaluated across six expanding-window rolling-origin folds with a 12-month forecast horizon. A post-COVID-only model is evaluated separately on two comparable folds.

Model performance is assessed using MAE, RMSE and WAPE, with WAPE as the primary selection metric. Metrics are pooled across forecast observations rather than averaged across folds.

### Model Performance

| Model | MAE | RMSE | WAPE |
|---|---:|---:|---:|
| **COVID Missing A** | **88,996** | **109,996** | **5.44%** |
| SARIMA 3 | 96,874 | 122,876 | 5.92% |
| COVID Missing C | 116,209 | 145,192 | 7.11% |
| SARIMA 2 | 116,353 | 151,601 | 7.11% |
| Seasonal Naive | 118,310 | 139,775 | 7.23% |
| ETS Multiplicative | 119,365 | 150,939 | 7.30% |

See the [modeling notebook](notebooks/03_modeling_backtesting.ipynb) for the full comparison.

### Selected Model

**SARIMA(1,0,0)(1,1,0)[12] — COVID Missing A**

Observations from March 2020 through December 2021 are treated as missing during model estimation, preserving the regular monthly time index and retaining the original historical observations for reporting.

This configuration achieved the lowest pooled MAE, RMSE and WAPE across all six folds. However, the alternative SARIMA 3 performed better on the two most recent folds and showed less evidence of residual autocorrelation. Model selection therefore prioritizes overall historical forecasting performance rather than assuming that the selected model is statistically optimal.

## Business Recommendations

| Business area | Recommended action | Monitoring KPIs |
|---|---|---|
| Capacity planning | Schedule maintenance during low-demand months and review peak capacity | Utilization, occupancy |
| Workforce planning | Align staffing with monthly demand | Labor cost, overtime, productivity |
| Financial planning | Use market forecasts alongside company-specific data and scenario budgets | Budget variance, EBITDA, cash flow |
| Revenue management | Evaluate seasonal pricing and targeted offers | ADR, RevPAR, occupancy |
| Marketing | Target low-demand periods and encourage longer stays | CAC, ROAS, length of stay |
| Risk management | Monitor forecast deviations and update models as new data arrive | WAPE, MAE, bias, interval coverage |

## Project Structure

```text
vienna-tourism-forecasting/
├── data/
│   ├── raw/                         # Official source files and metadata
│   └── processed/
│       ├── vienna_overnight_stays_monthly.csv
│       ├── model_performance.csv
│       └── vienna_overnight_stays_forecast.csv
├── notebooks/
│   ├── 01_data_preparation.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   ├── 03_modeling_backtesting.ipynb
│   ├── 04_final_forecast.ipynb
│   └── 05_business_insights.ipynb
├── powerbi/
│   └── tourism_forecasting.pbix
├── images/
│   ├── tourism_overview.png
│   └── demand_forecast.png
├── requirements.txt
├── .gitignore
└── README.md
```

## Reproducibility

The project was developed using Python 3.13.9. Download or clone the repository and open a terminal in its root directory.

```bash
python -m pip install -r requirements.txt
python -m pip install notebook
python -m notebook
```

Ensure the original source CSV files and their metadata are available in `data/raw/`. Run notebooks 01–04 in numerical order to regenerate the processed datasets and forecast. Notebook 05 contains the business interpretation.

### Power BI Setup

Open [tourism_forecasting.pbix](powerbi/tourism_forecasting.pbix) in Power BI Desktop. The report contains imported data, so you can explore the existing dashboards without refreshing the data.

To refresh the report using your local copy of the repository:

1. Select **Home → Transform data** to open Power Query Editor.
2. Select the `ProjectPath` parameter (or open **Home → Manage Parameters**).
3. Set its current value to the absolute path of your local repository root, for example `C:\Projects\vienna-tourism-forecasting`. Do not include a trailing backslash or quotation marks.
4. Select **Close & Apply**.
5. Select **Home → Refresh** in Power BI Desktop and save the report.

All three CSV sources are configured through the same parameter:

| Power Query | Source relative to `ProjectPath` |
|---|---|
| `FactTourism` | `data/processed/vienna_overnight_stays_monthly.csv` |
| `FactForecast` | `data/processed/vienna_overnight_stays_forecast.csv` |
| `ModelPerformance` | `data/processed/model_performance.csv` |

Only `ProjectPath` needs to be changed; individual query paths do not require manual editing. For the original data snapshot, the expected row counts are 201, 12 and 11, respectively.

## Limitations and Future Improvements

- The dataset is limited to 201 monthly observations and includes a major structural disruption during the pandemic.
- Backtesting windows overlap, and model selection uses the same evaluation periods; the reported accuracy is not an independent holdout estimate.
- Residual diagnostics indicate remaining autocorrelation (Ljung–Box p = 0.0090) and heteroskedasticity in the selected approach.
- Prediction interval coverage has not been validated across the full 12-month horizon. Monthly bounds should not be summed to obtain an annual prediction interval.
- City-level overnight stays are a market demand indicator, not a direct forecast of individual business revenue or occupancy.

Future work includes independent validation against newly released observations, horizon-specific interval calibration, external demand drivers, and automated data updates and model monitoring.

## Technologies

- **Python:** pandas, NumPy, matplotlib, statsmodels
- **Analysis:** Jupyter Notebook, time series analysis, rolling-origin backtesting
- **Business intelligence:** Power BI Desktop, Power Query, DAX, data modeling

