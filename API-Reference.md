# API Reference

homepilot-proxmox-mcp exposes **150+ MCP tools** organized into functional categories. This page documents the categories, tool naming conventions, and the distinction between read-only and elevated tools.

## Tool Categories

### Virtual Machines (QEMU)

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_list_vms` | Read | List all VMs in cluster |
| `proxmox_vm_info` | Read | Detailed VM information |
| `proxmox_vm_metrics` | Read | VM RRD metrics |
| `proxmox_vm_pending_config` | Read | Pending VM config changes |
| `proxmox_vm_migrate_preconditions` | Read | Check migration prerequisites |
| `proxmox_vm_feature_check` | Read | Check VM feature support |
| `proxmox_create_vm` | Elevated | Create a new VM |
| `proxmox_configure_vm` | Elevated | Update VM configuration |
| `proxmox_update_vm_config` | Elevated | Update VM config (advanced kwargs) |
| `proxmox_start_vm` | Elevated | Start a VM |
| `proxmox_stop_vm` | Elevated | Stop (power off) a VM |
| `proxmox_shutdown_vm` | Elevated | Graceful shutdown |
| `proxmox_reboot_vm` | Elevated | Reboot a VM |
| `proxmox_reset_vm` | Elevated | Hardware reset a VM |
| `proxmox_suspend_vm` | Elevated | Suspend to RAM |
| `proxmox_resume_vm` | Elevated | Resume suspended VM |
| `proxmox_delete_vm` | Elevated | Delete a VM |
| `proxmox_clone_vm` | Elevated | Clone a VM |
| `proxmox_migrate_vm` | Elevated | Live/offline migrate VM |
| `proxmox_resize_vm` | Elevated | Resize VM disk |
| `proxmox_move_vm_disk` | Elevated | Move VM disk to different storage |
| `proxmox_send_vm_key` | Elevated | Send key press to VM |
| `proxmox_exec_vm` | Elevated | Execute command via QEMU Guest Agent |
| `proxmox_vm_monitor_command` | Elevated | Send raw QEMU monitor command (DANGEROUS) |
| `proxmox_regenerate_cloudinit` | Elevated | Regenerate cloud-init drive |
| `proxmox_set_cloudinit` | Elevated | Set cloud-init parameters |

### LXC Containers

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_list_lxc` | Read | List all LXC containers |
| `proxmox_lxc_info` | Read | Detailed LXC information |
| `proxmox_lxc_metrics` | Read | LXC metrics |
| `proxmox_lxc_interfaces` | Read | LXC network interfaces |
| `proxmox_lxc_pending_config` | Read | Pending LXC config changes |
| `proxmox_lxc_migrate_preconditions` | Read | Check migration prerequisites |
| `proxmox_lxc_feature_check` | Read | Check LXC feature support |
| `proxmox_create_lxc` | Elevated | Create LXC container |
| `proxmox_configure_lxc` | Elevated | Update LXC configuration |
| `proxmox_start_lxc` | Elevated | Start container |
| `proxmox_stop_lxc` | Elevated | Stop container |
| `proxmox_shutdown_lxc` | Elevated | Graceful shutdown |
| `proxmox_reboot_lxc` | Elevated | Reboot container |
| `proxmox_suspend_lxc` | Elevated | Suspend container |
| `proxmox_resume_lxc` | Elevated | Resume suspended container |
| `proxmox_delete_lxc` | Elevated | Delete container |
| `proxmox_clone_lxc` | Elevated | Clone container |
| `proxmox_migrate_lxc` | Elevated | Migrate container |
| `proxmox_resize_lxc` | Elevated | Resize container disk |
| `proxmox_move_lxc_volume` | Elevated | Move container volume |

### Nodes

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_list_nodes` | Read | List cluster nodes |
| `proxmox_node_status` | Read | Node status summary |
| `proxmox_get_node_detailed_status` | Read | Detailed node status |
| `proxmox_node_config` | Read | Node configuration |
| `proxmox_node_metrics` | Read | Node RRD metrics |
| `proxmox_node_dns` | Read | Node DNS settings |
| `proxmox_node_hosts` | Read | Node /etc/hosts |
| `proxmox_node_version` | Read | PVE version on node |
| `proxmox_node_journal` | Read | Journal log entries |
| `proxmox_node_syslog` | Read | Syslog entries |
| `proxmox_node_netstat` | Read | Network interface counters |
| `proxmox_list_services` | Read | List node services |
| `proxmox_service_state` | Read | Service state |
| `proxmox_list_tasks` | Read | List recent tasks |
| `proxmox_task_status` | Read | Task status |
| `proxmox_task_log` | Read | Task log entries |
| `proxmox_update_node_config` | Elevated | Update node config |
| `proxmox_update_dns` | Elevated | Update DNS settings |
| `proxmox_update_hosts` | Elevated | Update /etc/hosts |
| `proxmox_reboot_node` | Elevated | Reboot node |
| `proxmox_shutdown_node` | Elevated | Shutdown node |
| `proxmox_start_service` | Elevated | Start service |
| `proxmox_stop_service` | Elevated | Stop service |
| `proxmox_restart_service` | Elevated | Restart service |
| `proxmox_start_all` | Elevated | Start all guests on node |
| `proxmox_stop_all` | Elevated | Stop all guests on node |
| `proxmox_suspend_all` | Elevated | Suspend all VMs on node |
| `proxmox_migrate_all` | Elevated | Migrate all guests off node |
| `proxmox_node_execute` | Elevated | Execute command on node (DANGEROUS) |

### Storage

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_list_storage` | Read | List storage pools |
| `proxmox_get_storage` | Read | Detailed storage info |
| `proxmox_get_storage_on_node` | Read | Storage info on node |
| `proxmox_storage_content` | Read | List storage content |
| `proxmox_storage_status` | Read | Storage usage status |
| `proxmox_storage_metrics` | Read | Storage RRD metrics |
| `proxmox_list_isos` | Read | List ISOs in storage |
| `proxmox_list_storage_templates` | Read | List templates in storage |
| `proxmox_get_volume_info` | Read | Detailed volume info |
| `proxmox_storage_identity` | Read | Storage identity info |
| `proxmox_create_storage` | Elevated | Create storage pool |
| `proxmox_update_storage` | Elevated | Update storage config |
| `proxmox_delete_storage` | Elevated | Delete storage pool |
| `proxmox_upload_iso` | Elevated | Upload ISO file |
| `proxmox_upload_template` | Elevated | Upload template file |
| `proxmox_allocate_disk` | Elevated | Allocate disk image |
| `proxmox_copy_volume` | Elevated | Copy volume |
| `proxmox_delete_volume` | Elevated | Delete volume |
| `proxmox_update_volume_attributes` | Elevated | Update volume attributes |

### Cluster

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_cluster_status` | Read | Cluster quorum and health |
| `proxmox_cluster_config` | Read | Corosync config |
| `proxmox_cluster_config_nodes` | Read | Cluster node list |
| `proxmox_cluster_config_qdevice` | Read | QDevice status |
| `proxmox_cluster_options` | Read | Datacenter options |
| `proxmox_cluster_log` | Read | Cluster log entries |
| `proxmox_cluster_resources` | Read | List cluster resources |
| `proxmox_update_cluster_options` | Elevated | Update datacenter options |
| `proxmox_generate_cluster_config` | Elevated | Generate join config (DANGEROUS) |
| `proxmox_remove_cluster_node` | Elevated | Remove node from cluster |

### Snapshots

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_list_snapshots` | Read | List VM/LXC snapshots |
| `proxmox_snapshot_config` | Read | Snapshot configuration |
| `proxmox_create_snapshot` | Elevated | Create snapshot |
| `proxmox_delete_snapshot` | Elevated | Delete snapshot |
| `proxmox_rollback_snapshot` | Elevated | Rollback to snapshot |
| `proxmox_update_snapshot_config` | Elevated | Update snapshot description |

### Backups

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_backup_info_index` | Read | Backup info index |
| `proxmox_backup_info_not_backed_up` | Read | Guests not in any backup job |
| `proxmox_backup_job_included_volumes` | Read | Backup job volumes |
| `proxmox_list_backup_jobs` | Read | List scheduled backup jobs |
| `proxmox_get_backup_job` | Read | Get backup job config |
| `proxmox_list_backups` | Read | List backups in storage |
| `proxmox_extract_backup_config` | Read | Extract backup config |
| `proxmox_create_backup` | Elevated | Create backup |
| `proxmox_create_backup_job` | Elevated | Create scheduled backup job |
| `proxmox_update_backup_job` | Elevated | Update backup job |
| `proxmox_delete_backup_job` | Elevated | Delete backup job |
| `proxmox_restore_backup` | Elevated | Restore from backup |
| `proxmox_prune_backups` | Elevated | Prune old backups |
| `proxmox_file_restore_list` | Read | List PBS restore entries |
| `proxmox_file_restore_download` | Read | Download file from PBS backup |

### Networking

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_list_network` | Read | List network interfaces |
| `proxmox_list_bridges` | Read | List network bridges |
| `proxmox_get_network_interface` | Read | Interface details |
| `proxmox_create_network` | Elevated | Create network interface |
| `proxmox_update_network` | Elevated | Update network interface |
| `proxmox_delete_network` | Elevated | Delete network interface |
| `proxmox_revert_network` | Elevated | Revert pending network changes |

### Firewall

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_list_cluster_firewall_rules` | Read | List cluster firewall rules |
| `proxmox_list_cluster_firewall_aliases` | Read | List cluster firewall aliases |
| `proxmox_list_cluster_firewall_ipsets` | Read | List cluster firewall IPSets |
| `proxmox_list_cluster_firewall_ipset_content` | Read | List IPSet entries |
| `proxmox_list_cluster_firewall_macros` | Read | List firewall macros |
| `proxmox_list_cluster_firewall_refs` | Read | List firewall references |
| `proxmox_get_cluster_firewall_rule` | Read | Get specific cluster rule |
| `proxmox_get_cluster_firewall_alias` | Read | Get cluster alias |
| `proxmox_get_cluster_firewall_options` | Read | Cluster firewall options |
| `proxmox_create_cluster_firewall_rule` | Elevated | Create cluster firewall rule |
| `proxmox_update_cluster_firewall_rule` | Elevated | Update cluster firewall rule |
| `proxmox_delete_cluster_firewall_rule` | Elevated | Delete cluster firewall rule |
| `proxmox_create_cluster_firewall_alias` | Elevated | Create cluster alias |
| `proxmox_update_cluster_firewall_alias` | Elevated | Update cluster alias |
| `proxmox_delete_cluster_firewall_alias` | Elevated | Delete cluster alias |
| `proxmox_create_cluster_firewall_ipset` | Elevated | Create cluster IPSet |
| `proxmox_add_cluster_firewall_ipset_entry` | Elevated | Add IPSet entry |
| `proxmox_delete_cluster_firewall_ipset_entry` | Elevated | Remove IPSet entry |
| `proxmox_set_cluster_firewall_options` | Elevated | Set cluster firewall options |
| `proxmox_list_vm_firewall_*` | Read | VM firewall listing |
| `proxmox_create_vm_firewall_*` | Elevated | VM firewall create |
| `proxmox_update_vm_firewall_*` | Elevated | VM firewall update |
| `proxmox_delete_vm_firewall_*` | Elevated | VM firewall delete |
| `proxmox_list_node_firewall_*` | Read | Node firewall listing |
| `proxmox_create_node_firewall_rule` | Elevated | Create node firewall rule |
| `proxmox_delete_node_firewall_rule` | Elevated | Delete node firewall rule |

### ACL, Users, Roles, Groups, Tokens

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_list_acl` | Read | List ACL rules |
| `proxmox_check_permissions` | Read | Check effective permissions |
| `proxmox_list_roles` | Read | List roles |
| `proxmox_get_role` | Read | Get role details |
| `proxmox_list_users` | Read | List users |
| `proxmox_get_user` | Read | Get user details |
| `proxmox_list_groups` | Read | List groups |
| `proxmox_get_group` | Read | Get group details |
| `proxmox_list_tokens` | Read | List API tokens for user |
| `proxmox_get_token` | Read | Get token details |
| `proxmox_list_tfa` | Read | List TFA configurations |
| `proxmox_set_acl` | Elevated | Set ACL rules |
| `proxmox_delete_acl` | Elevated | Delete ACL rules |
| `proxmox_create_user` | Elevated | Create PVE user |
| `proxmox_update_user` | Elevated | Update PVE user |
| `proxmox_delete_user` | Elevated | Delete PVE user |
| `proxmox_change_password` | Elevated | Change user password |
| `proxmox_create_role` | Elevated | Create role |
| `proxmox_update_role` | Elevated | Update role |
| `proxmox_delete_role` | Elevated | Delete role |
| `proxmox_create_group` | Elevated | Create group |
| `proxmox_update_group` | Elevated | Update group |
| `proxmox_delete_group` | Elevated | Delete group |
| `proxmox_create_token` | Elevated | Create API token |
| `proxmox_update_token` | Elevated | Update token |
| `proxmox_delete_token` | Elevated | Delete token |
| `proxmox_add_tfa_entry` | Elevated | Add TFA entry |
| `proxmox_delete_tfa_entry` | Elevated | Delete TFA entry |
| `proxmox_unlock_tfa` | Elevated | Unlock TFA auth |
| `proxmox_create_ticket` | Read | Create auth ticket |

### HA (High Availability)

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_ha_status` | Read | HA manager status |
| `proxmox_ha_manager_status` | Read | HA manager detailed status |
| `proxmox_list_ha_groups` | Read | List HA groups |
| `proxmox_get_ha_group` | Read | Get HA group config |
| `proxmox_list_ha_resources` | Read | List HA resources |
| `proxmox_get_ha_resource` | Read | Get HA resource config |
| `proxmox_list_ha_rules` | Read | List HA rules |
| `proxmox_get_ha_rule` | Read | Get HA rule config |
| `proxmox_create_ha_resource` | Elevated | Create HA resource |
| `proxmox_update_ha_resource` | Elevated | Update HA resource |
| `proxmox_delete_ha_resource` | Elevated | Delete HA resource |
| `proxmox_migrate_ha_resource` | Elevated | Migrate HA resource |
| `proxmox_relocate_ha_resource` | Elevated | Relocate HA resource |
| `proxmox_create_ha_group` | Elevated | Create HA group |
| `proxmox_update_ha_group` | Elevated | Update HA group |
| `proxmox_delete_ha_group` | Elevated | Delete HA group |
| `proxmox_create_ha_rule` | Elevated | Create HA rule |
| `proxmox_update_ha_rule` | Elevated | Update HA rule |
| `proxmox_delete_ha_rule` | Elevated | Delete HA rule |
| `proxmox_arm_ha` | Elevated | Arm HA manager |
| `proxmox_disarm_ha` | Elevated | Disarm HA manager |

### Ceph

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_ceph_status` | Read | Ceph cluster status |
| `proxmox_ceph_metadata` | Read | Ceph cluster metadata |
| `proxmox_ceph_flags` | Read | Ceph cluster flags |
| `proxmox_ceph_log` | Read | Ceph log on node |
| `proxmox_list_ceph_osd` | Read | List Ceph OSDs |
| `proxmox_list_ceph_mon` | Read | List Ceph monitors |
| `proxmox_list_ceph_mgr` | Read | List Ceph managers |
| `proxmox_list_ceph_mds_*` | Read | Ceph MDS detail |
| `proxmox_list_ceph_pools` | Read | List Ceph pools |
| `proxmox_get_ceph_pool` | Read | Get Ceph pool details |
| `proxmox_ceph_pool_status` | Read | Ceph pool status |
| `proxmox_ceph_cfg_*` | Read | Ceph configuration |
| `proxmox_ceph_crush` | Read | CRUSH map |
| `proxmox_init_ceph` | Elevated | Initialize Ceph on node |
| `proxmox_create_ceph_osd` | Elevated | Create Ceph OSD |
| `proxmox_destroy_ceph_osd` | Elevated | Destroy Ceph OSD |
| `proxmox_ceph_osd_in` | Elevated | Mark OSD in |
| `proxmox_ceph_osd_out` | Elevated | Mark OSD out |
| `proxmox_ceph_osd_scrub` | Elevated | Scrub OSD |
| `proxmox_create_ceph_mon` | Elevated | Create Ceph monitor |
| `proxmox_destroy_ceph_mon` | Elevated | Destroy monitor |
| `proxmox_create_ceph_mgr` | Elevated | Create Ceph MGR |
| `proxmox_destroy_ceph_mgr` | Elevated | Destroy MGR |
| `proxmox_create_ceph_mds` | Elevated | Create Ceph MDS |
| `proxmox_destroy_ceph_mds` | Elevated | Destroy MDS |
| `proxmox_create_ceph_pool` | Elevated | Create Ceph pool |
| `proxmox_destroy_ceph_pool` | Elevated | Destroy pool |
| `proxmox_update_ceph_pool` | Elevated | Update pool |
| `proxmox_set_ceph_flag` | Elevated | Set Ceph flag |
| `proxmox_restart_ceph` | Elevated | Restart Ceph services |
| `proxmox_stop_ceph` | Elevated | Stop Ceph services |
| `proxmox_start_ceph` | Elevated | Start Ceph services |

### SDN (Software-Defined Networking)

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_list_sdn_zones` | Read | List SDN zones |
| `proxmox_get_sdn_zone` | Read | Get SDN zone config |
| `proxmox_list_sdn_vnets` | Read | List SDN VNets |
| `proxmox_get_sdn_vnet` | Read | Get VNet config |
| `proxmox_list_sdn_subnets` | Read | List subnets in VNet |
| `proxmox_list_sdn_controllers` | Read | List SDN controllers |
| `proxmox_list_sdn_dns` | Read | List SDN DNS |
| `proxmox_list_sdn_ipams` | Read | List SDN IPAMs |
| `proxmox_list_sdn_fabrics` | Read | List SDN fabrics |
| `proxmox_sdn_dry_run` | Read | Preview pending changes |
| `proxmox_create_sdn_zone` | Elevated | Create SDN zone |
| `proxmox_update_sdn_zone` | Elevated | Update SDN zone |
| `proxmox_delete_sdn_zone` | Elevated | Delete SDN zone |
| `proxmox_create_sdn_vnet` | Elevated | Create VNet |
| `proxmox_update_sdn_vnet` | Elevated | Update VNet |
| `proxmox_delete_sdn_vnet` | Elevated | Delete VNet |
| `proxmox_create_sdn_subnet` | Elevated | Create subnet |
| `proxmox_delete_sdn_subnet` | Elevated | Delete subnet |
| `proxmox_create_sdn_controller` | Elevated | Create SDN controller |
| `proxmox_delete_sdn_controller` | Elevated | Delete controller |
| `proxmox_apply_sdn` | Elevated | Apply pending SDN changes |
| `proxmox_sdn_rollback` | Elevated | Rollback pending SDN changes |

### Templates & ISOs

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_list_templates` | Read | List appliance templates |
| `proxmox_list_storage_templates` | Read | List downloaded templates |
| `proxmox_list_isos` | Read | List ISOs |
| `proxmox_download_template` | Elevated | Download template from URL |
| `proxmox_upload_iso` | Elevated | Upload ISO file |
| `proxmox_upload_template` | Elevated | Upload template file |

### Pools

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_list_pools` | Read | List resource pools |
| `proxmox_get_pool` | Read | Get pool details |
| `proxmox_create_pool` | Elevated | Create pool |
| `proxmox_update_pool` | Elevated | Update pool |
| `proxmox_delete_pool` | Elevated | Delete pool |

### Replication

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_list_replication` | Read | List replication jobs |
| `proxmox_get_replication` | Read | Get replication job config |
| `proxmox_get_replication_status` | Read | Replication job status |
| `proxmox_get_replication_log` | Read | Replication job log |
| `proxmox_create_replication` | Elevated | Create replication job |
| `proxmox_update_replication` | Elevated | Update replication job |
| `proxmox_delete_replication` | Elevated | Delete replication job |
| `proxmox_schedule_replication` | Elevated | Schedule replication now |

### Disks & Filesystems

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_list_disks` | Read | List local disks |
| `proxmox_get_disk_smart` | Read | Get disk SMART data |
| `proxmox_list_zfs` | Read | List ZFS pools |
| `proxmox_zfs_detail` | Read | Get ZFS pool details |
| `proxmox_zfs_create` | Elevated | Create ZFS pool |
| `proxmox_zfs_destroy` | Elevated | Destroy ZFS pool |
| `proxmox_list_lvm` | Read | List LVM volume groups |
| `proxmox_lvm_detail` | Read | Get LVM VG details |
| `proxmox_lvm_create` | Elevated | Create LVM VG |
| `proxmox_lvm_destroy` | Elevated | Destroy LVM VG |
| `proxmox_list_lvmthin` | Read | List LVM thin pools |
| `proxmox_get_lvmthin_detail` | Read | LVM thin pool details |
| `proxmox_lvmthin_create` | Elevated | Create LVM thin pool |
| `proxmox_lvmthin_destroy` | Elevated | Destroy LVM thin pool |
| `proxmox_directory_list` | Read | List PVE directory storages |
| `proxmox_get_directory_detail` | Read | Get directory details |
| `proxmox_directory_create` | Elevated | Create directory storage |
| `proxmox_directory_destroy` | Elevated | Destroy directory storage |
| `proxmox_init_gpt` | Elevated | Initialize disk with GPT |
| `proxmox_wipe_disk` | Elevated | Wipe a disk |

### ACME & Certificates

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_list_acme_accounts` | Read | List ACME accounts |
| `proxmox_get_acme_account` | Read | Get ACME account |
| `proxmox_list_acme_plugins` | Read | List ACME plugins |
| `proxmox_list_certificates` | Read | List node certificates |
| `proxmox_acme_meta` | Read | Get ACME directory metadata |
| `proxmox_create_acme_account` | Elevated | Create ACME account |
| `proxmox_update_acme_account` | Elevated | Update ACME account |
| `proxmox_delete_acme_account` | Elevated | Delete ACME account |
| `proxmox_order_acme_certificate` | Elevated | Order ACME certificate |
| `proxmox_renew_acme_certificate` | Elevated | Renew ACME certificate |
| `proxmox_revoke_certificate` | Elevated | Revoke certificate |
| `proxmox_upload_custom_certificate` | Elevated | Upload custom certificate |
| `proxmox_delete_custom_certificate` | Elevated | Delete custom certificate |

### Notifications

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_notification_index` | Read | Notification system index |
| `proxmox_notification_endpoints_index` | Read | Endpoints index |
| `proxmox_list_notification_matchers` | Read | List matchers |
| `proxmox_list_notification_targets` | Read | List targets |
| `proxmox_list_sendmail_endpoints` | Read | List sendmail endpoints |
| `proxmox_list_gotify_endpoints` | Read | List Gotify endpoints |
| `proxmox_list_smtp_endpoints` | Read | List SMTP endpoints |
| `proxmox_list_webhook_endpoints` | Read | List webhook endpoints |
| `proxmox_create_notification_matcher` | Elevated | Create matcher |
| `proxmox_create_sendmail_endpoint` | Elevated | Create sendmail endpoint |
| `proxmox_create_gotify_endpoint` | Elevated | Create Gotify endpoint |
| `proxmox_create_smtp_endpoint` | Elevated | Create SMTP endpoint |
| `proxmox_create_webhook_endpoint` | Elevated | Create webhook endpoint |
| `proxmox_test_notification_target` | Elevated | Send test notification |

### QEMU Guest Agent & Console

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_agent_info` | Read | QEMU Guest Agent info |
| `proxmox_agent_osinfo` | Read | Guest OS info |
| `proxmox_agent_network_interfaces` | Read | Guest network interfaces |
| `proxmox_agent_fsinfo` | Read | Guest filesystem info |
| `proxmox_agent_get_host_name` | Read | Guest hostname |
| `proxmox_agent_get_time` | Read | Guest time |
| `proxmox_agent_get_timezone` | Read | Guest timezone |
| `proxmox_agent_get_users` | Read | Guest users |
| `proxmox_agent_get_vcpus` | Read | Guest vCPU info |
| `proxmox_agent_get_memory_*` | Read | Guest memory info |
| `proxmox_agent_ping` | Elevated | Ping QEMU agent |
| `proxmox_agent_file_read` | Elevated | Read file from VM |
| `proxmox_agent_file_write` | Elevated | Write file to VM |
| `proxmox_agent_exec_status` | Read | Get command exec status |
| `proxmox_agent_set_user_password` | Elevated | Set VM user password |
| `proxmox_agent_shutdown` | Elevated | Shutdown VM via agent |
| `proxmox_agent_fsfreeze*` | Elevated | Freeze/thaw VM filesystems |
| `proxmox_agent_fstrim` | Elevated | TRIM VM filesystem |
| `proxmox_vm_vnc_proxy` | Elevated | Create VNC proxy |
| `proxmox_vm_spice_proxy` | Elevated | Create SPICE proxy |
| `proxmox_vm_termproxy` | Elevated | Create terminal proxy |
| `proxmox_lxc_vnc_proxy` | Elevated | Create LXC VNC proxy |
| `proxmox_lxc_spice_proxy` | Elevated | Create LXC SPICE proxy |
| `proxmox_lxc_termproxy` | Elevated | Create LXC terminal proxy |

## Task Tracking

Many elevated operations (create, delete, migrate, etc.) return a PVE task UPID (Unique Process ID). Use these tools to track progress:

| Tool | Access | Description |
|------|--------|-------------|
| `proxmox_list_tasks` | Read | List recent tasks |
| `proxmox_task_status` | Read | Get task status |
| `proxmox_task_log` | Read | Get task log |
| `proxmox_stop_task` | Elevated | Stop a running task |

## Read-Only vs Elevated

### Read-Only Tools (Monitor Token)

All `list_*`, `get_*`, `info`, `metrics`, `status`, and similar query tools use the monitor token. They cannot modify any PVE resources and are safe to call without restriction.

### Elevated Tools (Admin Token + Confirm Required)

Tools that create, modify, or delete resources require:
1. `PROXMOX_ALLOW_ELEVATED=true` environment variable
2. `confirm=true` parameter in the tool call

The server's `raise_if_not_elevated()` method enforces this at runtime, providing a clear error message if either condition is not met.