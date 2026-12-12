---
name: dataproc-to-databricks
description: Assess, estimate, and translate Google Cloud Dataproc Spark/PySpark jobs, Hive/Presto workloads, init actions, and GCS pipelines to Databricks Photon, Delta Lake, Unity Catalog, and Workflows.
---

# Dataproc to Databricks Migration Toolkit Migration Assistant

Use the bundled `dataproc-to-databricks` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **Dataproc to Databricks Migration Toolkit** migration path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze source artifacts, dependencies, and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides object/workload counts or asks for sprint timelines, effort, or target architecture recommendations, invoke the estimation tool from the `dataproc-to-databricks` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints, syntax mappings, and best-practice patterns for the target platform.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
