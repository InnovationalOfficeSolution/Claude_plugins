# PulseConvert for Redshift to Databricks Migration Toolkit

**PulseConvert for Redshift to Databricks Migration Toolkit** (by Office Solution AI Labs) is an enterprise cloud data warehouse modernization plugin for Claude. It connects to the `redshift-to-databricks` MCP server to help data engineers and architects assess Amazon Redshift workloads, estimate migration effort, generate Databricks conversion blueprints, and schedule enterprise modernization audits.

## Key Capabilities

- **Automated Redshift Scoping**: Evaluate automated modernization coverage for Redshift SQL, views and materialized views, PL/pgSQL stored procedures and UDFs, `DISTKEY`/`SORTKEY` table designs, `COPY`/`UNLOAD` load patterns, Redshift Spectrum external tables, WLM queues, and AWS Glue / Step Functions orchestration.
- **Complexity & Sprint Estimation**: Generate sprint plans, complexity ratings, automation percentages, and Databricks target recommendations (`Databricks SQL Warehouses`, `PySpark`, `Lakeflow Jobs`, `Lakeflow Declarative Pipelines`, `Unity Catalog`).
- **Redshift to Databricks Mapping**: Retrieve technical conversion blueprints for:
  - Redshift SQL dialect functions and data types to Databricks SQL
  - PL/pgSQL stored procedures to Databricks SQL scripting and PySpark
  - `DISTKEY`/`SORTKEY` designs to Delta Lake liquid clustering
  - `COPY`/`UNLOAD` from Amazon S3 to Auto Loader and `COPY INTO`
  - Redshift Spectrum and data sharing to Unity Catalog external locations and Delta Sharing
  - AWS Glue jobs and Step Functions to Lakeflow Jobs
- **Discovery Audit Scheduling**: Book a formal enterprise Redshift-to-Databricks assessment and technical feasibility study.

## Installation

```
/plugin install pulseconvert-redshift-to-databricks --marketplace InnovationalOfficeSolution/Claude_plugins
```
