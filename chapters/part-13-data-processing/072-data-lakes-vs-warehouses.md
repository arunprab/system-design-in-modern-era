# Chapter 72: Data Lakes vs Warehouses

*Part 13 · Data Processing*

![Data Lakes vs Warehouses diagram](../../assets/diagrams/072-data-lakes-vs-warehouses.svg)

## Overview

Data lakes and data warehouses are two approaches to storing large datasets for analytics. A data lake stores raw, unprocessed data in its original format (schema-on-read), while a data warehouse stores cleaned, structured data in a predefined schema (schema-on-write). Modern architectures often use both: a lake for raw ingestion and a warehouse for business analytics.

## Analogy

> A data lake is a reservoir that collects all water (data) from every stream — you filter it when you need to drink. A warehouse is a bottled water factory — water is filtered and packaged before storage.

## Key Points

- Data lakes store everything: JSON logs, CSV files, images, Parquet files — no schema required at write time
- Data warehouses require a defined schema (star/snowflake) and ETL to clean and transform data before loading
- Lakes are cheaper for storage (S3: $0.023/GB) but queries are slower without optimization
- Warehouses (Redshift, BigQuery, Snowflake) are optimized for SQL analytics with columnar storage and query optimization
- Lakehouse architecture (Delta Lake, Apache Iceberg) combines both: raw storage with ACID transactions and schema enforcement
- Choose a lake when data variety is high and use cases are unknown; choose a warehouse when you need fast, reliable BI dashboards

---

[← CQRS](071-cqrs.md) · [Contents](../../README.md#contents) · [Stream Processing →](073-stream-processing.md)
