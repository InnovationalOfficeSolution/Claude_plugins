# PulseConvert for AWS Migrate

**PulseConvert for AWS Migrate** (by Office Solution AI Labs) is a data center and cloud migration plugin for Claude. It connects to the `aws-migrate` MCP server to help infrastructure teams and architects assess on-premises and other-cloud estates, plan migration waves, and map workloads to AWS services.

## Key Capabilities

- **Estate Scoping (`inspect_aws_migrate_scope`)**: Review migration coverage for VMware, Hyper-V, and physical servers, databases, Windows / .NET applications, file shares, landing zones, and resilience.
- **Wave & Sprint Estimation (`estimate_aws_migration`)**: Calculate complexity scores, migration waves, sprint durations, automation hours saved, and target service mix.
- **Workload Mapping (`translate_workload_to_aws`)**: Retrieve mappings and commands for discovery and business case, server rehost with AWS MGN, EC2 rightsizing, database migration with AWS DMS, file share transfer with AWS DataSync, .NET modernization, landing zone setup with AWS Control Tower, and backup / DR with AWS Backup and AWS Elastic Disaster Recovery.
- **Discovery Audit Scheduling (`schedule_aws_migrate_audit`)**: Book an enterprise discovery audit and data center exit feasibility review.

## Installation

```
/plugin install pulseconvert-aws-migrate --marketplace InnovationalOfficeSolution/Claude_plugins
```

## Trademark Notice

This plugin is developed by Office Solution AI Labs. It is not an AWS product and is not affiliated with or endorsed by Amazon Web Services. AWS and related marks are trademarks of Amazon.com, Inc. or its affiliates.
