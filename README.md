# Does Rent Control Change Market Rents? Evidence from Mountain View's Measure V

**Lisa Truong** · M.A. Applied Economics, San José State University

Difference-in-differences, autocorrelation diagnostics, and ARIMA forecasting applied to Mountain View, California's 2016 rent control law, using monthly Zillow rent data.

![Mountain View vs. neighboring cities](figures/fig1_rents.png)

## Question

In November 2016, Mountain View voters approved **Measure V**, which capped annual rent increases and added just-cause eviction protections for about 15,000 multi-family units. Neighboring cities with the same tech job market did not. **Did Mountain View's market rents grow differently after rent control took effect?**

## Key findings

| | Estimate | p-value |
|---|---|---|
| DiD effect on market rents | **−0.95%** (≈ −$31/month) | |
| Naive OLS standard errors | | 0.001 |
| Newey–West (12 lags) | | 0.002 |
| AR(1) feasible GLS (GLSAR) | | **0.12** |
| Placebo-in-space permutation (6 cities) | rank 4 of 6 | **0.67** |
| ARIMAX counterfactual forecast | −0.85% | 0 of 36 months outside 95% PI |

- **No robust effect on market rents.** The estimate is small and negative, and only looks significant when serial correlation is ignored.
- **Autocorrelation changes the conclusion.** Residuals are strongly autocorrelated (Durbin–Watson = 0.72, Breusch–Godfrey p = 0.0006, ρ = 0.64). Correcting for AR(1) errors raises the standard error 1.85× and removes significance, echoing Bertrand, Duflo & Mullainathan (2004).
- **Parallel trends holds.** There is no pre-period trend in the Mountain View–comparison gap (p = 0.98).
- **Comparison cities matter for forecasting.** An ARIMAX model using neighbors' rents forecasts a pre-period holdout far better (RMSE 1.1%) than Mountain View-only models (3.0–7.9%).
- **Interpretation.** California's Costa-Hawkins Act lets landlords reset rents at turnover and exempts post-1995 units, so a null effect on *asking* rents is plausible even if sitting tenants benefited.

| Autocorrelation in DiD residuals | Placebo test |
|---|---|
| ![ACF](figures/fig4_acf.png) | ![Placebo](figures/fig5_placebo.png) |

![Counterfactual forecast](figures/fig6_counterfactual.png)

## Methods

- **Difference-in-differences** with city and month fixed effects, shown to be equivalent to a single time-series "gap" regression
- **Event study** and pre-trend test for parallel trends
- **Autocorrelation:** Durbin–Watson, Breusch–Godfrey, ACF/PACF, Newey–West HAC, GLSAR (Prais–Winsten-style AR(1) FGLS)
- **Permutation inference:** placebo-in-space tests treating each comparison city as treated
- **Forecasting:** ADF stationarity tests, holdout model comparison (naive, drift, ARIMA, ARIMAX), counterfactual forecast, and a 12-month ARIMA forecast selected by AIC
- **Robustness:** alternative treatment dates, anticipation, comparison groups, and sample windows

## Data

| Data | Source |
|---|---|
| Monthly rent index (ZORI, smoothed, all homes plus multifamily), city level | [Zillow Research](https://www.zillow.com/research/data/) |
| Measure V (CSFRA) effective date: December 23, 2016 | [City of Mountain View](https://www.mountainview.gov/our-city/departments/housing/rent-stabilization/csfra-act-regulations-and-resolutions) |

**Sample:** Mountain View vs. Palo Alto, Redwood City, San Mateo, Santa Clara, and Sunnyvale, May 2015 – December 2019 (56 months). The window ends before California's statewide rent cap (AB 1482) and COVID-19.

**Files included** (data cleaning pipeline)

| Stage | File | Contents |
|---|---|---|
| 1. Raw | `City_zori_uc_sfrcondomfr_sm_month.csv` | Full Zillow city-level file, 4,056 US cities, wide format (downloaded December 2026) |
| 2. Filtered | `zori_mountain_view_snapshot.csv` | The 10 candidate Bay Area cities |
| 3. Clean panel | `rent_panel.csv` | Long format, gaps interpolated, balanced 6 cities × 56 months, with log rent and DiD variables |

Source: Zillow Observed Rent Index. Cleaning steps are in Section 5 of the notebook.

## Limitations

One treated city with five comparisons gives low power. The pre-period is short (20 months), Zillow's smoothing creates mechanical autocorrelation, and ZORI measures asking rents, including units Measure V does not cover. See Section 12 of the notebook for the full list.

## How to run

1. Open `Mountain_View_Rent_Control.ipynb` in [Google Colab](https://colab.research.google.com/) (File → Upload notebook) or locally with Jupyter.
2. Run all cells. In Colab, data is cached to `MyDrive/rent_control_project/`; locally, to `./rent_control_project/`.

Local setup:
```bash
pip install -r requirements.txt
jupyter notebook Mountain_View_Rent_Control.ipynb
```

## Repository structure

```
├── Mountain_View_Rent_Control.ipynb       # full analysis with outputs
├── City_zori_uc_sfrcondomfr_sm_month.csv  # 1. raw Zillow file
├── zori_mountain_view_snapshot.csv        # 2. filtered to 10 cities
├── rent_panel.csv                         # 3. clean analysis panel
├── figures/                               # key figures used in this README
├── requirements.txt
└── README.md
```

## References

- Bertrand, M., Duflo, E., & Mullainathan, S. (2004). How much should we trust differences-in-differences estimates? *Quarterly Journal of Economics*, 119(1), 249–275.
- Diamond, R., McQuade, T., & Qian, F. (2019). The effects of rent control expansion on tenants, landlords, and inequality: Evidence from San Francisco. *American Economic Review*, 109(9), 3365–3394.
