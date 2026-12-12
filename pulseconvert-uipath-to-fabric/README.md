# PulseConvert for UiPath to Microsoft Fabric

**PulseConvert for UiPath to Microsoft Fabric** (by Office Solution AI Labs) is an enterprise automation telemetry and analytics plugin for Claude. It connects to the `uipath-to-fabric` MCP server to help data engineers and architects inspect UiPath execution logs, Orchestrator queue transactions, Document Understanding extraction results, and desktop scraping payloads, estimate capacity sizing, and map telemetry into Microsoft Fabric Eventhouse, KQL, and OneLake Delta Lake.

## Key Capabilities

- **Automated Scope Analysis (`inspect_uipath_fabric_scope`)**: Evaluate automated ingestion and intelligence pipeline coverage for UiPath execution logs, Orchestrator queue transactions, Document Understanding extraction results, and desktop scraping payloads to Microsoft Fabric.
- **Complexity & Capacity Sizing (`estimate_uipath_fabric_conversion`)**: Calculate workload complexity, automation percentage (85–95%), sprint duration, and capacity sizing for integrating UiPath telemetry and document extraction payloads into Fabric Lakehouse and Real-Time Intelligence.
- **Telemetry Integration Mapping (`map_uipath_telemetry_to_fabric`)**: Retrieve technical integration specifications for `ROBOT_EXECUTION_LOGS`, `DOCUMENT_UNDERSTANDING_EXTRACTION`, `ORCHESTRATOR_TRANSACTION_QUEUES`, `DATA_SCRAPING_EXTRACT_TABLE`, and `PROCESS_MINING_EVENT_LOGS`.
- **Discovery Audit Scheduling (`schedule_uipath_fabric_audit`)**: Register a formal technical discovery audit and architecture review with an enterprise data architect for establishing a UiPath-to-Fabric OneLake operational analytics platform.
