---
name: qlikview-to-powerbi
description: Inspect, estimate, and translate QlikView (.qvw) and Qlik Sense (.qvf) applications, Set Analysis expressions, AGGR() functions, QVD load scripts, ApplyMap, and Section Access to Power BI DAX, Power Query M, and RLS.
---

# QlikView to Power BI Migration Assistant

Use the bundled `qlikview-to-powerbi` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for this migration path.

## Available MCP Tools

1. `inspect_qlikview_migration_scope`
   - Use for questions about automated conversion coverage for QVW/QVF apps, Set Analysis, QVD load scripts, data models, and Section Access.
   - Optional `focus_area`: `'set_analysis'`, `'scripting'`, `'security'`, `'datamodel'`, or `'all'`.

2. `estimate_qlikview_conversion`
   - Use when the user provides QVW/QVD counts or asks for complexity, sprint timelines, or Star Schema modeling recommendations.
   - Required arg: `qvw_count` (integer). Optional: `qvd_count`, `has_complex_set_analysis`, `has_section_access`, `has_aggr`.

3. `translate_set_analysis_to_dax`
   - Use for concrete Qlik-to-Power BI DAX and Power Query M conversion rules.
   - Required `feature_name`: `'SET_ANALYSIS'`, `'AGGR_FUNCTION'`, `'APPLY_MAP'`, `'SECTION_ACCESS'`, `'QVD_LAKEHOUSE_EXTRACTION'`, or `'SYNTHETIC_KEYS'`.

4. `schedule_qlikview_migration_audit`
   - Only call when the user explicitly requests scheduling a QlikView migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
