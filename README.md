
# RetailPulse | End-to-End Databricks Lakehouse

An automated retail data engineering and analytics project built using Databricks, PySpark, Delta Lake, Lakeflow, Unity Catalog, and GitHub Actions.

## Project Overview

RetailPulse demonstrates an end-to-end retail data engineering solution that processes synthetic retail transactions, implements data quality controls, removes duplicate records, quarantines invalid transactions, and delivers business insights through an interactive Databricks SQL dashboard.

The project implements a production-style Medallion Architecture with automated orchestration, incremental processing, monitoring, validation, and CI/CD deployment.

## Technology Stack

| Technology | Purpose |
|---|---|
| Databricks | Lakehouse platform |
| Python | Synthetic data generation |
| PySpark | Data processing and transformation |
| Spark SQL | Data validation and analytics |
| Delta Lake | Reliable data storage |
| Auto Loader | Incremental file ingestion |
| Lakeflow Declarative Pipelines | Data pipeline processing |
| Lakeflow Jobs | Workflow orchestration |
| Unity Catalog | Data governance and organization |
| Databricks SQL | Business analytics |
| Databricks AI/BI Dashboards | Data visualization |
| GitHub | Source control |
| GitHub Actions | CI/CD automation |
| Databricks Asset Bundles | Infrastructure and deployment configuration |
| YAML | Declarative resource configuration |
| Serverless Compute | Managed execution environment |

## Architecture

```text
       Synthetic Retail Order Generator
                      |
                      v
               Raw Order Files
                      |
                      v
            Databricks Auto Loader
                      |
                      v
          BRONZE - Raw Delta Records
                      |
                      v
        Deduplication and Validation
                 /          \
                v            v
        SILVER - Valid    QUARANTINE
           Orders       Rejected Orders
                |
                v
        GOLD - Business Aggregations
                |
                v
        Databricks AI/BI Dashboard
```

## Medallion Architecture

### Bronze Layer

The Bronze layer captures incoming retail transaction records.

Key responsibilities:

- Incremental ingestion using Databricks Auto Loader.
- Preservation of raw transaction records.
- Storage using Delta Lake.
- Retention of duplicate and invalid records for downstream processing.

Table:

- `bronze_orders`

### Silver Layer

The Silver layer processes and validates raw retail transactions.

Key responsibilities:

- Data cleansing.
- Order deduplication.
- Business rule validation.
- Separation of valid and invalid records.
- Preparation of reliable datasets for analytics.

Tables:

- `silver_orders`
- `silver_orders_quarantine`

### Gold Layer

The Gold layer provides business-ready aggregated datasets for reporting and analytics.

Tables:

- `gold_sales_by_city`
- `gold_sales_by_category`
- `gold_sales_by_segment`
- `gold_sales_per_minute`
- `gold_top_products`
- `gold_data_quality`

Business metrics:

- Total revenue.
- Total valid orders.
- Average order value.
- Revenue by product.
- Revenue by city.
- Revenue by category.
- Revenue by customer segment.
- Minute-level revenue trends.
- Data rejection rate.

## Data Quality Framework

The project implements automated data quality checks to ensure data accuracy, consistency, completeness, and freshness.

Invalid records are routed to a dedicated quarantine table rather than silently discarded.

Validation results are stored in:

`workspace.retail_pulse_dev.dq_check_results`

### Automated Validation Checks

| Validation Check | Latest Result |
|---|---|
| Silver table contains records | PASS |
| Silver contains no invalid records | PASS |
| Silver contains no duplicate order IDs | PASS |
| Bronze unique orders reconcile with Silver and Quarantine | PASS |
| Rejection rate remains below 20% | PASS |
| Data freshness validation | PASS |
| Gold revenue matches Silver revenue | PASS |
| Gold order count matches Silver order count | PASS |

All eight automated validation checks passed during the verified scheduled execution on December 27, 2026.

## Data Reconciliation

Verified results as of December 27, 2026:

| Processing Stage | Record Count |
|---|---:|
| Bronze raw records | 1,766 |
| Bronze unique orders | 1,650 |
| Bronze duplicate records | 116 |
| Silver valid orders | 1,529 |
| Quarantine rejected orders | 121 |

Reconciliation:

```text
Bronze Raw Records
1,766 = 1,650 + 116

Bronze Unique Orders
1,650 = 1,529 + 121
```

The reconciliation confirms that the observed record counts balance across the processing layers.

## Business Metrics

Verified results as of December 27, 2026:

| Metric | Value |
|---|---:|
| Total Revenue | 7,955,492.99 |
| Total Valid Orders | 1,529 |
| Average Order Value | 5,203.07 |
| Rejected Orders | 121 |
| Data Rejection Rate | 7.33% |
| Data Acceptance Rate | 92.67% |
| Automated Quality Checks Passed | 8/8 |

These values represent a verified execution snapshot and will change as new synthetic transactions are generated.

## Workflow Orchestration

The project uses Databricks Lakeflow Jobs to automate the complete data processing workflow.

Job name:

`retail_pulse_job`

Task execution sequence:

```text
    generate_orders
           |
           v
     run_pipeline
           |
           v
        validate
```

### Task 1 - Generate Orders

- Generates synthetic retail transactions.
- Produces new order batches.
- Introduces duplicate and invalid records for data quality testing.
- Provides input for incremental ingestion.

### Task 2 - Run Pipeline

- Executes the Lakeflow Declarative Pipeline.
- Processes Bronze, Silver, and Gold datasets.
- Performs deduplication and data validation.
- Routes invalid transactions to quarantine.
- Updates analytical datasets.

### Task 3 - Validate

- Executes automated data quality checks.
- Reconciles record counts.
- Validates Silver and Gold metrics.
- Checks data freshness.
- Stores validation results.

### Workflow Configuration

- Daily execution at 9:00 AM America/New_York.
- Sequential task dependencies.
- Maximum concurrent runs: 1.
- Pipeline retry configured.
- Job failure email notifications configured.
- Job queue enabled.
- Serverless execution.

## Verified Scheduled Execution

The automated workflow was successfully executed by the Databricks scheduler without manual intervention.

| Property | Result |
|---|---|
| Execution Date | December 27, 2026 |
| Trigger | Automatic Scheduler |
| Start Time | 9:00 AM EST |
| Duration | 4 minutes 51 seconds |
| Job Status | Succeeded |
| Generate Orders | Succeeded |
| Run Pipeline | Succeeded |
| Validate | Succeeded |
| Quality Checks | 8/8 Passed |

## CI/CD Implementation

The project uses GitHub Actions and Databricks Asset Bundles to manage deployment configuration and automate resource deployment.

```text
        Source Code Changes
                 |
                 v
          GitHub Repository
                 |
                 v
           GitHub Actions
                 |
                 v
       Databricks Asset Bundles
                 |
                 v
        Databricks Workspace
                 |
                 v
       Lakeflow Jobs and Pipelines
```

Key capabilities:

- Git-based source control.
- Automated deployment workflow.
- YAML-based resource configuration.
- Bundle-managed Databricks resources.
- Repeatable deployment configuration.
- Development environment isolation.

## Data Governance

The project organizes datasets using Unity Catalog.

| Resource | Name |
|---|---|
| Catalog | workspace |
| Schema | retail_pulse_dev |
| Environment | Development |
| Storage Format | Delta Lake |

The catalog and schema provide centralized organization of Bronze, Silver, Gold, and data quality datasets.

## Business Intelligence Dashboard

Dashboard name:

`RetailPulse_Live_Sales`

The dashboard provides interactive retail business insights using Gold-layer datasets.

Dashboard capabilities:

- Total revenue KPI.
- Revenue over time.
- Product-level revenue analysis.
- Customer segment analysis.
- Scheduled data refresh.
- Interactive visualizations.

Dashboard refresh is configured for 9:30 AM America/New_York, following the daily data processing job scheduled for 9:00 AM.

The separate refresh schedule provides a processing buffer but is not a direct task dependency.

## Repository Structure

```text
retail-pulseMain/
|
|-- .github/
|   |-- workflows/
|
|-- resources/
|   |-- Databricks resource configurations
|
|-- source/
|   |-- Data generation notebooks
|   |-- Data transformation logic
|   |-- Data validation notebooks
|
|-- databricks.yml
|-- deploy.yml
|-- README.md
```

## Engineering Features

- End-to-end data engineering.
- Medallion Architecture.
- Incremental data ingestion.
- Delta Lake storage.
- Data deduplication.
- Data cleansing and validation.
- Invalid record quarantine.
- Automated data reconciliation.
- Business metric aggregation.
- Data freshness monitoring.
- Workflow orchestration.
- Task dependency management.
- Retry configuration.
- Failure notification configuration.
- Scheduled execution.
- Serverless compute.
- Unity Catalog organization.
- CI/CD deployment.
- Infrastructure configuration using YAML.
- Interactive business intelligence dashboards.

## Project Outcomes

The RetailPulse project demonstrates:

- Successful automated processing of synthetic retail transactions.
- Reliable separation of valid, duplicate, and rejected records.
- Successful reconciliation across Bronze, Silver, and Gold layers.
- Automated data quality monitoring.
- Successful scheduler-triggered workflow execution.
- Business dashboard updates following new data processing.
- Git-based deployment management.

## Future Enhancements

- Event-driven ingestion using Kafka.
- Continuous streaming pipeline execution.
- Change Data Capture implementation.
- Slowly Changing Dimensions Type 2.
- Additional automated unit and integration tests.
- Separate staging and production environments.
- Advanced observability and operational alerting.
- Performance benchmarking.
- Cloud infrastructure integration.
- Automated dashboard refresh dependencies.

## Project Status

Core implementation completed and verified.

- Data ingestion: Completed
- Bronze layer: Completed
- Silver layer: Completed
- Gold layer: Completed
- Data quality framework: Completed
- Quarantine processing: Completed
- Workflow orchestration: Completed
- CI/CD configuration: Completed
- Dashboard implementation: Completed
- Scheduled job execution: Verified
- Scheduled dashboard refresh: Configured

## Environment and Limitations

This project was developed using Databricks Free Edition and synthetic retail transaction data.

It demonstrates production-style data engineering practices in a development environment and is not a commercial production deployment.

## Author

Swarnadeep Chatterjee

Data Engineering | Databricks | PySpark | SQL | Delta Lake | Lakehouse Architecture | CI/CD
