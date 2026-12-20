# DK Energy Lakehouse

A daily data pipeline built on Databricks, using open data from Energinet (Denmark's energy operator).

The goal is to answer one simple question: **when during the day is electricity in Denmark both cheap and green?**

This is a learning project to build hands-on data engineering skills: ingestion from an API, the medallion architecture (bronze, silver, gold), Delta Lake, scheduling and testing.

## Data

Both datasets come from the free Energi Data Service API (no key needed):

- **DayAheadPrices**: electricity price per 15 minutes, in DKK and EUR
- **CO2Emis**: CO2 per kWh, every 5 minutes

Only the two Danish price areas are used: DK1 (West Denmark) and DK2 (East Denmark).

## How it works

- **Raw:** API responses saved unchanged as JSON files in a Unity Catalog volume
- **Bronze:** raw data loaded into Delta tables, with the load time and source file added
- **Silver:** cleaned data with proper timestamps, empty rows and duplicates removed (prices done, CO2 in progress). Averaging to hourly comes next*
- **Gold:** business tables, such as the cheapest and greenest hours per day *(in progress)*

## Progress

- [x] step 1: Setup, Databricks linked to GitHub
- [x] step 2: API ingestion to bronze tables
- [x] step 3: Silver layer for prices: text times turned into timestamps, empty rows and duplicates removed, saved as `silver_prices` (CO2 next)

## Tools

Databricks Free Edition, PySpark, Delta Lake, Unity Catalog, GitHub

## Notebooks

- `00_explore_api`: first look at the API data
- `01_ingest_bronze`: downloads 90 days of data and loads the bronze tables
- `02_transform_silver`: cleans `bronze_prices` and saves it as the Delta table `silver_prices`