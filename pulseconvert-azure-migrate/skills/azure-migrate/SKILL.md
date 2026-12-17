---
name: azure-migrate
description: Assess, estimate, and map on-premises and other-cloud estates — VMware, Hyper-V, and physical servers, SQL Server databases, IIS/ASP.NET web apps, file shares, firewall rules, and backup/DR — to Microsoft Azure using Azure Migrate, Azure Database Migration Service, Azure VMs, Azure SQL Managed Instance, and App Service. Use for data center to Azure migrations, not for Azure Synapse/ADF to Fabric.
---

# Azure Migrate Assistant

Use the bundled `azure-migrate` MCP server tools whenever the user asks about scoping, estimating, or planning a move of servers, databases, web apps, or file shares from a data center or another cloud to Microsoft Azure.

## Available MCP Tools

1. `inspect_azure_migrate_scope`
   - Use for questions about migration coverage for servers, databases, web apps, file shares, networking, and resilience moving to Azure.
   - Optional `focus_area`: `'discovery_and_assessment'`, `'server_migration'`, `'database_migration'`, `'web_app_modernization'`, `'storage_and_file_shares'`, `'networking_and_landing_zone'`, `'resilience_and_licensing'`, or `'all'`.

2. `estimate_azure_migration`
   - Use when the user provides server, database, or web app counts, or asks for complexity scores, migration waves, sprint durations, automation hours saved, or target service mix.
   - Required arg: `server_count` (integer). Optional: `database_count`, `web_app_count`, `storage_tb`, `legacy_os_server_count`, `source_environment` (`'vmware'`, `'hyperv'`, `'physical'`, `'other_cloud'`, or `'mixed'`), `needs_disaster_recovery`.

3. `translate_workload_to_azure`
   - Use for concrete workload-to-Azure mappings and commands.
   - Required `feature_name`: `'AZURE_MIGRATE_APPLIANCE_DISCOVERY'`, `'SERVER_REPLICATION_TO_AZURE_VM'`, `'VM_RIGHTSIZING_TO_AZURE_SKUS'`, `'DISKS_TO_AZURE_MANAGED_DISKS'`, `'SQL_SERVER_TO_AZURE_SQL_MI'`, `'IIS_WEB_APP_TO_APP_SERVICE'`, `'FIREWALL_RULES_TO_NSG'`, or `'BACKUP_DR_TO_AZURE_BACKUP_ASR'`.

4. `schedule_azure_migrate_audit`
   - Books a discovery audit and data center exit feasibility review. Only call when the user explicitly requests it and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
