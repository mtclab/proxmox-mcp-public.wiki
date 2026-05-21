# Zabbix Integration

Monitoring Proxmox VE clusters with Zabbix using proxmox-mcp.

## Overview

Proxmox VE bare-metal nodes reject SSH (`PermitRootLogin=no`), making traditional zabbix-agent2 impossible on PVE hosts. Instead, use **HTTP agent** items in Zabbix that query the PVE API directly through proxmox-mcp.

## Setup

### 1. Create PVE API Token

On the Proxmox node:

```bash
pveum user add monitor@pve --comment "Zabbix monitoring"
pveum role add PVEAuditor -privs "VM.Audit VM.Monitor Datastore.Audit Sys.Audit"
pveum aclmod / --users monitor@pve --roles PVEAuditor
pveum user token add monitor@pve zabbix --privsep 0
# Token format: monitor@pve!zabbix=uuid-here
```

### 2. Configure Zabbix HTTP Agent Items

For each PVE node, create a host in Zabbix and add HTTP agent items:

| Item | URL | Description |
|------|-----|-------------|
| PVE Node Status | `/api2/json/nodes/{HOST.NAME}/status` | CPU, memory, uptime |
| PVE VM List | `/api2/json/nodes/{HOST.NAME}/qemu` | Running VMs |
| PVE LXC List | `/api2/json/nodes/{HOST.NAME}/lxc` | Running containers |
| PVE Storage | `/api2/json/nodes/{HOST.NAME}/storage` | Storage usage |
| PVE Cluster Status | `/api2/json/cluster/status` | Cluster health |

Configuration:
- **URL**: `https://{HOST.NAME}:8006{URL}`
- **Headers**: `Authorization: PVEAPIToken=monitor@pve!zabbix=uuid`
- **SSL verify**: Disable for self-signed certs

### 3. zabbix-agent2 on VMs/LXCs

Guest VMs and LXCs running on PVE can use regular zabbix-agent2:

```bash
apt install zabbix-agent2
# /etc/zabbix/zabbix_agent2.conf
Server=<zabbix-server-ip>
ServerActive=<zabbix-server-ip>
systemctl restart zabbix-agent2
```

## 3-Node Cluster Example

```
PVE Cluster (api-only)          Zabbix Server
┌─────────────────┐             ┌──────────────┐
│  pve1 (LXC host) │◄─────────│              │
│  pve2 (VM host)  │◄─ HTTP ──│  Zabbix       │
│  pve3 (VM host)  │◄─ agent ─│  (PostgreSQL) │
└─────────────────┘             └──────┬───────┘
                                       │
                              ┌────────┼────────┐
                              │        │        │
                              ▼        ▼        ▼
                           Host     Host     Host
                           (agent2) (agent2) (agent2)
```

## Monitoring Checklist

- [ ] PVE API token created with least-privilege role
- [ ] Zabbix hosts created for each PVE node
- [ ] HTTP agent items configured with PVE API URLs
- [ ] SSL verification disabled for self-signed certs
- [ ] zabbix-agent2 installed on all guest VMs/LXCs
- [ ] Triggers configured for CPU, memory, disk thresholds
- [ ] Actions configured for alerting (email, webhook)

## See Also

- **[[Authentication]]** — PVE token creation details
- **[[Security]]** — SSRF guard and audit considerations