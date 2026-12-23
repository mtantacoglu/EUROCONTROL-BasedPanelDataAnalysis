# Operational Congestion and Aviation-Related CO₂ Emissions in European Aviation Systems: Data

This repository contains the processed data used in the article "Operational Congestion and Aviation-Related CO₂ Emissions in European Aviation Systems: A EUROCONTROL-Based Panel Data Analysis".

## Files
| File | Content |
|---|---|
| `state_month_panel_2020_2025.csv` | Monthly state-level panel: 43 states × 72 months = 3,096 state-months. `COMPLETE_CASE = 1` marks the 2,154 state-months (31 states) used in the estimation. |
| `state_coverage.csv` | State-level data coverage: for each of the 43 states, mean monthly departing flights, the number of months (of 72) in which each operational indicator is reported, the number of months in the estimation sample, and the inclusion status with the reason for exclusion. |
| `variable_sources_units.csv` | Variable sources and units: source dataset, source column, original unit and denominator of each variable. |

## Abbreviations in `state_coverage.csv`
PD = ATC pre-departure delay; AD = airport arrival ATFM delay; ED = en-route ATFM delay; ASMA = ASMA additional time; TO = taxi-out additional time.

## Main variables in `state_month_panel_2020_2025.csv`
| Variable | Definition |
|---|---|
| YEAR, MONTH, STATE | Panel identifiers |
| CO2 | Monthly CO₂ emissions (tonnes) of IFR flights departing the state |
| DEPARTING_FLIGHTS (= TF) | Monthly number of departing IFR flights |
| CO2_PER_FLIGHT | CO2 / DEPARTING_FLIGHTS (tonnes per flight) |
| *_TOTAL | Total delay or additional-time minutes in the state-month |
| *_FLIGHTS | Flight count from the same source file, used as the denominator |
| *_PER_FLIGHT | *_TOTAL / *_FLIGHTS (minutes per flight) |
| LN_CO2_PER_FLIGHT | ln(CO2_PER_FLIGHT); dependent variable |
| LN_PREDEP_DELAY, LN_AIRPORT_DELAY, LN_ENROUTE_DELAY, LN_ASMA, LN_TAXI_OUT | ln(1 + minutes per flight); explanatory variables |
| LN_CO2, LN_TF | ln(CO2) and ln(DEPARTING_FLIGHTS); total-emissions model |
| ASINH_* | Inverse hyperbolic sine transformation (robustness check) |
| *_BM_PER_FLIGHT, LN_*_BM | Sensitivity variant in which blank ATFM delay days are treated as missing instead of zero |
| APT_FLT_DEP, APT_FLT_TOT, N_AIRPORTS | Airport traffic counts, retained for reference only |
| COMPLETE_CASE | 1 if all model variables are observed, 0 otherwise |

## Source
All raw data are from the EUROCONTROL Aviation Intelligence Portal (https://ansperformance.eu/data/), 2020–2025 files. The code used for data preparation and estimation is available from the corresponding author upon reasonable request.
