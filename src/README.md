# Source Code

This directory contains the reusable Python code developed for the project.

## Package

`retail_demand/` is the main Python package.

It will contain focused modules for:

- Data loading and validation
- Exploratory data analysis
- Demand forecasting
- Forecast evaluation
- Inventory policy simulation
- Cost and service-level analysis

## Development Principles

1. Keep modules focused on a clear responsibility.
2. Separate data preparation from forecasting logic.
3. Keep forecasting evaluation separate from inventory simulation.
4. Make assumptions explicit and reproducible.
5. Avoid embedding local file paths or machine-specific settings.
