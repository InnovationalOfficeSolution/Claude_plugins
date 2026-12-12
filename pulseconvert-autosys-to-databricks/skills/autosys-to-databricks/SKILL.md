---
name: autosys-to-databricks
description: Assess, estimate, and translate AutoSys JIL job definitions — BOX, CMD, and File Watcher jobs, start conditions, calendars, global variables, machines, retries, and alarms — to Databricks Workflows (Lakeflow Jobs) tasks, dependencies, condition tasks, file arrival triggers, cron schedules, and Databricks Asset Bundles.
---

# Autosys to Databricks Workflows Migration Assistant

Use the bundled `autosys-to-databricks` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **Autosys to Databricks Workflows Migration** path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze AutoSys JIL exports, job types, box hierarchies, start conditions, calendars, global variables, machines, and alarms for dependencies and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides job/box/calendar counts or asks for sprint timelines, effort, or orchestration architecture recommendations (single vs. multi-task jobs, Lakeflow Jobs vs. Declarative Pipelines), invoke the estimation tool from the `autosys-to-databricks` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints: BOX jobs to multi-task jobs; start conditions to task dependencies and `run_if`/condition tasks; CMD jobs to notebook, script, and SQL tasks; File Watchers to file arrival triggers; calendars to cron schedules; JIL to Databricks Asset Bundles.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
