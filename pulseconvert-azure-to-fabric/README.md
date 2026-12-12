# PulseConvert for Azure Synapse & ADF to Microsoft Fabric

**PulseConvert for Azure Synapse & ADF to Microsoft Fabric** (by Office Solution AI Labs) is an enterprise cloud analytics consolidation plugin for Claude. It connects to the `azure-to-fabric` MCP server to help data engineers and architects inspect Azure Synapse dedicated/serverless SQL pools, Synapse Spark notebooks, ADF pipelines, and ADLS Gen2 storage, estimate F-SKU capacity sizing, and map workloads to Microsoft Fabric.

## Key Capabilities

- **Automated Scope Analysis (`inspect_azure_migration_scope`)**: Evaluate automated conversion coverage for Azure Synapse dedicated/serverless SQL, Synapse Spark notebooks, ADF pipelines, Mapping Data Flows, and ADLS Gen2 lakes to Fabric.
- **Complexity & F-SKU Sizing (`estimate_azure_conversion`)**: Calculate workload complexity, automation percentage (92–98%), sprint duration, and Fabric Capacity (F-SKU) sizing for transitioning Synapse and ADF to `Fabric Warehouse` or `Fabric Lakehouse`.
- **Workload Mapping (`map_azure_workload_to_fabric`)**: Retrieve technical conversion specifications for `DEDICATED_SQL_DISTRIBUTIONS`, `ADF_PIPELINES_AND_TRIGGERS`, `ADLS_GEN2_SHORTCUTS`, `SYNAPSE_SPARK_NOTEBOOKS`, and `MAPPING_DATA_FLOWS`.
- **Discovery Audit Scheduling (`schedule_azure_migration_audit`)**: Register a formal technical discovery audit and feasibility review with an enterprise cloud architect for an Azure Synapse & ADF-to-Fabric consolidation.
