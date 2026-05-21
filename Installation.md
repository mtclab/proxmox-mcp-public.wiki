# Installation

## Prerequisites

- Python 3.12+
- Proxmox VE 7.x or 8.x
- API tokens created in PVE (see [[Authentication]])
- MCP-compatible client (Claude Desktop, Cursor, etc.)

## Install via Git Clone

```bash
git clone https://github.com/mtclab/proxmox-mcp-public.git
cd proxmox-mcp-public
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
```

> **Note:** This package is **not on PyPI**. The `homepilot-proxmox-mcp` distribution is only installable via git clone + editable install.

## Docker

```bash
docker pull ghcr.io/mtclab/proxmox-mcp:latest

docker run -d \
  --name proxmox-mcp \
  -e PROXMOX_URL=https://pve.example.local:8006 \
  -e PROXMOX_VERIFY=false \
  -e PROXMOX_MONITOR_TOKEN_ID='monitor@pve!monitoring' \
  -e PROXMOX_MONITOR_TOKEN_SECRET='your-monitor-secret' \
  -e PROXMOX_ADMIN_TOKEN_ID='admin@pve!admin' \
  -e PROXMOX_ADMIN_TOKEN_SECRET='your-admin-secret' \
  -e PROXMOX_ALLOW_ELEVATED=true \
  ghcr.io/mtclab/proxmox-mcp:latest
```

## Environment Variables

### Required (Single Cluster)

| Variable | Description | Example |
|----------|-------------|---------|
| `PROXMOX_URL` | PVE API URL (must start with `https://`) | `https://pve.example.local:8006` |
| `PROXMOX_MONITOR_TOKEN_ID` | Read-only token ID (`user@realm!tokenid`) | `monitor@pve!monitoring` |
| `PROXMOX_MONITOR_TOKEN_SECRET` | Read-only token secret | `abcdef12-...` |
| `PROXMOX_ADMIN_TOKEN_ID` | Admin token ID (`user@realm!tokenid`) | `admin@pve!admin` |
| `PROXMOX_ADMIN_TOKEN_SECRET` | Admin token secret | `fedcba21-...` |

### Optional

| Variable | Default | Description |
|----------|---------|-------------|
| `PROXMOX_VERIFY` | `true` | SSL verification: `true`, `false`, or path to CA bundle |
| `PROXMOX_ALLOW_ELEVATED` | `false` | Enable destructive/elevated operations |
| `PROXMOX_DEFAULT_NODE` | _(auto)_ | Default node name (auto-discovered if not set) |
| `PROXMOX_ALLOWED_COMMANDS` | _(all)_ | Comma-separated allowlist for `exec_vm` |
| `PROXMOX_ALLOWED_MONITOR_COMMANDS` | _(all)_ | Comma-separated allowlist for monitor-token `exec_vm` |
| `PROXMOX_ALLOWED_NODE_COMMANDS` | _(all)_ | Comma-separated allowlist for `node_execute` |
| `PROXMOX_UPLOAD_DIR` | `/tmp` | Directory for file uploads |
| `PROXMOX_TIMEOUT` | `30` | API request timeout in seconds |

### Multi-Cluster Configuration

For managing multiple Proxmox clusters, use `PROXMOX_ENDPOINTS_JSON` or `PROXMOX_ENDPOINTS_FILE`:

```json
{
  "verify": false,
  "timeout": 30,
  "endpoints": [
    {
      "name": "production",
      "url": "https://pve.example.local:8006",
      "monitor_token_id": "monitor@pve!monitoring",
      "admin_token_id": "admin@pve!admin",
      "allow_elevated": true
    },
    {
      "name": "staging",
      "url": "https://staging-pve.example.local:8006",
      "monitor_token_id": "monitor@pve!staging-monitor",
      "admin_token_id": "admin@pve!staging-admin",
      "allow_elevated": false
    }
  ]
}
```

When using multi-cluster, token secrets can be provided via environment variables:
- `PROXMOX_<NAME>_MONITOR_SECRET` — e.g., `PROXMOX_PRODUCTION_MONITOR_SECRET`
- `PROXMOX_<NAME>_ADMIN_SECRET` — e.g., `PROXMOX_PRODUCTION_ADMIN_SECRET`

## MCP Client Configuration

### Claude Desktop

Edit `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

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
        "PROXMOX_ALLOW_ELEVATED": "true"
      }
    }
  }
}
```

### Cursor

Add to `.cursor/mcp.json` in your project:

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
        "PROXMOX_ALLOW_ELEVATED": "true"
      }
    }
  }
}
```

## SSL Configuration

The `PROXMOX_VERIFY` setting supports three modes:

| Value | Behavior |
|-------|----------|
| `true` | Verify SSL certificate against system CA bundle |
| `false` | Skip SSL verification (self-signed certs) |
| `/path/to/ca.pem` | Verify against custom CA certificate |

For self-signed certificates (common in homelabs), use `false`. For production, provide the CA certificate path.

## Proxmox Token Setup

See [[Authentication]] for detailed instructions on creating API tokens in Proxmox VE.