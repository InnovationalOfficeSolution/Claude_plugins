---
name: hive-metastore-to-unity-catalog
description: Assess, estimate, and upgrade Databricks workspace-local hive_metastore tables, DBFS mounts, legacy ACLs, and notebooks/jobs to Unity Catalog using UCX and SYNC best practices.
---

# Hive Metastore to Unity Catalog Migration Accelerator Migration Assistant

Use the bundled `hive-metastore-to-unity-catalog` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **Hive Metastore to Unity Catalog Migration Accelerator** migration path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze source artifacts, dependencies, and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides object/workload counts or asks for sprint timelines, effort, or target architecture recommendations, invoke the estimation tool from the `hive-metastore-to-unity-catalog` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints, syntax mappings, and best-practice patterns for the target platform.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
