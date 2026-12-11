# Portfolio Tail Risk Analysis

An analysis of one-day portfolio risk for an ADMS 4509 Financial Risk Management group project at York University. The notebook compares extreme value theory (EVT), historical simulation, and a normal-distribution benchmark using 99% Value at Risk (VaR) and Expected Shortfall (ES).

## Portfolio and snapshots

The group constructed a $5 million buy-and-hold portfolio, initially allocating 20% each to Amazon (AMZN), Walmart (WMT), JPMorgan Chase (JPM), Johnson & Johnson (JNJ), and Microsoft (MSFT). The holding period was October 8–November 12, 2026.

The analysis estimates risk for two distinct snapshots:

| Snapshot | Historical returns | Portfolio used for scenarios |
|---|---|---|
| October 7, pre-investment | November 17, 2021–October 7, 2026; 1,226 observations | $5 million; 20% in each stock |
| November 12, after close | November 17, 2021–November 12, 2026; 1,252 observations | Closing-value weights; $5,334,563 including assumed residual cash |

The November snapshot represents a **hypothetical subsequent one-day hold**, since the group was closing its positions. The $709.09 cash balance is inferred from the stated whole-share purchases, assuming no dividends, interest, fees, or other cash movements in the cash reconciliation.

## Methods

- **EVT — peaks over threshold (POT):** Fit a generalized Pareto distribution (GPD) by maximum likelihood to portfolio-loss excesses over the 95th-percentile threshold. Estimate one-day 99% VaR and ES from the fitted tail.
- **Sample-normal:** Estimate VaR and ES using the historical mean and standard deviation of the same portfolio-loss series.
- **Historical simulation:** Rank historical portfolio-loss scenarios. Empirical ES uses the worst 1% of observations, with fractional weighting at the cutoff.

Daily stock log returns, calculated from adjusted closing prices in the supplied workbook, are converted to simple returns before applying the snapshot weights. Each historical scenario applies the snapshot weights to that day's stock returns; November cash is assumed to have zero one-day return.

VaR is the estimated loss threshold exceeded with 1% probability over one trading day. ES estimates the average loss in that worst 1% tail. Neither is a maximum possible loss or a measure of total holding-period loss.

## Results

| Snapshot | Method | 99% VaR | 99% ES |
|---|---|---:|---:|
| October 7 | Sample-normal | 2.39% ($119,324) | 2.74% ($137,185) |
| October 7 | Historical simulation | 2.96% ($147,980) | 3.68% ($183,998) |
| October 7 | EVT: POT–GPD | 2.82% ($141,075) | 3.63% ($181,736) |
| November 12 | Sample-normal | 2.36% ($126,055) | 2.72% ($144,962) |
| November 12 | Historical simulation | 2.92% ($155,526) | 3.64% ($194,223) |
| November 12 | EVT: POT–GPD | 2.78% ($148,422) | 3.59% ($191,552) |

For these samples and assumptions, EVT and historical simulation give higher tail-loss estimates than the sample-normal benchmark. The November dollar estimates use a larger portfolio value; weights and historical cutoffs also differ, so differences between dates cannot be attributed to time alone. These comparisons do not establish which method forecasts best.

## Diagnostics and limitations

The 95th-percentile GPD fits use 62 exceedances for October and 63 for November. Q–Q plots compare fitted and observed excess quantiles. Sensitivity checks at the 90th, 95th, and 97.5th percentile thresholds show relatively stable results across the tested choices, although the highest threshold leaves a smaller tail sample.

These checks do not establish out-of-sample forecast accuracy. Tail estimates depend on limited historical extremes, the threshold, fitted distribution, and assumptions about portfolio composition. The static EVT model does not explicitly update volatility in the manner of an EWMA or GARCH model. The group’s separate volatility-model and risk-contribution estimates should only be compared directly where their dates, positions, and assumptions align.

## Repository contents

```text
data/                Source workbook: adjusted prices and daily stock log returns
src/                 Jupyter notebook: calculations, diagnostics, and visualizations
outputs/             Risk comparison CSV files and workbook
graphs_and_charts/   Q–Q plots and interactive Plotly HTML charts
rough_research_notes_2026-11-29.pdf   Background notes and preliminary results
```

## Run the notebook

The notebook uses Python with Jupyter, pandas, NumPy, SciPy, openpyxl, Matplotlib, and Plotly. Install these packages in your chosen environment, for example:

```bash
python -m pip install jupyter pandas numpy scipy openpyxl matplotlib plotly
```

Open `src/evt_notebook.ipynb` in Jupyter, with the notebook's working directory set to `src`, and run the cells in order. The notebook reads the workbook from `data/` and writes charts and comparison files to the existing `graphs_and_charts/` and `outputs/` folders. Rerunning export cells may overwrite files with the same names.

Open `graphs_and_charts/evt_var_sensitivity_3d_readout.html` in a browser for the interactive EVT confidence-level sensitivity chart. It illustrates model-implied VaR from the two fitted tails; it does not simulate market paths.

## Data and scope

The project uses historical stock data from Yahoo Finance, supplied in the project workbook by a group member. The group project also included EWMA and GARCH volatility modeling and marginal, incremental, and component risk analysis. This repository focuses on the EVT tail-risk analysis and matching benchmarks.

Prepared for ADMS 4509, Financial Risk Management, York University. Results are educational estimates, not investment advice.
