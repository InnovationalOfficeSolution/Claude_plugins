# PulseConvert for MS Access to Microsoft Fabric

**PulseConvert for MS Access to Microsoft Fabric** (by Office Solution AI Labs) is an enterprise database modernization plugin for Claude. It connects to the `ms-access-to-fabric` MCP server to help engineers and architects inspect Microsoft Access (`.accdb`/`.mdb`) split databases, Jet/ACE SQL queries, VBA DoCmd macros, and bound Forms, estimate upsizing effort, and translate workloads to Microsoft Fabric SQL, Lakehouse, and Power Apps.

## Key Capabilities

- **Automated Scope Analysis (`inspect_ms_access_fabric_scope`)**: Evaluate automated modernization coverage for Microsoft Access split databases, Jet/ACE SQL queries (`Nz`, `IIf`, `TRANSFORM...PIVOT`), VBA `DoCmd` macros, and Forms to Fabric and Power Platform.
- **Complexity & Upsizing Estimation (`estimate_ms_access_fabric_conversion`)**: Quantify workload complexity, automated SQL upsizing savings, sprint duration, and target architecture (`Fabric SQL` vs `Lakehouse + Power Apps`) for Access databases.
- **Pattern Translation (`translate_ms_access_pattern_to_fabric`)**: Look up exact translation specifications for `JET_SQL_NZ_IIF_TO_TSQL`, `TRANSFORM_PIVOT_CROSSTAB`, `LINKED_TABLES_AND_SPLIT_DB`, `VBA_DOCMD_CHAINS_TO_PIPELINE`, and `FORMS_AND_ACCESS_REPORTS`.
- **Discovery Audit Scheduling (`schedule_ms_access_fabric_audit`)**: Book an enterprise shadow-IT Access (`.accdb`) consolidation and Fabric SQL/Power Apps modernization review.
