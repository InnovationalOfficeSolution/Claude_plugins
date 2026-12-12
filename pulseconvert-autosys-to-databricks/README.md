# PulseConvert for Autosys to Databricks Workflows Migration

**PulseConvert for Autosys to Databricks Workflows Migration** (by Office Solution AI Labs) is an enterprise orchestration modernization plugin for Claude. It connects to the `autosys-to-databricks` MCP server to help platform engineers and architects assess AutoSys Workload Automation estates, estimate migration effort, generate Databricks Workflows (Lakeflow Jobs) conversion blueprints, and schedule enterprise modernization audits.

## Key Capabilities

- **Automated AutoSys Scoping**: Evaluate automated conversion coverage for AutoSys JIL definitions, `BOX`, `CMD`, and File Watcher (`FW`) jobs, start conditions (`s()`, `f()`, `d()`, `n()`, `e()`), run calendars and exclusion calendars, global variables, machines and virtual machines, resources, and alarms.
- **Complexity & Sprint Estimation**: Generate sprint plans, complexity ratings, automation percentages, and Databricks orchestration recommendations (`Databricks Workflows / Lakeflow Jobs`, `Lakeflow Declarative Pipelines`, `Databricks Asset Bundles`).
- **AutoSys to Databricks Workflows Mapping**: Retrieve technical conversion blueprints for:
  - `BOX` jobs and nested boxes to multi-task Databricks jobs and Run Job tasks
  - Start conditions and exit codes to task dependencies, `run_if` conditions, and If/else condition tasks
  - `CMD` jobs and scripts to notebook, Python script, SQL, and JAR tasks
  - File Watcher jobs to file arrival triggers
  - `run_calendar`, `start_times`, and `run_window` to cron schedules and periodic triggers
  - Global variables, `max_run_alarm`, `n_retrys`, and alarms to job parameters, timeouts, retries, and notifications
  - JIL deployment to Databricks Asset Bundles for CI/CD
- **Discovery Audit Scheduling**: Book a formal enterprise AutoSys-to-Databricks assessment and technical feasibility study.

## Installation

```
/plugin install pulseconvert-autosys-to-databricks --marketplace InnovationalOfficeSolution/Claude_plugins
```
