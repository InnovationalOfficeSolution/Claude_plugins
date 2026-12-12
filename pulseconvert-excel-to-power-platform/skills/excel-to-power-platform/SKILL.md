---
name: excel-to-power-platform
description: Assess, estimate, and translate Excel .xlsx/.xlsm workbooks, VBA macros and UserForms, formulas, named ranges, Power Query, pivot tables, and shared-workbook processes to Microsoft Power Platform — Power Apps, Power Fx, Dataverse, Power Automate cloud/desktop flows, and Power BI.
---

# Excel to Power Platform Accelerator Migration Assistant

Use the bundled `excel-to-power-platform` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **Excel to Power Platform Accelerator** migration path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze Excel workbooks, VBA modules, UserForms, formulas, named ranges, external data connections, pivot tables, and multi-user processes for dependencies and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides workbook/macro/sheet counts or asks for sprint timelines, effort, or target architecture recommendations (Canvas vs. Model-Driven Power Apps, Dataverse vs. SharePoint Lists, cloud vs. desktop flows), invoke the estimation tool from the `excel-to-power-platform` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints: worksheets to Dataverse tables; formulas to Power Fx; UserForms to Power Apps forms; VBA macros to Power Automate flows; pivot tables and Power Query to Power BI and Dataflows; workbook protection to Dataverse security roles.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
