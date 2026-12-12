---
name: informatica-to-fabric
description: Inspect, estimate, and translate Informatica PowerCenter mappings, workflows, worklets, lookups, routers, and update strategies to Microsoft Fabric PySpark, Data Factory, Dataflows Gen2, and Delta MERGE.
---

# Informatica to Microsoft Fabric Migration Assistant

Use the bundled `informatica-to-fabric` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for this migration path.

## Available MCP Tools

1. `inspect_informatica_migration_scope`
   - Use for questions about automated conversion coverage for Informatica PowerCenter mappings, workflows, worklets, lookups, and routers to Microsoft Fabric.
   - Optional `focus_area`: `'mappings_and_transformations'`, `'lookups_and_update_strategies'`, `'workflows_and_sessions'`, `'parameters_and_configs'`, or `'all'`.

2. `estimate_informatica_conversion`
   - Use when the user provides Informatica mapping/workflow counts or asks for complexity, automation percentage, sprint duration, or Lakehouse target architecture.
   - Required args: `mapping_count` (integer), `workflow_count` (integer). Optional: `has_unconnected_lookups`, `has_custom_sql`, `target_engine_preference` (`'Fabric Lakehouse (PySpark & Data Factory)'`, `'Fabric Dataflows Gen2'`, or `'Auto-recommend'`).

3. `translate_informatica_transformation_to_fabric`
   - Use for concrete Informatica-to-Fabric technical conversion specifications.
   - Required `feature_name`: `'EXPRESSION_TRANSFORMATION'`, `'ROUTER_TRANSFORMATION'`, `'CONNECTED_LOOKUP'`, `'UPDATE_STRATEGY'`, or `'WORKFLOWS_AND_SESSIONS'`.

4. `schedule_informatica_migration_audit`
   - Only call when the user explicitly requests scheduling an Informatica to Fabric migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
