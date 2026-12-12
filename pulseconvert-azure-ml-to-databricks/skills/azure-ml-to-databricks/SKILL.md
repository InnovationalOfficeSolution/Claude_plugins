---
name: azure-ml-to-databricks
description: Assess, estimate, and translate Azure Machine Learning workloads — SDK v1/v2 training jobs, pipelines and components, environments, compute, datastores and data assets, model registry, managed online/batch endpoints, AutoML, and prompt flow — to Databricks MLflow, Unity Catalog models and features, Mosaic AI Model Serving, Lakeflow Jobs, Databricks AutoML, and the Mosaic AI Agent Framework.
---

# Azure ML to Databricks Migration Assistant

Use the bundled `azure-ml-to-databricks` MCP server tools whenever the user asks about scoping, estimating, or converting workloads for the **Azure ML to Databricks Migration** path.

## Core Migration Workflow

1. **Scope & Readiness Assessment**
   - Analyze Azure ML workspaces, training jobs, pipelines, environments, compute, data assets, registered models, endpoints, AutoML runs, and prompt flows for dependencies and automation coverage before estimating or converting.
2. **Complexity & Sprint Estimation**
   - When the user provides model/pipeline/endpoint counts or asks for sprint timelines, effort, or target architecture recommendations (job vs. serverless compute, real-time vs. batch serving), invoke the estimation tool from the `azure-ml-to-databricks` MCP server.
3. **Technical Mapping & Code Translation**
   - Retrieve concrete source-to-target conversion blueprints: `azureml` SDK code to MLflow-tracked Databricks jobs; pipelines to Lakeflow Jobs; data assets to Unity Catalog volumes and tables; model registry to Unity Catalog models; endpoints to Mosaic AI Model Serving; AutoML and prompt flow to Databricks AutoML and the Agent Framework.
4. **Enterprise Migration Audit**
   - Only invoke the audit scheduling tool when the user explicitly requests a migration audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
