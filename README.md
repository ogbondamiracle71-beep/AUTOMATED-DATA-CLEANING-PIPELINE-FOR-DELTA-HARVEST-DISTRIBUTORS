# AUTOMATED-DATA-CLEANING-PIPELINE-FOR-DELTA-HARVEST-DISTRIBUTORS
A Python data pipeline that replaces a manual, error-prone weekly reporting routine for Delta Harvest Distributors Ltd with an automated process. It ingests warehouse and supplier files, cleans and validates them, and produces analysis-ready tables that feed a Power BI dashboard refreshed every morning.

**Tech stack:** Python · pandas · Power BI · Excel/CSV

---

## Table of Contents

- [Business Context](#business-context)
- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Solution Overview](#solution-overview)
- [Data Sources](#data-sources)
- [Data Cleaning and Validation](#data-cleaning-and-validation)
- [Output Tables](#output-tables)
- [Key Metrics](#key-metrics)
- [Dashboard](#dashboard)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Scheduling](#scheduling)
- [Expected Results](#expected-results)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Business Context

Delta Harvest Distributors Ltd is an FMCG (fast-moving consumer goods) distribution company based in Asaba, Delta State. It supplies supermarkets, mini-marts and open-market retailers across **Delta, Edo and Anambra** states, distributing packaged foods, beverages and household items from **3 regional warehouses** to roughly **150 retail outlets**.

## Problem Statement

Sales, inventory and supplier performance were tracked using disconnected Excel exports:

- Each of the 3 warehouses exports a daily sales/inventory CSV from its POS system.
- Supplier delivery records are logged in a separate Excel workbook by the procurement officer.
- Every Monday, an analyst manually pulled all files, copy-pasted them into one master workbook, cleaned inconsistent product names and formats, and rebuilt the Power BI report. This took **1 to 2 full days**.
- Management received the report on Wednesday, so the data was already **3 to 4 days stale**.
- Manual handling caused real errors: duplicated entries, mismatched SKU codes across warehouses, and mistyped regional labels (`"Asaba"` vs `"asaba "` vs `"ASB"`).

## Objectives

1. Cut the reporting cycle from days to minutes.
2. Eliminate manual copy-paste errors.
3. Provide a Power BI dashboard that **refreshes automatically each morning**.
4. Show **sales performance, stock levels and stockout risk** by warehouse and product.

## Solution Overview

```
Warehouse POS CSVs (x3) ─┐
                         ├─> Python pipeline ─> Clean tables (CSV/Parquet) ─> Power BI ─> Dashboard
Supplier delivery log  ──┘   (ingest, clean,      (facts + dimensions,        (scheduled
                              validate, export)    exceptions report)          morning refresh)
```

The pipeline applies the same cleaning rules on every run, so results are consistent and no one touches the data by hand.

## Data Sources

| Source | Format | Frequency | Notes |
|---|---|---|---|
| Warehouse sales and inventory (one per warehouse) | CSV exported from POS | Daily | One folder per warehouse |
| Supplier deliveries | Excel workbook | Updated by procurement officer | Logged as a table with fixed columns |
| Warehouse mapping | CSV/Excel | As needed | Maps every known alias to one canonical warehouse name |
| Product master | CSV/Excel | As needed | Maps each warehouse's local SKU code to one master SKU |

## Data Cleaning and Validation

| Problem | How the pipeline handles it |
|---|---|
| Inconsistent regional labels (`"Asaba"`, `"asaba "`, `"ASB"`) | Strip whitespace, standardize case, then map aliases to one canonical warehouse name using the warehouse mapping table. |
| Mismatched SKU codes across warehouses | Map local SKUs to a single master SKU using the product master. |
| Duplicated entries | Build a composite key (warehouse + date + transaction ID + SKU) and drop duplicates. |
| Inconsistent product names and formats | Standardize text, data types and date formats. |
| Unmapped warehouses or SKUs | Written to an **exceptions report** instead of being silently dropped, so they can be fixed at the source. |

The mapping tables are plain files, so a new alias or SKU is a one-line addition rather than a code change.

## Output Tables

The pipeline writes a star-schema-style set of tables that Power BI loads directly:

- **Facts:** `fact_sales`, `fact_inventory` (daily closing-stock snapshot per warehouse and SKU), `fact_deliveries`
- **Dimensions:** `dim_date`, `dim_product`, `dim_warehouse`, `dim_supplier`
- **Quality:** `exceptions` (unmapped values), plus a run log with row counts and duplicates removed

## Key Metrics

- Sales value and units sold
- Average daily sales (rolling window)
- **Days of cover** = closing stock ÷ average daily sales
- **Stockout risk flag:** days of cover compared with supplier lead time plus a safety buffer (thresholds are configurable)
- Supplier on-time, in-full (OTIF) rate and average lead time

## Dashboard

The Power BI report is built on the pipeline's output tables and includes:

1. **Executive Summary:** sales performance and warehouse comparison
2. **Sales Performance:** by warehouse, product category, state and time
3. **Inventory and Stockout Risk:** SKUs at risk by warehouse, sorted by days of cover
4. **Supplier Performance:** OTIF %, lead time and delivery variance
5. **Data Quality:** exceptions, duplicates removed and last refresh time

*Add screenshots here, for example:* `![Executive Summary](images/executive-summary.png)`

## Project Structure

```
├── README.md
├── requirements.txt
├── config.yaml                  # Paths, thresholds, safety buffer
├── data/
│   ├── raw/                     # Warehouse CSVs and supplier workbook (not committed)
│   ├── reference/               # Warehouse and product mapping tables
│   └── processed/               # Clean output tables for Power BI
├── src/
│   ├── ingest.py                # Read and combine source files
│   ├── clean.py                 # Standardize, map, deduplicate
│   ├── validate.py              # Checks and exceptions report
│   ├── metrics.py               # Days of cover, stockout risk, OTIF
│   └── main.py                  # Runs the full pipeline
├── powerbi/
│   └── DeltaHarvest_Dashboard.pbix
└── images/                      # Dashboard screenshots
```

> Update this tree to match your actual repository.

## Installation

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

1. Place the latest warehouse CSVs and the supplier workbook in `data/raw/`.
2. Check that the mapping tables in `data/reference/` are up to date.
3. Run the pipeline:

   ```bash
   python src/main.py
   ```

4. Clean tables are written to `data/processed/`. Review the exceptions report for any unmapped values.
5. Refresh the Power BI report (or let the scheduled refresh pick up the new files).

## Scheduling

To run the pipeline automatically each morning before the Power BI refresh:

- **Windows:** Task Scheduler running `python src/main.py` daily
- **Linux/macOS:** a cron entry such as `0 5 * * * /path/to/venv/bin/python /path/to/src/main.py`

Schedule the Power BI refresh shortly after the pipeline finishes (for example pipeline at 5:00 AM, refresh at 6:00 AM).

## Expected Results

| Metric | Before | After |
|---|---|---|
| Reporting effort | 1 to 2 days of manual work | Automated, runs in minutes |
| Data freshness at delivery | 3 to 4 days old | At most 1 day old |
| Duplicate and SKU/label errors | Frequent | Removed by rule-based cleaning and flagged in the exceptions report |
| Stockout visibility | None | Daily days-of-cover and risk flags by warehouse and SKU |

> These are the targeted outcomes of the design. Update this table with measured results once the pipeline is running in production.

## Future Improvements

- Email or Teams alerts when the pipeline fails or exceptions exceed a threshold
- Automated tests for cleaning and validation rules
- Direct database loading instead of file output
- Demand forecasting to improve reorder recommendations

## Author

**[Ogbonda_ Miracle_Chizim]**
[LinkedIn](https://linkedin.com/in/Miracle_Ogbonda) · [Email](mailto:ogbondamiracle71@gmail.com)
