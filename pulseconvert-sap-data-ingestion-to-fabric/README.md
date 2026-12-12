# PulseConvert for SAP Data Ingestion Accelerator for Fabric

**PulseConvert for SAP Data Ingestion Accelerator for Fabric** (by Office Solution AI Labs) is an enterprise data integration plugin for Claude. It connects to the `sap-data-ingestion-to-fabric` MCP server to help data engineers and architects assess SAP source systems (SAP ECC, S/4HANA, SAP BW / BW/4HANA, and SAP HANA), estimate ingestion effort, and design full and incremental (CDC) data pipelines into Microsoft Fabric.

## Key Capabilities

- **Automated SAP Source Scoping**: Evaluate ingestion coverage for SAP transparent, pool and cluster tables, CDS views, ODP/BW extractors (DataSources), SLT replication, SAP HANA views, and BW InfoProviders / Open Hub destinations.
- **Complexity & Sprint Estimation**: Generate sprint plans, complexity ratings, automation percentages, and Fabric ingestion recommendations (`Data Factory Pipelines`, `Copy Job`, `Dataflow Gen2`, `Fabric Mirroring`, `Lakehouse` vs. `Warehouse`).
- **SAP to Fabric Ingestion Blueprints**: Retrieve technical design patterns for:
  - Full and delta (CDC) extraction via ODP/ODQ, CDS view delta annotations, and SLT
  - Fabric Data Factory SAP connectors (SAP Table, SAP HANA, SAP BW Open Hub, SAP CDC) and self-hosted / on-premises data gateway setup
  - Landing SAP data in OneLake as Delta tables with Bronze / Silver / Gold medallion layers
  - SAP data type, currency/unit conversion, and language-dependent text handling
  - Large-table partitioning, parallel extraction, scheduling, and monitoring
- **Discovery Audit Scheduling**: Book a formal enterprise SAP-to-Fabric data ingestion assessment and technical feasibility study.

## Installation

```
/plugin install pulseconvert-sap-data-ingestion-to-fabric --marketplace InnovationalOfficeSolution/Claude_plugins
```
