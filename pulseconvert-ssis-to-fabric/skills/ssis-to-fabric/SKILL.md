---
name: ssis-to-fabric
description: Inspect, estimate, and translate SSIS packages (.dtsx), Control Flow tasks, Data Flow transformations, and Script Tasks to Microsoft Fabric Data Factory Pipelines, Dataflows Gen2, and Lakehouse Notebooks.
---

# SSIS to Microsoft Fabric Migration Assistant

Use the bundled `ssis-to-fabric` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for this migration path.

## Available MCP Tools

1. `inspect_ssis_migration_scope`
   - Use for questions about automated modernization coverage for SSIS packages (`.dtsx`), Control Flow tasks, Data Flow transformations, and Script Tasks to Fabric Data Factory and Lakehouse.
   - Optional `focus_area`: `'control_flow'`, `'data_flow'`, `'scripting'`, `'storage'`, or `'all'`.

2. `estimate_ssis_conversion`
   - Use when the user provides SSIS package counts or asks for complexity, automation percentage, sprint duration, or target engine recommendations.
   - Required arg: `package_count` (integer). Optional: `has_script_components`, `has_cdc_or_incremental`, `has_custom_assemblies`, `target_engine_preference` (`'Fabric Data Factory Pipelines'`, `'Fabric Dataflows Gen2'`, `'Fabric Lakehouse Notebooks'`, or `'Auto-recommend'`).

3. `map_ssis_component_to_fabric`
   - Use for concrete SSIS-to-Fabric technical mapping rules and pipeline patterns.
   - Required `feature_name`: `'LOOKUP_TRANSFORMATION'`, `'DERIVED_COLUMN'`, `'CONDITIONAL_SPLIT'`, `'SCRIPT_TASK'`, `'FOREACH_LOOP'`, or `'MERGE_UPSERT_CDC'`.

4. `schedule_ssis_migration_audit`
   - Only call when the user explicitly requests scheduling an SSIS to Fabric migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
