---
name: sagemaker-to-databricks
description: Assess, estimate, and translate AWS SageMaker Pipelines, Feature Store, Training Jobs, and Endpoints to Databricks Mosaic AI, MLflow, Unity Catalog Feature Store, and Model Serving.
---

# SageMaker to Databricks Migration Migration Assistant

Use the bundled `sagemaker-to-databricks` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **SageMaker to Databricks Migration** migration path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze source artifacts, dependencies, and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides object/workload counts or asks for sprint timelines, effort, or target architecture recommendations, invoke the estimation tool from the `sagemaker-to-databricks` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints, syntax mappings, and best-practice patterns for the target platform.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
