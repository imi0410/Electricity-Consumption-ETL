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