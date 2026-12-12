---
name: cobol-to-databricks
description: Assess, estimate, and translate mainframe COBOL programs, copybooks, JCL job streams, VSAM/QSAM files, DB2 for z/OS and IMS data, CICS batch logic, and EBCDIC/packed-decimal (COMP-3) layouts to Databricks PySpark, Spark SQL, Delta Lake, Lakeflow Jobs, and Unity Catalog.
---

# COBOL to Databricks Modernization Accelerator Assistant

Use the bundled `cobol-to-databricks` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **COBOL to Databricks Modernization Accelerator** migration path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze COBOL programs, copybooks, JCL job streams, VSAM/QSAM datasets, DB2/IMS sources, CICS dependencies, and sort utilities for dependencies and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides program/copybook/JCL job counts, lines of code, or data volumes, or asks for sprint timelines, effort, or target architecture recommendations (PySpark vs. Databricks SQL, Lakeflow Jobs vs. Declarative Pipelines), invoke the estimation tool from the `cobol-to-databricks` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints: COBOL batch logic to PySpark/Spark SQL; copybooks (`REDEFINES`, `OCCURS`, `COMP-3`) to Spark schemas; EBCDIC file decoding to Delta ingestion; JCL to Lakeflow Jobs; VSAM/QSAM/DB2 to Delta tables in Unity Catalog.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
