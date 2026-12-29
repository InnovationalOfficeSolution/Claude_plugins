# PulseConvert for Mainframe to Azure Migration

**PulseConvert for Mainframe to Azure Migration** (by Office Solution AI Labs) is an enterprise mainframe modernization plugin for Claude. It connects to the `mainframe-to-azure` MCP server to help modernization architects and engineering teams assess IBM z/OS mainframe estates, choose between refactoring and replatforming, estimate effort, and map mainframe components to Azure.

## Key Capabilities

- **Scope Analysis (`inspect_mainframe_azure_scope`)**: Evaluate automated migration coverage for portfolio analysis, code modernization, JCL batch, CICS online transactions, data migration (Db2 for z/OS, VSAM, IMS), hybrid integration, and security and operations.
- **Complexity & Sprint Estimation (`estimate_mainframe_azure_migration`)**: Calculate complexity scores, the recommended strategy (refactor, replatform, or replatform then refactor), sprint durations, and automation hours saved.
- **IBM z/OS mainframe to Microsoft Azure Mapping (`translate_mainframe_component_to_azure`)**: Retrieve concrete mappings for:
  - Portfolio analysis and planning
  - COBOL to C# / .NET or Java
  - Copybooks and host files
  - JCL batch to Azure Batch
  - CICS transactions to APIs with Azure API Management
  - Db2 for z/OS and VSAM to Azure SQL
  - Replatforming on Rocket Enterprise Server
  - Hybrid integration with Logic Apps IBM connectors
  - RACF to Microsoft Entra ID
- **Discovery Audit Scheduling (`schedule_mainframe_azure_audit`)**: Book an enterprise discovery audit and feasibility review.

## Installation

```
/plugin install pulseconvert-mainframe-to-azure --marketplace InnovationalOfficeSolution/Claude_plugins
```

## Trademark Notice

This plugin is developed by Office Solution AI Labs. It is not affiliated with or endorsed by Microsoft, IBM, or Rocket Software. Azure and Microsoft Entra are trademarks of Microsoft Corporation; IBM, z/OS, CICS, and Db2 are trademarks of IBM.
