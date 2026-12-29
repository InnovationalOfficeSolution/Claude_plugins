# PulseConvert for VMware to Proxmox Migration

**PulseConvert for VMware to Proxmox Migration** (by Office Solution AI Labs) is an enterprise virtualization migration plugin for Claude. It connects to the `vmware-to-proxmox` MCP server to help infrastructure and virtualization teams assess VMware vSphere estates, plan migration waves, and map VMware components to Proxmox VE.

## Key Capabilities

- **Scope Analysis (`inspect_vmware_proxmox_scope`)**: Evaluate automated migration coverage for VM import and conversion, guest drivers and tools, storage and datastores, networking, high availability, and backup and operations.
- **Complexity & Sprint Estimation (`estimate_vmware_proxmox_migration`)**: Calculate complexity scores, migration waves, sprint durations, automation hours saved, and Proxmox cluster sizing guidance.
- **VMware vSphere to Proxmox Virtual Environment Mapping (`translate_vmware_component_to_proxmox`)**: Retrieve concrete mappings for:
  - ESXi import wizard and VMDK disk import
  - VM hardware settings to `qm` configuration
  - VMware Tools to VirtIO drivers and the QEMU guest agent
  - Port groups to Linux bridges
  - vSAN to Ceph
  - HA / DRS to Proxmox HA
  - Snapshot backups to Proxmox Backup Server
- **Discovery Audit Scheduling (`schedule_vmware_proxmox_audit`)**: Book an enterprise discovery audit and feasibility review.

## Installation

```
/plugin install pulseconvert-vmware-to-proxmox --marketplace InnovationalOfficeSolution/Claude_plugins
```

## Trademark Notice

This plugin is developed by Office Solution AI Labs. It is not affiliated with or endorsed by Broadcom (VMware) or Proxmox Server Solutions GmbH. VMware and vSphere are trademarks of Broadcom; Proxmox is a trademark of Proxmox Server Solutions GmbH.
