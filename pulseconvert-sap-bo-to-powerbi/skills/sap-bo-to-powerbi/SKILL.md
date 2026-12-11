---
name: sap-bo-to-powerbi
description: Discover, score, and translate SAP BusinessObjects Webi documents, Universes (.unv/.unx), join contexts, derived tables, and @Prompt/@Select functions to Microsoft Power BI Semantic Models and DAX.
---

# SAP BusinessObjects to Power BI Migration Assistant

Use the bundled `sap-bo-to-powerbi` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for this migration path.

## Available MCP Tools

1. `discover_sap_bo_capabilities`
   - Use for questions about automated conversion coverage for SAP BO Universes, Webi reports, `@functions`, and security.
   - Optional `focus_area`: `'universes'`, `'webi_reports'`, `'at_functions'`, `'security'`, or `'all'`.

2. `score_webi_universe_migration`
   - Use when the user provides Webi document or Universe counts or asks for complexity points, sprint estimates, or semantic model recommendations.
   - Required arg: `webi_doc_count` (integer). Optional: `universe_count`, `has_universe_contexts`, `has_derived_tables`, `has_sap_bw_source`.

3. `get_sap_bo_conversion_rules`
   - Use for concrete SAP BO-to-Power BI conversion rules.
   - Required `sap_feature`: `'UNIVERSE_CONTEXTS'`, `'AT_PROMPT_FUNCTION'`, `'AT_SELECT_REUSE'`, `'DERIVED_TABLE'`, or `'WEBI_MERGED_DIMENSIONS'`.

4. `request_sap_bo_architecture_consult`
   - Only call when the user explicitly requests scheduling an SAP BO architecture consultation and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
