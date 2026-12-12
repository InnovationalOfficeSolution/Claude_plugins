---
name: redshift-to-fabric
description: Assess, estimate, and translate AWS Redshift DDL, DISTKEY/SORTKEY schemas, PL/pgSQL stored procedures, Spectrum external tables, and COPY/UNLOAD pipelines to Microsoft Fabric Warehouse, OneLake Delta, and Data Factory.
---

# AWS Redshift to Microsoft Fabric Migration Assistant

Use the bundled `redshift-to-fabric` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **AWS Redshift to Microsoft Fabric** migration path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze source artifacts, dependencies, and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides object/workload counts or asks for sprint timelines, effort, or target architecture recommendations, invoke the estimation tool from the `redshift-to-fabric` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints, syntax mappings, and best-practice patterns for the target platform.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
