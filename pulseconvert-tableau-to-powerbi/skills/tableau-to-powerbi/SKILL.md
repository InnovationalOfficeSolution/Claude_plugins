---
name: tableau-to-powerbi
description: Assess, estimate, and translate Tableau .twb/.twbx workbooks, Hyper extracts, LOD expressions (FIXED, INCLUDE, EXCLUDE), Table Calculations, Tableau Prep flows, and RLS to Microsoft Power BI DAX and Fabric Direct Lake.
---

# Tableau to Power BI Migration Assistant

Use the bundled `tableau-to-powerbi` MCP server tools whenever the user asks about scoping, estimating, or converting Tableau workbooks, Hyper extracts, LOD expressions, Table Calculations, Tableau Prep flows, or user filters/RLS to Microsoft Power BI.

## Available MCP Tools

1. `inspect_tableau_migration_scope`
   - Use for questions about automated conversion coverage for Tableau `.twb`/`.twbx` workbooks, Hyper extracts, calculated fields, LOD expressions, Table Calculations, and dashboard visuals.
   - Optional `focus_area`: `'calculations'`, `'visuals'`, `'data_layer'`, `'security'`, or `'all'`.

2. `estimate_tableau_conversion`
   - Use when the user provides Tableau workbook/dashboard counts or asks for complexity scores, sprint timelines, automation savings, or Power BI Import vs. Fabric Direct Lake recommendations.
   - Required arg: `workbook_count` (integer). Optional: `total_dashboards`, `data_source_type`, `has_lod_calculations`, `has_table_calculations`, `has_row_level_security`, `target_model_mode`.

3. `translate_lod_to_dax`
   - Use for concrete Tableau-to-DAX and Power BI conversion specifications.
   - Required `feature_name`: `'LOD_FIXED'`, `'LOD_INCLUDE'`, `'LOD_EXCLUDE'`, `'TABLE_CALC_RUNNING_TOTAL'`, `'TABLEAU_PREP'`, or `'USER_FILTERS_RLS'`.

4. `schedule_tableau_migration_audit`
   - Only call when the user explicitly requests scheduling a Tableau to Power BI migration audit and provides `contact_name`, `work_email`, and `company_name`.
