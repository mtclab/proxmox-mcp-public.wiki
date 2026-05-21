# homepilot-proxmox-mcp

A Python MCP (Model Context Protocol) server providing **full Proxmox VE API coverage** — VMs, LXC containers, storage, networking, cluster management, and more — through a secure, dual-token authentication model.

> **Note:** This package is **not on PyPI**. Install via git clone + editable install (see [[Installation]]).

## Features

- **150+ MCP tools** covering the complete PVE API
- **Dual-token auth** — read-only monitor token + admin token for elevated operations
- **Read-only by default** — elevated operations require `PROXMOX_ALLOW_ELEVATED=true` AND `confirm=true`
- **Multi-cluster support** — connect to multiple Proxmox clusters from a single instance
- **Auto node discovery** — queries `/nodes`, never assumes node names
- **SSL flexible** — `verify=True/False/path/to/ca.pem`
- **Task tracking** — UPID polling with exit status checking
- **Error aware** — handles PVE 595 errors, SSL mismatches, token permission errors
- **SSRF guard** — validates URLs, blocks private/internal IP resolution
- **Command allowlist** — restrict `exec_vm` and `node_execute` commands via configurable allowlist
- **Audit-ready** — all elevated operations require explicit confirmation

## Quick Install

```bash
git clone https://github.com/mtclab/proxmox-mcp-public.git
cd proxmox-mcp-public
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
```

Then configure your MCP client (Claude Desktop, Cursor, etc.):

```json
{
  "mcpServers": {
    "proxmox": {
      "command": "homepilot-proxmox-mcp",
      "env": {
        "PROXMOX_URL": "https://pve.example.local:8006",
        "PROXMOX_VERIFY": "false",
        "PROXMOX_MONITOR_TOKEN_ID": "monitor@pve!monitoring",
        "PROXMOX_MONITOR_TOKEN_SECRET": "your-monitor-secret",
        "PROXMOX_ADMIN_TOKEN_ID": "admin@pve!admin",
        "PROXMOX_ADMIN_TOKEN_SECRET": "your-admin-secret",
        "PROXMOX_ALLOW_ELEVATED": "false"
      }
    }
  }
}
```

## Docker

```bash
docker run -d \
  -e PROXMOX_URL=https://pve.example.local:8006 \
  -e PROXMOX_VERIFY=false \
  -e PROXMOX_MONITOR_TOKEN_ID='monitor@pve!monitoring' \
  -e PROXMOX_MONITOR_TOKEN_SECRET='secret' \
  -e PROXMOX_ADMIN_TOKEN_ID='admin@pve!admin' \
  -e PROXMOX_ADMIN_TOKEN_SECRET='secret' \
  -e PROXMOX_ALLOW_ELEVATED=true \
  ghcr.io/mtclab/proxmox-mcp:latest
```

## Screenshots

| | |
|---|---|
| ![PVE Dashboard](images/pve-dashboard.png) | ![PVE Datacenter](images/pve-datacenter.png) |
| ![PVE Login](images/pve-login.png) | ![HomePilot Resources](images/pve-homepilot-resources.png) |
| ![HomePilot App](images/homepilot-app.png) | ![HomePilot via Proxy](images/homepilot-via-proxy.png) |
| ![Zabbix Login](images/zabbix-login.png) | ![Zabbix via Proxy](images/zabbix-via-proxy.png) |

## Wiki Pages

- **[[Installation]]** — git clone, Docker, configuration, Proxmox token setup, MCP client config
- **[[Authentication]]** — Dual-token model, least-privilege setup, token creation in PVE
- **[[Security]]** — SSRF guard, command allowlist, confirm mechanism, audit considerations
- **[[API Reference]]** — Tool categories, read-only vs elevated, task tracking

## Architecture

```
proxmox_mcp/
├── server.py          # MCP server, tool registration (150+ tools)
├── client.py          # PVE API client (dual token, node discovery, SSL)
├── config.py          # Environment config, multi-endpoint, validation
├── multi_client.py    # Multi-cluster orchestration
├── discovery.py        # Read-only discovery tools
├── lifecycle.py        # VM/LXC create/start/stop/delete/migrate
├── templates.py        # Template catalog, download, upload
├── snapshots.py        # Snapshot management
├── backups.py          # Backup/restore
├── networking.py       # Network interface management
├── permissions.py      # ACL, roles, users, tokens, groups
├── storage.py          # Storage pools, ISOs, volumes
├── firewall.py         # Cluster/node/VM firewall rules, IPSets, aliases
├── ha.py               # HA groups, resources, rules
├── ceph.py             # Ceph status, pools, OSDs, MDS, MGR
├── sdn.py              # SDN zones, VNets, subnets, controllers
├── nodes.py            # Node status, services, DNS, tasks
├── access.py           # Domains, TFA, tickets
├── apt.py              # APT repositories, updates, changelogs
├── notifications.py    # Notification endpoints, matchers
├── replication.py      # Replication jobs
├── pools.py            # Resource pools
├── hardware.py         # PCI/USB mappings
├── mapping.py           # Directory mappings
├── metrics.py          # Metric server configuration
├── tasks.py            # Task tracking, UPID parsing
├── console.py          # VNC/SPICE/termproxy
├── cloudinit.py        # Cloud-init configuration
├── certificates.py     # ACME, custom certificates
├── capabilities.py      # QEMU capabilities, CPU models
├── disks.py             # Disk management, SMART, ZFS, LVM
├── exceptions.py        # Custom exceptions
└── utils.py            # confirm_required, node_resolver, SSRF guard, validation
```

## Links

- **Source**: [github.com/mtclab/proxmox-mcp-public](https://github.com/mtclab/proxmox-mcp-public)
- **PVE API Docs**: [pve.proxmox.com/pve-docs/api-viewer](https://pve.proxmox.com/pve-docs/api-viewer/index.html)
- **PVE API Wiki**: [pve.proxmox.com/wiki/Proxmox_VE_API](https://pve.proxmox.com/wiki/Proxmox_VE_API)

## License

MIT