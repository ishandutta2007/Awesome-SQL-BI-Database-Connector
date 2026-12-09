# Awesome-SQL-BI-Database-Connector

<p align="center">
  <img src="assets/banner.svg" alt="Awesome SQL & BI Database Connectors" width="100%"/>
</p>

<p align="center">
  <!-- Left badges -->
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-bleeviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <!-- Center badges -->
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-SQL-BI-Database-Connector?style=flat-square&logo=github&color=gold" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-SQL-BI-Database-Connector?style=flat-square&logo=github&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-SQL-BI-Database-Connector?style=flat-square&logo=github&color=orange" alt="Issues"/>
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-SQL-BI-Database-Connector?style=flat-square&logo=github&color=green" alt="License"/>
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-SQL-BI-Database-Connector?style=flat-square&logo=github&color=purple" alt="Last Commit"/>
  <!-- Right badges -->
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github" /></a>
</p>

---

## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [➕ Additional Strong Open-Source Options](#-additional-strong-open-source-options)
- [🛠️ Frameworks for Building Custom Systems](#️-frameworks-for-building-custom-systems)
- [🤝 How to Contribute](#-how-to-contribute)
- [💖 Support This Project](#-support-this-project)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)

---

## 📊 Sector Overview & Market Dynamics

The **SQL & BI Database Connector market** is estimated at **$15-20B globally** (2024), growing at ~18% CAGR driven by cloud data warehouse adoption, self-service analytics demand, and the proliferation of SaaS data sources. The sector is **moderately concentrated** at the enterprise tier (Microsoft, Salesforce/Tableau, Google/Looker dominate ~60% of enterprise BI spend) but **highly fragmented** in the data integration/ELT layer where 50+ vendors compete across Fivetran, Airbyte, CData, and 100+ niche connectors—no single winner-take-all dynamic exists due to heterogeneous source ecosystems and multi-cloud strategies.

---

## ☁️ SaaS/Hosted Platforms

*Sorted by company size (revenue/valuation) descending*

| # | Platform | Pricing (Starting Tier) | Free Tier Limits | Company Size (Revenue/Valuation) | Category |
|---|----------|-------------------------|------------------|----------------------------------|----------|
| 1 | **[Microsoft Power BI](https://powerbi.microsoft.com)** | Power BI Pro: **$10/user/mo**<br>Power BI Premium: **$20/user/mo** or **$4,995/mo/capacity** | Power BI Desktop: **Free forever** (local authoring)<br>Power BI Service Free: **1 GB/user**, no sharing, no API embed | **$211B revenue** (Microsoft FY2024)<br>**$3.2T market cap** | BI Platform |
| 2 | **[Google Looker](https://looker.com)** | **Custom**: typically **$3,000–5,000/mo** minimum (per instance) | Looker Studio (ex-Data Studio): **Free forever**<br>Looker: **30-day trial** (full features, no row limits) | **$307B revenue** (Alphabet FY2024)<br>**$2T+ market cap** | BI Platform |
| 3 | **[Tableau](https://tableau.com)** (Salesforce) | Creator: **$75/user/mo**<br>Explorer: **$42/user/mo**<br>Viewer: **$15/user/mo**<br>(billed annually) | Tableau Public: **Free forever** (public data only, 10M row limit)<br>Tableau Desktop/Server: **14-day trial** (full features) | **$35B revenue** (Salesforce FY2024)<br>**$250B market cap** | BI Platform |
| 4 | **[MongoDB Atlas SQL & BI Connector](https://mongodb.com/atlas/business-intelligence)** | Included in Atlas **M10+ clusters ($57/mo)**<br>Dedicated BI Connector: **$1,500/mo** | Atlas M0/M2/M5: **Free forever** (shared, 512MB–2GB)<br>BI Connector: **30-day trial** (on M10+) | **$1.6B revenue** (MongoDB FY2024)<br>**$30B market cap** | SQL-over-NoSQL |
| 5 | **[Fivetran](https://fivetran.com)** | **MAR-based**: ~**$1.50/MAR/mo**<br>Minimums: **~$1,000/mo** (varies by connector) | **Free plan**: **500,000 MAR/mo** (forever)<br>**14-day trial** for paid connectors/features | **~$300M ARR** (2023)<br>**$5.6B valuation** (2022) | ELT / Data Integration |
| 6 | **[Sigma Computing](https://sigmacomputing.com)** | **Custom**: starts **~$2,000–3,000/mo** (per workspace) | **14-day free trial** (full features, unlimited users during trial) | **~$100M+ ARR** (2023)<br>**$1.5B valuation** (2023) | BI Platform |
| 7 | **[Airbyte Cloud](https://airbyte.com/cloud)** | **$1.50/GB** data synced<br>Dedicated: **$2,500/mo** | **14-day free trial** (full features)<br>Airbyte **Open Source: Free forever** (self-hosted) | **~$40M ARR** (2023)<br>**$1.5B valuation** (2022) | ELT / Data Integration |
| 8 | **[CData Software](https://cdata.com)** | Drivers: **$399–999/yr** per driver<br>Connect Cloud: **$300+/mo** | **30-day free trial** (all drivers, full features) | **~$100M+ revenue** (est. private) | Drivers / Connectivity |
| 9 | **[Progress DataDirect](https://progress.com/datadirect)** | **Custom enterprise**: **$10,000–50,000+/yr** | **30-day free trial** (evaluation only) | **$700M revenue** (Progress FY2024)<br>**$2.5B market cap** | Drivers / Connectivity |
| 10 | **[Simba Drivers](https://insightsoftware.com/products/simba-drivers/)** (insightsoftware) | **Custom OEM/Enterprise** pricing (not public) | **30-day evaluation trial** | **~$1B+ revenue** (insightsoftware, private) | Drivers / Connectivity |

> **Legend**: MAR = Monthly Active Rows • M0/M2/M5 = Atlas free shared tiers • All prices USD, billed annually unless noted • "Custom" = contact sales for quote • Free tier = forever free plan (not trial)

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub_Stars descending • Badges link to stargazers page*

| # | Project | GitHub_Stars | Description |
|---|---------|-------|-------------|
| 1 | **[Apache Superset](https://github.com/apache/superset)** [![Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers) | 75,849 ⭐ | Enterprise-ready open-source BI platform powered by SQLAlchemy, supporting 50+ database drivers and dialects out of the box for self-service SQL visualization. |
| 2 | **[DBeaver Community](https://github.com/dbeaver/dbeaver)** [![Stars](https://img.shields.io/github/stars/dbeaver/dbeaver?style=social&color=white)](https://github.com/dbeaver/dbeaver/stargazers) | 52,651 ⭐ | Universal open-source SQL client and database management tool supporting 100+ relational, NoSQL, and analytical databases via JDBC drivers. |
| 3 | **[Metabase](https://github.com/metabase/metabase)** [![Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers) | 50,862 ⭐ | Popular open-source BI tool featuring native database drivers for PostgreSQL, MySQL, MongoDB, ClickHouse, Druid, BigQuery, Snowflake, and Spark SQL. |
| 4 | **[DuckDB](https://github.com/duckdb/duckdb)** [![Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers) | 43,891 ⭐ | Ultra-fast in-process analytical SQL database featuring native extensions (`postgres_scanner`, `mysql_scanner`, `sqlite_scanner`, `httpfs`, `iceberg`) to query external databases directly. |
| 5 | **[Hasura GraphQL Engine](https://github.com/hasura/graphql-engine)** [![Stars](https://img.shields.io/github/stars/hasura/graphql-engine?style=social&color=white)](https://github.com/hasura/graphql-engine/stargazers) | 32,123 ⭐ | Open-source data federation engine connecting PostgreSQL, MySQL, SQL Server, BigQuery, and MongoDB into a unified API layer for analytics and apps. |
| 6 | **[Redash](https://github.com/getredash/redash)** [![Stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers) | 28,918 ⭐ | Developer-friendly open-source SQL query and dashboarding tool offering 40+ native data source runners spanning SQL, NoSQL, REST APIs, and search engines. |
| 7 | **[Airbyte](https://github.com/airbytehq/airbyte)** [![Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers) | 22,496 ⭐ | Leading open-source data integration platform with 500+ connectors and a Python/YAML CDK for syncing databases and SaaS tools into BI warehouses. |
| 8 | **[Cube](https://github.com/cube-js/cube)** [![Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers) | 21,361 ⭐ | Open-source universal semantic layer exposing PostgreSQL-compatible SQL, REST, and GraphQL APIs so Tableau, Power BI, and Superset connect to one governed metrics layer. |
| 9 | **[Apache Arrow](https://github.com/apache/arrow)** [![Stars](https://img.shields.io/github/stars/apache/arrow?style=social&color=white)](https://github.com/apache/arrow/stargazers) | 17,494 ⭐ | Next-generation open-source database connectivity standard and columnar transport protocol (Flight SQL / ADBC) replacing legacy row-based ODBC/JDBC bottlenecks for modern BI tools. |
| 10 | **[PrestoDB](https://github.com/prestodb/presto)** [![Stars](https://img.shields.io/github/stars/prestodb/presto?style=social&color=white)](https://github.com/prestodb/presto/stargazers) | 16,784 ⭐ | Open-source distributed SQL query engine originally developed at Meta for running interactive BI queries across federated relational, NoSQL, and data lake connectors. |
| 11 | **[Apache Doris](https://github.com/apache/doris)** [![Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers) | 16,294 ⭐ | High-performance real-time analytical database featuring Multi-Catalog federation to directly query Hive, Iceberg, MySQL, PostgreSQL, and Elasticsearch from BI tools. |
| 12 | **[Trino](https://github.com/trinodb/trino)** [![Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers) | 13,579 ⭐ | Fast distributed SQL query engine providing dozens of built-in connectors to query MongoDB, PostgreSQL, MySQL, Cassandra, Elasticsearch, Iceberg, and Kafka via standard SQL. |
| 13 | **[StarRocks](https://github.com/StarRocks/starrocks)** [![Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers) | 12,335 ⭐ | Sub-second MPP analytical SQL database with external catalog connectors for querying data lakes without ingestion. |
| 14 | **[FerretDB](https://github.com/ferretdb/ferretdb)** [![Stars](https://img.shields.io/github/stars/ferretdb/ferretdb?style=social&color=white)](https://github.com/ferretdb/ferretdb/stargazers) | 11,120 ⭐ | Open-source MongoDB-compatible document database proxy built on PostgreSQL, enabling teams to query document workloads seamlessly from standard SQL BI tools. |
| 15 | **[Steampipe](https://github.com/turbot/steampipe)** [![Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers) | 8,032 ⭐ | Open-source zero-ETL query engine built on PostgreSQL FDWs allowing BI tools to query 140+ cloud and SaaS APIs (AWS, GitHub, Salesforce, Stripe) using live SQL. |
| 16 | **[CloudQuery](https://github.com/cloudquery/cloudquery)** [![Stars](https://img.shields.io/github/stars/cloudquery/cloudquery?style=social&color=white)](https://github.com/cloudquery/cloudquery/stargazers) | 6,581 ⭐ | High-performance open-source ELT framework written in Go that syncs cloud infrastructure and SaaS APIs into normalized SQL tables for direct BI querying. |
| 17 | **[dlt (data load tool)](https://github.com/dlt-hub/dlt)** [![Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers) | 6,193 ⭐ | Lightweight open-source Python library for building declarative data connectors with automatic schema inference and loading into DuckDB, Postgres, Snowflake, and BigQuery. |
| 18 | **[Apache Calcite](https://github.com/apache/calcite)** [![Stars](https://img.shields.io/github/stars/apache/calcite?style=social&color=white)](https://github.com/apache/calcite/stargazers) | 5,221 ⭐ | Foundational open-source dynamic data management framework powering SQL parsing, query optimization, and custom JDBC/BI adapters across dozens of engines. |
| 19 | **[Meltano](https://github.com/meltano/meltano)** [![Stars](https://img.shields.io/github/stars/meltano/meltano?style=social&color=white)](https://github.com/meltano/meltano/stargazers) | 2,693 ⭐ | Open-source DataOps CLI built around the Singer specification offering hundreds of open-source taps (extractors) and targets (loaders) for BI pipelines. |
| 20 | **[Apache Drill](https://github.com/apache/drill)** [![Stars](https://img.shields.io/github/stars/apache/drill?style=social&color=white)](https://github.com/apache/drill/stargazers) | 2,024 ⭐ | Schema-free open-source SQL query engine supporting ANSI SQL and ODBC/JDBC BI connectivity directly over MongoDB, JSON, Parquet, HBase, and cloud storage. |
| 21 | **[Teiid](https://github.com/teiid/teiid)** [![Stars](https://img.shields.io/github/stars/teiid/teiid?style=social&color=white)](https://github.com/teiid/teiid/stargazers) | 321 ⭐ | Open-source data virtualization system enabling unified JDBC/ODBC/OData access across heterogeneous relational and NoSQL sources. |

---

## ➕ Additional Strong Open-Source Options

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[MindsDB](https://github.com/mindsdb/mindsdb)** [![Stars](https://img.shields.io/github/stars/mindsdb/mindsdb?style=social&color=white)](https://github.com/mindsdb/mindsdb/stargazers) | ~24,000 ⭐ | Open-source AI and federated SQL layer exposing 200+ databases and SaaS applications as virtual MySQL/PostgreSQL tables. |
| **[Nango](https://github.com/nango/nango)** [![Stars](https://img.shields.io/github/stars/nango/nango?style=social&color=white)](https://github.com/nango/nango/stargazers) | ~3,000 ⭐ | Open-source OAuth and API sync infrastructure simplifying custom SaaS-to-SQL connector development. |
| **[pgx / Psycopg / SQLAlchemy](https://github.com/sqlalchemy/sqlalchemy)** [![Stars](https://img.shields.io/github/stars/sqlalchemy/sqlalchemy?style=social&color=white)](https://github.com/sqlalchemy/sqlalchemy/stargazers) | 8,500+ ⭐ | Foundational Python SQL toolkit and dialect ecosystem powering open-source BI connectivity. |
| **[PostgreSQL FDW Ecosystem](https://github.com/postgres/postgres)** | Built-in | Built-in SQL/MED federation layer in PostgreSQL (`postgres_fdw`, `mongo_fdw`, `mysql_fdw`, `multicorn`) exposing external databases as native SQL tables for any BI tool. |

---

## 🛠️ Frameworks for Building Custom Systems

Combine these building blocks for a complete open-source SQL & BI Database Connector stack:

| Layer | Recommended Projects |
|-------|---------------------|
| **Federated SQL Query & NoSQL-to-SQL Translation** | **Trino** • **DuckDB** (with scanner extensions) |
| **High-Speed Columnar Driver Transport** | **Apache Arrow ADBC / Flight SQL** |
| **Universal Semantic Layer (PostgreSQL-wire)** | **Cube** (for Tableau/Power BI/Superset) |
| **ELT Connector Ingestion** | **Airbyte** • **dlt** • **Meltano** • **CloudQuery** |
| **Zero-ETL Live Query** | **Steampipe** • **PostgreSQL FDWs** |
| **Document-to-SQL Bridge** | **FerretDB** • **MindsDB** |
| **Real-Time Analytics Engine** | **Apache Doris** • **StarRocks** • **Apache Druid** |

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. **Add/edit entries** in `README.md` (follow existing table format).
3. **Include**: name, link, 1–2 sentence description, pricing, free tier, company size (for SaaS), or Stars_Count (for OSS).
4. **Submit PR** with a short explanation.

---

## 💖 Support This Project

If you find this curated list helpful, please consider supporting it:

- ⭐ **Star** this repository to show your appreciation
- 🍴 **Fork** it to create your own customized version
- 📢 **Share** it with colleagues and on social media
- 🐛 **Report issues** or suggest improvements via GitHub Issues
- 💡 **Contribute** by adding new tools or updating existing entries

If you'd like to directly support the maintainer's work, you can buy me a coffee via GitHub Sponsors:

<p align="center">
  <a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Sponsor-ishandutta2007-%23EA4AAA?style=for-the-badge&logo=github-sponsors&logoColor=white" alt="Sponsor ishandutta2007" /></a>
</p>

Your support helps keep this list updated and maintained. Thank you! 🙏

---

## ⚠️ Disclaimer

This list is curated for informational purposes. Pricing, free tiers, and company metrics change frequently—always verify with vendor websites before making decisions. Open-source Stars_Counts are snapshots from December 2026. Inclusion does not imply endorsement.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-SQL-BI-Database-Connector&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-SQL-BI-Database-Connector&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-SQL-BI-Database-Connector&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-SQL-BI-Database-Connector&type=date&legend=top-left)

---

<p align="center">
  <sub>Last updated: December 2026 • Maintained by <a href="https://github.com/ishandutta2007">ishandutta2007</a> • ⭐ Star this repo if you find it useful!</sub>
</p>
