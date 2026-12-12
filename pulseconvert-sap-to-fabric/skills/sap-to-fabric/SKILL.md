---
name: sap-to-fabric
description: Inspect, size, and accelerate SAP ERP (ECC 6.0 / S/4HANA) core tables (BSEG, ACDOCA, VBAK, VBAP, MARA, EKKO), ABAP CDS Views, TCURR currency conversion, and delta CDC pipelines to Microsoft Fabric OneLake Delta tables and Direct Lake semantic models.
---

# SAP to Fabric Data Model Accelerator Assistant

Use the bundled `sap-to-fabric` MCP server tools whenever the user asks about scoping, sizing, or accelerating SAP ERP data models into Microsoft Fabric.

## Available MCP Tools

1. `inspect_sap_fabric_model_scope`
   - Use for questions about automated schema acceleration coverage for SAP ERP (ECC 6.0 / S/4HANA) core tables, ABAP CDS Views, `TCURR` currency conversion, and delta CDC pipelines to Microsoft Fabric OneLake Lakehouse.
   - Optional `focus_area`: `'financial_accounting_fi_co'`, `'sales_and_distribution_sd'`, `'materials_management_mm'`, `'abap_cds_views_and_extractors'`, or `'all'`.

2. `estimate_sap_fabric_conversion`
   - Use when the user provides SAP table counts or asks for complexity, automation percentage, sprint duration, or Medallion Lakehouse sizing for Fabric Direct Lake semantic models.
   - Required arg: `table_count` (integer). Optional: `cds_view_count` (integer), `total_sap_storage_gb` (integer), `modules` (comma-separated string, e.g. `'FI,CO,SD,MM'`).

3. `translate_sap_table_to_fabric`
   - Use for concrete SAP-to-Fabric Delta table and Direct Lake semantic model conversion specifications.
   - Required `feature_name`: `'BSEG_ACDOCA_FINANCIALS'`, `'VBAK_VBAP_SALES_ORDERS'`, `'ABAP_CDS_VIEWS'`, `'TCURR_CURRENCY_CONVERSION'`, or `'SAP_CDC_TO_DELTA_LAKE'`.

4. `schedule_sap_fabric_audit`
   - Only call when the user explicitly requests scheduling an SAP to Fabric data model audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
