---
name: cloudera-to-databricks
description: Assess, estimate, and translate Cloudera CDH/CDP and Hadoop workloads — Hive and Impala SQL, Spark on YARN, MapReduce/Pig, Oozie workflows, HDFS data, HBase/Kudu tables, Sqoop/NiFi ingestion, and Ranger/Sentry security — to Databricks SQL, Delta Lake, Lakeflow Jobs, Auto Loader, and Unity Catalog.
---

# Cloudera to Databricks Migration Accelerator Assistant

Use the bundled `cloudera-to-databricks` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **Cloudera to Databricks Migration Accelerator** migration path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze Hive/Impala schemas and SQL, Spark/MapReduce/Pig jobs, Oozie workflows, HDFS data formats and volumes, HBase/Kudu tables, ingestion tools, and Ranger/Sentry policies for dependencies and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides table/job/workflow counts, cluster sizes, or data volumes, or asks for sprint timelines, effort, or target architecture recommendations (Databricks SQL, PySpark, Lakeflow, Unity Catalog), invoke the estimation tool from the `cloudera-to-databricks` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints: HiveQL/Impala to Databricks SQL; Spark on YARN, MapReduce, and Pig to Databricks PySpark; HDFS and Hive tables to Delta Lake; Oozie to Lakeflow Jobs; Sqoop/NiFi to Auto Loader and Lakeflow Connect; Ranger/Sentry to Unity Catalog.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
