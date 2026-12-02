# Data Engineering Portfolio

A central index of hands-on Data Engineering projects focused on batch ingestion, change data capture (CDC), cloud object storage, Snowflake warehousing, dbt transformations, orchestration, and analytics.

> **Repository layout:** Each project is intended to remain in its own repository. This repository is the portfolio landing page and technology index.

## Projects

### 1. Banking End-to-End CDC and Analytics Pipeline

**Architecture:** Synthetic banking data → MySQL → Debezium / Kafka Connect → Apache Kafka → Parquet / MinIO → Apache Airflow → Snowflake → dbt.

**Technologies verified in the submitted project archive:**
- Python, Faker, MySQL, MySQL Connector/Python
- Debezium MySQL connector, Kafka Connect, Apache Kafka, ZooKeeper, kafka-python
- Boto3, MinIO (S3-compatible object storage), Pandas, Fastparquet, Parquet
- Apache Airflow, Docker Compose, Snowflake Connector for Python
- dbt Core, dbt-snowflake, SQL, Jinja

**Repository status:** The source ZIP has been reviewed and sanitized. The intended standalone repository is Banking-end-to-end-data-project; it was not visible in the connected GitHub account at the time this index was updated.

**Known setup issue:** The source generator and Debezium connector are MySQL-specific, while the submitted Compose configuration provisions PostgreSQL for local service state and does not provide the expected MySQL source service. Resolve and test this configuration before describing the stack as one-command reproducible.

### 2. Netflix S3-to-SQL Server ETL

**Architecture:** CSV object in AWS S3 → Python / Pandas processing → Microsoft SQL Server.

**Technologies verified in the submitted project archive:**
- Python, AWS S3, Boto3
- Pandas, SQLAlchemy, pyodbc
- Microsoft SQL Server, Microsoft ODBC Driver 18
- CSV

**Repository status:** The source ZIP has been reviewed and sanitized. The intended standalone repository is netflix-data-etl-pipelines; it was not visible in the connected GitHub account at the time this index was updated.

**Implementation note:** The archive includes a script named test_etl.py; it acts as an executable ETL script, not a conventional automated test suite.

### 3. Airbnb Snowflake + dbt Analytics

**Architecture:** Inside Airbnb CSV / GZIP snapshots → Python loader → Snowflake internal stage and raw tables → dbt staging / intermediate / marts → Streamlit dashboard.

**Technologies verified in the submitted project archive:**
- Python, SQL, Snowflake
- dbt Core, dbt-snowflake, Snowflake Connector for Python
- Pandas, Streamlit, Altair
- Jinja, YAML / PyYAML, CSV, GZIP

The packaged dbt manifest contains 13 models and 46 test nodes. These are manifest counts; they are not a claim that the project was freshly executed against a live Snowflake account during publication.

**Repository status:** The sanitized source package is prepared. The intended standalone repository is Snowflake-DBT-Project; it was not present in the connected account's accessible repository list at the time this index was updated.

## Technology Inventory

See [TECHNOLOGY_INVENTORY.md](TECHNOLOGY_INVENTORY.md) for project-by-project technologies and scope boundaries.

## Project Scope and Accuracy

- These are hands-on portfolio projects; this page does not claim production deployment.
- A technology is listed under a project only when it appears in that project's submitted source, dependency, or configuration files.
- Tools such as PySpark, Databricks, Fivetran, AWS Glue, AWS Lambda, Snowpipe, Snowflake Streams / Tasks, and Power BI are not attributed to these three projects because they were not found in the submitted project code.
- Sample configuration files are intended for placeholders only. Never commit real passwords, tokens, private keys, or populated local credential files.
- Keep virtual environments, local database state, generated outputs, and machine-specific configuration out of Git.

## Repository Links

The connected GitHub account currently exposes this portfolio repository and Cricbuzz-Clone. The three project repository destinations above still need to be created or made accessible to the GitHub integration. Once published, add their direct GitHub URLs here and verify each link.

[View repositories on the GitHub profile](https://github.com/theboogieman383-beep?tab=repositories)
