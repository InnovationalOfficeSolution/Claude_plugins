---
name: azure-to-fabric
description: Inspect, size, and consolidate Azure Synapse dedicated/serverless SQL pools, Synapse Spark notebooks, Azure Data Factory (ADF) pipelines, Mapping Data Flows, and ADLS Gen2 storage to Microsoft Fabric.
---

# Azure Synapse & ADF to Microsoft Fabric Consolidation Assistant

Use the bundled `azure-to-fabric` MCP server tools whenever the user asks about scoping, estimating, or consolidating workloads for this migration path.

## Available MCP Tools

1. `inspect_azure_migration_scope`
   - Use for questions about automated conversion coverage for Azure Synapse dedicated/serverless SQL, Synapse Spark notebooks, ADF pipelines, and ADLS Gen2 lakes to Fabric.
   - Optional `focus_area`: `'dedicated_and_serverless_sql'`, `'adf_pipelines_and_data_flows'`, `'synapse_spark_notebooks'`, `'adls_gen2_storage'`, or `'all'`.

2. `estimate_azure_conversion`
   - Use when the user provides Synapse DWU or ADF pipeline counts, or asks for complexity, automation percentage, sprint duration, or Fabric Capacity (F-SKU) sizing.
   - Required args: `synapse_dwu` (integer), `pipeline_count` (integer). Optional: `notebook_count`, `storage_tb`, `has_data_flows`, `target_engine_preference` (`'Fabric Warehouse'`, `'Fabric Lakehouse'`, or `'Auto-recommend'`).

3. `map_azure_workload_to_fabric`
   - Use for concrete Azure-to-Fabric technical conversion specifications.
   - Required `feature_name`: `'DEDICATED_SQL_DISTRIBUTIONS'`, `'ADF_PIPELINES_AND_TRIGGERS'`, `'ADLS_GEN2_SHORTCUTS'`, `'SYNAPSE_SPARK_NOTEBOOKS'`, or `'MAPPING_DATA_FLOWS'`.

4. `schedule_azure_migration_audit`
   - Only call when the user explicitly requests scheduling an Azure Synapse & ADF to Fabric migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
