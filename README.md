# End-to-End Banking Data Engineering Pipeline

An end-to-end banking data engineering project demonstrating data ingestion, transformation, orchestration, governance, and analytics using **Azure, Apache Spark, PySpark, SQL Server, and Databricks**.

## Project Overview

This project demonstrates the development of a banking data pipeline that ingests data from relational databases and cloud storage, processes it through a Medallion Architecture, and prepares curated datasets for analytical consumption.

The pipeline covers:

- Relational data ingestion from SQL Server using JDBC.
- Incremental file ingestion using Databricks Auto Loader.
- Data processing and transformation using PySpark and Spark SQL.
- Bronze, Silver, and Gold data layers using Delta Lake.
- Metadata-driven ingestion and processing.
- Pipeline orchestration using Databricks Workflows and Jobs.
- Credential management using Databricks Secret Scopes.
- Analytical dashboards and email notifications.

## Architecture

The project follows the Medallion Architecture:

**Source Systems → Bronze → Silver → Gold → Analytics**

| Layer | Purpose |
|---|---|
| Source | SQL Server tables and CSV files from cloud storage |
| Bronze | Ingested source data with minimal transformation |
| Silver | Cleaned, validated, and structured data |
| Gold | Business-oriented analytical datasets |
| Consumption | Dashboards and reporting |

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python, PySpark, SQL |
| Data Ingestion | Databricks Auto Loader, JDBC |
| Data Processing | Apache Spark, Spark SQL |
| Storage | Azure Blob Storage, Delta Lake |
| Database | Microsoft SQL Server |
| Architecture | Medallion Architecture |
| Orchestration | Databricks Workflows, Jobs |
| Security | Unity Catalog, Databricks Secret Scopes |
| Analytics | Databricks SQL Dashboards |
| Development | VS Code, Databricks Notebooks, Git |

## Repository Structure

```text
end-to-end-banking-data-engineering/
│
├── 00_Source_Files/
│   ├── 01_SQL_Server/
│   │   ├── 01_Create_Tables.sql
│   │   ├── 02_Insert_Historical_data.sql
│   │   └── 03_Incrementat data.sql
│   │
│   └── 02_Blob/
│       ├── credit_bureau_reports_1.csv
│       ├── credit_bureau_reports_2_incremental.csv
│       ├── payment_gateway_logs_1.csv
│       └── payment_gateway_logs_2_incremental.csv
│
├── 01_Setup_Metadata/
│   ├── 01_Setup_Metadata.sql
│   └── 02_Check_Metadata.sql
│
├── 02_Source_to_Silver/
│   ├── 00_Setup_Secret_Scope.py
│   ├── 01_Read_Tables_List.py
│   ├── 02_Read_Table_Parameters.py
│   ├── 03_Source_to_Bronze.py
│   └── 04_Bronze_to_Silver.py
│
├── 03_Silver_to_Gold/
│   ├── gold_transformations/
│   │   ├── branch_performance.py
│   │   ├── customer_360.py
│   │   ├── daily_bank_kpi.py
│   │   ├── risk_customer_summary.py
│   │   └── transaction_channel_summary.py
│   └── 01_Silver_to_Gold_Driver.py
│
├── 04_Email_Notification/
│   └── 01_Send_Email.py
│
├── 05_Dashboard/
│   └── NeoBank_Dashboard.lvdash.json
│
├── screenshots/
├── README.md
└── .gitignore
```

## Project Modules

### 1. Source Data Setup

- SQL scripts for creating banking database tables.
- Historical data insertion.
- Incremental data insertion.
- CSV datasets containing credit bureau reports and payment gateway logs.

### 2. Metadata Setup

- Initialize metadata tables.
- Store source table configurations and processing parameters.
- Retrieve metadata to drive ingestion processes.

### 3. Source-to-Silver Pipeline

- Configure secret scopes for secure credential management.
- Retrieve source table lists and processing parameters.
- Ingest relational data using JDBC.
- Ingest cloud files using Auto Loader.
- Process source data into Bronze and Silver layers.

### 4. Silver-to-Gold Transformations

Create business-oriented datasets for:

- Branch Performance Analysis
- Customer 360
- Daily Banking KPIs
- Risk Customer Summary
- Transaction Channel Summary

### 5. Email Notifications

Email notification module for pipeline-related notifications.

### 6. Dashboard

The repository includes the `NeoBank_Dashboard.lvdash.json` dashboard definition for analytical consumption through Databricks.

## Prerequisites

- Python (compatible with the project environment)
- Microsoft SQL Server
- SQL Server Management Studio
- Azure account and Blob Storage access, if required by the configured ingestion paths
- Databricks workspace with the required compute and features
- JDBC driver compatible with the SQL Server connection
- VS Code (optional for local development)

## Setup and Execution

### Step 1: Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd end-to-end-banking-data-engineering
```

### Step 2: Configure SQL Server

1. Create the banking database.
2. Execute `01_Create_Tables.sql`.
3. Execute `02_Insert_Historical_data.sql`.
4. Execute the incremental data script when required.

### Step 3: Configure Cloud Storage

1. Create or identify the required Azure storage account and container.
2. Upload the source CSV files.
3. Configure the storage access credentials.
4. Update the corresponding storage paths in the Databricks configuration.

### Step 4: Configure Databricks

1. Set up the Databricks workspace.
2. Configure Unity Catalog and the required catalog/schema.
3. Configure Secret Scopes.
4. Add the required SQL Server and storage credentials.
5. Configure JDBC connectivity and compute.

### Step 5: Configure Metadata

Execute the SQL scripts under `01_Setup_Metadata/` to initialize and validate the metadata configuration.

### Step 6: Execute the Data Pipeline

Run the modules in the following sequence:

1. Source-to-Bronze ingestion.
2. Bronze-to-Silver transformation.
3. Silver-to-Gold transformations.
4. Email notification.
5. Dashboard configuration and execution.

Configure Databricks Workflows/Jobs to orchestrate the required tasks and dependencies.

**Note:** Actual execution requires environment-specific configuration, including database connection details, storage paths, catalog/schema names, credentials, and compute settings.

## Security Considerations

- Do not commit database passwords, access keys, tokens, or SMTP credentials.
- Use Databricks Secret Scopes for sensitive configuration.
- Use appropriate Unity Catalog permissions.
- Keep environment-specific configuration separate from source code.

## Future Improvements

- Add automated data quality checks.
- Implement pipeline monitoring and failure alerts.
- Add structured logging and error handling.
- Introduce automated testing for transformation logic.
- Add CI/CD deployment for Databricks assets.
- Document pipeline execution metrics and performance.

## Learning Resources and Attribution

This project is based on the educational material and source code provided by DataBeli.

- Original repository: https://github.com/databeli/databricks_course
- Original project: `13_Banking_Project`
- Tutorial: https://www.youtube.com/watch?v=aEGan35iBbE

This repository is maintained as a learning and portfolio project. Original authorship and applicable licensing terms should be respected. Modifications and independent contributions should be documented clearly.

## Author

**Sumedha Parashar**

- GitHub: https://github.com/sumedhaparashar
- LinkedIn: https://linkedin.com/in/sumedha-parashar-3406a9283/
