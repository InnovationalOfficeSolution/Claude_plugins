# PulseConvert for AWS to Azure Migration

**PulseConvert for AWS to Azure Migration** (by Office Solution AI Labs) is a cloud-to-cloud migration plugin for Claude. It connects to the `aws-to-azure` MCP server to help cloud architects and infrastructure teams assess AWS estates, plan migration waves, and map services to Microsoft Azure.

## Key Capabilities

- **Estate Scoping (`inspect_aws_azure_scope`)**: Review migration coverage for compute and storage, object storage, databases, serverless and containers, networking, identity and security, and operations / infrastructure as code.
- **Wave & Sprint Estimation (`estimate_aws_azure_migration`)**: Calculate complexity scores, migration waves, sprint durations, automation hours saved, and target Microsoft Azure service mix.
- **Service Mapping (`translate_aws_service_to_azure`)**: Retrieve concrete mappings and commands for:
  - EC2 replication to Azure Virtual Machines, and EC2 instance types to Azure VM sizes
  - EBS volumes to Azure Managed Disks
  - S3 buckets and data to Azure Blob Storage
  - RDS / Aurora to Azure SQL and Azure Database for PostgreSQL / MySQL
  - Lambda functions to Azure Functions
  - EKS and ECR to AKS and Azure Container Registry
  - VPCs and Security Groups to VNets and Network Security Groups
  - IAM to Microsoft Entra ID and Azure RBAC
- **Discovery Audit Scheduling (`schedule_aws_azure_audit`)**: Book an enterprise discovery audit and cloud exit feasibility review.

## Installation

```
/plugin install pulseconvert-aws-to-azure --marketplace InnovationalOfficeSolution/Claude_plugins
```

## Trademark Notice

This plugin is developed by Office Solution AI Labs. It is not affiliated with or endorsed by Amazon Web Services or Microsoft. AWS is a trademark of Amazon.com, Inc. or its affiliates; Azure and Microsoft Entra are trademarks of Microsoft Corporation.
