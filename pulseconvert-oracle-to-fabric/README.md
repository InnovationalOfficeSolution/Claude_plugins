# PulseConvert for Oracle to Microsoft Fabric

**PulseConvert for Oracle to Microsoft Fabric** (by Office Solution AI Labs) is an enterprise database modernization plugin for Claude. It connects to the `oracle-to-fabric` MCP server to help data engineers and architects inspect Oracle Database schemas, PL/SQL packages, procedures, materialized views, triggers, and partitioning, estimate migration effort, and map workloads to Microsoft Fabric Lakehouse and Synapse Data Warehouse.

## Key Capabilities

- **Automated Scope Analysis (`inspect_oracle_migration_scope`)**: Evaluate automated conversion coverage for Oracle Database schemas, PL/SQL packages, procedures, materialized views, triggers, and partitioning to Microsoft Fabric.
- **Complexity & Sprint Estimation (`estimate_oracle_conversion`)**: Calculate workload complexity, automation percentage (85–95%), sprint duration, and target architecture (`Fabric Lakehouse (PySpark & Delta Lake)`, `Fabric Synapse Data Warehouse (T-SQL)`, or `Auto-recommend`).
- **Object & Pattern Translation (`translate_oracle_object_to_fabric`)**: Retrieve technical conversion specifications for `PLSQL_PACKAGES`, `MATERIALIZED_VIEWS`, `PARTITIONED_TABLES`, `AUTONOMOUS_TRANSACTIONS`, and `ODI_DATA_FLOWS`.
- **Discovery Audit Scheduling (`schedule_oracle_migration_audit`)**: Register a formal technical discovery audit and feasibility review with an enterprise database migration architect for an Oracle-to-Fabric migration project.
