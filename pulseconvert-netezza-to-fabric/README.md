# PulseConvert for Netezza Warehouse to Fabric Migration Accelerator

**PulseConvert for Netezza Warehouse to Fabric Migration Accelerator** (by Office Solution AI Labs) is an enterprise migration accelerator plugin for Claude. It connects to the `netezza-to-fabric` MCP server to help architects and engineers assess IBM Netezza estates, estimate migration effort, generate Microsoft Fabric conversion blueprints, and schedule enterprise modernization audits.

## Key Capabilities

- **Automated Scope Analysis (`inspect_netezza_fabric_scope`)**: Evaluate automated migration coverage for Netezza tables, views and materialized views, MPP distribution (`DISTRIBUTE ON`) and zone maps (`ORGANIZE ON`), NZPLSQL stored procedures, `nzsql` / shell batch scripts, `nzload` jobs and external tables, user-defined extensions (UDF/UDA/UDTF) and INZA packages, and security / workload management.
- **Complexity & Sprint Estimation (`estimate_netezza_fabric_conversion`)**: Calculate workload complexity scores, sprint durations, automation hours saved, and Microsoft Fabric capacity sizing.
- **IBM Netezza to Microsoft Fabric Mapping (`translate_netezza_pattern_to_fabric`)**: Retrieve technical conversion specifications for:
  - `DISTRIBUTE ON` / `ORGANIZE ON` DDL cleanup for Fabric Warehouse (distribution and zone maps are managed automatically)
  - NZPLSQL stored procedures to Fabric Warehouse T-SQL procedures
  - `nzload` and external tables (`CREATE EXTERNAL TABLE ... USING`) to `COPY INTO` from OneLake
  - Netezza SQL functions to T-SQL equivalents
  - `nzsql` batch scripts and schedules to Fabric Data Factory pipelines
  - `GROOM` / `GENERATE STATISTICS` maintenance retirement
- **Discovery Audit Scheduling (`schedule_netezza_fabric_audit`)**: Book the Netezza appliance decommissioning feasibility review for a Netezza-to-Fabric migration.

## Installation

```
/plugin install pulseconvert-netezza-to-fabric --marketplace InnovationalOfficeSolution/Claude_plugins
```
