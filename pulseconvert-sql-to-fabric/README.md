# PulseConvert for SQL Server to Microsoft Fabric

**PulseConvert for SQL Server to Microsoft Fabric** (by Office Solution AI Labs) is an enterprise database modernization plugin for Claude. It connects to the `sql-to-fabric` MCP server to help data engineers and architects inspect Microsoft SQL Server and Azure SQL T-SQL stored procedures, views, schemas, and SQL Agent jobs, estimate migration effort and capacity sizing, and map workloads to Microsoft Fabric Synapse Data Warehouse and Lakehouse.

## Key Capabilities

- **Automated Scope Analysis (`inspect_sql_migration_scope`)**: Evaluate automated conversion coverage for SQL Server / Azure SQL T-SQL stored procedures, views, indexes, and SQL Agent jobs to Microsoft Fabric.
- **Complexity & Capacity Estimation (`estimate_sql_conversion`)**: Calculate workload complexity, automation percentage (90–98%), sprint duration, and capacity sizing for migrating SQL Server databases to `Fabric Synapse Data Warehouse` or `Fabric Lakehouse`.
- **Feature Mapping (`map_sql_feature_to_fabric`)**: Retrieve technical conversion specifications for `STORED_PROCEDURES`, `LINKED_SERVERS`, `CLUSTERED_COLUMNSTORE`, `SQL_AGENT_JOBS`, and `TEMPORARY_TABLES`.
- **Discovery Audit Scheduling (`schedule_sql_migration_audit`)**: Register a formal technical discovery audit and feasibility review with a cloud data architect for a SQL Server-to-Fabric migration project.
