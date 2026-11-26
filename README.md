
# Banking Transactions Data Engineering Project

## Project Overview

This project demonstrates a basic end-to-end data engineering pipeline using Snowflake and SQL.

The pipeline processes synthetic banking transaction data, identifies data-quality issues, separates valid and rejected records, and creates business-ready summary tables for analysis.

## Technologies Used

- Snowflake
- SQL
- Git and GitHub

## Project Architecture

The project follows a three-layer architecture:

```text
CSV Source Data
      |
      v
   RAW Layer
      |
      v
 Data Quality Checks
      |
      +-------------------+
      |                   |
      v                   v
  CLEAN Layer        REJECTED Table
      |
      v
   MART Layer
      |
      v
 Business Summaries
```

### 1. RAW Layer

Stores the original transaction records loaded from the CSV file.

The original transaction date is stored as VARCHAR so that invalid date values can also be preserved for validation.

### 2. CLEAN Layer

Contains valid and deduplicated transaction records.

Data-quality checks include:

- Missing customer IDs
- Missing transaction amounts
- Negative or zero transaction amounts
- Invalid transaction dates
- Unexpected transaction types
- Unexpected transaction statuses
- Duplicate transaction IDs

Invalid records are retained in a separate REJECTED table with a rejection reason.

### 3. MART Layer

Contains business-ready summary tables:

- DAILY_TRANSACTION_SUMMARY
- CUSTOMER_TRANSACTION_SUMMARY

A query is also included to identify the top five customers by transaction amount.

## Dataset

The project uses a synthetic banking transactions CSV file containing 150 records.

The dataset includes deliberately introduced data-quality issues, such as missing values, invalid dates, unexpected values, and duplicate transaction IDs.

No real customer or banking information is used.

## SQL Scripts

The SQL scripts are organised in execution order:

| Script | Description |
|---|---|
| 01_create_database_schemas.sql | Creates database and schemas |
| 02_create_stage_file_format.sql | Creates CSV file format and internal stage |
| 03_load_raw_data.sql | Creates RAW table and loads source data |
| 04_data_quality_checks.sql | Identifies data-quality issues |
| 05_create_clean_rejected_tables.sql | Creates CLEAN and REJECTED tables |
| 06_data_cleaning.sql | Separates valid and rejected records |
| 07_create_mart_tables.sql | Creates business summary tables |
| 08_data_reconciliation.sql | Reconciles record counts |

## Data Reconciliation

The pipeline processes all 150 source records.

| Layer | Record Count |
|---|---:|
| RAW | 150 |
| CLEAN | 142 |
| REJECTED | 8 |
| Total Processed | 150 |

The reconciliation confirms that all source records are accounted for across the CLEAN and REJECTED tables.

## Key Concepts Practised

- Snowflake databases and schemas
- Internal stages and file formats
- Loading CSV data using COPY INTO
- SQL data validation
- Handling invalid records
- Deduplication using ROW_NUMBER()
- TRY_TO_DATE() for safe date conversion
- Aggregations using GROUP BY
- Creating analytical summary tables
- Data reconciliation

## How to Run

1. Create the Snowflake database and schemas.
2. Create the file format and internal stage.
3. Upload the CSV file to the Snowflake stage using SnowSQL PUT.
4. Run the SQL scripts in numerical order.
5. Review the CLEAN, REJECTED, and MART tables.

Note: The PUT command is executed through SnowSQL, using the local path to the CSV file. The remaining SQL scripts can be executed in a Snowflake worksheet or through a Snowflake SQL client.

## Future Improvements

- Implement incremental data loading.
- Automate data ingestion using Snowpipe.
- Add more business metrics and analytical queries.
- Schedule pipeline execution.
- Add automated data-quality monitoring.
