---
name: sap-reporting-to-fabric
description: Assess, estimate, and translate SAP reporting estates — SAP BW/BW4HANA BEx queries, InfoProviders, HANA calculation views, Analysis for Office workbooks, SAP Analytics Cloud stories, ABAP/ALV reports, and BW analysis authorizations — to Microsoft Fabric Lakehouse/Warehouse, Data Factory, OneLake, and Power BI Direct Lake semantic models with DAX.
---

# SAP Reporting to Fabric Modernization Accelerator Migration Assistant

Use the bundled `sap-reporting-to-fabric` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **SAP Reporting to Fabric Modernization Accelerator** migration path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze BEx queries, InfoProviders, HANA calculation views, Analysis for Office workbooks, SAP Analytics Cloud stories, ABAP/ALV reports, data extraction paths, and authorizations for dependencies and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides query/report/InfoProvider counts or asks for sprint timelines, effort, or target architecture recommendations (Fabric Lakehouse vs. Warehouse, Power BI Direct Lake vs. Import), invoke the estimation tool from the `sap-reporting-to-fabric` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints: BEx key figures, variables, and hierarchies to DAX and semantic model design; InfoProviders and calculation views to Lakehouse/Warehouse star schemas; ODP/SLT extraction to Data Factory pipelines and Mirroring; analysis authorizations to Power BI RLS.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
