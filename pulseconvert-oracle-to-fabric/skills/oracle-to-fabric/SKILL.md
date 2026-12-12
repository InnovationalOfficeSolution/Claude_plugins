---
name: oracle-to-fabric
description: Inspect, estimate, and translate Oracle Database schemas, PL/SQL packages, procedures, materialized views, triggers, partitioning, and ODI flows to Microsoft Fabric Lakehouse and Synapse Data Warehouse.
---

# Oracle to Microsoft Fabric Migration Assistant

Use the bundled `oracle-to-fabric` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for this migration path.

## Available MCP Tools

1. `inspect_oracle_migration_scope`
   - Use for questions about automated conversion coverage for Oracle Database schemas, PL/SQL packages, procedures, materialized views, triggers, and partitioning to Microsoft Fabric.
   - Optional `focus_area`: `'plsql_and_procedural_logic'`, `'schema_and_tables'`, `'materialized_views_and_synonyms'`, `'etl_and_data_pipelines'`, or `'all'`.

2. `estimate_oracle_conversion`
   - Use when the user provides Oracle schema/table/procedure counts or asks for complexity, automation percentage, sprint duration, or target architecture.
   - Required args: `schema_count` (integer), `table_count` (integer), `procedure_count` (integer). Optional: `has_exadata`, `has_materialized_views`, `target_engine_preference` (`'Fabric Lakehouse (PySpark & Delta Lake)'`, `'Fabric Synapse Data Warehouse (T-SQL)'`, or `'Auto-recommend'`).

3. `translate_oracle_object_to_fabric`
   - Use for concrete Oracle-to-Fabric technical conversion specifications.
   - Required `feature_name`: `'PLSQL_PACKAGES'`, `'MATERIALIZED_VIEWS'`, `'PARTITIONED_TABLES'`, `'AUTONOMOUS_TRANSACTIONS'`, or `'ODI_DATA_FLOWS'`.

4. `schedule_oracle_migration_audit`
   - Only call when the user explicitly requests scheduling an Oracle to Fabric migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
