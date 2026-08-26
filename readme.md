# Systemic Market Risk & Financial Contagion Modeling

A research-grade system for detecting emerging systemic financial stress in
Indian markets (with global spillover variables), identifying the
assets/sectors that transmit that stress, estimating forward-looking stress
probabilities, and producing an interpretable **Systemic Risk Index (0-100)**.

> **Not a stock-price predictor.** This project measures *system-level
> fragility* — volatility regimes, cross-asset correlation stress, network
> connectedness, macro stress and anomaly signals — and combines them into an
> early-warning framework, following the Diebold-Yilmaz connectedness /
> financial-stability literature.

---

## ⚠️ Important — network access note

This repository was generated in a sandboxed environment **without live
internet access**, so the pipeline has not been executed end-to-end here.
Every module is fully coded and designed to run against real public
APIs/data — you just need to run it yourself on a machine with internet
access. Each data-acquisition module also has a `--synthetic` fallback mode
so you can validate the full pipeline mechanics (schemas, joins, feature
engineering, models, dashboard) with realistic fake data before wiring in
live sources.

```bash
# real data
python src/data/run_pipeline.py

# or, to sanity check the whole pipeline without internet:
python src/data/run_pipeline.py --synthetic
```

---

## 1. Research Questions

| # | Question |
|---|----------|
| RQ1 | Does network connectedness rise before systemic stress episodes? |
| RQ2 | Do network features improve early-warning prediction beyond volatility features alone? |
| RQ3 | Which sectors/assets act as net stress transmitters vs receivers? |
| RQ4 | Does feature importance shift across market regimes? |
| RQ5 | Can ML detect stress earlier than VIX/volatility alone? |
| RQ6 | Do macro shocks propagate differently across regimes? |
| RQ7 | Does combining market + macro + network data materially improve prediction over any single source? |

These are tested quantitatively in `notebooks/` and `src/evaluation/backtesting.py`,
not just discussed. See `outputs/reports/` after running the pipeline.

**Terminology discipline enforced throughout:**
`Correlation ≠ Causation` · `Anomaly ≠ Crisis` · `Spillover ≠ Proven Causal Contagion`.

---

## 2. Architecture

```text
Public APIs / Kaggle
        ↓
Data Acquisition  (src/data/)
        ↓
Data Validation
        ↓
Frequency Alignment
        ↓
Feature Engineering  (src/features/)
        ↓
 Volatility · Dependence · Macro Stress
        ↓
     Stress Features
        ↓
 Regime Detection · Anomaly Detection · Network Analysis
   (src/regimes/)   (src/anomaly/)      (src/network/)
        ↓
   Contagion Engine  (src/contagion/)
        ↓
   Early-Warning ML  (src/models/)
        ↓
   Explainable AI (SHAP)
        ↓
   SYSTEMIC RISK INDEX  (src/risk/)
        ↓
      Dashboard  (dashboard/app.py)
```

---

## 3. Data Variables, Sources & Backups

~30 series total (per the "20-40 series, not hundreds" design constraint).
Full machine-readable version: `data/metadata/data_dictionary.csv`.

### A. Indian Equity Indices (daily OHLCV)

| Variable | Primary Source | Ticker | Backup Source | History |
|---|---|---|---|---|
| NIFTY 50 | Yahoo Finance (`yfinance`) | `^NSEI` | NSE India historical archives (nseindia.com) | 2007–present |
| NIFTY Bank | Yahoo Finance | `^NSEBANK` | NSE archives | 2001–present |
| NIFTY Financial Services | Yahoo Finance | `NIFTY_FIN_SERVICE.NS` | NSE archives | 2018–present |
| NIFTY IT | Yahoo Finance | `^CNXIT` | NSE archives | 1996–present |
| NIFTY Auto | Yahoo Finance | `^CNXAUTO` | NSE archives | 2004–present |
| NIFTY Pharma | Yahoo Finance | `^CNXPHARMA` | NSE archives | 2005–present |
| NIFTY FMCG | Yahoo Finance | `^CNXFMCG` | NSE archives | 2005–present |
| NIFTY Metal | Yahoo Finance | `^CNXMETAL` | NSE archives | 2004–present |
| NIFTY Realty | Yahoo Finance | `^CNXREALTY` | NSE archives | 2007–present |
| NIFTY Energy | Yahoo Finance | `^CNXENERGY` | NSE archives | 2005–present |

### B. Major Listed Indian Bank Equities

| Bank | Ticker (NSE, via yfinance) |
|---|---|
| HDFC Bank | `HDFCBANK.NS` |
| ICICI Bank | `ICICIBANK.NS` |
| State Bank of India | `SBIN.NS` |
| Axis Bank | `AXISBANK.NS` |
| Kotak Mahindra Bank | `KOTAKBANK.NS` |
| IndusInd Bank | `INDUSINDBK.NS` |
| Bank of Baroda | `BANKBARODA.NS` |

Balance-sheet fields (GNPA, NNPA, CAR, ROA, ROE, NIM, deposits, advances) are
**not reliably available through a free real-time API**. Recommended
approach (documented as a second layer per project brief §4):

1. **Layer 1 (v1, automatable):** equity price/volume/market-cap only, via `yfinance`.
2. **Layer 2 (manual/semi-automated):** quarterly balance-sheet fields sourced
   from each bank's investor-relations disclosures, or from Kaggle datasets
   such as *"Indian Banks Financial Ratios"* / *"NSE/BSE Bank Fundamentals"*
   (verify license + freshness before use), loaded via `src/data/kaggle_loader.py`.

### C. Indian Macro Variables

| Variable | Primary Source | Backup | Frequency |
|---|---|---|---|
| RBI Repo Rate | RBI DBIE (Database on Indian Economy, `dbie.rbi.org.in`) | Trading Economics / manual CSV | Event-driven (~bi-monthly) |
| 10Y G-Sec Yield | RBI DBIE / CCIL | investing.com historical (manual) | Daily |
| CPI Inflation | MOSPI (mospi.gov.in) | FRED series `INDCPIALLMINMEI` | Monthly |
| WPI Inflation | Office of Economic Adviser (eaindustry.nic.in) | Manual CSV | Monthly |
| IIP (Index of Industrial Production) | MOSPI | FRED `INDPROINDMISMEI` | Monthly |
| GDP Growth | MOSPI | World Bank API (`NY.GDP.MKTP.KD.ZG`) | Quarterly |
| Bank Credit Growth | RBI DBIE (Sectoral Deployment of Credit) | Manual CSV | Monthly |
| Broad Money Supply (M3) | RBI DBIE | FRED `MYAGM2INM189N` | Monthly |
| USD/INR | Yahoo Finance | RBI reference rate | Daily |
| FX Reserves | RBI Weekly Statistical Supplement | Manual CSV | Weekly |

RBI/MOSPI do not expose a clean public REST API for all series; where no
API exists the module downloads the published CSV/XLS release directly
(documented per-series in the data dictionary) rather than scraping HTML.

### D. Global Variables

| Variable | Source | Ticker |
|---|---|---|
| S&P 500 | Yahoo Finance | `^GSPC` |
| Nasdaq Composite | Yahoo Finance | `^IXIC` |
| VIX | Yahoo Finance | `^VIX` |
| US 10Y Treasury Yield | Yahoo Finance / FRED | `^TNX` / `DGS10` |
| DXY (US Dollar Index) | Yahoo Finance | `DX-Y.NYB` |
| Brent Crude | Yahoo Finance | `BZ=F` |
| Gold | Yahoo Finance | `GC=F` |
| MSCI World proxy (ETF) | Yahoo Finance | `URTH` |

### E. Volatility

| Variable | Source | Ticker |
|---|---|---|
| India VIX | NSE India (`niftyindices.com`) / Yahoo Finance | `^INDIAVIX` |
| VIX | Yahoo Finance | `^VIX` |
| Realized vol, EWMA vol, vol-of-vol | **Derived** in `src/features/` from OHLCV | — |

All API endpoints, keys, and fallback status are recorded at runtime in
`data/metadata/source_status.csv` (written by `run_pipeline.py`).

---

## 4. Master Dataset Schema

Three normalized long-format tables + one wide analytical feature store.

**`market_master.csv`**
```
Date | Asset | Open | High | Low | Close | Volume | Return
```

**`macro_master.csv`**
```
Date | CPI | WPI | Repo_Rate | GDP | IIP | USDINR | Credit_Growth | Bond_Yield_10Y | FX_Reserves | M3
```

**`banking_master.csv`**
```
Date | Bank | Close | Market_Cap | Volume | GNPA | NNPA | Capital_Adequacy | ROA | ROE | NIM | Loans | Deposits
```

**`feature_store.parquet`** (final wide table, one row per trading day) —
built by `src/data/master_dataset.py`, joined on `Date`, forward-filled only
for genuinely low-frequency series (macro), never for price data.

---

## 5. Folder Structure

```text
AI-Systemic-Risk-Engine/
├── README.md
├── requirements.txt
├── .env.example
├── config/config.yaml
├── data/{raw/{market,macro,banking,global}, processed, metadata}
├── notebooks/  (01_data_collection ... 10_backtesting)
├── src/
│   ├── data/        # acquisition, validation, master dataset
│   ├── features/    # stress feature engineering
│   ├── regimes/      # KMeans / GMM / HMM regime detection
│   ├── anomaly/       # Isolation Forest / LOF / Autoencoder
│   ├── network/       # rolling correlation network + centrality
│   ├── contagion/     # Granger causality, Diebold-Yilmaz connectedness
│   ├── models/        # early-warning ML (LogReg/RF/XGB/LSTM) + SHAP
│   ├── risk/          # composite Systemic Risk Index construction
│   └── evaluation/    # walk-forward validation, crisis backtesting
├── models/            # saved model artifacts
├── outputs/{risk_scores,predictions,networks,reports}
├── dashboard/app.py   # Streamlit + Plotly, 6 tabs
└── tests/
```

---

## 6. Phase-by-Phase Roadmap

| Phase | Module | Deliverable |
|---|---|---|
| 1 | `src/data/` | Raw data lake + `data_dictionary.csv` |
| 2 | `notebooks/02_eda.ipynb` | Returns/drawdown/vol/correlation EDA |
| 3 | `src/features/stress_features.py` | Market/tail/correlation/liquidity/macro/cross-asset stress features |
| 4 | `src/network/network_analysis.py` | Rolling correlation network + centrality, normal vs stress comparison |
| 5 | `src/contagion/contagion_analysis.py` | Granger causality + Diebold-Yilmaz connectedness, net spillover score |
| 6 | `src/regimes/regime_detection.py` | KMeans → GMM → HMM regime timeline |
| 7 | `src/anomaly/anomaly_detection.py` | Isolation Forest / LOF / Autoencoder → Systemic Anomaly Score |
| 8 | `src/models/target.py` | Future-stress target definition (vol/drawdown/composite) |
| 9 | `src/models/train.py` | LogReg / RF / XGBoost / LSTM early-warning models, walk-forward validated |
| 10 | `src/models/explain.py` | SHAP-based driver attribution |
| 11 | `src/risk/systemic_risk_index.py` | Composite 0–100 Systemic Risk Index (equal / PCA / ML weighting) |
| 12 | `src/network/contagion_map.py` | Interactive contagion network for the dashboard |
| 13 | `src/evaluation/backtesting.py` | Historical crisis backtests (GFC, Euro crisis, COVID, 2022 shock, Indian corrections) |
| 14 | `src/risk/scenario_engine.py` | Rate/FX/oil/equity/vol shock scenario simulation |
| 15 | `dashboard/app.py` | 6-tab Streamlit dashboard |

## 7. Target Variable Methodology (Phase 8)

Defined and compared in `src/models/target.py`:

- **Option A — Volatility target:** realized volatility over the next `N`
  trading days exceeds its own trailing 90th/95th percentile.
- **Option B — Drawdown target:** maximum drawdown over the next `N` days
  exceeds a fixed threshold (e.g. -10%).
- **Option C — Composite target:** a blended future-stress score (vol +
  drawdown + correlation shock) exceeds its historical 90th percentile.

All three are computed and evaluated on (a) economic meaning, (b) label
stability across thresholds, (c) class balance, (d) out-of-sample
predictive usefulness (walk-forward AUC/PR-AUC) — see
`outputs/reports/target_selection.md` after running Phase 8/9. **No target
is hardcoded as "the" answer without this comparison being run.**

## 8. Validation Discipline (Phase 9)

- No random train/test splits — ever.
- Expanding-window + rolling-window walk-forward validation
  (`src/evaluation/walkforward.py`).
- Explicit leakage checks: target computed strictly from `t+1..t+N`, features
  strictly from `..t`; no feature is allowed to include same-day-or-later
  target information (`src/evaluation/leakage_checks.py`).

## 9. Running the full system

```bash
pip install -r requirements.txt
cp .env.example .env   # fill in any API keys you have (FRED, Kaggle, etc.)

python src/data/run_pipeline.py          # Phase 1
python src/models/train.py               # Phases 3–11
streamlit run dashboard/app.py           # Phase 15
```

## 10. Terminology & scope discipline

- **Correlation ≠ Causation** — the network/correlation modules never claim
  causal contagion; only Granger-causality and Diebold-Yilmaz directional
  connectedness results are described as directional predictive relationships,
  and even those are reported as statistical, not structural/causal, claims.
- **Anomaly ≠ Crisis** — `anomaly/` produces a *Systemic Anomaly Score*,
  which is a statistical outlier signal, not an automatic crisis label.
- **Spillover ≠ Proven Causal Contagion** — spillover/connectedness numbers
  describe *statistical co-movement and forecast-error variance
  decomposition*, not verified causal transmission mechanisms.
