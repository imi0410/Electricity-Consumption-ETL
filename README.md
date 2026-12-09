# Electricity Consumption & Load Forecasting ETL Pipeline

Production-ready RapidMiner AI Studio ETL pipeline for daily electricity load forecasting, integrating **OPSD** electricity consumption data with **Open-Meteo** weather data, enforced by automated data quality gates and structured export handling.

## Project Overview

- **Goal:** Produce a clean, validated daily dataset (**274 records**) for machine learning load forecasting.
- **Granularity & Key:** Daily frequency (`date` as `id` role).
- **Target Variable:** Daily electricity load (`daily_load_mwh`, `label` role).
- **Pipeline Structure:** `Load Data` → `Clean OPSD` / `Clean Open-Meteo` → `Join (2)` → `Transform & Roles` → `Quality gates`.

![Main ETL Process and Subprocesses](Docs/Images/full_process.png)

## Data Sources & Feature Engineering

- **OPSD:** Historical power load and generation data aggregated to daily frequency (`daily_load_mwh`, solar/wind features).
- **Open-Meteo:** Daily meteorological data (temperature, wind speed, precipitation, sunshine hours) joined on `date`.
- **Roles & Features:** Calendar flag (`is_weekend`), `date` assigned to `id`, and `daily_load_mwh` assigned to `label`.

## Data Quality Gates

Automated checks built with `Branch` and `Process Failed` operators:

1. **Row Count Gate:** Verifies the expected row count (274 daily records).
2. **Missing Label Gate:** Blocks runs with missing target values in `daily_load_mwh`.
3. **Duplicate Dates Gate:** Ensures unique `date` keys across daily rows.
4. **Load Range Gate:** Validates load values against expected minimum/range thresholds.

## Repository Structure

```text
.
├── README.md
├── Data/
│   ├── Processed/
│   └── Raw/
├── Docs/
│   ├── Images/
│   └── report.md
├── Processes/
```

## How to Run

1. Open **RapidMiner Studio / AI Studio** and attach or open the project folder as a local repository.
2. Verify that the raw input files (`OPSD` CSV and `Open-Meteo` XLSX) are reachable via the paths configured in the `Load Data` subprocess.
3. Open the main ETL process from the `processes/` directory.
4. Execute the workflow using the **Run** button.
5. At the end of the run, `Quality gates` validates the output conditions, and the resulting dataset is written to the target CSV file.
