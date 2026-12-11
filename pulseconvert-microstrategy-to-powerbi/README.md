# PulseConvert for MicroStrategy to Power BI

**PulseConvert for MicroStrategy to Power BI** (by Office Solution AI Labs) is an enterprise BI modernization plugin for Claude. It connects to the `microstrategy-to-powerbi` MCP server to help BI teams inspect MicroStrategy Dossiers, Report Services Documents (RSD), and Intelligent Cubes, estimate migration effort, translate compound/level metrics and security filters to Power BI DAX and RLS, and schedule discovery audits.

## Key Capabilities

- **Automated Migration Scoping (`inspect_microstrategy_migration_scope`)**: Inspect conversion coverage across MicroStrategy Dossiers, Report Services Documents (RSD), Intelligent Cubes, prompts, and security filters.
- **Complexity & Sprint Estimation (`estimate_microstrategy_conversion`)**: Calculate workload complexity, automation percentage (`85-95%`), sprint duration, and DAX modeling architecture from dossier, RSD, and cube counts.
- **Metric & Cube to DAX Mapping (`translate_microstrategy_metric_to_dax`)**: Retrieve conversion specifications for `LEVEL_METRICS`, `COMPOUND_METRICS`, `INTELLIGENT_CUBES`, `PROMPT_OBJECTS`, `SECURITY_FILTERS`, and `REPORT_SERVICES_DOCUMENTS`.
- **Discovery Audit Scheduling (`schedule_microstrategy_migration_audit`)**: Register a formal technical discovery audit and feasibility review for a MicroStrategy to Power BI migration project.
