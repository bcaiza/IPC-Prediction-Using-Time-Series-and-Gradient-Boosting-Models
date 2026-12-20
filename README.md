# IPC-Prediction-Using-Time-Series-and-Gradient-Boosting-Models

**City-level ARIMA and SARIMA models versus a global Gradient Boosting model, benchmarked against the naive forecast and the historical mean**

Master's Thesis (TFM) · Master's in Computer Science · Universidad Internacional del Ecuador (UIDE)

---

## Overview

This repository contains the full notebook for my master's thesis. The study tests whether **ARIMA** and **SARIMA** models (fitted separately for each city) and a global **Gradient Boosting** model (trained on all nine cities at once) can forecast the monthly percentage change in the Consumer Price Index (CPI) better than two simple benchmarks: the **naive forecast** and the **historical mean**. Forecast horizons are **1, 2 and 3 months**.

**Cities:** Quito, Guayaquil, Cuenca, Ambato, Machala, Manta, Loja, Esmeraldas and Santo Domingo.

**Target variable:**

$$V_{c,m} = \left(\frac{CPI_{c,m} - CPI_{c,m-1}}{CPI_{c,m-1}}\right)\times 100$$

### Hypothesis

> ARIMA, SARIMA and Gradient Boosting will achieve a significantly lower RMSE than the naive forecast and the historical mean, according to the Diebold-Mariano test, in at least three of the nine cities and for horizons of one, two and three months.

---

## Data

| Item | Details |
|---|---|
| Source | [INEC](https://www.ecuadorencifras.gob.ec/) (Ecuador's National Institute of Statistics and Census): spliced CPI indices by national, regional and city level, with the full COICOP hierarchy |
| File | `ipc_ind_nac_reg_ciud_emp_clase_06_2026.xlsx` |
| Period | Jan 2005 to Jun 2026 (258 months). Santo Domingo starts in Jan 2015 (138 months) |
| Base years | 2004 = 100 until Dec 2014 and 2014 = 100 from Jan 2015 (spliced series) |
| Observations | 2,202 index levels and 2,193 monthly changes |

> The INEC file is **not included** in this repository. Download it from the INEC website and place it next to the notebook, or change `RUTA_DATOS` in the parameters cell.

The notebook's loader detects the file layout on its own: dates in rows or columns, and several month formats. It then picks the **general index** row for each city. It also accepts a tidy CSV with the columns `fecha, ciudad, ipc` (date, city, CPI).

---

## Methodology (CRISP-DM)

| Phase | Section | Content |
|---|---|---|
| 1. Business understanding | §1 | Problem, hypothesis and decision rule |
| 2. Data understanding | §2–§3 | Loading, integrity checks and 16 exploratory analyses |
| 3. Data preparation | §4 | Walk-forward validation and predictor features |
| 4. Modeling | §5–§7 | Benchmarks, city-level ARIMA/SARIMA and global Gradient Boosting |
| 5. Evaluation | §8–§10 | MAE, RMSE, Diebold-Mariano test and hypothesis testing |
| 6. Deployment | §11 | Results export only (no production system) |

### Exploratory analysis

The exploratory analysis covers:

- **Seasonality:** Kruskal-Wallis test, plus STL decomposition with trend and seasonal strength
- **Stationarity:** ADF and KPSS tests
- **Normality:** Jarque-Bera and Shapiro-Wilk tests
- **Heteroskedasticity:** ARCH-LM and McLeod-Li tests
- **Structural breaks:** Welch, Levene, Zivot-Andrews and CUSUM tests, plus the effect of the 2015 base-year splice
- **Dependence and predictability:** ACF and PACF, and theoretical predictability
- **Relations between cities:** correlation and hierarchical clustering
- **COICOP divisions:** an analysis of the spending divisions

### Validation scheme

- **Rolling-origin (walk-forward) validation** with an expanding window. Each forecast uses only data observed up to its origin.
- **Gradient Boosting validation:** Jul 2020 to Jun 2022 (24 months). This period is used only for hyperparameter selection.
- **Test period:** Jul 2022 to Jun 2026, which gives **48 months × 9 cities × 3 horizons**. All models are evaluated on exactly the same target dates.

### Models

| Model | Type | Specification |
|---|---|---|
| Naive | Benchmark | $\hat y_{t+h} = y_t$ |
| Historical mean | Benchmark | City mean up to the forecast origin |
| ARIMA $(p,d,q)$ | Local (per city) | $p,q \in \{0..3\}$ chosen by AIC; $d$ from ADF and KPSS |
| SARIMA $(p,d,q)(P,D,Q)_{12}$ | Local (per city) | $p,q \in \{0..2\}$, $P,Q \in \{0,1\}$ chosen by AIC; $D=1$ only if $F_S > 0.64$ |
| Gradient Boosting | Global (9 cities) | One model per horizon (direct strategy), retrained at every origin |

The ARIMA and SARIMA orders are identified with data up to the first forecast origin. The **coefficients are re-estimated at every origin**, and forecasts are recursive.

**Gradient Boosting features (27):**

- 12 lags
- 3-, 6- and 12-month moving averages
- Month of the target date, as an integer and as sine and cosine terms
- One-hot city indicators

Hyperparameters are chosen from a grid of 36 combinations per horizon.

### Evaluation

- **Metrics:** RMSE (primary metric), MAE, and RMSE relative to the naive forecast.
- **Significance:** one-sided **Diebold-Mariano** test with squared-error loss and the Harvey-Leybourne-Newbold (1997) correction, at α = 0.05.
- **Decision rule:** a model passes at horizon $h$ if it significantly beats **both benchmarks** in at least 3 cities. The hypothesis holds for a model if it passes at all three horizons.

---

## Key Results

### Aggregate RMSE (9 cities, test period)

| Model | h = 1 | h = 2 | h = 3 |
|---|---|---|---|
| Naive | 0.8152 | 0.7787 | 0.7602 |
| **Historical mean** | **0.5656** | **0.5654** | 0.5653 |
| ARIMA | 0.5910 | 0.5757 | 0.5721 |
| SARIMA | 0.5829 | 0.5761 | 0.5740 |
| **Gradient Boosting** | 0.5669 | 0.5705 | **0.5639** |

### Hypothesis test

| Model | Cities with a significant improvement over naive (h = 1/2/3) | Over historical mean | Over both | Verdict |
|---|---|---|---|---|
| ARIMA | 8 / 8 / 9 | 0 / 0 / 0 | 0 / 0 / 0 | Not supported |
| SARIMA | 9 / 7 / 9 | 0 / 0 / 0 | 0 / 0 / 0 | Not supported |
| Gradient Boosting | 9 / 8 / 9 | 0 / 0 / 0 | 0 / 0 / 0 | Not supported |

**The hypothesis is not supported.** All three models clearly beat the naive forecast. None of them significantly beats the historical mean in any city or at any horizon.

**Best model by RMSE** across the 27 city × horizon combinations: historical mean (13), Gradient Boosting (6), SARIMA (5) and ARIMA (3).

### Interpretation

The exploratory analysis anticipates this result:

- **Low persistence:** first-order autocorrelation (ρ₁) ranges from 0.02 to 0.24. When ρ₁ < 0.5, the naive forecast is theoretically worse than the mean. That makes the historical mean a hard benchmark to beat.
- **Seasonality is significant but moderate:** Kruskal-Wallis detects it in all 9 cities. Even so, no STL seasonal strength exceeds 0.64.
- **Heavy tails and heteroskedasticity** appear in most cities. As a result, extreme months weigh heavily on the RMSE.
- **The mean level shifts after the 2015 splice.** This affects every model trained on an expanding window.

---

## Repository Structure

```
.
├── TFM_IPC_Ecuador_Pronostico.ipynb    # Full notebook (CRISP-DM)
├── README.md
└── resultados/                         # Created when the notebook runs
    ├── dataset_ipc_9_ciudades.csv      # Cleaned dataset in long format
    ├── pronosticos_walk_forward.csv    # All test-period forecasts
    ├── metricas_por_ciudad.csv         # MAE and RMSE by model, city and horizon
    ├── diebold_mariano.csv             # DM statistics and p-values
    ├── resultados_tfm_ipc.xlsx         # All tables, one per sheet
    ├── configuracion_ejecucion.json    # Parameters, hyperparameters and versions
    └── figuras/                        # Charts as 200-dpi PNGs
```

> The notebook's code, comments and outputs are in Spanish.

---

## How to Run

### Option 1: Google Colab

1. Open the notebook in Colab.
2. Upload the INEC file to the runtime.
3. Run all cells (*Runtime → Run all*).

### Option 2: Local

```bash
git clone https://github.com/<username>/<repository>.git
cd <repository>
python -m venv .venv
source .venv/bin/activate        # On Windows: .venv\Scripts\activate
pip install pandas numpy scipy matplotlib seaborn statsmodels scikit-learn openpyxl xlrd joblib jupyter
jupyter notebook TFM_IPC_Ecuador_Pronostico.ipynb
```

> The cell that downloads `ipc_todo.xlsx` uses `google.colab.files` and only works in Colab. When running locally, skip that cell or comment out the `files.download(...)` line.

### Configurable parameters

All parameters are in the **"Parámetros del estudio"** (study parameters) cell:

| Parameter | Default | Description |
|---|---|---|
| `RUTA_DATOS` | `ipc_ind_nac_reg_ciud_emp_clase_06_2026.xlsx` | INEC file or tidy CSV |
| `HORIZONTES` | `[1, 2, 3]` | Forecast horizons in months |
| `INICIO_TEST` | `2022-07-01` | First test target date |
| `MESES_VALIDACION` | `24` | Validation months for Gradient Boosting |
| `GB_REENTRENAR_CADA` | `1` | Gradient Boosting retraining frequency during testing (months) |
| `ALFA` | `0.05` | Diebold-Mariano significance level |
| `MIN_CIUDADES_HIPOTESIS` | `3` | Minimum number of cities needed to support the hypothesis |
| `SEMILLA` | `42` | Random seed |
| `N_JOBS` | `-1` | CPU cores for parallel processing |

### Approximate runtime

On a standard Colab runtime, a full run takes about **25 minutes**:

| Step | Approximate time |
|---|---|
| Gradient Boosting hyperparameter search | ~16 min |
| ARIMA/SARIMA walk-forward | ~3 min |
| Gradient Boosting walk-forward | ~3 min |
| ARIMA/SARIMA order identification | ~2 min |

---

## Tested Environment

| Library | Version |
|---|---|
| Python | 3.13 |
| pandas | 2.2.3 |
| numpy | 2.4.6 |
| statsmodels | 0.15.0 |
| scikit-learn | 1.6.1 |
| scipy | 1.16.3 |
| matplotlib | 3.10.0 |
| seaborn | 0.13.2 |

---

## Limitations and Future Work

**Limitations:**

- The 48-month test period limits the power of the Diebold-Mariano test.
- Santo Domingo has a short series.
- The base-year splice introduces structural breaks.
- The scope covers short-term forecasting only.

**Future work:**

- Hierarchical or COICOP-division models
- Exogenous variables such as oil prices, exchange rates and trading partners' CPI
- Forecast combination
- Algorithms such as LightGBM or XGBoost

---

## Author

Boris Caiza, Alvaro Quisilema, Josue Tello
Master's in Computer Science, UIDE
[Email or LinkedIn]


---

## License

Released under the [MIT License](LICENSE). The CPI data belongs to Ecuador's National Institute of Statistics and Census (INEC).
