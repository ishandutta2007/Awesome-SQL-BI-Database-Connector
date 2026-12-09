# Awesome-SQL-BI-Database-Connector

# Top SQL & BI Database Connector Tools Ecosystem

**Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects**  
*Focused on SQL-to-NoSQL BI Bridges, ODBC/JDBC/ADBC Drivers, Federated Query Engines, Semantic Metrics Layers & ELT Data Connectors*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **SQL & BI Database Connectors**. These tools bridge business intelligence frontends (Tableau, Power BI, Looker, Superset, Metabase) with relational databases, NoSQL document stores, cloud data warehouses, and SaaS APIs—translating SQL queries over ODBC/JDBC/Flight SQL, federating heterogeneous sources, or syncing tables into BI-ready destinations.

**Examples** include MongoDB BI Connector, Fivetran, Airbyte, CData, Progress DataDirect, Simba (insightsoftware), Google Looker, Tableau, Microsoft Power BI, and Sigma Computing (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source BI connectors, federated SQL query engines, Apache Arrow Flight SQL / ADBC drivers, SQL-over-NoSQL translation layers, universal semantic APIs, and ELT connector frameworks — ideal for BI architects, data engineers, and analytics developers connecting diverse data sources.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas SQL & BI Connector](https://mongodb.com)**  
  Official SQL interface and ODBC/JDBC BI connector allowing Tableau, Power BI, and SQL tools to query nested MongoDB BSON collections directly using standard SQL.

- **[Fivetran](https://fivetran.com)**  
  Fully managed automated ELT connector platform offering hundreds of zero-maintenance database, SaaS, and event connectors for cloud data warehouses and BI tools.

- **[Airbyte Cloud](https://airbyte.com)**  
  Managed data integration platform providing 500+ connectors and a low-code Connector Builder to sync databases and APIs into BI-ready destinations.

- **[CData Software (Connect Cloud & Drivers)](https://cdata.com)**  
  Comprehensive library of real-time ODBC, JDBC, ADO.NET, and cloud SQL connectors bridging hundreds of SaaS, NoSQL, and big data sources with BI tools.

- **[Progress DataDirect](https://progress.com)**  
  Enterprise-grade high-performance ODBC, JDBC, and OData data connectivity drivers engineered for BI, analytics, and hybrid data integration.

- **[Simba (by insightsoftware)](https://insightsoftware.com)**  
  Industry-standard ODBC and JDBC driver ecosystem powering native BI connectivity for BigQuery, Spark, Databricks, Snowflake, and NoSQL platforms.

- **[Google Looker](https://google.com)**  
  Enterprise business intelligence and semantic modeling platform featuring native SQL dialects and connectors for dozens of cloud warehouses and databases.

- **[Tableau](https://tableau.com)**  
  Leading visual analytics and BI platform offering native connectors, Web Data Connectors (WDC), and Hyper extracts across relational, cloud, and file sources.

- **[Microsoft Power BI](https://microsoft.com)**  
  Enterprise analytics platform powered by Power Query (M) connectors, DirectQuery live SQL pushdown, and on-premise data gateways.

- **[Sigma Computing](https://sigmacomputing.com)**  
  Cloud analytics and BI platform connecting directly to Snowflake, Databricks, BigQuery, and PostgreSQL with live spreadsheet-to-SQL query generation.

## Open-Source GitHub Projects

- **[Trino](https://github.com)**  
  Fast distributed SQL query engine providing dozens of built-in connectors to query MongoDB, PostgreSQL, MySQL, Cassandra, Elasticsearch, Iceberg, and Kafka via standard SQL.

- **[Presto (PrestoDB)](https://github.com)**  
  Open-source distributed SQL query engine originally developed at Meta for running interactive BI queries across federated relational, NoSQL, and data lake connectors.

- **[Apache Drill](https://github.com)**  
  Schema-free open-source SQL query engine supporting ANSI SQL and ODBC/JDBC BI connectivity directly over MongoDB, JSON, Parquet, HBase, and cloud storage.

- **[Apache Calcite](https://github.com)**  
  Foundational open-source dynamic data management framework powering SQL parsing, query optimization, and custom JDBC/BI adapters across dozens of engines.

- **[Apache Arrow Flight SQL & ADBC](https://github.com)**  
  Next-generation open-source database connectivity standard and columnar transport protocol replacing legacy row-based ODBC/JDBC bottlenecks for modern BI tools.

- **[DuckDB (with Scanner & Extension Ecosystem)](https://github.com)**  
  Ultra-fast in-process analytical SQL database featuring native extensions (`postgres_scanner`, `mysql_scanner`, `sqlite_scanner`, `httpfs`, `iceberg`) to query external databases directly.

- **[PostgreSQL Foreign Data Wrappers (FDW Ecosystem)](https://github.com)**  
  Built-in SQL/MED federation layer in PostgreSQL (`postgres_fdw`, `mongo_fdw`, `mysql_fdw`, `multicorn`) exposing external databases as native SQL tables for any BI tool.

- **[FerretDB](https://github.com)**  
  Open-source MongoDB-compatible document database proxy built on PostgreSQL, enabling teams to query document workloads seamlessly from standard SQL BI tools.

- **[Cube](https://github.com)**  
  Open-source universal semantic layer exposing PostgreSQL-compatible SQL, REST, and GraphQL APIs so Tableau, Power BI, and Superset connect to one governed metrics layer.

- **[Airbyte (Open Source)](https://github.com)**  
  Leading open-source data integration platform with 500+ connectors and a Python/YAML CDK for syncing databases and SaaS tools into BI warehouses.

- **[dlt (data load tool)](https://github.com)**  
  Lightweight open-source Python library for building declarative data connectors with automatic schema inference and loading into DuckDB, Postgres, Snowflake, and BigQuery.

- **[Meltano](https://github.com)**  
  Open-source DataOps CLI built around the Singer specification offering hundreds of open-source taps (extractors) and targets (loaders) for BI pipelines.

- **[CloudQuery](https://github.com)**  
  High-performance open-source ELT framework written in Go that syncs cloud infrastructure and SaaS APIs into normalized SQL tables for direct BI querying.

- **[Steampipe](https://github.com)**  
  Open-source zero-ETL query engine built on PostgreSQL FDWs allowing BI tools to query 140+ cloud and SaaS APIs (AWS, GitHub, Salesforce, Stripe) using live SQL.

- **[Apache Superset](https://github.com)**  
  Enterprise-ready open-source BI platform powered by SQLAlchemy, supporting 50+ database drivers and dialects out of the box for self-service SQL visualization.

- **[Metabase](https://github.com)**  
  Popular open-source BI tool featuring native database drivers for PostgreSQL, MySQL, MongoDB, ClickHouse, Druid, BigQuery, Snowflake, and Spark SQL.

- **[Redash](https://github.com)**  
  Developer-friendly open-source SQL query and dashboarding tool offering 40+ native data source runners spanning SQL, NoSQL, REST APIs, and search engines.

- **[DBeaver Community](https://github.com)**  
  Universal open-source SQL client and database management tool supporting 100+ relational, NoSQL, and analytical databases via JDBC drivers.

- **[Hasura Data Connector / GraphQL Engine](https://github.com)**  
  Open-source data federation engine connecting PostgreSQL, MySQL, SQL Server, BigQuery, and MongoDB into a unified API layer for analytics and apps.

- **[Apache Doris](https://github.com)**  
  High-performance real-time analytical database featuring Multi-Catalog federation to directly query Hive, Iceberg, MySQL, PostgreSQL, and Elasticsearch from BI tools.

### Additional Strong Open-Source Options

- **[StarRocks](https://github.com)** for a sub-second MPP analytical SQL database with external catalog connectors for querying data lakes without ingestion.
- **[Teiid](https://github.com)** for an open-source data virtualization system enabling unified JDBC/ODBC/OData access across heterogeneous relational and NoSQL sources.
- **[MindsDB](https://github.com)** for an open-source AI and federated SQL layer exposing 200+ databases and SaaS applications as virtual MySQL/PostgreSQL tables.
- **[Nango](https://github.com)** for open-source OAuth and API sync infrastructure simplifying custom SaaS-to-SQL connector development.
- **[pgx / Psycopg / SQLAlchemy](https://github.com)** for the foundational Python SQL toolkit and dialect ecosystem powering open-source BI connectivity.

**Frameworks for building custom systems**: Combine **Trino** or **DuckDB** (federated SQL query & NoSQL-to-SQL translation), **Apache Arrow ADBC / Flight SQL** (high-speed columnar driver transport), **Cube** (PostgreSQL-wire universal semantic layer for Tableau/Power BI), and **Airbyte** or **dlt** (ELT connector ingestion) for a complete open-source SQL & BI Database Connector stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.
