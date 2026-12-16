# PulseConvert for Netezza Warehouse to AWS Migration Accelerator

**PulseConvert for Netezza Warehouse to AWS Migration Accelerator** (by Office Solution AI Labs) is an enterprise migration accelerator plugin for Claude. It connects to the `netezza-to-aws` MCP server to help architects and engineers assess IBM Netezza estates, estimate migration effort, generate AWS conversion blueprints, and schedule enterprise modernization audits.

## Key Capabilities

- **Automated Scope Analysis (`inspect_netezza_aws_scope`)**: Evaluate automated migration coverage for Netezza tables, views and materialized views, MPP distribution (`DISTRIBUTE ON`) and zone maps (`ORGANIZE ON`), NZPLSQL stored procedures, `nzsql` / shell batch scripts, `nzload` jobs and external tables, user-defined extensions (UDF/UDA/UDTF) and INZA packages, and security / workload management.
- **Complexity & Sprint Estimation (`estimate_netezza_aws_conversion`)**: Calculate workload complexity scores, sprint durations, automation hours saved, and indicative Amazon Redshift sizing.
- **IBM Netezza to AWS Mapping (`translate_netezza_pattern_to_aws`)**: Retrieve technical conversion specifications for:
  - `DISTRIBUTE ON` / `ORGANIZE ON` to Amazon Redshift `DISTKEY` / `SORTKEY` design
  - NZPLSQL stored procedures to Redshift PL/pgSQL
  - `nzload` and external tables to Amazon S3 staging and Redshift `COPY`
  - Netezza SQL functions to Redshift equivalents
  - `nzsql` batch scripts and schedules to AWS Step Functions
  - `GROOM` / `GENERATE STATISTICS` to Redshift automatic vacuum and analyze
- **Discovery Audit Scheduling (`schedule_netezza_aws_audit`)**: Book the Netezza appliance decommissioning feasibility review for a Netezza-to-AWS (Amazon Redshift) migration.

## Installation

```
/plugin install pulseconvert-netezza-to-aws --marketplace InnovationalOfficeSolution/Claude_plugins
```
