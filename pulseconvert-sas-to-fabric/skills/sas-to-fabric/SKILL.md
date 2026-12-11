---
name: sas-to-fabric
description: Inspect, estimate, and translate SAS Base programs (.sas), SAS macros, PROC SQL queries, and SAS7BDAT datasets to Microsoft Fabric PySpark, Spark SQL, and Data Factory.
---

# SAS to Microsoft Fabric Migration Assistant

Use the bundled `sas-to-fabric` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for this migration path.

## Available MCP Tools

1. `inspect_sas_migration_scope`
   - Use for questions about automated conversion coverage for SAS Base programs (`.sas`), SAS macros, `PROC SQL` queries, and `SAS7BDAT` datasets to Microsoft Fabric PySpark and Spark SQL.
   - Optional `focus_area`: `'data_step'`, `'macros'`, `'proc_sql'`, `'architecture'`, or `'all'`.

2. `estimate_sas_conversion`
   - Use when the user provides SAS program/macro/dataset counts or asks for complexity scores, automation percentage, sprint timelines, or Lakehouse architecture recommendations.
   - Required arg: `program_count` (integer). Optional: `macro_count`, `dataset_count`, `has_proc_sql`, `has_complex_macros`, `target_engine_preference` (`'Fabric PySpark Notebooks'`, `'Fabric Spark SQL'`, `'Fabric Data Factory'`, or `'Auto-recommend'`).

3. `translate_sas_step_to_pyspark`
   - Use for concrete SAS-to-Fabric technical translation specifications and code blueprints.
   - Required `feature_name`: `'DATA_STEP_RETAIN'`, `'PROC_SQL'`, `'PROC_TRANSPOSE'`, `'SAS_MACRO_PIPELINES'`, `'PROC_FORMAT'`, or `'SAS7BDAT_TO_DELTA'`.

4. `schedule_sas_migration_audit`
   - Only call when the user explicitly requests scheduling a SAS to Fabric migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
