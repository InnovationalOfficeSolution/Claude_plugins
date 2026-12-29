# PulseConvert for BizTalk to Azure Integration Services Modernization

**PulseConvert for BizTalk to Azure Integration Services Modernization** (by Office Solution AI Labs) is an enterprise integration modernization plugin for Claude. It connects to the `biztalk-to-azure-integration-services` MCP server to help integration architects and developers assess Microsoft BizTalk Server estates, estimate modernization effort, and map BizTalk artifacts to Azure Integration Services.

## Key Capabilities

- **Scope Analysis (`inspect_biztalk_ais_scope`)**: Evaluate automated migration coverage for orchestrations and workflows, adapters and ports, maps and schemas, pipelines and rules, messaging and publish/subscribe, B2B / EDI, and monitoring and operations.
- **Complexity & Sprint Estimation (`estimate_biztalk_ais_modernization`)**: Calculate complexity scores, sprint durations, automation hours saved, and Logic Apps Standard / Service Bus sizing guidance.
- **Microsoft BizTalk Server to Azure Integration Services Mapping (`translate_biztalk_artifact_to_azure`)**: Retrieve concrete mappings for:
  - Orchestrations to Logic App workflows
  - Adapters to Logic Apps connectors
  - Maps to XSLT transforms, and flat-file schemas
  - MessageBox publish/subscribe to Service Bus topics
  - Business Rules Engine to the Logic Apps rules engine
  - EDI / AS2 to Integration Account
  - Custom pipeline components to Azure Functions
  - On-premises connectivity
- **Discovery Audit Scheduling (`schedule_biztalk_ais_audit`)**: Book an enterprise discovery audit and feasibility review.

## Installation

```
/plugin install pulseconvert-biztalk-to-azure-integration-services --marketplace InnovationalOfficeSolution/Claude_plugins
```

## Trademark Notice

This plugin is developed by Office Solution AI Labs. It is not affiliated with or endorsed by Microsoft. BizTalk and Azure are trademarks of Microsoft Corporation.
