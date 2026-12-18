# GB Platform Review Logs

This folder is the human-readable review layer. The append-only files under `live/` remain the raw source of truth.

## Current deployment gate

- **Mode:** `shadow_only`
- **Deployment ready:** `False`
- **Graded days:** 89 / 30
- **Model MAE:** 68.84 GBP/MWh
- **Persistence MAE:** 42.81 GBP/MWh
- **Improvement:** -60.83%
- **P10–P90 coverage:** 0.089

## Latest daily results

| Delivery date | P50 mean | VaR | Expected shortfall | Model MAE | Persistence MAE | Improvement | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-17 | 141.83 | 14,951.18 | 18,407.46 | 12.94 | 12.89 | -0.42% | 0.688 |
| 2026-12-16 | 137.01 | 14,939.02 | 17,865.37 | 10.65 | 16.54 | 35.61% | 0.729 |
| 2026-12-15 | 74.81 | 22,434.99 | 26,385.67 | 61.50 | 31.17 | -97.28% | 0.000 |
| 2026-12-14 | 20.86 | 21,362.22 | 24,477.75 | 117.73 | 8.66 | -1,259.64% | 0.000 |
| 2026-12-13 | 9.17 | 7,300.33 | 8,268.19 | 114.33 | 33.42 | -242.09% | 0.000 |
| 2026-12-12 | 80.46 | 1,295.12 | 1,994.65 | 64.09 | 12.25 | -423.39% | 0.000 |
| 2026-12-11 | 217.14 | 3,096.97 | 5,761.65 | 62.31 | 14.38 | -333.29% | 0.000 |
| 2026-12-09 | 218.67 | 15,406.38 | 18,677.04 | 62.99 | 60.01 | -4.96% | 0.083 |
| 2026-12-04 | 95.84 | 8,875.53 | 10,166.37 | 162.41 | 51.50 | -215.35% | 0.000 |
| 2026-12-03 | — | — | — | 173.30 | 81.11 | -113.65% | 0.000 |
| 2026-12-02 | — | — | — | 129.57 | 37.57 | -244.91% | 0.000 |
| 2026-11-25 | — | — | — | 119.12 | 18.89 | -530.70% | 0.000 |
| 2026-10-25 | 18.35 | 7,589.19 | 9,369.60 | 48.97 | 111.35 | 56.02% | 0.260 |
| 2026-10-19 | 185.69 | 21,879.53 | 25,451.27 | 13.06 | 39.54 | 66.98% | 0.854 |

## Files

- [`daily_summary.csv`](daily_summary.csv): one row per delivery date, updated after grading.
- [`forecast_history.csv`](forecast_history.csv): append-only daily forecast and risk history.
- [`grading_history.csv`](grading_history.csv): append-only grading history.
- [`latest_forecast.json`](latest_forecast.json): latest forecast review snapshot.
- [`latest_grading.json`](latest_grading.json): latest grading review snapshot.
- [`latest_deployment_gate.json`](latest_deployment_gate.json): latest deployment-gate state.
- [`daily/`](daily): permanent detailed JSON records grouped by delivery date.

Registered forecast runs: **85**  
Registered grading runs: **90**
