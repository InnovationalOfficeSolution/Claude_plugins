---
name: netezza-to-aws
description: Assess, estimate, and translate IBM Netezza (PureData System for Analytics / Netezza Performance Server) DISTRIBUTE ON/ORGANIZE ON tables, NZPLSQL stored procedures, nzsql scripts, nzload/external tables, and Netezza SQL dialect to Amazon Redshift, Amazon S3, and AWS Step Functions.
---

# Netezza Warehouse to AWS Migration Accelerator Assistant

Use the bundled `netezza-to-aws` MCP server tools whenever the user asks about scoping, estimating, or converting IBM Netezza workloads for the **Netezza Warehouse to AWS Migration Accelerator** path.

## Available MCP Tools

1. `inspect_netezza_aws_scope`
   - Use for questions about automated migration coverage for Netezza tables, NZPLSQL, nzsql scripts, nzload/external tables, and Netezza SQL moving to Amazon Redshift, Amazon S3, and AWS orchestration.
   - Optional `focus_area`: `'mpp_distribution_and_sort_keys'`, `'nzplsql_and_sql_dialect'`, `'nzload_and_s3_ingestion'`, `'nzsql_scripts_and_orchestration'`, `'security_and_workload_management'`, or `'all'`.

2. `estimate_netezza_aws_conversion`
   - Use when the user provides Netezza object counts or data volume, or asks for complexity scores, sprint durations, automation hours saved, or indicative Amazon Redshift sizing.
   - Required arg: `table_count` (integer). Optional: `proc_count`, `script_count`, `storage_tb`, `uses_udx`, `uses_external_tables`.

3. `translate_netezza_pattern_to_aws`
   - Use for concrete Netezza-to-AWS DDL and code conversions.
   - Required `feature_name`: `'DISTRIBUTE_ON_TO_REDSHIFT_DISTKEY'`, `'NZPLSQL_TO_REDSHIFT_PLPGSQL'`, `'NZLOAD_EXTERNAL_TABLE_TO_S3_COPY'`, `'NETEZZA_SQL_FUNCTIONS_TO_REDSHIFT'`, `'NZSQL_SCRIPTS_TO_STEP_FUNCTIONS'`, or `'GROOM_TO_REDSHIFT_AUTO_VACUUM'`.

4. `schedule_netezza_aws_audit`
   - Books the Netezza appliance decommissioning feasibility review for a Netezza-to-AWS (Amazon Redshift) migration. Only call when the user explicitly requests scheduling an audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
