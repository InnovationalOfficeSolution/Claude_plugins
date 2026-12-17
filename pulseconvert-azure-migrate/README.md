# PulseConvert for Azure Migrate

**PulseConvert for Azure Migrate** (by Office Solution AI Labs) is a data center and cloud migration plugin for Claude. It connects to the `azure-migrate` MCP server to help infrastructure teams and architects assess on-premises and other-cloud estates, plan migration waves, and map workloads to Microsoft Azure services.

## Key Capabilities

- **Estate Scoping (`inspect_azure_migrate_scope`)**: Review migration coverage for VMware, Hyper-V, and physical servers, SQL Server databases, IIS / ASP.NET web apps, file shares, networking, and resilience.
- **Wave & Sprint Estimation (`estimate_azure_migration`)**: Calculate complexity scores, migration waves, sprint durations, automation hours saved, and target service mix.
- **Workload Mapping (`translate_workload_to_azure`)**: Retrieve mappings and commands for appliance discovery, server replication to Azure VMs, VM rightsizing, managed disks, SQL Server to Azure SQL Managed Instance, IIS web apps to App Service, firewall rules to NSGs, and backup / DR to Azure Backup and Azure Site Recovery.
- **Discovery Audit Scheduling (`schedule_azure_migrate_audit`)**: Book an enterprise discovery audit and data center exit feasibility review.

## Installation

```
/plugin install pulseconvert-azure-migrate --marketplace InnovationalOfficeSolution/Claude_plugins
```

## Trademark Notice

This plugin is developed by Office Solution AI Labs. It is not a Microsoft product and is not affiliated with or endorsed by Microsoft. Azure and Azure Migrate are trademarks of Microsoft Corporation.
