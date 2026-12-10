# PulseConvert for Ab Initio to Databricks

**PulseConvert for Ab Initio to Databricks** (by Office Solution AI Labs) is an enterprise ETL and mainframe-scale graph modernization plugin for Claude. It connects to the `ab-initio-to-databricks` MCP server to help data engineers and architects assess, estimate, and translate Ab Initio `.mp` graphs, Conduct>It Plans, DML record formats, and EME metadata into Databricks PySpark, Delta Live Tables (DLT), Databricks Workflows (DABs), and Unity Catalog.

## Key Capabilities

- **Automated Migration Scoping (`analyze_ab_initio_databricks_support`)**: Evaluate automated conversion coverage (`80% - 88%`) across Ab Initio `.mp` graphs (Rollup, Scan, Reformat, Join, Sort, Partition), DML record schemas, Conduct>It Plans & PSet parameter sets, and EME lineage metadata.
- **Complexity & Sprint Estimation (`estimate_ab_initio_databricks_migration`)**: Generate sprint timelines, manual vs. accelerated hour estimates, complexity ratings, and phased Co>Operating System retirement plans from graph and plan counts.
- **PySpark, DLT & Unity Catalog Mapping (`map_ab_initio_to_databricks`)**: Retrieve technical mapping specifications and code examples for:
  - `ROLLUP_TO_PYSPARK` — Ab Initio Rollup components to Photon-accelerated PySpark `groupBy().agg()`
  - `REFORMAT_TO_DLT` — Ab Initio Reformat & reject ports to declarative Delta Live Tables (`@dlt.table` & `@dlt.expect_or_drop`)
  - `DML_TO_UNITY_CATALOG` — Ab Initio DML record formats to Unity Catalog Managed Delta DDL
- **Discovery Audit Scheduling (`request_ab_initio_databricks_audit`)**: Register a formal Ab Initio to Databricks migration feasibility audit with Office Solution AI Labs.
