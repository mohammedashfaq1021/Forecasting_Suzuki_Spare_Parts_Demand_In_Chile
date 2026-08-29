# Inchcape Suzuki Chile — Collision Spare Parts Demand Forecasting

## Overview
Forecast monthly Suzuki collision spare-parts demand in Chile at SKU level using statistical and machine-learning forecasting methods.

## Objective
Build an explainable forecasting solution for an 18-month horizon and improve on the existing 70% WMAPE benchmark.

## Methods
- Data cleaning and SKU-month aggregation
- Exploratory analysis and demand profiling using ADI and CV²
- Lifecycle classification and leakage-safe feature engineering
- Rolling-origin backtesting
- Benchmark models: Zero Forecast, Last Observation, Historical Mean, Moving Averages and Croston
- Advanced models: XGBoost and LightGBM
- Demand-profile routed forecasting
- Planner-ready forecast outputs and controlled rounding

## Key Results
- **8,097 collision SKUs**
- **18-month forecast horizon**
- **Best statistical baseline:** 6-month Moving Average
- **Best overall framework:** Demand-profile Routed Ensemble
- **Official WMAPE:** 65.82%
- **Current benchmark:** 70.00%
- **Improvement:** 4.18 WMAPE points (5.96%)

## Business Recommendation
Use the 6-month Moving Average as the operational baseline, with stronger automation for high-volume SKUs and increased planner review for lower-volume and long-tail SKUs.

## Technologies
Python, Pandas, NumPy, Matplotlib, XGBoost, LightGBM, Jupyter Notebook.
