---
name: ssas-to-fabric
description: Inspect, estimate, and translate SQL Server Analysis Services (SSAS) Multidimensional cubes and Tabular models, MDX calculations, hierarchies, partitions, and security roles to Microsoft Fabric Direct Lake semantic models.
---

# SSAS to Microsoft Fabric Migration Assistant

Use the bundled `ssas-to-fabric` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for this migration path.

## Available MCP Tools

1. `inspect_ssas_migration_scope`
   - Use for questions about automated conversion coverage for SSAS Multidimensional cubes, Tabular models, MDX calculations, DAX measures, partitions, and security roles to Microsoft Fabric.
   - Optional `focus_area`: `'multidimensional_to_tabular'`, `'mdx_to_dax'`, `'direct_lake_and_partitions'`, `'security_and_rls'`, or `'all'`.

2. `estimate_ssas_conversion`
   - Use when the user provides SSAS cube/table counts or asks for complexity, automation percentage, sprint duration, or Direct Lake target architecture.
   - Required args: `cube_count` (integer), `table_count` (integer). Optional: `calculated_member_count` (integer), `model_type` (`'multidimensional'` or `'tabular'`).

3. `translate_ssas_feature_to_fabric`
   - Use for concrete SSAS-to-Fabric Direct Lake semantic model conversion specifications.
   - Required `feature_name`: `'MDX_TO_DAX_CALCULATIONS'`, `'PARENT_CHILD_HIERARCHIES'`, `'MANY_TO_MANY_DIMENSIONS'`, `'TABULAR_DIRECT_LAKE'`, or `'DYNAMIC_SECURITY_RLS'`.

4. `schedule_ssas_migration_audit`
   - Only call when the user explicitly requests scheduling an SSAS to Fabric migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
