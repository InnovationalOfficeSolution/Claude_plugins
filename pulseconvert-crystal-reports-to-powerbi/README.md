# PulseConvert for Crystal Reports to Power BI

**PulseConvert for Crystal Reports to Power BI** (by Office Solution AI Labs) is an enterprise reporting modernization plugin for Claude. It connects to the `crystal-reports-to-powerbi` MCP server to help BI teams inspect `.rpt` transpilation coverage, size subreport and stored procedure complexity, translate Crystal syntax formulas to Power BI Paginated (RDL) expressions, and schedule discovery audits.

## Key Capabilities

- **Transpilation Rules & Matrix (`get_crystal_transpilation_specs`)**: Inspect automated transpilation rules and support matrix for `.rpt` layouts, subreports, formulas, data sources, and parameters to Power BI Paginated (RDL).
- **RPT Workload Sizing (`size_rpt_workload`)**: Quantify conversion complexity, automation rate (up to 95%), sprint schedules, and subreport dependencies across an `.rpt` inventory.
- **Formula & Feature to RDL Mapping (`map_crystal_formula_to_rdl`)**: Look up exact expression translations for `CRYSTAL_SYNTAX_FORMULA`, `RUNNING_TOTAL_FIELD`, `SUBREPORT_LINKING`, `CONDITIONAL_SUPPRESSION`, and `STORED_PROCEDURE_PARAMS`.
- **Discovery Audit Scheduling (`schedule_rpt_modernization_audit`)**: Submit an enterprise discovery request and technical proof-of-concept audit for batch converting Crystal Reports (`.rpt`) estates.
