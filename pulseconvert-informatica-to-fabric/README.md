# PulseConvert for Informatica to Microsoft Fabric

**PulseConvert for Informatica to Microsoft Fabric** (by Office Solution AI Labs) is an enterprise ETL modernization plugin for Claude. It connects to the `informatica-to-fabric` MCP server to help data engineers and architects inspect Informatica PowerCenter mappings, workflows, worklets, lookups, and routers, estimate migration effort, and translate transformations to Microsoft Fabric PySpark, Data Factory, Dataflows Gen2, and Delta MERGE.

## Key Capabilities

- **Automated Scope Analysis (`inspect_informatica_migration_scope`)**: Evaluate automated conversion coverage for Informatica PowerCenter mappings, workflows, worklets, lookups, and routers to Microsoft Fabric.
- **Complexity & Sprint Estimation (`estimate_informatica_conversion`)**: Calculate workload complexity, automation percentage (82–92%), sprint duration, and Lakehouse target architecture (`Fabric Lakehouse (PySpark & Data Factory)`, `Fabric Dataflows Gen2`, or `Auto-recommend`).
- **Transformation Translation (`translate_informatica_transformation_to_fabric`)**: Retrieve technical conversion specifications for `EXPRESSION_TRANSFORMATION`, `ROUTER_TRANSFORMATION`, `CONNECTED_LOOKUP`, `UPDATE_STRATEGY`, and `WORKFLOWS_AND_SESSIONS`.
- **Discovery Audit Scheduling (`schedule_informatica_migration_audit`)**: Register a formal technical discovery audit and feasibility review with an enterprise ETL modernization architect for an Informatica-to-Fabric migration.
