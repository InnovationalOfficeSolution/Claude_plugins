---
name: cognos-to-powerbi
description: Assess, estimate, and translate IBM Cognos Report Studio reports, Framework Manager packages, DMR models, prompt macros, and report bursting to Microsoft Power BI Semantic Models and DAX.
---

# IBM Cognos to Power BI Migration Assistant

Use the bundled `cognos-to-powerbi` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for this migration path.

## Available MCP Tools

1. `check_cognos_modernization_scope`
   - Use for questions about automated conversion coverage for Cognos Report Studio, Framework Manager, DMR models, prompts, and bursting.
   - Optional `focus_area`: `'framework_manager'`, `'report_studio'`, `'prompts'`, `'security'`, or `'all'`.

2. `evaluate_cognos_reports`
   - Use when the user provides report/package counts or asks for complexity scoring, sprint timelines, or Power BI semantic architecture recommendations.
   - Required arg: `report_count` (integer). Optional: `package_count`, `has_complex_prompt_pages`, `has_bursting`, `has_multiple_queries`, `target_model_mode`.

3. `convert_framework_manager_to_dax`
   - Use for concrete Cognos-to-Power BI conversion blueprints.
   - Required `cognos_feature`: `'FRAMEWORK_MANAGER_QUERY_SUBJECT'`, `'PROMPT_MACRO'`, `'DMR_DIMENSIONAL_MODEL'`, `'REPORT_BURSTING'`, or `'CALCULATED_MEASURE'`.

4. `book_cognos_migration_review`
   - Only call when the user explicitly requests booking a Cognos migration review and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
