# PulseConvert for Informatica to Databricks

**PulseConvert for Informatica to Databricks** (by Office Solution AI Labs) is an enterprise ETL modernization plugin for Claude. It connects to the `informatica-to-databricks` MCP server to help data engineers and architects inspect Informatica PowerCenter mappings, routers, lookups, and workflows, estimate migration effort, and translate workloads to Databricks PySpark, Delta Live Tables (DLT), Delta MERGE, and Databricks Jobs.

## Key Capabilities

- **Automated Scope Analysis (`inspect_informatica_databricks_scope`)**: Evaluate automated conversion coverage for Informatica PowerCenter mappings, routers, lookups, and workflows to Databricks PySpark and Delta Live Tables.
- **Complexity & Sprint Estimation (`estimate_informatica_databricks_conversion`)**: Calculate workload complexity, automation percentage (84–94%), sprint duration, and Lakehouse architecture (`Delta Live Tables (DLT)`, `Databricks Multi-task Workflows`, or `Auto-recommend`).
- **Transformation Translation (`translate_informatica_to_pyspark_delta`)**: Retrieve technical conversion specifications for `EXPRESSION_TO_PYSPARK`, `LOOKUP_BROADCAST_JOIN`, `UPDATE_STRATEGY_DELTA_MERGE`, `DLT_PIPELINES`, and `WORKFLOW_TO_DATABRICKS_JOBS`.
- **Discovery Audit Scheduling (`schedule_informatica_databricks_audit`)**: Register a formal technical discovery audit and feasibility review with a Databricks solutions architect for an Informatica-to-Databricks migration project.
