# Retail Demand & Inventory Decision Intelligence

An end-to-end analytics project exploring retail demand forecasting and
cost-aware inventory replenishment decisions using the Walmart M5
Forecasting dataset.

## Project Objective

Build a reproducible analytical workflow that connects historical retail
demand patterns with forecasting and inventory decision analysis.

The project will investigate how demand forecasts can inform replenishment
decisions while considering inventory costs and service-level trade-offs.

## Project Scope

- Profile and understand the M5 retail sales dataset.
- Select a suitable store and department for focused analysis.
- Prepare and validate the selected demand time series.
- Develop and evaluate demand forecasting approaches.
- Build a transparent inventory replenishment simulation.
- Compare simulated cost and service outcomes under different policies.
- Present findings through analytical reports and Power BI.

## Dataset

The project uses the
[Walmart M5 Forecasting competition dataset](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data).

See the [M5 Dataset Acquisition Guide](docs/data-acquisition.md)
for download instructions and expected source files.

The dataset contains historical sales and supporting calendar and price
information. It does not provide complete ground-truth records of actual
on-hand inventory, stockouts, replenishment lead times, or realized
inventory costs.

## Important Analytical Distinction

Forecast accuracy and inventory simulation outcomes will be evaluated
separately.

Inventory costs, service levels, and replenishment outcomes derived from
assumptions will be explicitly labelled as simulated results. They will
not be presented as observed historical business outcomes.

## Technology Stack

- Python
- Pandas
- NumPy
- DuckDB
- SQL
- Pytest
- Git and GitHub
- Power BI

## Repository Structure

```text
retail-demand-intelligence/
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
├── docs/
├── powerbi/
├── reports/
│   ├── figures/
│   └── tables/
├── sql/
├── src/
│   └── retail_demand/
└── tests/
```

## Project Status

**Status:** Initial setup

The repository currently contains the project structure and initial
documentation. Dataset profiling, analysis, forecasting, simulation,
and reporting are planned development stages.

## Reproducibility

Raw competition data and generated datasets will not be committed to Git.
Project instructions and data-access details are documented as the
workflow develops.

## Disclaimer

This is an independent analytical project. Simulated inventory outcomes
are exploratory estimates based on explicitly documented assumptions,
not actual Walmart operational results.
