---
name: tableau-to-databricks
description: Assess, estimate, and translate Tableau .twb/.twbx workbooks, Hyper extracts, calculated fields, LOD expressions (FIXED, INCLUDE, EXCLUDE), Table Calculations, Tableau Prep flows, and user filters/RLS to Databricks SQL, AI/BI Dashboards, Delta Lake, Lakeflow Declarative Pipelines, and Unity Catalog.
---

# Tableau to Databricks Accelerator Migration Assistant

Use the bundled `tableau-to-databricks` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **Tableau to Databricks Accelerator** migration path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze Tableau workbooks, data sources, Hyper extracts, calculated fields, dashboards, Prep flows, and security rules for dependencies and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides workbook/dashboard/data source counts or asks for sprint timelines, effort, or target architecture recommendations (AI/BI Dashboards, Databricks SQL, Metric Views, Unity Catalog), invoke the estimation tool from the `tableau-to-databricks` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints: LOD expressions and Table Calculations to Databricks SQL window functions, Hyper extracts to Delta tables, Tableau Prep flows to PySpark / Lakeflow Declarative Pipelines, and user filters to Unity Catalog row filters and column masks.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
