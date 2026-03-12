# Clinician Insights

## Domain
Developed for the National Health Services (NHS) in the UK, handling data for hospitals, clinics, clinicians, and patients.

## Problem Statement
Clinicians and practices face challenges using their data effectively. Current reports only compare their performance against their own past metrics (e.g., last month's or last year's performance). This isolated view does not provide enough context to determine actual performance standings or identify areas needing improvement.

## Core Objective
To generate a comprehensive registry that provides aggregated benchmark data and actionable insights across 10,000 practices, giving providers the necessary context to evaluate their performance effectively.

## Team & Logistics
- **Team Size:** 9 members
- **Roles:** 1 Manager, 3 Data Engineers, 1 Application/DevOps Engineer, and 2 QA Engineers
- **Timeline:** 9 - 10 months duration

## Technical Architecture & Data Pipeline
- **Cloud Infrastructure:** Built entirely on the AWS Cloud.
- **Scale & Execution:** Processes terabytes (TBs) of data across 10,000 practices (hospitals). Runs on a monthly frequency with an approximate runtime of 4 hours.
- **Ingestion Layer (Bronze):** Raw data is collected from Salesforce connector, ERP connector, Manual Data Entry, Forms connector, and Email connector. This data lands in an Amazon S3 bucket in Parquet format.
- **Transformation Layer (Silver/Gold):** AWS Glue (PySpark) handles the complex ETL scripts, applying Medallion data design principles in a fully serverless environment.
- **Consumption Layer:** Curated data is loaded into Amazon Redshift to generate a 20 to 25 GB rollup table that is consumed by the application team. Amazon Athena is also integrated for ad-hoc querying.
- **Orchestration & Testing:** The workflow uses Amazon Managed Workflows for Apache Airflow (MWAA) for orchestration, CloudWatch for monitoring, and Databricks for testing and validation.

## Data Processing Logic
- **Base Datasets:** The pipeline creates the `Procedure Performed` (patient-related data) and `Practice Provider` (hospital data) tables, and then merges them.
- **Rollup Generation:** A CUBE function is used to generate arrays of every possible combination of dimensions (category, location, date, and procedure code) to enable multilevel drill-down reporting.
- **Handling Nulls:** To handle NULL values resulting from the CUBE operation, the pipeline applies a `COALESCE(<column name>, 'ALL')` wrapper. This ensures any NULL is replaced with the string `'ALL'`.
- **Calculated Metrics:**
  - **Total Physicians:** Calculated using `COUNT(DISTINCT master)`.
  - **Mean Procedure Count:** Calculated as the `AVG(procedure_code_count)` for each CUBE group, heavily relying on logic to keep the result `ROUND`ed to two decimal places.
  - **25th Percentile:** Extracted using the Approx Percentile function (`pct_25`).

## Codebase Structure
- **Version Control:** Managed via GitHub.
- **Root Files:** Includes `Readme.md`, `requirements.txt`, `main.py`.
- **Directories:** 
  - `docs/`: Project documentation and architectural diagrams.
  - `schemas/`: Final table schemas and DDL definitions.
  - `sql/`: Standalone SQL queries and validation scripts.
  - `algorithm/`: Contains the core ETL PySpark/SQL scripts.
  - `common/`: Shared utility functions used across the pipeline.
