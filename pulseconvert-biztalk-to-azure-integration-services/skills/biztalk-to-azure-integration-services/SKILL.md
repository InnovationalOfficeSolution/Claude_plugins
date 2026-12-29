---
name: biztalk-to-azure-integration-services
description: Assess, estimate, and translate Microsoft BizTalk Server applications — orchestrations, receive/send ports and adapters, maps and schemas, flat files, pipelines and custom components, Business Rules Engine, MessageBox publish/subscribe, EDI / AS2, and BAM tracking — to Azure Integration Services (Logic Apps Standard, Service Bus, API Management, Event Grid, Azure Functions, Integration Account).
---

# BizTalk to Azure Integration Services Modernization Assistant

Use the bundled `biztalk-to-azure-integration-services` MCP server tools whenever the user asks about scoping, estimating, or planning a move from Microsoft BizTalk Server to Azure Integration Services.

## Available MCP Tools

1. `inspect_biztalk_ais_scope`
   - Use for questions about modernization coverage for orchestrations, adapters and ports, maps and schemas, pipelines and rules, messaging and publish/subscribe, B2B / EDI, and monitoring.
   - Optional: `focus_area` (`'orchestrations_and_workflows'`, `'adapters_and_ports'`, `'maps_and_schemas'`, `'pipelines_and_rules'`, `'messaging_and_pubsub'`, `'b2b_edi'`, `'monitoring_and_operations'`, or `'all'`).

2. `estimate_biztalk_ais_modernization`
   - Use when the user provides BizTalk application, orchestration, map, or port counts, or asks for complexity scores, sprint durations, automation hours saved, or Logic Apps Standard / Service Bus sizing.
   - Required `application_count` (integer).
   - Optional: `orchestration_count`, `map_count`, `port_count`, `uses_edi`, `uses_bre`, `uses_custom_pipelines`.

3. `translate_biztalk_artifact_to_azure`
   - Use for concrete BizTalk-to-Azure mappings and examples.
   - Required `feature_name` (string): `'ORCHESTRATION_TO_LOGIC_APP_WORKFLOW'`, `'ADAPTERS_TO_CONNECTORS'`, `'MAPS_TO_XSLT_TRANSFORMS'`, `'FLAT_FILE_SCHEMAS'`, `'MESSAGEBOX_TO_SERVICE_BUS_TOPICS'`, `'BRE_TO_LOGIC_APPS_RULES_ENGINE'`, `'EDI_AS2_TO_INTEGRATION_ACCOUNT'`, `'CUSTOM_PIPELINES_TO_AZURE_FUNCTIONS'`, or `'ON_PREMISES_CONNECTIVITY'`.

4. `schedule_biztalk_ais_audit`
   - Books an enterprise discovery audit. Only call when the user explicitly requests it and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
