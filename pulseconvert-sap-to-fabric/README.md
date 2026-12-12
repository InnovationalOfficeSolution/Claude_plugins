# PulseConvert for SAP to Fabric Data Model Accelerator

**PulseConvert for SAP to Fabric Data Model Accelerator** (by Office Solution AI Labs) is an enterprise ERP data modernization plugin for Claude. It connects to the `sap-to-fabric` MCP server to help data engineers and architects inspect SAP ERP (ECC 6.0 / S/4HANA) core tables (`BSEG`, `ACDOCA`, `VBAK`, `VBAP`, `MARA`, `EKKO`), ABAP CDS Views, `TCURR` currency conversion, and delta CDC pipelines, estimate Medallion Lakehouse sizing, and accelerate schemas into Microsoft Fabric Delta tables and Direct Lake semantic models.

## Key Capabilities

- **Automated Scope Analysis (`inspect_sap_fabric_model_scope`)**: Evaluate automated schema acceleration coverage for SAP ERP (ECC 6.0 / S/4HANA) core tables, ABAP CDS Views, `TCURR` currency conversion, and delta CDC pipelines to Microsoft Fabric OneLake Lakehouse.
- **Complexity & Lakehouse Sizing (`estimate_sap_fabric_conversion`)**: Calculate workload complexity, automation percentage (85–95%), sprint duration, and Medallion Lakehouse sizing for accelerating SAP data models to Fabric Direct Lake semantic models.
- **SAP Schema Translation (`translate_sap_table_to_fabric`)**: Retrieve technical conversion specifications for `BSEG_ACDOCA_FINANCIALS`, `VBAK_VBAP_SALES_ORDERS`, `ABAP_CDS_VIEWS`, `TCURR_CURRENCY_CONVERSION`, and `SAP_CDC_TO_DELTA_LAKE`.
- **Discovery Audit Scheduling (`schedule_sap_fabric_audit`)**: Register a formal technical discovery audit and architecture review with an enterprise SAP data modernization architect for migrating SAP workloads to Microsoft Fabric.
