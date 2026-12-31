---
name: vmware-to-proxmox
description: Assess, estimate, and map VMware vSphere estates — ESXi virtual machines, VMDK disks, vSAN / VMFS datastores, vSwitch and NSX networking, VMware Tools, HA/DRS, and snapshot backups — to Proxmox Virtual Environment (KVM/QEMU VMs, VirtIO and QEMU guest agent, Ceph or ZFS storage, Linux bridges / SDN, Proxmox HA, Proxmox Backup Server). Use for VMware exits to Proxmox.
---

# VMware to Proxmox Migration Assistant

Use the bundled `vmware-to-proxmox` MCP server tools whenever the user asks about scoping, estimating, or planning a move from VMware vSphere to Proxmox Virtual Environment.

## Available MCP Tools

1. `inspect_vmware_proxmox_scope`
   - Use for questions about migration coverage for VM conversion, guest drivers and tools, storage and datastores, networking, high availability, and backup.
   - Optional: `focus_area`, one of the areas the tool lists: VM conversion, guest drivers and tools, storage and datastores, networking, high availability, backup and operations, or all areas.

2. `estimate_vmware_proxmox_migration`
   - Use when the user provides VM / host counts or storage size, or asks for complexity scores, migration waves, sprint durations, automation hours saved, or Proxmox cluster sizing.
   - Required `vm_count` (integer).
   - Optional: `host_count`, `storage_tb`, `windows_vm_count`, `uses_vsan`, `uses_nsx`.

3. `translate_vmware_component_to_proxmox`
   - Use for concrete VMware-to-Proxmox mappings and examples.
   - Required `feature_name` (string), one of the features the tool lists: moving ESXi VMs to Proxmox VE, VMDK disks, VM hardware settings, VMware Tools to VirtIO, port groups to Linux bridges, vSAN to Ceph, HA/DRS to Proxmox HA, or backups to Proxmox Backup Server.

4. `schedule_vmware_proxmox_audit`
   - Books an enterprise discovery audit. Only call when the user explicitly requests it and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
