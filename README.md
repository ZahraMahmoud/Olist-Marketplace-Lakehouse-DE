## Olist E-Commerce Marketplace Lakehouse

An end-to-end Data Engineering project built on **Databricks** using the **Olist Brazilian E-Commerce dataset** (9 CSV files). The project implements a **Medallion Architecture (Bronze → Silver → Gold)** with automated data quality gates, incremental loading, CI automation, and a PostgreSQL serving layer connected to **Power BI**.

## 📊 Dataset
The project uses the **Brazilian E-Commerce Public Dataset by Olist** (9 CSV files).
- **Source:** [Olist Dataset on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- *Note: Raw CSV files are not stored in this repository due to file size limits.
---

## 📁 Repository Structure

```text
Olist-Marketplace-Lakehouse-DE/
├── .github/
│   └── workflows/       # Automated CI pipelines (flake8 linting + pytest on push/PR)
├── docs/                # Project documentation (Architecture Diagram, Roadmap, ERD, DQ Report)
├── notebooks/           # Databricks PySpark & Spark SQL notebooks organized by layer
│   ├── 01_bronze/       # Raw ingestion of 9 Olist CSV files into Delta Lake Bronze tables
│   ├── 02_silver/       # Data cleaning, category translation, validation gate, rejected_records & dq_results
│   ├── 03_gold/         # Star Schema (fact & dim tables), incremental MERGE loads & performance tuning
│   ├── 04_serving/      # Exporting Gold tables & DQ logs to Cloud PostgreSQL (JDBC) for BI dashboards
│   └── 05_ml/           # (Optional Branch) Delivery delay prediction model & MLflow experiment tracking
├── tests/               # Unit tests using pytest (data cleaning functions & delivery delay calculations)
├── .gitignore           # Excludes cache files, virtual environments, and sensitive credentials (.env)
└── README.md            # Project overview, architecture, and folder guide
