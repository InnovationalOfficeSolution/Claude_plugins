# PulseConvert for SSRS to Power BI

**PulseConvert for SSRS to Power BI** (by Office Solution AI Labs) is an enterprise BI modernization plugin for Claude. It connects to the `ssrs-to-powerbi` MCP server to help BI engineers and architects inspect SQL Server Reporting Services (SSRS) RDL definitions, shared datasets, Visual Basic expressions, matrix tablixes, and subreports, estimate migration effort, and map workloads to Power BI Paginated Reports and Shared Semantic Models.

## Key Capabilities

- **Automated Scope Analysis (`inspect_ssrs_migration_scope`)**: Evaluate automated conversion coverage for SSRS RDL definitions, shared datasets, Visual Basic expressions, matrix tablixes, and subreports to Power BI Paginated Reports.
- **Complexity & Capacity Estimation (`estimate_ssrs_conversion`)**: Calculate workload complexity, automation percentage (85–95%), sprint duration, and capacity sizing for migrating SSRS RDL reports to Power BI Paginated Reports.
- **RDL & Expression Mapping (`map_rdl_expression_to_powerbi`)**: Retrieve technical conversion specifications for `RDL_TABLIX_MATRIX`, `VB_EXPRESSIONS`, `SHARED_DATASETS`, `SUBREPORTS`, `CUSTOM_VB_CODE`, and `DATA_DRIVEN_SUBSCRIPTIONS`.
- **Discovery Audit Scheduling (`schedule_ssrs_migration_audit`)**: Register a formal technical discovery audit and feasibility review with an enterprise reporting architect for an SSRS-to-Power BI migration project.
