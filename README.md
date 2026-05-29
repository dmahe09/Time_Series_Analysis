# Milan Mobile Network Traffic Forecasting

Comparative Time Series Analysis and Forecasting of Mobile Network Traffic using the TIM Milan dataset.

## Project Structure

```
milan_forecasting/
├── data/
│   ├── milano-grid.geojson          ← Grid file (already included)
│   └── sms-call-internet-mi-*.txt   ← Place downloaded TIM .txt files here
├── outputs/                         ← All figures and tables generated here
├── milan_traffic_forecasting.ipynb  ← Main notebook (all 3 tasks)
├── requirements.txt
└── README.md
```

## Dataset Setup

Download the following files from Harvard Dataverse and place them in the `data/` folder:

**Traffic data** (https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/EGZHFV):
- All files from `sms-call-internet-mi-2013-11-01.txt` to `sms-call-internet-mi-2013-12-22.txt`

**Grid file** (already included):
- `milano-grid.geojson`

## Installation

### Windows / macOS / Linux

1. **Install Python 3.10+** from https://python.org

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter**:
   ```bash
   jupyter notebook milan_traffic_forecasting.ipynb
   ```

5. **Run all cells** from top to bottom (Cell → Run All).

## What the Notebook Does

| Section | Description |
|---------|-------------|
| Task 1 | Loads all `.txt` files with memory-optimised dtypes, reports memory before/after |
| Task 2 | Full EDA: PDF, time series plots, rolling stats, ADF test, decomposition, ACF/PACF, heatmap, anomalies |
| Task 3 | SARIMA (with Fourier exogenous features), LSTM, and GRU forecasting for Dec 16–22 |

## Models

| Model | Type | Key Parameters |
|-------|------|---------------|
| SARIMA | Statistical | ARIMAX(2,0,1) + Fourier daily/weekly features |
| LSTM | Neural Network | 2-layer (32→16 units), seq_len=72, dropout=0.2 |
| GRU | Neural Network | 2-layer (32→16 units), seq_len=72, dropout=0.2 |

## Outputs

All figures saved to `outputs/`:
- `fig1_pdf.png` — Traffic distribution PDF
- `fig2_ts2weeks.png` — First two weeks time series
- `fig3_rolling_*.png` — Rolling statistics per area
- `fig4_decomp_*.png` — Seasonal decomposition per area
- `fig5_acfpacf_*.png` — ACF/PACF per area
- `fig6_heatmap.png` — Spatial traffic heatmap
- `fig7_anomaly_*.png` — Outlier detection per area
- `fig8_forecast_[MODEL]_[AREA].png` — 9 forecast plots
- `fig9_rmse_comparison.png` — Model comparison bar chart
- `fig10_failure_*.png` — Failure analysis per area
- `table_metrics_[AREA].csv` — MAE/MAPE/RMSE per area
- `table_times.csv` — Training and execution times

## Hardware Notes

The notebook was developed and tested on a standard laptop (CPU only). Approximate runtimes:
- Data loading: ~2–5 min (depends on disk speed)
- SARIMA fitting: ~5–15 min total (3 areas)
- LSTM training: ~5–10 min total (3 areas)
- GRU training: ~5–10 min total (3 areas)

GPU acceleration (if available) will significantly speed up LSTM/GRU training.
