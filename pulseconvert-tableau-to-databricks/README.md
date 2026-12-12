# PulseConvert for Tableau to Databricks Accelerator

**PulseConvert for Tableau to Databricks Accelerator** (by Office Solution AI Labs) is an enterprise BI and analytics modernization plugin for Claude. It connects to the `tableau-to-databricks` MCP server to help BI architects and data engineers assess Tableau `.twb`/`.twbx` workbooks, Hyper extracts, calculated fields, LOD expressions, Table Calculations, and Tableau Prep flows, estimate migration effort, and map workloads to the Databricks Lakehouse.

## Key Capabilities

- **Automated Tableau Scoping**: Evaluate automated modernization coverage for Tableau `.twb`/`.twbx` workbooks, published data sources, Hyper extracts, calculated fields, LOD expressions (`FIXED`, `INCLUDE`, `EXCLUDE`), Table Calculations, dashboard layouts, Tableau Prep flows, and user filters / Row-Level Security.
- **Complexity & Sprint Estimation**: Generate sprint plans, complexity ratings, automation percentages, and Databricks target recommendations (`Databricks SQL Warehouses`, `AI/BI Dashboards`, `AI/BI Genie`, `Metric Views`, `Unity Catalog`).
- **Tableau Logic to Databricks Mapping**: Retrieve technical conversion blueprints for:
  - LOD expressions to Databricks SQL aggregates, CTEs, and `OVER (PARTITION BY ...)` windows
  - Table Calculations (`RUNNING_*`, `WINDOW_*`, `RANK`, `LOOKUP`) to Spark SQL window functions
  - Hyper extracts to Delta Lake tables and materialized views
  - Tableau Prep flows to PySpark and Lakeflow Declarative Pipelines (Delta Live Tables)
  - User filters / RLS to Unity Catalog row filters and column masks
- **Discovery Audit Scheduling**: Book a formal enterprise Tableau-to-Databricks assessment and technical feasibility study.

## Installation

```
/plugin install pulseconvert-tableau-to-databricks --marketplace InnovationalOfficeSolution/Claude_plugins
```
