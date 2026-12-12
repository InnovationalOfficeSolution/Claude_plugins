# PulseConvert for Cloudera to Databricks Migration Accelerator

**PulseConvert for Cloudera to Databricks Migration Accelerator** (by Office Solution AI Labs) is an enterprise big data modernization plugin for Claude. It connects to the `cloudera-to-databricks` MCP server to help data engineers and platform architects assess Cloudera CDH / CDP and Hadoop estates, estimate migration effort, generate Databricks conversion blueprints, and schedule enterprise modernization audits.

## Key Capabilities

- **Automated Cloudera Scoping**: Evaluate automated modernization coverage for Hive (HiveQL) and Impala SQL, Spark on YARN jobs, MapReduce and Pig scripts, Oozie workflows and coordinators, HDFS datasets (Parquet, ORC, Avro), HBase and Kudu tables, Sqoop / NiFi / Flume ingestion, and Ranger / Sentry security policies.
- **Complexity & Sprint Estimation**: Generate sprint plans, complexity ratings, automation percentages, and Databricks target recommendations (`Databricks SQL Warehouses`, `PySpark`, `Lakeflow Jobs`, `Lakeflow Declarative Pipelines`, `Unity Catalog`).
- **Cloudera to Databricks Mapping**: Retrieve technical conversion blueprints for:
  - HiveQL and Impala SQL (including UDFs and SerDes) to Databricks SQL
  - Spark on YARN, MapReduce, and Pig jobs to Databricks Runtime PySpark / Scala
  - HDFS Parquet / ORC / Avro and Hive tables to Delta Lake with in-place or copy-based conversion
  - Oozie workflows and coordinators to Lakeflow Jobs
  - Sqoop, NiFi, and Flume ingestion to Auto Loader and Lakeflow Connect
  - Ranger / Sentry policies and Atlas lineage to Unity Catalog grants, row filters, and lineage
- **Discovery Audit Scheduling**: Book a formal enterprise Cloudera-to-Databricks assessment and technical feasibility study.

## Installation

```
/plugin install pulseconvert-cloudera-to-databricks --marketplace InnovationalOfficeSolution/Claude_plugins
```
