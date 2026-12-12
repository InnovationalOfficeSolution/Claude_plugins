---
name: uipath-to-power-automate
description: Inspect, estimate, and translate UiPath RPA workflows, XAML activities, Robotic Enterprise Framework (ReFramework), UI selectors, and Orchestrator queues to Microsoft Power Automate Desktop and Cloud Flows.
---

# UiPath to Power Automate Migration Assistant

Use the bundled `uipath-to-power-automate` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for this migration path.

## Available MCP Tools

1. `inspect_uipath_pa_scope`
   - Use for questions about automated conversion coverage for UiPath RPA workflows, XAML activities, ReFramework, UI selectors, and Orchestrator queues to Microsoft Power Automate Desktop and Cloud Flows.
   - Optional `focus_area`: `'reframework_state_machine'`, `'xaml_ui_automation'`, `'orchestrator_queues_and_assets'`, `'excel_and_data_table_operations'`, or `'all'`.

2. `estimate_uipath_pa_conversion`
   - Use when the user provides UiPath process or XAML file counts or asks for complexity, automation percentage, sprint duration, or target architecture blueprint.
   - Required args: `process_count` (integer), `xaml_file_count` (integer). Optional: `queue_count` (integer), `uses_reframework` (boolean).

3. `translate_uipath_activity_to_powerautomate`
   - Use for concrete UiPath-to-Power Automate Desktop and Cloud Flow conversion specifications.
   - Required `activity_name`: `'REFRAMEWORK_STATE_MACHINE'`, `'TYPE_INTO_CLICK_SELECTORS'`, `'EXCEL_APPLICATION_SCOPE'`, `'ORCHESTRATOR_QUEUE_ITEMS'`, or `'INVOKE_CODE_VB_NET'`.

4. `schedule_uipath_pa_audit`
   - Only call when the user explicitly requests scheduling a UiPath to Power Automate migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
