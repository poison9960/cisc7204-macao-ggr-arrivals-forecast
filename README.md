# CISC7204 Class L — Team 02 · Final Project Archive

**Project:** Visitor Arrivals and Macao's Gaming Revenue: A Regime-Aware Forecast Evaluation, 2019–2025
**Course:** CISC7204 Data Science and Data Visualization, Class L, Team 02 · University of Macau · 2026/2027 Semester 1
**Members:** HUANG Yudan MC653633 · CHEN Yuhan MC655401 · WANG Paner MC643160 · WU Ling MC648566 · LIU Yingtong MC649032 · LI Yulin MC648955

## What this archive contains

| Path | Description |
|---|---|
| `CISC7204_Assignment02_84m.ipynb` | Main analysis notebook: acquisition, validation, EDA, baseline models, regime diagnosis, validation-based window selection, 2025 holdout, rolling backtest and diagnostics. |
| `data/raw/` | Three official raw series: DICJ monthly GGR, MGTO total arrivals, MGTO arrivals by 28 source markets (2019-01 → 2025-12). Read-only source data. |
| `data/processed/panel_84m.csv` | Pre-built cleaned 84-month panel, synced with the notebook output. |
| `data_dictionary_84m.csv` | Variable definitions, units and sources. |
| `gambling_visitors_cleaned.csv` | Final cleaned panel written by the notebook (84 rows × 31 columns). |
| `figures/` | Eight notebook-generated figures (fig1 → fig8). |
| `READABILITY_STATEMENT.md` | Reading order, file map, key terms, data provenance and reproducibility checklist. |

## Research summary

The panel covers 84 consecutive months (2019-01 → 2025-12). Pooling all 84 months makes every
model fail out of sample (test R² negative) because the sample mixes pre-COVID, pandemic and
reopening regimes; Chow tests reject a single relationship at 2020-02 and 2023-01. The training
window length is selected on **2024 validation data only**; the 2025 test months are untouched until
the final single holdout. The selected 24-month model gives 2025 test R² **0.658**, RMSE **941.6**,
MAE **832.9** — comparable to the original 48-month Model 4 (0.666 / 929.3 / 755.3). The rolling
one-step backtest (RMSE 1,967.6, MAE 1,430.5) beats seasonal naive; its edge over last value is not
significant. The 84-month extension is a regime diagnostic / stress test, not a claim that more data
buys a higher R².

## Environment and installation

Python 3.10+ recommended. Dependencies:

```
pandas
numpy
scikit-learn
scipy
matplotlib
seaborn
```

Install them (optional virtual environment first):

```bash
python -m pip install pandas numpy scikit-learn scipy matplotlib seaborn
```

## How to test-run

1. Unzip this archive and open the notebook **from the archive root folder** (the notebook uses
   `Path.cwd()` relative paths; do not launch it from another directory).
2. Confirm the three raw files exist under `data/raw/` and are not renamed.
3. In Jupyter, run **Kernel → Restart & Run All**. The notebook should finish with no errors and
   regenerate the cleaned panel, `data/processed/panel_84m.csv` and the eight figures in `figures/`.
4. Cross-check the reported numbers against the comparison table in the notebook's final module.

## Reproducibility checklist

- [ ] `data/raw/` contains the three original files, unchanged.
- [ ] Restart & Run All completes without errors.
- [ ] `figures/` holds exactly the eight figures fig1 → fig8.
- [ ] `gambling_visitors_cleaned.csv` has 84 rows × 31 columns.
- [ ] Every number in the report and deck traces to a notebook cell.

## Repository

Public GitHub repository: **[insert public GitHub URL before submission]**

## Scope and limitations

Association and prediction only — no causal claim. Short-horizon model; single 10-month holdout;
short-window coefficients are imprecise; no supply-side controls (capacity, hotel rooms, transport,
FX, VIP/mass mix). See `READABILITY_STATEMENT.md` and the final report for the full limitation list.
