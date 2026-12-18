# PulseConvert for Azure to AWS Migration

**PulseConvert for Azure to AWS Migration** (by Office Solution AI Labs) is a cloud-to-cloud migration plugin for Claude. It connects to the `azure-to-aws` MCP server to help cloud architects and infrastructure teams assess Microsoft Azure estates, plan migration waves, and map services to AWS.

## Key Capabilities

- **Estate Scoping (`inspect_azure_aws_scope`)**: Review migration coverage for compute and storage, object storage, databases, serverless and containers, networking, identity and security, and operations / infrastructure as code.
- **Wave & Sprint Estimation (`estimate_azure_aws_migration`)**: Calculate complexity scores, migration waves, sprint durations, automation hours saved, and target AWS service mix.
- **Service Mapping (`translate_azure_service_to_aws`)**: Retrieve concrete mappings and commands for:
  - Azure VMs to Amazon EC2 with AWS Application Migration Service (MGN), and VM sizes to EC2 instance types
  - Managed Disks to Amazon EBS
  - Blob Storage data to Amazon S3
  - Azure SQL and Azure Database for PostgreSQL / MySQL to Amazon RDS / Aurora
  - Azure Functions to AWS Lambda
  - AKS and ACR to Amazon EKS and ECR
  - VNets and NSGs to VPCs and Security Groups
  - Microsoft Entra ID and Azure RBAC to AWS IAM Identity Center
- **Discovery Audit Scheduling (`schedule_azure_aws_audit`)**: Book an enterprise discovery audit and cloud exit feasibility review.

## Installation

```
/plugin install pulseconvert-azure-to-aws --marketplace InnovationalOfficeSolution/Claude_plugins
```

## Trademark Notice

This plugin is developed by Office Solution AI Labs. It is not affiliated with or endorsed by Amazon Web Services or Microsoft. AWS is a trademark of Amazon.com, Inc. or its affiliates; Azure and Microsoft Entra are trademarks of Microsoft Corporation.
