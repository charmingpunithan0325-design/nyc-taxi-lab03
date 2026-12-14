# NIBM Data Engineering â€“ Lab 03

## Incremental Loading and Change Data Capture (CDC)

**Student:** P. Punithan
**Registration Number:** COHNDDS262F-009
**GitHub Repository:**
https://github.com/charmingpunithan0325-design/nyc-taxi-lab03
**Branch:** `main`

## 1. Project Overview

This project implements an incremental data ingestion pipeline and a Change Data Capture (CDC) demonstration using PostgreSQL, Python, and dbt. It extends the supplied Lab 02 analytical models and uses bundled synthetic CSV fixtures.

The project demonstrates safe repeatable ingestion, file-change detection, transactional replacement, bounded month-range processing, data transformation, analytical reconciliation, and atomic CDC application.

> **Data note:** The CSV files are synthetic classroom fixtures using TLC-style column names. They are not genuine NYC TLC observations. No TLC download or historical archive backfill is required.

## 2. Technologies

- Python 3.11
- PostgreSQL
- psycopg
- `uv` for Python dependency management
- dbt Core 1.9.4
- dbt-postgres 1.9.0
- Git and GitHub
- PowerShell and pgAdmin 4

## 3. Project Structure

```text
nyc-taxi-lab03/
|-- data/
|   |-- samples/
|   |-- raw/
|-- etl/
|   |-- cli.py
|   |-- common.py
|   |-- policy.py
|   |-- pipeline.py
|-- sql/
|   |-- cdc_demo/
|-- dbt/
|   |-- models/
|   |-- tests/
|-- tests/
|-- .env.example
|-- .gitignore
|-- README.md
```

## 4. Incremental ETL Implementation

The ETL pipeline uses a checksum and a database load ledger to decide how each month should be processed.

- **LOAD:** The month has no successful prior load.
- **SKIP:** The incoming file checksum matches the recorded checksum and a forced replacement was not requested.
- **REPLACE:** The file has changed, or a forced replacement was requested.

Monthly replacement is performed within a database transaction. The previous successful data and ledger entry are protected if a replacement fails. The pipeline checks the number of loaded rows before recording a successful load.

The command-line interface supports:

- Database setup.
- Loading an individual month.
- Processing a bounded month range.
- Staging the corrected January fixture.
- Restoring the original sample fixtures.
- Viewing load status.

## 5. Data Validation and Results

The bundled fixtures contain three months of synthetic data. The corrected January file is used for the final corrected dataset.

The verified final results after correction are:

| Description | Result |
|---|---:|
| Total accepted trips | 6 |
| Total fare amount | 103.00 |

The sample pipeline also handles missing optional CSV fields and rejects invalid records according to the supplied transformation rules.

## 6. dbt Transformations and Tests

The supplied dbt project transforms the raw taxi and zone data into analytical staging, core, and mart models.

The project includes five dbt models and twelve dbt tests.

The completed dbt build result was:

```text
PASS=17 WARN=0 ERROR=0 SKIP=0 TOTAL=17
```

The analytical models include trip facts, location dimensions, and a daily taxi report. Reconciliation tests check that the reporting output agrees with the underlying fact data.

## 7. Change Data Capture (CDC)

The CDC demonstration is implemented in the `cdc_demo` PostgreSQL schema.

The schema contains:

- `source_customers`
- `target_customers`
- `change_log`
- `checkpoint`

A trigger records insert, update, and delete events in the change log. The CDC applier processes events after the saved checkpoint and updates the target table. Target changes and checkpoint advancement are committed in one transaction.

The exercise verified initial loading, update, delete and insert events, rollback, retry, and replay/idempotency.

The final target state was:

| Customer ID | City |
|---:|---|
| 101 | Colombo |
| 102 | Matara |
| 104 | Negombo |

The final checkpoint was `true | 6`.

Both source-to-target and target-to-source reconciliation queries returned zero rows.

**Scope limitation:** This classroom CDC example assumes sequential source transactions and one consumer. Customer IDs are immutable. Its event ID is not a general commit-order cursor for concurrent production workloads.

## 8. Python Unit Tests

Run the unit and sample tests from the repository root:

```powershell
python -m unittest discover -s tests -p "test_*.py"
```

The test suite contains nine tests covering the load decision policy, month parsing and ranges, and bundled sample fixtures.

Verified test result:

```text
Ran 9 tests
OK
```

## 9. Setup and Usage

1. Create the dedicated PostgreSQL database named `nyc_taxi_lab03`.
2. Copy `.env.example` to `.env` and configure the local database credentials in `.env`.
3. Install the ETL and dbt dependencies:

```powershell
python -m uv sync --project etl
python -m uv
