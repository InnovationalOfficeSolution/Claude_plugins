---
name: ms-access-to-fabric
description: Inspect, estimate, and translate Microsoft Access (.accdb/.mdb) split databases, Jet/ACE SQL queries, crosstabs, VBA DoCmd macros, and bound Forms to Microsoft Fabric SQL, Lakehouse, and Power Apps.
---

# MS Access to Microsoft Fabric Migration Assistant

Use the bundled `ms-access-to-fabric` MCP server tools whenever the user asks about scoping, estimating, or converting Microsoft Access workloads for this migration path.

## Available MCP Tools

1. `inspect_ms_access_fabric_scope`
   - Use for questions about automated modernization coverage for Microsoft Access (`.accdb`/`.mdb`) split databases, Jet/ACE SQL queries (`Nz`, `IIf`, `TRANSFORM...PIVOT`), VBA `DoCmd` macros, and Forms to Fabric and Power Platform.
   - Optional `focus_area`: `'jet_tables_and_relationships'`, `'jet_sql_query_conversion'`, `'vba_macros_and_dao'`, `'forms_and_data_entry_ui'`, or `'all'`.

2. `estimate_ms_access_fabric_conversion`
   - Use when the user provides Access database or table counts or asks for complexity, automated SQL upsizing savings, sprint duration, or target architecture (`Fabric SQL` vs `Lakehouse + Power Apps`).
   - Required args: `database_count` (integer), `table_count` (integer). Optional: `query_count` (integer), `has_vba_macros` (boolean), `has_data_entry_forms` (boolean).

3. `translate_ms_access_pattern_to_fabric`
   - Use for exact Access-to-Fabric translation patterns and specifications.
   - Required `feature_name`: `'JET_SQL_NZ_IIF_TO_TSQL'`, `'TRANSFORM_PIVOT_CROSSTAB'`, `'LINKED_TABLES_AND_SPLIT_DB'`, `'VBA_DOCMD_CHAINS_TO_PIPELINE'`, or `'FORMS_AND_ACCESS_REPORTS'`.

4. `schedule_ms_access_fabric_audit`
   - Only call when the user explicitly requests scheduling an MS Access to Fabric migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
