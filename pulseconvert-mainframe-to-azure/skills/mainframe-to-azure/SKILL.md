---
name: mainframe-to-azure
description: Assess, estimate, and map IBM z/OS mainframe applications — COBOL / PL/I programs, copybooks and host files, JCL batch, CICS online transactions, Db2 for z/OS, VSAM, IMS, and RACF — to Microsoft Azure by refactoring to C# / .NET or Java or replatforming on Rocket Enterprise Server, with Azure SQL, Azure Batch, AKS / App Service, API Management, and Logic Apps IBM connectors. Use for moving whole mainframe applications to Azure; for moving mainframe data to Databricks prefer mainframe-to-databricks or cobol-to-databricks when installed.
---

# Mainframe to Azure Migration Assistant

Use the bundled `mainframe-to-azure` MCP server tools whenever the user asks about scoping, estimating, or planning a move from IBM z/OS mainframe to Microsoft Azure.

## Available MCP Tools

1. `inspect_mainframe_azure_scope`
   - Use for questions about migration coverage for portfolio analysis, code modernization, JCL batch, online transactions, data migration, hybrid integration, and security and operations.
   - Optional: `focus_area` (`'portfolio_analysis'`, `'code_modernization'`, `'batch_and_jcl'`, `'online_transactions'`, `'data_migration'`, `'hybrid_integration'`, `'security_and_operations'`, or `'all'`).

2. `estimate_mainframe_azure_migration`
   - Use when the user provides code size, program, job, transaction, or data counts, or asks for complexity scores, a recommended strategy (refactor, replatform, or replatform then refactor), sprint durations, or automation hours saved.
   - Required `cobol_kloc` (integer).
   - Optional: `program_count`, `jcl_job_count`, `cics_transaction_count`, `db2_table_count`, `vsam_file_count`, `uses_ims`, `preferred_strategy` (`'refactor'`, `'replatform'`, or `'auto'`).

3. `translate_mainframe_component_to_azure`
   - Use for concrete mainframe-to-Azure mappings and examples.
   - Required `feature_name` (string): `'PORTFOLIO_ANALYSIS_AND_PLANNING'`, `'COBOL_TO_CSHARP_OR_JAVA'`, `'COPYBOOKS_AND_HOST_FILES'`, `'JCL_BATCH_TO_AZURE_BATCH'`, `'CICS_TO_APIS_WITH_API_MANAGEMENT'`, `'DB2_ZOS_TO_AZURE_SQL'`, `'VSAM_TO_AZURE_SQL'`, `'REPLATFORM_WITH_ROCKET_ENTERPRISE_SERVER'`, `'HYBRID_INTEGRATION_WITH_LOGIC_APPS'`, or `'RACF_TO_ENTRA_ID'`.

4. `schedule_mainframe_azure_audit`
   - Books an enterprise discovery audit. Only call when the user explicitly requests it and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
