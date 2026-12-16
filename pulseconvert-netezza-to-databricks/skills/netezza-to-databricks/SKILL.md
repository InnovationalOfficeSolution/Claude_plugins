---
name: netezza-to-databricks
description: Assess, estimate, and translate IBM Netezza (PureData System for Analytics / Netezza Performance Server) DISTRIBUTE ON/ORGANIZE ON tables, NZPLSQL stored procedures, nzsql scripts, nzload/external tables, and Netezza SQL dialect to Databricks Delta Lake liquid clustering, PySpark notebooks, Spark SQL, COPY INTO, Databricks Workflows (Lakeflow Jobs), and Unity Catalog.
---

# Netezza to Databricks Migration Assistant

Use the bundled `netezza-to-databricks` MCP server tools whenever the user asks about scoping, estimating, or converting IBM Netezza workloads for the **Netezza to Databricks Migration** path.

## Available MCP Tools

1. `inspect_netezza_databricks_scope`
   - Use for questions about automated migration coverage for Netezza tables, NZPLSQL, nzsql scripts, nzload/external tables, and Netezza SQL moving to Delta Lake, Unity Catalog, and Databricks SQL.
   - Optional `focus_area`: `'mpp_distribution_and_clustering'`, `'nzplsql_and_sql_dialect'`, `'nzload_and_ingestion'`, `'nzsql_scripts_and_workflows'`, `'security_and_governance'`, or `'all'`.

2. `estimate_netezza_databricks_conversion`
   - Use when the user provides Netezza object counts or data volume, or asks for complexity scores, sprint durations, automation hours saved, or Databricks SQL Warehouse sizing.
   - Required arg: `table_count` (integer). Optional: `proc_count`, `script_count`, `storage_tb`, `uses_udx`, `uses_external_tables`.

3. `translate_netezza_to_databricks`
   - Use for concrete Netezza-to-Databricks DDL and code conversions.
   - Required `feature_name`: `'DISTRIBUTE_ORGANIZE_ON_TO_LIQUID_CLUSTERING'`, `'NZPLSQL_TO_PYSPARK_NOTEBOOK'`, `'NZLOAD_EXTERNAL_TABLE_TO_COPY_INTO'`, `'NETEZZA_SQL_FUNCTIONS_TO_SPARK_SQL'`, `'NZSQL_SCRIPTS_TO_WORKFLOWS'`, or `'GROOM_TO_PREDICTIVE_OPTIMIZATION'`.

4. `schedule_netezza_databricks_audit`
   - Books the Netezza appliance decommissioning feasibility review for a Netezza-to-Databricks lakehouse migration. Only call when the user explicitly requests scheduling an audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
