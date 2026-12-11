# PulseConvert for Tableau to Power BI

**PulseConvert for Tableau to Power BI** (by Office Solution AI Labs) is an enterprise BI modernization plugin for Claude. It connects to the `tableau-to-powerbi` MCP server to help BI architects and engineers inspect Tableau `.twb`/`.twbx` workbooks, Hyper extracts, calculated fields, LOD expressions, and Table Calculations, estimate migration effort, and map workloads to Microsoft Power BI DAX and Fabric Direct Lake.

## Key Capabilities

- **Automated Migration Scoping (`inspect_tableau_migration_scope`)**: Evaluate automated conversion coverage (`85% - 95%`) across Tableau `.twb`/`.twbx` workbooks, Hyper extracts, LOD expressions (`FIXED`, `INCLUDE`, `EXCLUDE`), Table Calculations, dashboard visual layouts, and Row-Level Security (RLS).
- **Complexity & Sprint Estimation (`estimate_tableau_conversion`)**: Calculate workload complexity, automation savings, sprint timelines, and target architecture recommendations (`Fabric Direct Lake` vs. `Power BI Import Mode`) from workbook and dashboard counts.
- **LOD, Table Calc & RLS to DAX Mapping (`translate_lod_to_dax`)**: Retrieve technical conversion specifications for:
  - `LOD_FIXED` — Tableau `{FIXED ...}` expressions to Power BI `CALCULATE` / `ALLEXCEPT` DAX
  - `LOD_INCLUDE` — Tableau `{INCLUDE ...}` expressions to `SUMX` / `AVERAGEX` with `VALUES`
  - `LOD_EXCLUDE` — Tableau `{EXCLUDE ...}` expressions to `CALCULATE` with `REMOVEFILTERS`
  - `TABLE_CALC_RUNNING_TOTAL` — `RUNNING_*` and `WINDOW_*` calculations to `WINDOW` / `OFFSET` DAX
  - `TABLEAU_PREP` — Tableau Prep flows to Power Query / Fabric Dataflow Gen2
  - `USER_FILTERS_RLS` — Tableau user filters to Power BI Dynamic RLS (`USERPRINCIPALNAME()`)
- **Discovery Audit Scheduling (`schedule_tableau_migration_audit`)**: Register a formal Tableau to Power BI migration feasibility audit with Office Solution AI Labs.
