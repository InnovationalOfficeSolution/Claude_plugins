---
name: hive-to-fabric
description: Assess, estimate, and translate Apache HiveQL (.hql), Hive Metastore DDL, Parquet/ORC partitions, custom UDFs, and Oozie workflows to Microsoft Fabric Lakehouse, Spark SQL, PySpark, and OneLake Delta.
---

# Hive to Microsoft Fabric Lakehouse Migration Assistant

Use the bundled `hive-to-fabric` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **Hive to Microsoft Fabric Lakehouse** migration path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze source artifacts, dependencies, and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides object/workload counts or asks for sprint timelines, effort, or target architecture recommendations, invoke the estimation tool from the `hive-to-fabric` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints, syntax mappings, and best-practice patterns for the target platform.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
