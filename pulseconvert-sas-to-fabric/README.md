# PulseConvert for SAS to Microsoft Fabric

**PulseConvert for SAS to Microsoft Fabric** (by Office Solution AI Labs) is an enterprise analytics and ETL modernization plugin for Claude. It connects to the `sas-to-fabric` MCP server to help data engineers and architects inspect SAS Base programs (`.sas`), custom macros, `PROC SQL` queries, and `SAS7BDAT` datasets, estimate migration effort, and translate workloads to Microsoft Fabric PySpark, Spark SQL, and Data Factory.

## Key Capabilities

- **Automated Scope Analysis (`inspect_sas_migration_scope`)**: Evaluate automated conversion coverage for SAS Base programs (`.sas`), SAS macros, `PROC SQL` queries, and `SAS7BDAT` datasets to Microsoft Fabric PySpark and Spark SQL.
- **Complexity & Sprint Estimation (`estimate_sas_conversion`)**: Calculate workload complexity, automation percentage (85–95%), sprint duration, and Lakehouse architecture recommendations (`Fabric PySpark Notebooks`, `Fabric Spark SQL`, `Fabric Data Factory`, or `Auto-recommend`).
- **SAS-to-PySpark Blueprints (`translate_sas_step_to_pyspark`)**: Retrieve technical translation specifications and code blueprints for `DATA_STEP_RETAIN`, `PROC_SQL`, `PROC_TRANSPOSE`, `SAS_MACRO_PIPELINES`, `PROC_FORMAT`, and `SAS7BDAT_TO_DELTA`.
- **Discovery Audit Scheduling (`schedule_sas_migration_audit`)**: Book a formal enterprise pipeline assessment and technical feasibility study for modernizing SAS estates to Microsoft Fabric.
