---
name: ab-initio-to-databricks
description: Assess, estimate, and translate Ab Initio .mp graphs, Conduct>It Plans, DML schemas, EME metadata, Rollup, Scan, and Reformat transforms to Databricks PySpark, Delta Live Tables (DLT), Databricks Workflows (DABs), and Unity Catalog.
---

# Ab Initio to Databricks Migration Assistant

Use the bundled `ab-initio-to-databricks` MCP server tools whenever the user asks about scoping, estimating, or converting Ab Initio `.mp` graphs, Conduct>It Plans, DML record formats, or EME metadata to the Databricks Data Intelligence Platform.

## Available MCP Tools

1. `analyze_ab_initio_databricks_support`
   - Use for questions about automated conversion support across Ab Initio `.mp` graphs (Rollup, Scan, Reformat, Join, Sort, Partition), DML schemas, Conduct>It Plans, and EME metadata.
   - Optional `focus_area`: `'graphs'`, `'dml_schemas'`, `'conduct_it'`, or `'all'`.

2. `estimate_ab_initio_databricks_migration`
   - Use when the user provides `.mp` graph or Conduct>It Plan counts or asks for complexity scores, sprint timelines, automation savings, or Databricks PySpark/DLT architecture recommendations.
   - Required arg: `graph_count` (integer). Optional: `plan_count` (integer).

3. `map_ab_initio_to_databricks`
   - Use for concrete Databricks PySpark, Delta Live Tables (DLT), and Unity Catalog conversion specifications.
   - Required `feature_name`: `'ROLLUP_TO_PYSPARK'`, `'REFORMAT_TO_DLT'`, or `'DML_TO_UNITY_CATALOG'`.

4. `request_ab_initio_databricks_audit`
   - Only call when the user explicitly requests scheduling an Ab Initio to Databricks migration audit and provides `contact_name`, `work_email`, and `company_name`.
