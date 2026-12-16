# PulseConvert for Netezza to Databricks Migration

**PulseConvert for Netezza to Databricks Migration** (by Office Solution AI Labs) is an enterprise migration accelerator plugin for Claude. It connects to the `netezza-to-databricks` MCP server to help architects and engineers assess IBM Netezza estates, estimate migration effort, generate Databricks conversion blueprints, and schedule enterprise modernization audits.

## Key Capabilities

- **Automated Scope Analysis (`inspect_netezza_databricks_scope`)**: Evaluate automated migration coverage for Netezza tables, views and materialized views, MPP distribution (`DISTRIBUTE ON`) and zone maps (`ORGANIZE ON`), NZPLSQL stored procedures, `nzsql` / shell batch scripts, `nzload` jobs and external tables, user-defined extensions (UDF/UDA/UDTF) and INZA packages, and security / governance.
- **Complexity & Sprint Estimation (`estimate_netezza_databricks_conversion`)**: Calculate workload complexity scores, sprint durations, automation hours saved, and Databricks SQL Warehouse sizing.
- **IBM Netezza to Databricks Mapping (`translate_netezza_to_databricks`)**: Retrieve technical conversion specifications for:
  - `DISTRIBUTE ON` / `ORGANIZE ON` to Delta Lake liquid clustering
  - NZPLSQL stored procedures to PySpark notebooks
  - `nzload` and external tables to `COPY INTO`
  - Netezza SQL functions to Spark SQL
  - `nzsql` batch scripts and schedules to Databricks Workflows (Lakeflow Jobs)
  - `GROOM` / `GENERATE STATISTICS` to Predictive Optimization
- **Discovery Audit Scheduling (`schedule_netezza_databricks_audit`)**: Book the Netezza appliance decommissioning feasibility review for a Netezza-to-Databricks lakehouse migration.

## Installation

```
/plugin install pulseconvert-netezza-to-databricks --marketplace InnovationalOfficeSolution/Claude_plugins
```
