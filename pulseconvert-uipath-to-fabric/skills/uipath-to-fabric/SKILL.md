---
name: uipath-to-fabric
description: Inspect, size, and map UiPath execution logs, Orchestrator queue transactions, Document Understanding extraction results, and desktop scraping payloads to Microsoft Fabric Eventhouse, KQL, and OneLake Delta Lake.
---

# UiPath to Microsoft Fabric Migration Assistant

Use the bundled `uipath-to-fabric` MCP server tools whenever the user asks about scoping, sizing, or integrating UiPath automation telemetry and extraction payloads into Microsoft Fabric.

## Available MCP Tools

1. `inspect_uipath_fabric_scope`
   - Use for questions about automated ingestion and intelligence pipeline coverage for UiPath execution logs, Orchestrator queue transactions, Document Understanding extraction results, and desktop scraping payloads into Microsoft Fabric OneLake Lakehouse.
   - Optional `focus_area`: `'robot_execution_logs_and_kql'`, `'orchestrator_queue_analytics'`, `'document_understanding_to_lakehouse'`, `'desktop_scraping_to_delta_tables'`, or `'all'`.

2. `estimate_uipath_fabric_conversion`
   - Use when the user provides daily transaction counts or document volume or asks for complexity, automation percentage, sprint duration, or Fabric capacity sizing.
   - Required arg: `daily_transactions` (integer). Optional: `document_volume_gb` (integer), `pipeline_count` (integer).

3. `map_uipath_telemetry_to_fabric`
   - Use for concrete UiPath-to-Fabric Eventhouse, KQL, and Delta Lake integration specifications.
   - Required `feature_name`: `'ROBOT_EXECUTION_LOGS'`, `'DOCUMENT_UNDERSTANDING_EXTRACTION'`, `'ORCHESTRATOR_TRANSACTION_QUEUES'`, `'DATA_SCRAPING_EXTRACT_TABLE'`, or `'PROCESS_MINING_EVENT_LOGS'`.

4. `schedule_uipath_fabric_audit`
   - Only call when the user explicitly requests scheduling a UiPath to Fabric architecture audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
