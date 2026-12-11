# PulseConvert for QlikView to Power BI

**PulseConvert for QlikView to Power BI** (by Office Solution AI Labs) is an enterprise BI modernization plugin for Claude. It connects to the `qlikview-to-powerbi` MCP server to help BI architects inspect QlikView `.qvw` and Qlik Sense `.qvf` apps, Set Analysis, QVD scripts, and Section Access, estimate Star Schema migration effort, translate Qlik logic to Power BI DAX and Power Query M, and schedule discovery audits.

## Key Capabilities

- **Automated Migration Scoping (`inspect_qlikview_migration_scope`)**: Inspect automated conversion coverage for QlikView `.qvw` and Qlik Sense `.qvf` apps, Set Analysis expressions, QVD load scripts, and Section Access.
- **Complexity & Sprint Estimation (`estimate_qlikview_conversion`)**: Calculate workload complexity, automation percentage (`85-95%`), sprint duration, and Star Schema modeling architecture from QVW and QVD counts.
- **Set Analysis & QVD to DAX Mapping (`translate_set_analysis_to_dax`)**: Retrieve DAX and Power Query M patterns for `SET_ANALYSIS`, `AGGR_FUNCTION`, `APPLY_MAP`, `SECTION_ACCESS`, `QVD_LAKEHOUSE_EXTRACTION`, and `SYNTHETIC_KEYS`.
- **Discovery Audit Scheduling (`schedule_qlikview_migration_audit`)**: Register a formal technical discovery audit and feasibility review for a QlikView to Power BI project.
