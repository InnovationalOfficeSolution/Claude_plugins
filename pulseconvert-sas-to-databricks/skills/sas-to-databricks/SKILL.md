---
name: sas-to-databricks
description: Assess, estimate, and translate SAS Base programs (.sas), DATA steps, SAS macros, PROC SQL, reporting and statistical PROCs, SAS7BDAT datasets, and SAS DI Studio / Enterprise Guide jobs to Databricks PySpark, Spark SQL, Spark MLlib/MLflow, Delta Lake, Lakeflow Jobs, and Unity Catalog.
---

# SAS to Databricks Migration Accelerator Assistant

Use the bundled `sas-to-databricks` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **SAS to Databricks Migration Accelerator** migration path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze SAS programs, DATA steps, macros, PROC usage, datasets, formats, libraries, and scheduled jobs for dependencies and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides program/macro/dataset counts or asks for sprint timelines, effort, or target architecture recommendations (PySpark vs. Databricks SQL, Lakeflow Jobs vs. Declarative Pipelines), invoke the estimation tool from the `sas-to-databricks` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints: DATA steps to PySpark; `PROC SQL` to Spark SQL; macros to parameterized Python; utility and statistical PROCs to PySpark, MLlib, and MLflow; `SAS7BDAT` to Delta tables in Unity Catalog.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
