---
name: sap-abap-to-spark
description: Inspect, estimate, and transpile custom SAP ABAP reports (Z/Y), Function Modules (RFC/BAPI), ABAP Managed Database Procedures (AMDP), internal table loops, and Open SQL with FOR ALL ENTRIES to PySpark DataFrames and Spark SQL.
---

# SAP ABAP to Spark Accelerator Assistant

Use the bundled `sap-abap-to-spark` MCP server tools whenever the user asks about scoping, estimating, or transpiling custom SAP ABAP code to PySpark and Apache Spark.

## Available MCP Tools

1. `inspect_sap_abap_spark_scope`
   - Use for questions about automated code transpilation coverage for custom SAP ABAP Reports, Function Modules, AMDP procedures, internal table loops, and Open SQL with `FOR ALL ENTRIES` to PySpark and Spark SQL.
   - Optional `focus_area`: `'abap_internal_tables_and_loops'`, `'open_sql_and_amdp'`, `'abap_aggregations_and_collect'`, `'bapis_and_rfc_extraction'`, or `'all'`.

2. `estimate_sap_abap_conversion`
   - Use when the user provides custom ABAP program counts or LOC estimates, or asks for complexity, automation percentage, sprint duration, or cluster sizing.
   - Required args: `program_count` (integer), `total_loc` (integer). Optional: `function_module_count` (integer), `uses_amdp` (boolean).

3. `translate_abap_logic_to_spark`
   - Use for concrete ABAP-to-PySpark transpilation specifications and code patterns.
   - Required `feature_name`: `'LOOP_AT_WHERE_INTERNAL_TABLE'`, `'FOR_ALL_ENTRIES_JOIN'`, `'COLLECT_AGGREGATION'`, `'READ_TABLE_BINARY_SEARCH'`, or `'AMDP_PROCEDURE_TO_PYSPARK'`.

4. `schedule_sap_abap_audit`
   - Only call when the user explicitly requests scheduling an SAP ABAP to Spark migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
