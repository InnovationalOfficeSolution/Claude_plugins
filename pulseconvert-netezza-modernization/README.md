# PulseConvert for Netezza Warehouse Modernization Accelerator

**PulseConvert for Netezza Warehouse Modernization Accelerator** (by Office Solution AI Labs) is a platform-selection and assessment plugin for Claude. It connects to the `netezza-modernization` MCP server to help architects assess an IBM Netezza warehouse, choose the right modernization target, and compare how Netezza features convert on each platform.

## Key Capabilities

- **Estate Assessment (`inspect_netezza_estate_scope`)**: Review the data model and distribution design, NZPLSQL and SQL code, `nzload` / `nzsql` batch jobs, and security and workload management before a target is chosen.
- **Target Platform Recommendation (`recommend_netezza_target_platform`)**: Rank Microsoft Fabric, AWS (Amazon Redshift), Databricks, and Netezza Performance Server as a Service using estate size and the organization's cloud, BI, data science, and team profile, with an effort estimate per target.
- **Side-by-Side Feature Comparison (`compare_netezza_feature_across_targets`)**: Compare conversions on Fabric, Redshift, and Databricks, with code examples and automation levels, for distribution / `ORGANIZE ON`, NZPLSQL procedures, `nzload` and external tables, SQL functions, `nzsql` scripts, and `GROOM` / statistics.
- **Decision Workshop Scheduling (`schedule_netezza_modernization_audit`)**: Book an enterprise discovery audit and target platform decision workshop.

## Installation

```
/plugin install pulseconvert-netezza-modernization --marketplace InnovationalOfficeSolution/Claude_plugins
```
