# PulseConvert for Azure ML to Databricks Migration

**PulseConvert for Azure ML to Databricks Migration** (by Office Solution AI Labs) is an enterprise machine learning and MLOps modernization plugin for Claude. It connects to the `azure-ml-to-databricks` MCP server to help ML engineers, data scientists, and architects assess Azure Machine Learning workloads, estimate migration effort, generate Databricks conversion blueprints, and schedule enterprise modernization audits.

## Key Capabilities

- **Automated Azure ML Scoping**: Evaluate automated conversion coverage for Azure ML workspaces, SDK v1 / v2 and CLI training jobs, Designer and SDK pipelines, environments (conda / Docker), compute clusters and instances, datastores and data assets, the model registry, managed online and batch endpoints, AutoML runs, and prompt flow.
- **Complexity & Sprint Estimation**: Generate sprint plans, complexity ratings, automation percentages, and Databricks target recommendations (`Databricks Runtime ML`, `MLflow`, `Unity Catalog Models`, `Mosaic AI Model Serving`, `Lakeflow Jobs`, `Databricks AutoML`).
- **Azure ML to Databricks Mapping**: Retrieve technical conversion blueprints for:
  - `azureml` SDK training scripts and command jobs to Databricks notebooks / jobs with MLflow tracking
  - Azure ML pipelines and components to Lakeflow Jobs multi-task workflows
  - Environments and compute to Databricks Runtime ML clusters, serverless compute, and library management
  - Datastores and data assets to Unity Catalog volumes and Delta tables, plus Feature Engineering in Unity Catalog
  - Model registry to MLflow Models in Unity Catalog with aliases and lineage
  - Managed online / batch endpoints to Mosaic AI Model Serving and batch inference jobs
  - AutoML and prompt flow to Databricks AutoML and the Mosaic AI Agent Framework
- **Discovery Audit Scheduling**: Book a formal enterprise Azure-ML-to-Databricks assessment and technical feasibility study.

## Installation

```
/plugin install pulseconvert-azure-ml-to-databricks --marketplace InnovationalOfficeSolution/Claude_plugins
```
