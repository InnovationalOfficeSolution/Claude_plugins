# PulseConvert for DataStage to Databricks Converter

**PulseConvert for DataStage to Databricks Converter** (by Office Solution AI Labs) is an enterprise ETL modernization plugin for Claude. It connects to the `datastage-to-databricks` MCP server to help data engineers and architects assess IBM DataStage estates, estimate migration effort, generate Databricks conversion blueprints, and schedule enterprise modernization audits.

## Key Capabilities

- **Automated DataStage Scoping**: Evaluate automated conversion coverage for DataStage parallel and server jobs (`.dsx` / `.isx` exports), job sequences, Transformer stage derivations and constraints, BASIC routines and custom functions, shared containers, parameter sets, and database / file connector stages.
- **Complexity & Sprint Estimation**: Generate sprint plans, complexity ratings, automation percentages, and Databricks target recommendations (`PySpark`, `Databricks SQL`, `Lakeflow Declarative Pipelines`, `Lakeflow Jobs`, `Unity Catalog`).
- **DataStage to Databricks Mapping**: Retrieve technical conversion blueprints for:
  - Transformer stage derivations, stage variables, and constraints to PySpark / Spark SQL expressions
  - Lookup, Join, Merge, Aggregator, Sort, Funnel, and Remove Duplicates stages to DataFrame operations
  - Change Capture / Change Apply and SCD stages to Delta Lake `MERGE INTO`
  - Job sequences, triggers, and loops to Lakeflow Jobs tasks and control flow
  - BASIC routines and parameter sets to Python functions and job parameters / widgets
  - Connector stages (DB2, Oracle, Teradata, files) to Auto Loader, Lakehouse Federation, and Unity Catalog tables
- **Discovery Audit Scheduling**: Book a formal enterprise DataStage-to-Databricks assessment and technical feasibility study.

## Installation

```
/plugin install pulseconvert-datastage-to-databricks --marketplace InnovationalOfficeSolution/Claude_plugins
```
