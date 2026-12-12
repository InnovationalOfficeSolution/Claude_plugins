# PulseConvert for SAP Reporting to Fabric Modernization Accelerator

**PulseConvert for SAP Reporting to Fabric Modernization Accelerator** (by Office Solution AI Labs) is an enterprise reporting and analytics modernization plugin for Claude. It connects to the `sap-reporting-to-fabric` MCP server to help BI architects and data engineers assess SAP reporting estates (SAP BW / BW/4HANA, SAP HANA, Analysis for Office, SAP Analytics Cloud, and ABAP reports), estimate migration effort, and map workloads to Microsoft Fabric and Power BI.

## Key Capabilities

- **Automated SAP Reporting Scoping**: Evaluate automated modernization coverage for BEx queries, InfoProviders (InfoCubes, ADSOs, CompositeProviders, MultiProviders), HANA calculation views, Analysis for Office workbooks, SAP Analytics Cloud stories, ABAP/ALV reports, and BW analysis authorizations.
- **Complexity & Sprint Estimation**: Generate sprint plans, complexity ratings, automation percentages, and Fabric target recommendations (`Fabric Lakehouse`, `Fabric Warehouse`, `Data Factory`, `Power BI Direct Lake`, `Power BI Import Mode`).
- **SAP to Fabric Mapping**: Retrieve technical conversion blueprints for:
  - BEx restricted & calculated key figures, variables, and hierarchies to DAX measures, slicers/parameters, and parent-child hierarchies
  - InfoProviders and HANA calculation views to Fabric Lakehouse/Warehouse star schemas and Power BI semantic models
  - SAP data extraction (ODP/SLT, BW extractors) to Fabric Data Factory pipelines, Mirroring, and OneLake
  - Analysis for Office and SAP Analytics Cloud reports to Power BI reports and paginated reports
  - BW analysis authorizations to Power BI Row-Level Security and OneLake security
- **Discovery Audit Scheduling**: Book a formal enterprise SAP-Reporting-to-Fabric assessment and technical feasibility study.

## Installation

```
/plugin install pulseconvert-sap-reporting-to-fabric --marketplace InnovationalOfficeSolution/Claude_plugins
```
