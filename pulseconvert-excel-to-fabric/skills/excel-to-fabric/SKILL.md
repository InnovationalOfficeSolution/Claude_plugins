---
name: excel-to-fabric
description: Assess, estimate, and translate Excel .xlsx/.xlsm/.csv workbooks, Power Query (M) transformations, VBA data-processing macros, formulas, lookups, pivot tables, and spreadsheet-based reporting to Microsoft Fabric Lakehouse/Warehouse, OneLake Delta tables, Dataflow Gen2, PySpark notebooks, Data Factory pipelines, and Power BI Direct Lake semantic models.
---

# Excel to Fabric Accelerator Migration Assistant

Use the bundled `excel-to-fabric` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **Excel to Fabric Accelerator** migration path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze Excel workbooks, Power Query queries, VBA macros, formulas, pivot tables, external data connections, and file-based reporting processes for dependencies and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides workbook/sheet/macro/query counts or data volumes, or asks for sprint timelines, effort, or target architecture recommendations (Lakehouse vs. Warehouse, Dataflow Gen2 vs. notebooks, Direct Lake vs. Import), invoke the estimation tool from the `excel-to-fabric` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints: worksheets to Delta tables; Power Query to Dataflow Gen2; VBA data processing to PySpark / Spark SQL; formulas and pivot tables to SQL views, DAX measures, and semantic models; manual refreshes to Data Factory pipelines.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
