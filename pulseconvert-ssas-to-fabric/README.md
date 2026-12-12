# PulseConvert for SSAS to Microsoft Fabric

**PulseConvert for SSAS to Microsoft Fabric** (by Office Solution AI Labs) is an enterprise semantic layer modernization plugin for Claude. It connects to the `ssas-to-fabric` MCP server to help BI engineers and architects inspect SQL Server Analysis Services (SSAS) Multidimensional cubes and Tabular models, MDX calculations, DAX measures, partitions, and security roles, estimate migration effort, and translate models to Microsoft Fabric Direct Lake semantic models.

## Key Capabilities

- **Automated Scope Analysis (`inspect_ssas_migration_scope`)**: Evaluate automated conversion coverage for SSAS Multidimensional cubes, Tabular models, MDX calculations, DAX measures, partitions, and security roles to Microsoft Fabric.
- **Complexity & Sprint Estimation (`estimate_ssas_conversion`)**: Calculate workload complexity, automation percentage (85–95%), sprint duration, and target architecture for migrating SSAS models to Fabric Direct Lake semantic models.
- **Semantic Feature Translation (`translate_ssas_feature_to_fabric`)**: Retrieve technical conversion specifications for `MDX_TO_DAX_CALCULATIONS`, `PARENT_CHILD_HIERARCHIES`, `MANY_TO_MANY_DIMENSIONS`, `TABULAR_DIRECT_LAKE`, and `DYNAMIC_SECURITY_RLS`.
- **Discovery Audit Scheduling (`schedule_ssas_migration_audit`)**: Register a formal technical discovery audit and feasibility review with an enterprise semantic model migration architect for an SSAS-to-Fabric modernization project.
