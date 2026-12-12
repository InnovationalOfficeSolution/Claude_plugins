---
name: sap-data-ingestion-to-fabric
description: Assess, estimate, and design data ingestion from SAP ECC, S/4HANA, SAP BW/BW4HANA, and SAP HANA — tables, CDS views, ODP/BW extractors, and SLT replication — into Microsoft Fabric using Data Factory SAP connectors, Copy Job, Mirroring, OneLake, and Lakehouse medallion layers with full and delta (CDC) loads.
---

# SAP Data Ingestion Accelerator for Fabric Assistant

Use the bundled `sap-data-ingestion-to-fabric` MCP server tools whenever the user asks about scoping, estimating, or building data ingestion for the **SAP Data Ingestion Accelerator for Fabric** path.

## Core Ingestion Workflow

1. **Scope & Readiness Assessment**
   - Analyze SAP source systems, tables, CDS views, ODP/BW extractors, SLT configurations, data volumes, and delta capabilities for dependencies and automation coverage before estimating or designing pipelines.
2. **Complexity & Sprint Estimation**
   - When the user provides table/extractor/CDS view counts or data volumes, or asks for sprint timelines, effort, or ingestion architecture recommendations (Data Factory vs. Copy Job vs. Mirroring, Lakehouse vs. Warehouse), invoke the estimation tool from the `sap-data-ingestion-to-fabric` MCP server.
3. **Technical Mapping & Pipeline Design**
   - Retrieve concrete ingestion blueprints: full and delta (CDC) extraction via ODP/ODQ, CDS views, and SLT; Fabric Data Factory SAP connector and gateway configuration; Delta table landing in OneLake with Bronze/Silver/Gold layers; SAP data type, currency, and unit handling.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
