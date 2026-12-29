---
name: greenplum-to-databricks
description: Assess, estimate, and translate Greenplum Database warehouses — DISTRIBUTED BY and append-optimized columnar partitioned tables, PL/pgSQL / PL/Python functions, gpfdist / PXF external tables, gpload jobs, PostgreSQL-dialect SQL, roles and resource groups, MADlib analytics, and VACUUM / ANALYZE — to Databricks Delta Lake, Spark SQL, Auto Loader, Databricks Workflows, Unity Catalog, Spark ML / MLflow, and Predictive Optimization.
---

# Greenplum Warehouse to Databricks Migration Assistant

Use the bundled `greenplum-to-databricks` MCP server tools whenever the user asks about scoping, estimating, or planning a move from Greenplum to Databricks.

## Available MCP Tools

1. `inspect_greenplum_databricks_scope`
   - Use for questions about migration coverage for distribution and storage, PL/pgSQL and SQL dialect, external tables and loading, batch orchestration, security and resource management, and MADlib analytics.
   - Optional: `focus_area` (`'distribution_and_storage'`, `'plpgsql_and_sql_dialect'`, `'external_tables_and_loading'`, `'batch_and_orchestration'`, `'security_and_resource_management'`, `'analytics_and_madlib'`, or `'all'`).

2. `estimate_greenplum_databricks_conversion`
   - Use when the user provides Greenplum object counts or data volume, or asks for complexity scores, sprint durations, automation hours saved, or Databricks SQL Warehouse sizing.
   - Required `table_count` (integer).
   - Optional: `function_count`, `external_table_count`, `storage_tb`, `uses_madlib`, `uses_pl_python_or_r`.

3. `translate_greenplum_to_databricks`
   - Use for concrete Greenplum-to-Databricks DDL and code conversions.
   - Required `feature_name` (string): `'DISTRIBUTED_BY_TO_LIQUID_CLUSTERING'`, `'AO_COLUMNAR_PARTITIONS_TO_DELTA'`, `'PLPGSQL_FUNCTIONS_TO_DELTA_MERGE'`, `'GPFDIST_PXF_TO_AUTO_LOADER'`, `'GREENPLUM_SQL_TO_SPARK_SQL'`, `'GPLOAD_CRON_TO_WORKFLOWS'`, `'ROLES_GRANTS_TO_UNITY_CATALOG'`, `'MADLIB_TO_SPARK_ML_MLFLOW'`, or `'VACUUM_ANALYZE_TO_PREDICTIVE_OPTIMIZATION'`.

4. `schedule_greenplum_databricks_audit`
   - Books an enterprise discovery audit. Only call when the user explicitly requests it and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
