# Data Engineering Pipeline Project

## Overview
This project demonstrates a **Medallion Architecture ETL pipeline** implemented on a **Databricks free account**. The pipeline ingests client-provided datasets on a daily basis, performs data quality checks, transforms the data through Bronze, Silver, and Gold layers, and prepares it for analytical reporting.

---

## Data Sources
The pipeline processes the following datasets provided by the client in the **landing zone (raw zone)**:

- `inventory`
- `sales`
- `product`

These datasets are ingested daily and serve as the input to the ETL process.

---

## Pipeline Architecture

### Bronze Layer
- Raw data from the landing zone is first ingested into the **Bronze layer**.
- **Data Quality Checks**:
  - **Critical checks**: If any critical check fails, the ETL **stops immediately**.
  - **Non-critical checks**: If critical checks pass but non-critical checks fail, the **failing records are moved to a quarantine zone** for review and can be returned to the client.
  - If **all checks pass**, data is processed and stored in the Bronze layer.

### Silver Layer
- Data from the Bronze layer is **cleaned and deduplicated**.
- Additional **columns are derived** to prepare the data for reporting in the Gold layer.
- Processed data is stored in the Silver layer.

### Gold Layer
- Silver layer data is read to create **SCD Type 2 fact and dimension tables** for analytics.
- Supports reporting such as:
  - Latest product inventory in each warehouse.
  - Sales revenue by product and product category for **LTD (Launch-to-Date)** and **YTD (Year-to-Date)**.

---

## Automation & Scheduling
- The entire pipeline is wrapped in **Databricks jobs**, which can be triggered to run automatically on a schedule.
- This ensures a fully automated ETL flow from raw ingestion to Gold layer reporting.

---

## Medallion Architecture Summary

| Layer | Description |
|-------|-------------|
| **Bronze** | Raw data with initial quality checks (critical/non-critical) |
| **Silver** | Cleaned, deduplicated, and transformed data ready for Gold processing |
| **Gold** | SCD Type 2 fact and dimension tables for reporting and analytics |

---

## Technologies Used
- **Databricks Workflows(Free Account)** – ETL orchestration and job scheduling
- **Delta Lake** – Data storage for Bronze, Silver, and Gold layers
- **PySpark** and **SQL** –– Data transformation and processing, Data quality checks and fact/dimension creation
- **Notebooks** – For interactive exploration and testing
