# PulseConvert for SSIS to Microsoft Fabric

**PulseConvert for SSIS to Microsoft Fabric** (by Office Solution AI Labs) is an enterprise ETL modernization plugin for Claude. It connects to the `ssis-to-fabric` MCP server to help data engineers and architects inspect SQL Server Integration Services (SSIS) packages (`.dtsx`), Control Flow tasks, Data Flow transformations, and Script Tasks, estimate migration effort, and map workloads to Microsoft Fabric Data Factory Pipelines, Dataflows Gen2, and Lakehouse Notebooks.

## Key Capabilities

- **Automated Scope Analysis (`inspect_ssis_migration_scope`)**: Evaluate automated modernization coverage for SSIS packages (`.dtsx`), Control Flow tasks, Data Flow transformations, and Script Tasks to Fabric Data Factory and Lakehouse.
- **Complexity & Sprint Estimation (`estimate_ssis_conversion`)**: Calculate workload complexity, automation percentage (85–95%), sprint duration, and target engine recommendations (`Fabric Data Factory Pipelines`, `Fabric Dataflows Gen2`, `Fabric Lakehouse Notebooks`, or `Auto-recommend`).
- **Component & Pattern Mapping (`map_ssis_component_to_fabric`)**: Retrieve technical mapping rules and pipeline patterns for `LOOKUP_TRANSFORMATION`, `DERIVED_COLUMN`, `CONDITIONAL_SPLIT`, `SCRIPT_TASK`, `FOREACH_LOOP`, and `MERGE_UPSERT_CDC`.
- **Discovery Audit Scheduling (`schedule_ssis_migration_audit`)**: Book an enterprise ETL migration assessment and feasibility review for modernizing SSIS packages to Microsoft Fabric Data Factory.
