# PulseConvert for Excel to Power Platform Accelerator

**PulseConvert for Excel to Power Platform Accelerator** (by Office Solution AI Labs) is an end-user computing (EUC) modernization plugin for Claude. It connects to the `excel-to-power-platform` MCP server to help solution architects and citizen developers assess business-critical Excel workbooks and VBA macros, estimate migration effort, and rebuild them as governed Microsoft Power Platform solutions.

## Key Capabilities

- **Automated Excel Scoping**: Evaluate modernization coverage for `.xlsx`/`.xlsm`/`.xlsb` workbooks, VBA modules and UserForms, complex formulas and named ranges, Power Query connections, pivot tables and charts, data validation lists, and multi-user / shared-workbook processes.
- **Complexity & Sprint Estimation**: Generate sprint plans, complexity ratings, automation percentages, and Power Platform target recommendations (`Power Apps Canvas`, `Power Apps Model-Driven`, `Dataverse`, `SharePoint Lists`, `Power Automate`, `Power BI`).
- **Excel to Power Platform Mapping**: Retrieve technical conversion blueprints for:
  - Worksheets and lookup tables to Dataverse tables, relationships, and choice columns
  - Excel formulas and named ranges to Power Fx and Dataverse calculated / rollup columns
  - VBA UserForms to Power Apps canvas and model-driven forms
  - VBA macros, scheduled refreshes, and email/report distribution to Power Automate cloud and desktop flows
  - Pivot tables, charts, and Power Query to Power BI reports and Dataflows
  - Workbook protection and sharing to Dataverse security roles and environment governance
- **Discovery Audit Scheduling**: Book a formal enterprise Excel-to-Power-Platform assessment and technical feasibility study.

## Installation

```
/plugin install pulseconvert-excel-to-power-platform --marketplace InnovationalOfficeSolution/Claude_plugins
```
