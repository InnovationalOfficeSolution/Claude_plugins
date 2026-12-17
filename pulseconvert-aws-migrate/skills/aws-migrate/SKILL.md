---
name: aws-migrate
description: Assess, estimate, and map on-premises and other-cloud estates — VMware, Hyper-V, and physical servers, databases, Windows/.NET applications, file shares, landing zones, and backup/DR — to AWS using AWS Application Migration Service (MGN), Amazon EC2, AWS DMS, AWS DataSync, and AWS Control Tower. Use for mixed or whole data center to AWS migrations; for VMware-only estates prefer vmware-to-aws when installed.
---

# AWS Migrate Assistant

Use the bundled `aws-migrate` MCP server tools whenever the user asks about scoping, estimating, or planning a move of servers, databases, applications, or file shares from a data center or another cloud to AWS.

For estates that are only VMware vSphere, prefer the dedicated `vmware-to-aws` plugin when it is installed.

## Available MCP Tools

1. `inspect_aws_migrate_scope`
   - Use for questions about migration coverage for servers, databases, applications, data transfer, landing zones, and resilience moving to AWS.
   - Optional `focus_area`: `'discovery_and_business_case'`, `'server_rehost'`, `'database_migration'`, `'application_modernization'`, `'data_transfer'`, `'landing_zone_and_networking'`, `'resilience_and_backup'`, or `'all'`.

2. `estimate_aws_migration`
   - Use when the user provides server, database, or web app counts, or asks for complexity scores, migration waves, sprint durations, automation hours saved, or target service mix.
   - Required arg: `server_count` (integer). Optional: `database_count`, `web_app_count`, `storage_tb`, `legacy_os_server_count`, `source_environment` (`'vmware'`, `'hyperv'`, `'physical'`, `'other_cloud'`, or `'mixed'`), `needs_disaster_recovery`.

3. `translate_workload_to_aws`
   - Use for concrete workload-to-AWS mappings and commands.
   - Required `feature_name`: `'DISCOVERY_AND_MIGRATION_EVALUATOR'`, `'SERVER_REHOST_WITH_MGN'`, `'SERVER_RIGHTSIZING_TO_EC2'`, `'DATABASE_MIGRATION_WITH_DMS'`, `'FILE_SHARES_WITH_DATASYNC'`, `'DOTNET_APP_MODERNIZATION'`, `'LANDING_ZONE_WITH_CONTROL_TOWER'`, or `'BACKUP_DR_TO_AWS_BACKUP_DRS'`.

4. `schedule_aws_migrate_audit`
   - Books a discovery audit and data center exit feasibility review. Only call when the user explicitly requests it and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
