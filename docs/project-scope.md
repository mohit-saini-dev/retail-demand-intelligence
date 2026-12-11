# Project Scope

## Project

Retail Demand & Inventory Decision Intelligence

From demand forecasting to cost-aware replenishment decisions.

## Objective

Build a reproducible analytical workflow that connects retail demand
forecasting with inventory replenishment decisions.

The project will use the Walmart M5 Forecasting dataset as its demand-data
foundation.

## Planned Workflow

1. Profile the available dataset and understand its structure.
2. Select one store and department using documented profiling criteria.
3. Prepare and validate the selected demand time series.
4. Develop demand forecasts using suitable baseline and candidate methods.
5. Evaluate forecasts using clearly defined metrics.
6. Simulate inventory replenishment under explicitly documented assumptions.
7. Compare replenishment policies using simulated cost and service outcomes.
8. Present validated findings through analytical reports and Power BI.

## Data and Evidence Boundaries

The M5 dataset provides historical sales and related competition data. It
does not provide complete ground truth for actual on-hand inventory,
stockouts, replenishment lead times, or realized inventory costs.

Therefore:

- Forecast evaluation must be based on appropriate observed demand data.
- Inventory policy outcomes must be presented as simulations.
- Simulation assumptions must be documented and reproducible.
- Simulated costs and service levels must never be described as actual
  Walmart operational results.
- No forecast performance or business impact claims will be made before
  the relevant analysis has been completed and validated.

## Technology

- Python, Pandas, NumPy
- DuckDB and SQL
- Pytest
- Git and GitHub
- Power BI

## Current Status

Repository scaffolding and initial project documentation are in place.
Dataset preparation, exploratory analysis, forecasting, and inventory
simulation have not yet been completed.
