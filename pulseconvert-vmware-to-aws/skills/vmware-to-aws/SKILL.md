---
name: vmware-to-aws
description: Assess, estimate, and map VMware vSphere estates — vCenter inventory, ESXi virtual machines, VMDK datastores, NSX networking, HA/DRS, and snapshot backups — to AWS Application Migration Service (MGN), Amazon EC2, Amazon EBS, Amazon VPC, Amazon RDS, and AWS Backup.
---

# VMware to AWS Migration Assistant

Use the bundled `vmware-to-aws` MCP server tools whenever the user asks about scoping, estimating, or converting VMware vSphere workloads for the **VMware to AWS Migration** path.

## Available MCP Tools

1. `inspect_vmware_aws_scope`
   - Use for questions about automated migration coverage for vCenter inventory, ESXi VMs, VMDK datastores, NSX networking, HA/DRS, and snapshot backups moving to AWS.
   - Optional `focus_area`: `'discovery_and_wave_planning'`, `'vm_rehost_and_rightsizing'`, `'storage_and_datastores'`, `'networking_and_security'`, `'resilience_and_backup'`, or `'all'`.

2. `estimate_vmware_aws_migration`
   - Use when the user provides VM/host counts or storage size, or asks for complexity scores, migration waves, sprint durations, automation hours saved, or EC2 rightsizing guidance.
   - Required arg: `vm_count` (integer). Optional: `host_count`, `storage_tb`, `legacy_os_vm_count`, `uses_nsx`, `has_database_vms`.

3. `translate_vmware_component_to_aws`
   - Use for concrete VMware-to-AWS mappings and commands.
   - Required `feature_name`: `'VCENTER_INVENTORY_TO_DISCOVERY'`, `'VM_TO_EC2_REHOST_MGN'`, `'VM_RIGHTSIZING_TO_EC2_TYPES'`, `'VMDK_DATASTORE_TO_EBS'`, `'NSX_NETWORKING_TO_VPC'`, or `'HA_DRS_SNAPSHOTS_TO_AWS_RESILIENCE'`.

4. `schedule_vmware_aws_audit`
   - Books the data center exit feasibility review for a VMware-to-AWS migration. Only call when the user explicitly requests scheduling an audit and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
