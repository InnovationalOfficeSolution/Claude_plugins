# PulseConvert for SAS to Databricks Migration Accelerator

**PulseConvert for SAS to Databricks Migration Accelerator** (by Office Solution AI Labs) is an enterprise analytics and ETL modernization plugin for Claude. It connects to the `sas-to-databricks` MCP server to help data engineers, data scientists, and architects assess SAS estates, estimate migration effort, generate Databricks conversion blueprints, and schedule enterprise modernization audits.

## Key Capabilities

- **Automated SAS Scoping**: Evaluate automated conversion coverage for SAS Base programs (`.sas`), DATA steps, SAS macros, `PROC SQL`, reporting and statistical PROCs, `SAS7BDAT` datasets and formats, and SAS DI Studio / Enterprise Guide / scheduled batch jobs.
- **Complexity & Sprint Estimation**: Generate sprint plans, complexity ratings, automation percentages, and Databricks target recommendations (`PySpark Notebooks`, `Databricks SQL`, `Lakeflow Jobs`, `Lakeflow Declarative Pipelines`, `Unity Catalog`).
- **SAS to Databricks Mapping**: Retrieve technical conversion blueprints for:
  - DATA steps (`RETAIN`, `BY`-group `FIRST.`/`LAST.`, arrays, `MERGE`) to PySpark DataFrames and window functions
  - `PROC SQL` to Spark SQL
  - SAS macros and macro variables to parameterized Python functions and job parameters
  - `PROC SORT`, `PROC TRANSPOSE`, `PROC FREQ`, `PROC MEANS`, and `PROC FORMAT` to PySpark / pandas API on Spark
  - Statistical PROCs (`PROC REG`, `PROC LOGISTIC`) to Spark MLlib, scikit-learn, and MLflow
  - `SAS7BDAT` datasets and libraries to Delta Lake tables in Unity Catalog
- **Discovery Audit Scheduling**: Book a formal enterprise SAS-to-Databricks assessment and technical feasibility study.

## Installation

```
/plugin install pulseconvert-sas-to-databricks --marketplace InnovationalOfficeSolution/Claude_plugins
```
