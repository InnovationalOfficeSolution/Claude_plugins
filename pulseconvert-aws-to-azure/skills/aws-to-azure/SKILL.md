---
name: aws-to-azure
description: Assess, estimate, and map AWS workloads — Amazon EC2 and EBS, Amazon S3, Amazon RDS / Aurora, AWS Lambda, Amazon EKS and ECR, VPC networking and Security Groups, AWS IAM, and CloudFormation / CDK / Terraform — to Microsoft Azure Virtual Machines, Managed Disks, Blob Storage, Azure SQL / Azure Database for PostgreSQL and MySQL, Azure Functions, AKS and ACR, VNets and NSGs, and Microsoft Entra ID with Azure RBAC.
---

# AWS to Azure Migration Assistant

Use the bundled `aws-to-azure` MCP server tools whenever the user asks about scoping, estimating, or planning a move of workloads from AWS to Microsoft Azure.

## Available MCP Tools

1. `inspect_aws_azure_scope`
   - Use for questions about migration coverage for AWS compute, storage, databases, serverless, containers, networking, identity, and infrastructure as code moving to Azure.
   - Optional `focus_area`: `'compute_and_storage'`, `'object_storage'`, `'databases'`, `'serverless_and_containers'`, `'networking'`, `'identity_and_security'`, `'operations_and_iac'`, or `'all'`.

2. `estimate_aws_azure_migration`
   - Use when the user provides AWS resource counts or data volume, or asks for complexity scores, migration waves, sprint durations, automation hours saved, or target Azure service mix.
   - Required arg: `instance_count` (integer, number of EC2 instances). Optional: `database_count`, `object_storage_tb`, `function_count`, `kubernetes_cluster_count`, `iac_template_count`, `needs_minimal_downtime`.

3. `translate_aws_service_to_azure`
   - Use for concrete AWS-to-Azure service mappings and commands.
   - Required `feature_name`: `'EC2_TO_AZURE_VM_REPLICATION'`, `'EC2_TYPES_TO_AZURE_VM_SIZES'`, `'EBS_TO_AZURE_MANAGED_DISKS'`, `'S3_TO_AZURE_BLOB_STORAGE'`, `'RDS_TO_AZURE_DATABASES'`, `'LAMBDA_TO_AZURE_FUNCTIONS'`, `'EKS_ECR_TO_AKS_ACR'`, `'VPC_SECURITY_GROUPS_TO_VNET_NSG'`, or `'IAM_TO_ENTRA_ID_AND_AZURE_RBAC'`.

4. `schedule_aws_azure_audit`
   - Books a discovery audit and cloud exit feasibility review for an AWS-to-Azure migration. Only call when the user explicitly requests it and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
