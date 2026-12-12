---
name: datastage-to-databricks
description: Assess, estimate, and convert IBM DataStage parallel and server jobs (.dsx/.isx exports), job sequences, Transformer stage logic, BASIC routines, shared containers, parameter sets, and connector stages to Databricks PySpark, Spark SQL, Delta Lake MERGE, Lakeflow Declarative Pipelines, Lakeflow Jobs, and Unity Catalog.
---

# DataStage to Databricks Converter Assistant

Use the bundled `datastage-to-databricks` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **DataStage to Databricks Converter** migration path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze DataStage job exports, stage types, Transformer logic, routines, shared containers, parameter sets, sequences, and source/target connectors for dependencies and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides job/sequence/routine counts or asks for sprint timelines, effort, or target architecture recommendations (PySpark vs. Databricks SQL, Lakeflow Declarative Pipelines vs. Jobs), invoke the estimation tool from the `datastage-to-databricks` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints: Transformer derivations to PySpark/Spark SQL; Lookup/Join/Aggregator stages to DataFrame operations; Change Capture and SCD to Delta `MERGE INTO`; sequences to Lakeflow Jobs; routines and parameter sets to Python functions and job parameters.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
