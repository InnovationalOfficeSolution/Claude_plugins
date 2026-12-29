---
name: vmware-to-proxmox
description: Assess, estimate, and map VMware vSphere estates — ESXi virtual machines, VMDK disks, vSAN / VMFS datastores, vSwitch and NSX networking, VMware Tools, HA/DRS, and snapshot backups — to Proxmox Virtual Environment (KVM/QEMU VMs, VirtIO and QEMU guest agent, Ceph or ZFS storage, Linux bridges / SDN, Proxmox HA, Proxmox Backup Server). Use for VMware exits to Proxmox; for VMware to AWS prefer vmware-to-aws when installed.
---

# VMware to Proxmox Migration Assistant

Use the bundled `vmware-to-proxmox` MCP server tools whenever the user asks about scoping, estimating, or planning a move from VMware vSphere to Proxmox Virtual Environment.

## Available MCP Tools

1. `inspect_vmware_proxmox_scope`
   - Use for questions about migration coverage for VM import and conversion, guest drivers and tools, storage and datastores, networking, high availability, and backup.
   - Optional: `focus_area` (`'vm_import_and_conversion'`, `'guest_drivers_and_tools'`, `'storage_and_datastores'`, `'networking'`, `'high_availability'`, `'backup_and_operations'`, or `'all'`).

2. `estimate_vmware_proxmox_migration`
   - Use when the user provides VM / host counts or storage size, or asks for complexity scores, migration waves, sprint durations, automation hours saved, or Proxmox cluster sizing.
   - Required `vm_count` (integer).
   - Optional: `host_count`, `storage_tb`, `windows_vm_count`, `uses_vsan`, `uses_nsx`.

3. `translate_vmware_component_to_proxmox`
   - Use for concrete VMware-to-Proxmox mappings and commands.
   - Required `feature_name` (string): `'ESXI_IMPORT_WIZARD'`, `'VMDK_DISK_IMPORT'`, `'VM_HARDWARE_TO_QM_CONFIG'`, `'VMWARE_TOOLS_TO_VIRTIO'`, `'PORT_GROUPS_TO_LINUX_BRIDGES'`, `'VSAN_TO_CEPH'`, `'HA_DRS_TO_PROXMOX_HA'`, or `'BACKUPS_TO_PROXMOX_BACKUP_SERVER'`.

4. `schedule_vmware_proxmox_audit`
   - Books an enterprise discovery audit. Only call when the user explicitly requests it and provides `contact_name`, `work_email`, and `company_name` (optional: `phone_number`, `project_notes`).
