# Data Directory

This directory contains the datasets used throughout the project.

## Directory Layout

- `raw/` — Original source files, preserved without modification.
- `interim/` — Temporary and intermediate datasets created during preparation.
- `processed/` — Validated datasets prepared for analysis and modeling.

## Data Management Rules

1. Keep original source data unchanged.
2. Document transformations applied to derived datasets.
3. Keep raw and generated data files out of Git.
4. Store scripts and documentation needed to reproduce data preparation.
5. Never treat simulated inventory outcomes as observed historical data.

## Dataset Source

The project uses the Walmart M5 Forecasting competition dataset.

See [the M5 Dataset Acquisition Guide](../docs/data-acquisition.md)
for download instructions and the expected source files.
