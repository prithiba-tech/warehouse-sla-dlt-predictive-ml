# Warehouse SLA Analytics and Predictive ML on Databricks

> Warehouse SLA analytics on Databricks: Auto Loader and Delta Live Tables pipelines, sub-minute data freshness, MLflow-tracked SLA miss risk model, AI/BI dashboards and Genie.

![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white)
![DLT](https://img.shields.io/badge/Delta_Live_Tables-00ADD4)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white)
![Azure](https://img.shields.io/badge/ADLS_Gen2-0078D4?logo=microsoftazure&logoColor=white)

## 1. Problem Statement

A logistics and supply chain company ran warehouse SLA reporting through Snowflake stored procedures and a pipeline with 5-10 minute latency. This proof of concept moved the logic to Databricks, reproducing the existing SLA rules, showing sub-minute data freshness, and adding predictive SLA miss risk scoring plus dashboards and a Genie space.

## 2. Architecture

```mermaid
flowchart LR
    A[ADLS Gen2<br/>landing files] -->|Auto Loader| B[(Bronze)]
    B -->|DLT| C[(Silver<br/>time-zone normalization)]
    C -->|DLT| D[(Gold<br/>SLA rules, hit/miss)]
    D --> E[Feature engineering]
    E --> F[SLA Miss Risk model<br/>MLflow tracking]
    D --> G[AI/BI Dashboards]
    D --> H[Genie Space]
    F --> G
```

Add your own diagram image here if you prefer: `architecture/architecture-diagram.png`

## 3. Tech Stack

| Area | Tools |
|---|---|
| Platform | Databricks, Delta Lake |
| Pipelines | Auto Loader, Delta Live Tables |
| Storage | Azure ADLS Gen2 |
| ML | Scikit-learn, MLflow |
| AI/BI | AI/BI Dashboards, Genie Space |
| Languages | Python, PySpark, SQL |

## 4. Approach

**Bronze**
- Auto Loader incrementally ingests files from ADLS Gen2

**Silver**
- Time-zone normalization
- Cleansing and standardization

**Gold**
- Account-level SLA rules
- Hit/miss calculation (recreating the logic from the original Snowflake stored procedures)

**Predictive ML**
- Feature engineering on Gold data
- Baseline Predictive SLA Miss Risk model
- Experiments tracked with MLflow

**Freshness test**
- Simulated micro-batch replay to measure data freshness

**Consumption**
- AI/BI Dashboards and a Genie Space across four domains:
  - SLA Performance
  - Exception and Root-Cause
  - Site and Customer
  - Predictive Risk

## 5. Results

| Metric | Baseline | Outcome |
|---|---|---|
| Data freshness | 5-10 min (existing pipeline) | < 60 seconds (simulated micro-batch replay) |
| Pipeline logic | Snowflake stored procedures | Replicated in DLT |
| ML model | None | Baseline SLA miss risk model, tracked in MLflow |

_Add model metrics here (for example AUC, precision, recall) from your synthetic-data run._

## 6. How to Run

1. Clone the repo: `git clone https://github.com/prithiba-A/warehouse-sla-dlt-predictive-ml.git`
2. Upload the synthetic warehouse event files from `data/sample/` to ADLS Gen2 (or a Unity Catalog volume).
3. Import `notebooks/` and `pipelines/` into your Databricks workspace.
4. Create and start the DLT pipeline using `pipelines/sla_pipeline`.
5. Run `notebooks/04_feature_engineering` and `notebooks/05_train_sla_risk_model`.
6. Open the MLflow experiment to compare runs.
7. Import the dashboard and create the Genie space from `genie/`.

## 7. Screenshots

| DLT pipeline | MLflow runs | Dashboard | Genie answer |
|---|---|---|---|
| ![dlt](docs/screenshots/dlt.png) | ![mlflow](docs/screenshots/mlflow.png) | ![dash](docs/screenshots/dashboard.png) | ![genie](docs/screenshots/genie.png) |

## Disclaimer

This project is a synthetic-data recreation of a proof of concept. No client data, names or proprietary logic are included.
