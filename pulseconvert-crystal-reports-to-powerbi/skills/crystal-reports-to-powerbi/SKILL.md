---
name: crystal-reports-to-powerbi
description: Inspect, size, and translate SAP Crystal Reports (.rpt) layouts, subreports, Crystal/Basic syntax formulas, running totals, and stored procedure parameters to Microsoft Power BI Paginated (RDL).
---

# Crystal Reports to Power BI Migration Assistant

Use the bundled `crystal-reports-to-powerbi` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for this migration path.

## Available MCP Tools

1. `get_crystal_transpilation_specs`
   - Use for questions about automated conversion rules for `.rpt` files, formulas, subreports, data sources, and formatting.
   - Optional `focus_area`: `'formulas'`, `'subreports'`, `'datasources'`, `'formatting'`, or `'all'`.

2. `size_rpt_workload`
   - Use when the user provides `.rpt` report/subreport counts or asks for complexity, automation rate, or sprint schedules.
   - Required arg: `report_count` (integer). Optional: `subreport_count`, `has_stored_procedures`, `has_crystal_syntax_formulas`, `has_running_totals`.

3. `map_crystal_formula_to_rdl`
   - Use for concrete Crystal-to-RDL expression and feature mappings.
   - Required `crystal_feature`: `'CRYSTAL_SYNTAX_FORMULA'`, `'RUNNING_TOTAL_FIELD'`, `'SUBREPORT_LINKING'`, `'CONDITIONAL_SUPPRESSION'`, or `'STORED_PROCEDURE_PARAMS'`.

4. `schedule_rpt_modernization_audit`
   - Only call when the user explicitly requests scheduling an `.rpt` modernization audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
