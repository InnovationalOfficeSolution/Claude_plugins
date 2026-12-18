---
name: azure-to-aws
description: Assess, estimate, and map Microsoft Azure workloads — Azure Virtual Machines and Managed Disks, Azure Blob Storage, Azure SQL / Azure Database for PostgreSQL and MySQL, Azure Functions, AKS and ACR, VNets and NSGs, Microsoft Entra ID with Azure RBAC, and ARM / Bicep / Terraform — to Amazon EC2 (AWS MGN) and EBS, Amazon S3, Amazon RDS / Aurora, AWS Lambda, Amazon EKS and ECR, VPC and Security Groups, and AWS IAM Identity Center.
---

# Azure to AWS Migration Assistant

Use the bundled `azure-to-aws` MCP server tools whenever the user asks about scoping, estimating, or planning a move of workloads from Microsoft Azure to AWS.

## Available MCP Tools

1. `inspect_azure_aws_scope`
   - Use for questions about migration coverage for Azure compute, storage, databases, serverless, containers, networking, identity, and infrastructure as code moving to AWS.
   - Optional `focus_area`: `'compute_and_storage'`, `'object_storage'`, `'databases'`, `'serverless_and_containers'`, `'networking'`, `'identity_and_security'`, `'operations_and_iac'`, or `'all'`.

2. `estimate_azure_aws_migration`
   - Use when the user provides Azure resource counts or data volume, or asks for complexity scores, migration waves, sprint durations, automation hours saved, or target AWS service mix.
   - Required arg: `vm_count` (integer, number of Azure VMs). Optional: `database_count`, `object_storage_tb`, `function_count`, `kubernetes_cluster_count`, `iac_template_count`, `needs_minimal_downtime`.

3. `translate_azure_service_to_aws`
   - Use for concrete Azure-to-AWS service mappings and commands.
   - Required `feature_name`: `'AZURE_VM_TO_EC2_WITH_MGN'`, `'AZURE_VM_SIZES_TO_EC2_TYPES'`, `'MANAGED_DISKS_TO_EBS'`, `'BLOB_STORAGE_TO_S3'`, `'AZURE_SQL_TO_RDS'`, `'AZURE_FUNCTIONS_TO_LAMBDA'`, `'AKS_ACR_TO_EKS_ECR'`, `'VNET_NSG_TO_VPC_SECURITY_GROUPS'`, or `'ENTRA_ID_RBAC_TO_IAM_IDENTITY_CENTER'`.

4. `schedule_azure_aws_audit`
   - Books a discovery audit and cloud exit feasibility review for an Azure-to-AWS migration. Only call when the user explicitly requests it and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
