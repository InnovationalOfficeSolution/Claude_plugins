# PulseConvert for Glue to Databricks Migration Toolkit

**PulseConvert for Glue to Databricks Migration Toolkit** (by Office Solution AI Labs) is an enterprise ETL modernization plugin for Claude. It connects to the `glue-to-databricks` MCP server to help data engineers and architects assess AWS Glue workloads, estimate migration effort, generate Databricks conversion blueprints, and schedule enterprise modernization audits.

## Key Capabilities

- **Automated AWS Glue Scoping**: Evaluate automated conversion coverage for Glue PySpark and Scala ETL jobs, Python shell jobs, `DynamicFrame` code and built-in transforms, Glue Studio visual jobs, the Glue Data Catalog (databases, tables, partitions), crawlers, job bookmarks, triggers and workflows, connections, and Glue Data Quality rulesets.
- **Complexity & Sprint Estimation**: Generate sprint plans, complexity ratings, automation percentages, and Databricks target recommendations (`PySpark`, `Databricks SQL`, `Lakeflow Jobs`, `Lakeflow Declarative Pipelines`, `Unity Catalog`).
- **Glue to Databricks Mapping**: Retrieve technical conversion blueprints for:
  - `GlueContext` and `DynamicFrame` code (`ApplyMapping`, `ResolveChoice`, `Relationalize`, `DropNullFields`) to Spark DataFrames
  - Glue Data Catalog databases and tables to Unity Catalog schemas, external locations, and Delta tables
  - Crawlers and S3 partition discovery to Auto Loader with schema inference and evolution
  - Job bookmarks to Auto Loader checkpoints, Structured Streaming, and Delta change data feed
  - Triggers and workflows to Lakeflow Jobs schedules, dependencies, and file arrival triggers
  - Glue Data Quality (DQDL) rules to Lakeflow Declarative Pipelines expectations
  - Glue connections and job parameters to Lakehouse Federation, secrets, and job parameters
- **Discovery Audit Scheduling**: Book a formal enterprise Glue-to-Databricks assessment and technical feasibility study.

## Installation

```
/plugin install pulseconvert-glue-to-databricks --marketplace InnovationalOfficeSolution/Claude_plugins
```
