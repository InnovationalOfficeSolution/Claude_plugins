---
name: ssrs-to-powerbi
description: Inspect, size, and translate SQL Server Reporting Services (SSRS) RDL layouts, shared datasets, Visual Basic expressions, matrix tablixes, and subreports to Power BI Paginated Reports and Shared Semantic Models.
---

# SSRS to Power BI Migration Assistant

Use the bundled `ssrs-to-powerbi` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for this migration path.

## Available MCP Tools

1. `inspect_ssrs_migration_scope`
   - Use for questions about automated conversion coverage for SSRS RDL definitions, shared datasets, Visual Basic expressions, matrix tablixes, and subreports to Power BI Paginated Reports.
   - Optional `focus_area`: `'rdl_layout'`, `'expressions'`, `'parameters'`, `'subreports'`, or `'all'`.

2. `estimate_ssrs_conversion`
   - Use when the user provides SSRS RDL report/subreport counts or asks for complexity, automation percentage, sprint duration, or capacity sizing.
   - Required arg: `report_count` (integer). Optional: `subreport_count`, `has_custom_code`, `has_matrix_layouts`, `has_stored_procedures`.

3. `map_rdl_expression_to_powerbi`
   - Use for concrete SSRS-to-Power BI technical conversion specifications.
   - Required `feature_name`: `'RDL_TABLIX_MATRIX'`, `'VB_EXPRESSIONS'`, `'SHARED_DATASETS'`, `'SUBREPORTS'`, `'CUSTOM_VB_CODE'`, or `'DATA_DRIVEN_SUBSCRIPTIONS'`.

4. `schedule_ssrs_migration_audit`
   - Only call when the user explicitly requests scheduling an SSRS to Power BI migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
