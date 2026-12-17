# Hospital Data Warehouse & Business Intelligence

A SQL Server data warehousing project for hospital pharmacy and clinical operations, developed as a two-person team project for the Database II course at Isfahan University of Technology (Fall 2020).

The project transforms operational hospital data into dimensional models for analytical reporting, with dedicated data marts, historical change tracking, and stored-procedure-based ETL workflows.

## Architecture

```mermaid
flowchart LR
    A[Hospital: operational database] -->|Extract| B[HospitalSA: staging area]
    B -->|Transform and load| C[HospitalDW: data warehouse]
    C --> D[Pharmacy data mart]
    C --> E[Clinic data mart]
    C --> F[Shared dimensions]
    B --> G[ETL logs]
    C --> G
```

## Key features

- Relational source database covering patients, doctors, insurance, medicines, appointments and other hospital operations.
- Dimensional data warehouse with **11 dimension tables and 7 fact tables** across two data marts.
- **54 T-SQL stored procedure definitions** across the staging and warehouse scripts, including initial and incremental loading routines.
- Slowly Changing Dimensions (SCD Types 1, 2 and 3) for handling attribute updates and historical changes.
- Surrogate keys, date dimensions, transaction-level facts, periodic snapshots, cumulative aggregates and a factless fact table.
- ETL execution logging with timestamps, table names, status, descriptions and affected-row counts, using `TRY/CATCH` error handling.
- Source-to-target mappings and transformation rules documented in a 20-page technical report.

## Dimensional model

| Data mart | Fact tables | Analytical purpose |
| --- | --- | --- |
| Pharmacy | `factTransactionalMedicine`, `factMonthlyMedicine`, `factAccumulativeMedicine` | Medicine sales, quantities, insurance contributions, manufacturer shares and revenue |
| Clinic | `factTransactionAppointment`, `factDailyAppointment`, `factAccumulativeAppointment`, `factlessPatientIllnesses` | Appointments, patient counts, payments, doctor and insurance shares, revenue and patient illness records |

Shared dimensions include patients, insurance policies, insurance companies and dates. Pharmacy-specific dimensions cover medicines and manufacturers; clinic-specific dimensions cover departments, doctors, doctor contracts, illnesses and illness types.

## ETL workflow

1. Extract operational records from `Hospital` into `HospitalSA` using staging stored procedures.
2. Transform source attributes, resolve dimensional keys and calculate business measures.
3. Populate the warehouse through initial-load procedures and process subsequent data through incremental-load procedures.
4. Apply historical dimension changes and update transaction and aggregate fact tables.
5. Record execution status and affected-row counts in staging and warehouse log tables.

The original project documentation reports testing with two months of generated hospital data, with 100,000 records in each main source table feeding transactional facts. These are documented test-data volumes, not independently reproduced performance benchmarks.

## Repository contents

| File | Description |
| --- | --- |
| `Source.sql` | Operational relational database schema |
| `SA.sql` | Staging database schema and extraction procedures |
| `DW.sql` | Dimensional warehouse schema, transformation and loading procedures |
| `Hospital.bak` | SQL Server source database backup |
| [ETL_Documentation.pdf](ETL_Documentation.pdf) | ER diagram, dimensional models, source-to-target mappings and transformation rules (Persian) |

## Running the project

The scripts are an archive of the original academic implementation. Use an isolated Microsoft SQL Server test instance with SQL Server Management Studio or an equivalent SQL client.

**Important:** The scripts contain `DROP DATABASE IF EXISTS` statements. Do not execute them against an existing production database.

- Restore `Hospital.bak` as `Hospital`, or use `Source.sql` to create an empty source schema and supply test data. Do not run `Source.sql` over a restored database.
- Review and run `SA.sql`, then execute `HospitalSA.dbo.InsertToSA` to populate staging tables.
- Before running `DW.sql`, provide a compatible date-dimension input file and replace the original hard-coded `BULK INSERT` path. The referenced `Date.txt` is not included in this archive.
- Review inconsistent `PatientIllnesses` / `PatientIlnesses` identifiers in the scripts and correct them as needed before executing the loaders.
- Once the schemas and input data are prepared, use `HospitalDW.dbo.FirstLoad` for initial loading and `HospitalDW.dbo.Load` for subsequent warehouse loads. Refresh staging data as needed and inspect the `Logs` tables after execution.

These instructions describe the intended workflow; the archived scripts have not been re-executed or validated on a current SQL Server instance. No Power BI or SAP BusinessObjects dashboard is included.

## Technologies and concepts

Microsoft SQL Server, T-SQL, relational database design, dimensional modeling, data warehousing, ETL, stored procedures, Slowly Changing Dimensions, data marts, analytical aggregation and execution logging.

## Project presentation

[Watch the original project presentation (Persian)](https://drive.google.com/file/d/1fRnwpxFowmc7HefFXtAMPaVgeoycRZDt/view?usp=sharing).

## Authors

Maryam Saeidmehr and Sajede Nicknadaf

Database II, Isfahan University of Technology, Fall 2020.
