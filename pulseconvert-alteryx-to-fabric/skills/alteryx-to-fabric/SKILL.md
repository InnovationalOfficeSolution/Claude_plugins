---
name: alteryx-to-fabric
description: Assess, estimate, and translate Alteryx .yxmd workflows, .yxmc macros, .yxwz apps, In-DB tools, spatial nodes, and Python/R scripts to Microsoft Fabric Data Factory, Dataflows Gen2, and PySpark.
---

# Alteryx to Microsoft Fabric Migration Assistant

Use the bundled `alteryx-to-fabric` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for this migration path.

## Available MCP Tools

1. `analyze_alteryx_workflow_support`
   - Use for questions about automated modernization support for Alteryx workflows, macros, apps, In-DB tools, spatial nodes, and Python/R scripts.
   - Optional `focus_area`: `'preparation'`, `'in_db'`, `'macros'`, `'spatial'`, or `'all'`.

2. `calculate_pipeline_modernization`
   - Use when the user provides workflow/macro counts or asks for complexity scores, sprint timelines, automation savings, or Fabric engine recommendations.
   - Required arg: `workflow_count` (integer). Optional: `macro_count`, `has_python_or_r`, `has_in_db`, `has_spatial`, `target_engine_preference`.

3. `map_alteryx_node_to_fabric`
   - Use for concrete Alteryx-to-Fabric technical mapping specifications.
   - Required `tool_name`: `'TOOL_FORMULA'`, `'TOOL_JOIN'`, `'TOOL_CROSSTAB_TRANSPOSE'`, `'TOOL_IN_DB_FILTER'`, `'TOOL_SPATIAL_MATCH'`, or `'MACRO_ITERATIVE'`.

4. `request_fabric_modernization_audit`
   - Only call when the user explicitly requests scheduling an Alteryx to Fabric migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
