---
name: glue-to-databricks
description: Assess, estimate, and translate AWS Glue PySpark/Scala ETL jobs, DynamicFrames and transforms, Glue Studio visual jobs, the Glue Data Catalog, crawlers, job bookmarks, triggers and workflows, and Glue Data Quality rules to Databricks PySpark, Delta Lake, Auto Loader, Lakeflow Jobs, Lakeflow Declarative Pipelines, and Unity Catalog.
---

# Glue to Databricks Migration Toolkit Assistant

Use the bundled `glue-to-databricks` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **Glue to Databricks Migration Toolkit** migration path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze Glue ETL scripts, DynamicFrame transforms, visual jobs, Data Catalog objects, crawlers, bookmarks, triggers, workflows, connections, and Data Quality rules for dependencies and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides job/workflow/catalog table counts or data volumes, or asks for sprint timelines, effort, or target architecture recommendations (PySpark jobs vs. Declarative Pipelines, batch vs. incremental), invoke the estimation tool from the `glue-to-databricks` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints: DynamicFrame code to DataFrames; Glue Data Catalog to Unity Catalog; crawlers and bookmarks to Auto Loader and checkpoints; triggers and workflows to Lakeflow Jobs; Data Quality rules to pipeline expectations.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
