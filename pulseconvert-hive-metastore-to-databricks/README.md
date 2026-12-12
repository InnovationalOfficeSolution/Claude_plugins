# PulseConvert for Hive Metastore to Databricks Migration Accelerator

**PulseConvert for Hive Metastore to Databricks Migration Accelerator** (by Office Solution AI Labs) is an enterprise migration accelerator plugin for Claude. It connects to the `hive-metastore-to-databricks` MCP server to help data engineers and architects assess source workloads, estimate migration effort, generate target conversion blueprints, and schedule enterprise modernization audits.

## Key Capabilities

- **Automated HMS Scoping**: Evaluate automated migration coverage for Hive Metastore databases, managed/external tables, SerDe formats (ORC/Parquet/Avro), partitions, and Ranger/Sentry permissions.
- **Complexity & Sprint Estimation**: Generate sprint plans, complexity ratings, automation percentages, and target Databricks catalog architecture (`UCX`, `Managed Delta`, `External Locations`).
- **Catalog & Permission Mapping**: Retrieve technical conversion blueprints for HMS `CREATE TABLE` DDL, `MSCK REPAIR`, partition pruning, and ACLs to Unity Catalog 3-level namespaces and `GRANT` statements.
- **Discovery Audit Scheduling**: Book a formal enterprise Hive Metastore-to-Databricks assessment and technical feasibility study.
