# PulseConvert for Greenplum Warehouse to Databricks Migration

**PulseConvert for Greenplum Warehouse to Databricks Migration** (by Office Solution AI Labs) is an enterprise data warehouse modernization plugin for Claude. It connects to the `greenplum-to-databricks` MCP server to help data engineers and architects assess Greenplum estates, estimate migration effort, and generate Databricks conversion blueprints.

## Key Capabilities

- **Scope Analysis (`inspect_greenplum_databricks_scope`)**: Evaluate automated migration coverage for distribution and storage, PL/pgSQL and SQL dialect, external tables and loading, batch and orchestration, security and resource management, and MADlib analytics.
- **Complexity & Sprint Estimation (`estimate_greenplum_databricks_conversion`)**: Calculate workload complexity scores, sprint durations, automation hours saved, and Databricks SQL Warehouse sizing.
- **Greenplum to Databricks Mapping (`translate_greenplum_to_databricks`)**: Retrieve concrete mappings for:
  - `DISTRIBUTED BY` to Delta Lake liquid clustering
  - Append-optimized columnar partitioned tables to Delta tables
  - PL/pgSQL functions to Delta `MERGE` logic
  - gpfdist / PXF external tables to Auto Loader
  - Greenplum (PostgreSQL-dialect) SQL to Spark SQL
  - gpload and cron jobs to Databricks Workflows
  - Roles and grants to Unity Catalog
  - MADlib models to Spark ML and MLflow
  - `VACUUM` / `ANALYZE` to Predictive Optimization
- **Discovery Audit Scheduling (`schedule_greenplum_databricks_audit`)**: Book an enterprise discovery audit and feasibility review.

## Installation

```
/plugin install pulseconvert-greenplum-to-databricks --marketplace InnovationalOfficeSolution/Claude_plugins
```
