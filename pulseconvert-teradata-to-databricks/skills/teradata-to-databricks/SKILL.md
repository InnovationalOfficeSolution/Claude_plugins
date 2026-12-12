---
name: teradata-to-databricks
description: Assess, estimate, and translate Teradata BTEQ, FastLoad, MultiLoad, TPT scripts, Teradata SQL, stored procedures, and Primary Index/PPI schemas to Databricks Spark SQL, PySpark, Delta Live Tables, and Unity Catalog.
---

# Teradata to Databricks Accelerator Migration Assistant

Use the bundled `teradata-to-databricks` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **Teradata to Databricks Accelerator** migration path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze source artifacts, dependencies, and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides object/workload counts or asks for sprint timelines, effort, or target architecture recommendations, invoke the estimation tool from the `teradata-to-databricks` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints, syntax mappings, and best-practice patterns for the target platform.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
