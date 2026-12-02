# Verified Technology Inventory

This file lists technologies found in the three project archives supplied for this portfolio. It does not imply production deployment or that tools are used across every project.

## Banking End-to-End CDC and Analytics Pipeline

**Found in source, dependencies, or configuration**
- Python, Faker
- MySQL, MySQL Connector/Python, MySQL DDL
- Debezium MySQL connector, Kafka Connect, Apache Kafka, ZooKeeper, kafka-python
- Boto3, MinIO (S3-compatible object storage)
- Pandas, Fastparquet, Parquet
- Apache Airflow, Docker Compose
- Snowflake Connector for Python
- dbt Core, dbt-snowflake, SQL, Jinja
- PostgreSQL is also provisioned in the submitted Compose configuration for local service state.

**Known setup caveat:** The data generator and Debezium connector are MySQL-specific, but the submitted Compose configuration provisions PostgreSQL and does not include the expected MySQL source service. Resolve and test this mismatch before describing the project as reproducible end to end.

## Netflix S3-to-SQL Server ETL

**Found in source, dependencies, or configuration**
- Python
- AWS S3, Boto3
- Pandas
- SQLAlchemy, pyodbc
- Microsoft SQL Server
- Microsoft ODBC Driver 18
- CSV

**Implementation caveat:** The file named `test_etl.py` is an executable ETL script rather than a conventional automated test suite. The submitted scripts contain local connection and object settings that should be externalized before production use.

## Airbnb Snowflake + dbt Analytics

**Found in source, dependencies, or configuration**
- Python, SQL, Snowflake
- dbt Core, dbt-snowflake
- Snowflake Connector for Python
- Jinja, YAML / PyYAML
- Pandas
- Streamlit, Altair
- CSV, GZIP

The packaged dbt manifest reports 13 models and 46 test nodes. These are counts from the manifest, not confirmation of a fresh execution against a live Snowflake account.

## Not Attributed to These Projects

The following technologies were not found in the submitted source code for these three projects and are intentionally omitted from their project-specific stacks:
- Apache Spark / PySpark
- Databricks
- Fivetran
- AWS Glue or AWS Lambda
- Snowpipe
- Snowflake Streams or Tasks
- Power BI

## Repository Hygiene

- Do not commit populated `.env`, private `profiles.yml`, credentials, access tokens, passwords, or private keys.
- Use example configuration templates with placeholders only.
- Keep virtual environments, caches, generated build outputs, local database state, and machine-specific configuration out of Git.
- Rotate any real credentials present in earlier archives or commits; deleting a file from the latest commit does not remove it from Git history.
