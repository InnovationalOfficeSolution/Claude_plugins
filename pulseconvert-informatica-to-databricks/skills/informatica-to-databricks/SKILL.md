---
name: informatica-to-databricks
description: Inspect, estimate, and translate Informatica PowerCenter mappings, routers, lookups, update strategies, and workflows to Databricks PySpark, Delta Live Tables (DLT), Delta MERGE, and Databricks Jobs.
---

# Informatica to Databricks Lakehouse Migration Assistant

Use the bundled `informatica-to-databricks` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for this migration path.

## Available MCP Tools

1. `inspect_informatica_databricks_scope`
   - Use for questions about automated conversion coverage for Informatica PowerCenter mappings, Routers, Lookups, and Workflows to Databricks PySpark and Delta Live Tables.
   - Optional `focus_area`: `'mappings_and_transformations'`, `'lookups_and_update_strategies'`, `'workflows_and_sessions'`, `'governance_and_security'`, or `'all'`.

2. `estimate_informatica_databricks_conversion`
   - Use when the user provides Informatica mapping/workflow counts or asks for complexity, automation percentage, sprint duration, or Lakehouse target architecture.
   - Required args: `mapping_count` (integer), `workflow_count` (integer). Optional: `has_dynamic_lookups`, `use_delta_live_tables`, `target_engine_preference` (`'Delta Live Tables (DLT)'`, `'Databricks Multi-task Workflows'`, or `'Auto-recommend'`).

3. `translate_informatica_to_pyspark_delta`
   - Use for concrete Informatica-to-Databricks PySpark and Delta conversion specifications.
   - Required `feature_name`: `'EXPRESSION_TO_PYSPARK'`, `'LOOKUP_BROADCAST_JOIN'`, `'UPDATE_STRATEGY_DELTA_MERGE'`, `'DLT_PIPELINES'`, or `'WORKFLOW_TO_DATABRICKS_JOBS'`.

4. `schedule_informatica_databricks_audit`
   - Only call when the user explicitly requests scheduling an Informatica to Databricks migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
