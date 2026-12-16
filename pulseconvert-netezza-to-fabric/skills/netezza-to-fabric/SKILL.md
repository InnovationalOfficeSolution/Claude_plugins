---
name: netezza-to-fabric
description: Assess, estimate, and translate IBM Netezza (PureData System for Analytics / Netezza Performance Server) DISTRIBUTE ON/ORGANIZE ON tables, NZPLSQL stored procedures, nzsql scripts, nzload/external tables, and Netezza SQL dialect to Microsoft Fabric Warehouse T-SQL, COPY INTO, OneLake, and Fabric Data Factory pipelines.
---

# Netezza Warehouse to Fabric Migration Accelerator Assistant

Use the bundled `netezza-to-fabric` MCP server tools whenever the user asks about scoping, estimating, or converting IBM Netezza workloads for the **Netezza Warehouse to Fabric Migration Accelerator** path.

## Available MCP Tools

1. `inspect_netezza_fabric_scope`
   - Use for questions about automated migration coverage for Netezza tables, NZPLSQL, nzsql scripts, nzload/external tables, and Netezza SQL moving to Fabric Warehouse and OneLake.
   - Optional `focus_area`: `'mpp_distribution_and_zone_maps'`, `'nzplsql_and_sql_dialect'`, `'nzload_and_external_tables'`, `'nzsql_scripts_and_scheduling'`, `'security_and_workload_management'`, or `'all'`.

2. `estimate_netezza_fabric_conversion`
   - Use when the user provides Netezza object counts or data volume, or asks for complexity scores, sprint durations, automation hours saved, or Fabric capacity sizing.
   - Required arg: `table_count` (integer). Optional: `proc_count`, `script_count`, `storage_tb`, `uses_udx`, `uses_external_tables`.

3. `translate_netezza_pattern_to_fabric`
   - Use for concrete Netezza-to-Fabric DDL and code conversions.
   - Required `feature_name`: `'DISTRIBUTE_ORGANIZE_ON_CLEANUP'`, `'NZPLSQL_TO_TSQL_PROCS'`, `'NZLOAD_EXTERNAL_TABLE_TO_COPY_INTO'`, `'NETEZZA_SQL_FUNCTIONS_TO_TSQL'`, `'NZSQL_SCRIPTS_TO_FABRIC_PIPELINES'`, or `'GROOM_STATISTICS_RETIREMENT'`.

4. `schedule_netezza_fabric_audit`
   - Books the Netezza appliance decommissioning feasibility review for a Netezza-to-Fabric migration. Only call when the user explicitly requests scheduling an audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
