# Goal and Task

The goal is to build a RapidMiner ETL process that combines OPSD electricity load data and Open-Meteo weather data into a single daily-granularity table. The core task is data preparation for a downstream supervised regression model that forecasts daily electricity load (`daily_load_mwh` in the `label` role), with days identified by `date` (`id`). The process should be manually and reproducibly executable, turning raw sources into a clean, unified table ready for model training.

The resulting dataset can be used by analysts, energy market specialists, or model builders working on daily load forecasting—for example, to estimate expected system load or analyze the relationship between weather and consumption. This requires an output where each day has exactly one row, unaddressed errors or missing values are eliminated, and roles are clearly defined (`date` = `id`, `daily_load_mwh` = `label`). Downstream analysis or modeling can only operate reliably when data is aligned in consistent units and time granularity, the target variable is complete, and predictors are clean and joinable. At the end of the process, the dataset is exported to a CSV file that can be passed directly into a regression or time-series forecasting step in AI Studio or another analytics tool.

---

# Data Sources

1. **OPSD (Open Power System Data) – Electricity Load Data**
  - **Link:** https://data.open-power-system-data.org/time_series/
  - **Format:** CSV
  - **Size (rows × columns):** `6577 × 6`
  - **Download date:** `2026-12-03`
  - **License / terms of use:** Open Power System Data open license
  - **Content:** Timestamped (`hourly`) electricity load data from which daily `date` and `daily_load_mwh` values are derived.

2. **Open-Meteo – Meteorological Data**
  - **Link:** https://open-meteo.com/
  - **Format:** XLSX
  - **Size (rows × columns):** `275 × 5`
  - **Download date:** `2026-12-03`
  - **License / terms of use:** Creative Commons Attribution 4.0 (CC BY 4.0) – free to use with attribution
  - **Content:** Daily weather data (`[e.g., temperature_2m_mean, precipitation_sum, wind_speed_10m_max]`) for the selected location and time period, joined on the `date` field with the load data.

---

# Data Quality and Exploration

In practice, the raw data was not in particularly poor shape; no severe database-level chaos or glaring duplicate rows appeared during exploration. In the Hungarian OPSD data, for example, actual load (`HU_load_actual_entsoe_transparency`), forecast, and wind generation had no missing values at all, solar generation (`HU_solar_generation_actual`) had only 7 missing values, and load values fell within a realistic range (between 3006 and 6680).

What required real attention was mostly technical and formatting-related: several columns did not have their proper data types set by default (for example, timestamps arrived as text/polynomial strings), so they had to be parsed, ordered, and converted into the daily `date` key and `daily_load_mwh` target variable. Where Open-Meteo also has minor formatting, type, or missing-value issues, cleaning is important primarily for reliability and filtering rather than because the raw file was unusable.

---

# Process Description
The first step of the data processing pipeline is **`Load Data`**, which reads the raw OPSD CSV and Open-Meteo XLSX files to bring the inputs into the RapidMiner process (leaving `6577` rows for OPSD and `275` rows for Open-Meteo). Next is **`Clean OPSD CSV Data`**, which cleans the load data, handles missing hourly electricity load values using hourly averages, and aggregates them by `date` into `daily_load_mwh` to produce a consistent daily target variable, leaving `274` rows. In the third step, **`Clean Open-Meteo XLSX`** sets attribute data types and removes the October 1st record for proper weather data type handling, also resulting in `274` rows. Then **`Join`** merges the cleaned OPSD and Open-Meteo datasets on the `date` field, creating shared daily records with predictors and target (`274` rows). In the fifth step, **`Transform & Roles`** applies the required attribute transformations, creates the `is_weekend` attribute, and sets the roles (`date` = `id`, `daily_load_mwh` = `label`), locking in the schema needed for modeling (`274` rows). Finally, **`Quality gates`** checks row count, missing label values, duplicates (`Check Duplicated`), and minimum daily load (`Min Daily load`), then uses a `Branch` operator to control output flow and filter out invalid or incomplete states while preserving the `274`-row dataset.

![full_process](Images/full_process.png)

---

# Data Quality Gate

At the end of the process, the output table is protected by the following validation rules:

- **Row count (`274` rows):** The output must contain exactly 274 daily records (`Row count` / `Check Row count`), immediately revealing if a row was dropped or duplicated during filtering or joining.
- **Missing `label` values (`0` missing values):** No missing values may remain in the `daily_load_mwh` (`label`) column (`Missing label` / `Check missing labels`), preventing incomplete target values from entering downstream modeling.
- **Duplicate rows (`0` duplicates):** Unique row checks (`Max rows` / `Check Duplicated`) catch any repeated records so the daily table remains unambiguous.
- **Minimum daily load (`Min Daily load` / `Check min load`):** Checks the lowest daily load value so unrealistically low or mis-aggregated figures do not pass through.

---

# Final Dataset

The final output contains **274 rows** and **9 attributes**.

- **Identifier (`id`):** `date` (`Date`)
- **Target variable (`label`):** `daily_load_mwh` (`Integer`) – daily total electricity load
- **Input features (`regular` role):**
  - `daily_solar_mwh` (`Real`) – daily total solar generation
  - `daily_wind_mwh` (`Integer`) – daily total wind generation
  - `precipitation_sum` (`Real`) – daily precipitation sum (Open-Meteo)
  - `sunshine_hours` (`Real`) – daily sunshine hours (Open-Meteo)
  - `temperature_2m_mean` (`Real`) – daily mean temperature (Open-Meteo)
  - `wind_speed_10m_max` (`Real`) – daily maximum wind speed (Open-Meteo)
  - `is_weekend` (`Binominal`) – weekend indicator

![final_dataset](Images/final_dataset.png)

---

# Limitations

- **Time coverage:** The dataset contains **274 daily records** (with the October 1st record removed), so it does not cover a full year, which limits full annual seasonality and all calendar patterns.
- **Information loss from daily aggregation:** Although the model is specifically designed for daily-level forecasting, aggregating to `daily_load_mwh` smooths out intraday peaks and troughs, so hourly load dynamics and peak timing do not appear directly.
- **Limited calendar and external features:** Input attributes are restricted to OPSD load and renewable generation data (`daily_solar_mwh`, `daily_wind_mwh`), selected Open-Meteo weather metrics, and the `is_weekend` indicator; dedicated public holiday or special calendar flags are not included.
- **Dependence on source data:** Output reliability and accuracy depend directly on the quality and completeness of the raw OPSD and Open-Meteo sources (including hourly-average imputation for missing OPSD values).

---

# Sources and Assistance

- **Data sources:** Open Power System Data (OPSD) electricity load data; Open-Meteo meteorological data.
- **Use of Generative AI:** I used generative AI (Gemini 4 Hydrogen) to help structure and edit the report, as well as to draft certain RapidMiner expressions (such as `parse` and `Branch` conditions). Designing the pipeline, configuring the quality gates, and verifying the results are my own work.