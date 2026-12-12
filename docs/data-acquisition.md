# M5 Dataset Acquisition Guide

## Official Dataset Source

The project uses the Walmart M5 Forecasting competition dataset:

https://www.kaggle.com/competitions/m5-forecasting-accuracy/data

Download the competition data from the official Kaggle Data tab.
A Kaggle account and acceptance of the competition's rules may be
required.

## Expected Files

Keep the original downloaded CSV files in `data/raw/`.

| File | Purpose |
|---|---|
| `calendar.csv` | Calendar dates and event-related information |
| `sales_train_validation.csv` | Historical unit sales for the validation series |
| `sales_train_evaluation.csv` | Historical unit sales for the evaluation series, where provided |
| `sell_prices.csv` | Item prices by store and week |
| `sample_submission.csv` | Competition submission format reference |

The exact files available may depend on the competition data package
downloaded. Do not manufacture missing files or substitute generated
data for source data.

## Local Directory Layout

After downloading and extracting the archive, the expected layout is:

    data/
      raw/
        calendar.csv
        sales_train_validation.csv
        sales_train_evaluation.csv
        sell_prices.csv
        sample_submission.csv

Only place files that are actually included in the downloaded archive.

## Data Handling Rules

1. Preserve downloaded source files without editing or overwriting them.
2. Do not commit raw competition data to Git.
3. Keep extracted and derived datasets in the appropriate data directories.
4. Record the source, download date, and files received.
5. Inspect file names, dimensions, columns, and data types before analysis.
6. Do not assume that the dataset contains actual inventory positions,
   observed stockouts, replenishment lead times, or realized inventory costs.

## Next Step

After acquisition, profile each available file and document its schema,
row count, date coverage, missing values, and data-quality observations
before selecting a store and department for analysis.
