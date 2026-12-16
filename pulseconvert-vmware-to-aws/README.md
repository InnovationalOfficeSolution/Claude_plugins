# PulseConvert for VMware to AWS Migration

**PulseConvert for VMware to AWS Migration** (by Office Solution AI Labs) is an enterprise migration accelerator plugin for Claude. It connects to the `vmware-to-aws` MCP server to help architects and engineers assess VMware vSphere estates, estimate migration effort, generate AWS conversion blueprints, and schedule enterprise modernization audits.

## Key Capabilities

- **Automated Scope Analysis (`inspect_vmware_aws_scope`)**: Evaluate automated migration coverage for vCenter inventory, ESXi hosts and clusters, virtual machines (including end-of-support operating systems), VMDK datastores, NSX networking and security, HA/DRS, snapshot backups, and database VMs that may suit Amazon RDS.
- **Complexity & Sprint Estimation (`estimate_vmware_aws_migration`)**: Calculate migration complexity scores, migration waves, sprint durations, automation hours saved, and EC2 rightsizing guidance.
- **VMware vSphere to AWS Mapping (`translate_vmware_component_to_aws`)**: Retrieve technical conversion specifications for:
  - vCenter inventory export to AWS discovery and migration wave planning
  - vSphere VMs to Amazon EC2 rehosting with AWS Application Migration Service (MGN)
  - VM CPU / memory sizing to EC2 instance types (rightsizing)
  - VMDK datastores to Amazon EBS volumes
  - NSX segments, distributed firewall, and load balancers to Amazon VPC, security groups, and Elastic Load Balancing
  - HA / DRS and snapshot backups to multi-AZ resilience and AWS Backup
- **Discovery Audit Scheduling (`schedule_vmware_aws_audit`)**: Book the data center exit feasibility review for a VMware-to-AWS migration.

## Installation

```
/plugin install pulseconvert-vmware-to-aws --marketplace InnovationalOfficeSolution/Claude_plugins
```
