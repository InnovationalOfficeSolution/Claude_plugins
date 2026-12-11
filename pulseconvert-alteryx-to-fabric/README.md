# PulseConvert for Alteryx to Microsoft Fabric

**PulseConvert for Alteryx to Microsoft Fabric** (by Office Solution AI Labs) is an enterprise ETL and workflow modernization plugin for Claude. It connects to the `alteryx-to-fabric` MCP server to help data engineers and architects inspect Alteryx `.yxmd` workflows, `.yxmc` macros, `.yxwz` apps, In-DB tools, and spatial nodes, estimate migration effort, and map workloads to Microsoft Fabric Data Factory, Dataflows Gen2, and PySpark Notebooks.

## Key Capabilities

- **Automated Workflow Scoping (`analyze_alteryx_workflow_support`)**: Evaluate automated modernization coverage for Alteryx workflows (`.yxmd`), macros (`.yxmc`), apps (`.yxwz`), In-DB tools, spatial nodes, and Python/R scripts.
- **Complexity & Sprint Estimation (`calculate_pipeline_modernization`)**: Generate sprint plans, complexity ratings, automation percentages, and target engine recommendations (`Fabric Data Factory Pipelines`, `Fabric Dataflows Gen2`, or `Fabric PySpark Notebooks`).
- **Node & Macro Mapping (`map_alteryx_node_to_fabric`)**: Retrieve technical conversion specifications for `TOOL_FORMULA`, `TOOL_JOIN`, `TOOL_CROSSTAB_TRANSPOSE`, `TOOL_IN_DB_FILTER`, `TOOL_SPATIAL_MATCH`, and `MACRO_ITERATIVE`.
- **Discovery Audit Scheduling (`request_fabric_modernization_audit`)**: Book a formal enterprise pipeline assessment and technical feasibility study for retiring Alteryx Server in favor of Microsoft Fabric.
