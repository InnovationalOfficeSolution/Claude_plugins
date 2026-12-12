---
name: sql-to-fabric
description: Inspect, size, and translate Microsoft SQL Server and Azure SQL T-SQL stored procedures, views, schemas, clustered columnstores, linked servers, and SQL Agent jobs to Microsoft Fabric Synapse Data Warehouse and Lakehouse.
---

# SQL Server to Microsoft Fabric Migration Assistant

Use the bundled `sql-to-fabric` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for this migration path.

## Available MCP Tools

1. `inspect_sql_migration_scope`
   - Use for questions about automated conversion coverage for SQL Server / Azure SQL T-SQL stored procedures, views, schemas, and SQL Agent jobs to Microsoft Fabric.
   - Optional `focus_area`: `'tsql_stored_procedures'`, `'tables_and_indexes'`, `'views_and_computed_columns'`, `'sql_agent_and_scheduling'`, or `'all'`.

2. `estimate_sql_conversion`
   - Use when the user provides SQL Server database size, table counts, or procedure counts, or asks for complexity, automation percentage, sprint duration, or capacity sizing.
   - Required args: `database_size_gb` (integer), `table_count` (integer), `procedure_count` (integer). Optional: `has_linked_servers`, `has_sql_agent_jobs`, `target_engine_preference` (`'Fabric Synapse Data Warehouse'`, `'Fabric Lakehouse'`, or `'Auto-recommend'`).

3. `map_sql_feature_to_fabric`
   - Use for concrete SQL Server-to-Fabric technical conversion specifications.
   - Required `feature_name`: `'STORED_PROCEDURES'`, `'LINKED_SERVERS'`, `'CLUSTERED_COLUMNSTORE'`, `'SQL_AGENT_JOBS'`, or `'TEMPORARY_TABLES'`.

4. `schedule_sql_migration_audit`
   - Only call when the user explicitly requests scheduling a SQL Server to Fabric migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
