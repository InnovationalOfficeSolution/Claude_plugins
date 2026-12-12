# PulseConvert for Hive Metastore to Unity Catalog Migration Accelerator

**PulseConvert for Hive Metastore to Unity Catalog Migration Accelerator** (by Office Solution AI Labs) is an enterprise migration accelerator plugin for Claude. It connects to the `hive-metastore-to-unity-catalog` MCP server to help data engineers and architects assess source workloads, estimate migration effort, generate target conversion blueprints, and schedule enterprise modernization audits.

## Key Capabilities

- **Automated HMS-to-UC Scoping**: Evaluate automated upgrade readiness for workspace-local `hive_metastore` catalogs, DBFS mounts, legacy Hive table ACLs, init scripts, and non-UC-compatible clusters/notebooks.
- **Complexity & Sprint Estimation**: Generate sprint plans, complexity ratings, automation percentages, and UCX wave-based rollout recommendations (`SYNC`, `Managed Migration`, `Shared Access Mode`).
- **UCX, Mount & ACL Mapping**: Retrieve technical conversion blueprints for `DBFS` mount replacement with External Locations, `hive_metastore.db.table` 3-level namespace rewrites, and legacy ACLs to UC Privileges.
- **Discovery Audit Scheduling**: Book a formal enterprise Unity Catalog upgrade assessment and technical feasibility study.
