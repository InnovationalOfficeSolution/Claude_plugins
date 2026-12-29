---
name: mainframe-to-aws
description: Assess, estimate, and map IBM z/OS mainframe applications — COBOL / PL/I programs, copybooks and EBCDIC data, JCL batch, CICS online transactions, Db2 for z/OS, VSAM, IMS, and RACF — to AWS by refactoring to Java with AWS Transform for mainframe or replatforming on Rocket Enterprise Server, with Amazon Aurora PostgreSQL, AWS Step Functions / AWS Batch, and Amazon ECS / EKS. Use for moving whole mainframe applications to AWS; for moving mainframe data to Databricks prefer mainframe-to-databricks or cobol-to-databricks when installed.
---

# Mainframe to AWS Migration Assistant

Use the bundled `mainframe-to-aws` MCP server tools whenever the user asks about scoping, estimating, or planning a move from IBM z/OS mainframe to AWS.

## Available MCP Tools

1. `inspect_mainframe_aws_scope`
   - Use for questions about migration coverage for portfolio analysis, code modernization, JCL batch, online transactions, data migration, and security and operations.
   - Optional: `focus_area` (`'portfolio_analysis'`, `'code_modernization'`, `'batch_and_jcl'`, `'online_transactions'`, `'data_migration'`, `'security_and_operations'`, or `'all'`).

2. `estimate_mainframe_aws_migration`
   - Use when the user provides code size, program, job, transaction, or data counts, or asks for complexity scores, a recommended strategy (refactor, replatform, or replatform then refactor), sprint durations, or automation hours saved.
   - Required `cobol_kloc` (integer).
   - Optional: `program_count`, `jcl_job_count`, `cics_transaction_count`, `db2_table_count`, `vsam_file_count`, `uses_ims`, `preferred_strategy` (`'refactor'`, `'replatform'`, or `'auto'`).

3. `translate_mainframe_component_to_aws`
   - Use for concrete mainframe-to-AWS mappings and examples.
   - Required `feature_name` (string): `'PORTFOLIO_ANALYSIS_WITH_AWS_TRANSFORM'`, `'COBOL_TO_JAVA_REFACTOR'`, `'COPYBOOKS_AND_EBCDIC_DATA'`, `'JCL_BATCH_TO_STEP_FUNCTIONS'`, `'CICS_TO_REST_APIS'`, `'DB2_ZOS_TO_AURORA_POSTGRESQL'`, `'VSAM_TO_AURORA_POSTGRESQL'`, `'REPLATFORM_WITH_ROCKET_ENTERPRISE_SERVER'`, or `'RACF_TO_IAM_AND_APP_ROLES'`.

4. `schedule_mainframe_aws_audit`
   - Books an enterprise discovery audit. Only call when the user explicitly requests it and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
