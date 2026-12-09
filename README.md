# Armin Gheorghina

Data engineer with 7+ years building production data pipelines: ingestion, dimensional models,
orchestration, CI/CD and monitoring on Databricks, Azure, AWS and Snowflake. I set up the
platform, build the pipelines, and debug them in production. I started in geomatics and
OpenStreetMap data, so geospatial pipelines are still a speciality.

## Featured

**[worldbank-indicators-pipeline](https://github.com/armingheorghina/worldbank-indicators-pipeline)**
is a config-driven, idempotent pipeline from the World Bank API to a tested star schema
(Python, DuckDB, dbt). Every value can be traced to the API response it came from.
A GitHub Actions workflow rebuilds the [interactive site](https://armingheorghina.github.io/worldbank-indicators-pipeline/)
from a live run on every push.

[![World Bank indicators site](https://raw.githubusercontent.com/armingheorghina/worldbank-indicators-pipeline/main/docs/site-overview.png)](https://armingheorghina.github.io/worldbank-indicators-pipeline/)

## Stack

| Area | Tools |
|---|---|
| Platforms | Databricks, Snowflake, Microsoft Fabric, Azure Data Lake, AWS (S3, IAM), SQL Server, PostgreSQL / PostGIS |
| Transformation | dbt, PySpark, Spark SQL, SSIS |
| Orchestration | Airflow, Azure Data Factory |
| Modelling | Kimball dimensional models, SCD Type 1 & 2, lakehouse and warehouse design |
| Data quality | automated validation and testing, lineage, governance, metadata |
| DevOps | Terraform, GitLab CI/CD, Azure DevOps, Docker, Git |
| Integration | REST / SOAP APIs, CSV, JSON, XML, Parquet |
| Geospatial | PostGIS, GDAL, OpenStreetMap tooling |

## What I work on

- Platform setup: wiring Databricks to cloud storage, compute and IAM, with infrastructure as code (Terraform).
- Ingestion from ERPs, REST and SOAP APIs, and files into lakehouse and warehouse layers.
- Dimensional models (star schemas, SCD Type 1 & 2) with tests, lineage and data contracts.
- Orchestration, CI/CD and monitoring for pipelines in production.
- Geospatial ETL with PostGIS and GDAL.

Databricks Certified Data Engineer Associate. MSc in Geomatics.

[LinkedIn](https://www.linkedin.com/in/armin-gheorghina-41934310b)
