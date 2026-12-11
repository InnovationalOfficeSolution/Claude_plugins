---
name: microstrategy-to-powerbi
description: Inspect, estimate, and translate MicroStrategy Dossiers, Report Services Documents (RSD), Intelligent Cubes, compound/level metrics, prompts, and security filters to Microsoft Power BI DAX and RLS.
---

# MicroStrategy to Power BI Migration Assistant

Use the bundled `microstrategy-to-powerbi` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for this migration path.

## Available MCP Tools

1. `inspect_microstrategy_migration_scope`
   - Use for questions about automated conversion coverage for MicroStrategy Dossiers, RSDs, Intelligent Cubes, calculations, prompts, and security filters.
   - Optional `focus_area`: `'calculations'`, `'cubes'`, `'prompts'`, `'security'`, or `'all'`.

2. `estimate_microstrategy_conversion`
   - Use when the user provides dossier/RSD/cube counts or asks for complexity scores, sprint timelines, or DAX modeling architecture.
   - Required arg: `dossier_count` (integer). Optional: `document_count`, `cube_count`, `has_compound_metrics`, `has_prompts`, `has_security_filters`.

3. `translate_microstrategy_metric_to_dax`
   - Use for concrete MicroStrategy-to-Power BI DAX and RLS conversion specifications.
   - Required `feature_name`: `'LEVEL_METRICS'`, `'COMPOUND_METRICS'`, `'INTELLIGENT_CUBES'`, `'PROMPT_OBJECTS'`, `'SECURITY_FILTERS'`, or `'REPORT_SERVICES_DOCUMENTS'`.

4. `schedule_microstrategy_migration_audit`
   - Only call when the user explicitly requests scheduling a MicroStrategy migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
