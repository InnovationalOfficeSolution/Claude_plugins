# PulseConvert for Excel to Fabric Accelerator

**PulseConvert for Excel to Fabric Accelerator** (by Office Solution AI Labs) is an end-user computing (EUC) and analytics modernization plugin for Claude. It connects to the `excel-to-fabric` MCP server to help data engineers and BI architects assess spreadsheet-based data processes and reporting, estimate migration effort, and rebuild them as governed, scalable Microsoft Fabric workloads.

## Key Capabilities

- **Automated Excel Scoping**: Evaluate modernization coverage for `.xlsx`/`.xlsm`/`.xlsb`/`.csv` files, Power Query (M) transformations, VBA data-processing macros, complex formulas and lookups, pivot tables and charts, external data connections, and manual file-based reporting cycles.
- **Complexity & Sprint Estimation**: Generate sprint plans, complexity ratings, automation percentages, and Fabric target recommendations (`Fabric Lakehouse`, `Fabric Warehouse`, `Dataflow Gen2`, `PySpark Notebooks`, `Data Factory Pipelines`, `Power BI Direct Lake`).
- **Excel to Fabric Mapping**: Retrieve technical conversion blueprints for:
  - Worksheets and spreadsheet files to OneLake Delta tables in Bronze / Silver / Gold medallion layers
  - Power Query (M) transformations to Dataflow Gen2
  - VBA data-processing macros and cross-sheet logic to PySpark / Spark SQL notebooks
  - Excel formulas, lookups, and pivot tables to SQL views, DAX measures, and Power BI semantic models
  - Manual file drops and refresh cycles to scheduled Data Factory pipelines and OneLake shortcuts
- **Discovery Audit Scheduling**: Book a formal enterprise Excel-to-Fabric assessment and technical feasibility study.

## Installation

```
/plugin install pulseconvert-excel-to-fabric --marketplace InnovationalOfficeSolution/Claude_plugins
```
