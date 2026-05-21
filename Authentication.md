# Authentication

homepilot-proxmox-mcp uses a **dual-token authentication model** that separates read-only access from privileged operations, following the principle of least privilege.

## Token Model

| Token | PVE Role | Purpose | Used For |
|-------|----------|---------|----------|
| **Monitor** | `PVEAuditor` (read-only) | Safe enumeration and status queries | Listing VMs, node status, storage info, metrics |
| **Admin** | `PVEAdmin` or `Administrator` | Destructive/elevated operations | Creating, starting, stopping, deleting, modifying resources |

### How It Works

1. **Read-only tools** always use the monitor token — these are safe even if the MCP client has no restrictions.
2. **Elevated tools** use the admin token, but **only when**:
   - `PROXMOX_ALLOW_ELEVATED=true` is set in environment
   - The caller passes `confirm=true` to the tool
3. If `PROXMOX_ALLOW_ELEVATED=false` (default), elevated tools return a clear error message.
4. The `confirm=true` parameter acts as a **second safety gate** — even with elevated enabled, each destructive call must be explicitly confirmed.

### Token Resolution Flow

```
Tool call → Is it read-only?
  ├─ Yes → Use monitor token (PVEAuditor)
  └─ No  → Is PROXMOX_ALLOW_ELEVATED=true?
       ├─ No  → Return error: "Elevated operations not allowed"
       └─ Yes → Is confirm=true?
            ├─ No  → Return error: "confirm=true required"
            └─ Yes → Use admin token (PVEAdmin)
```

## Creating API Tokens in Proxmox VE

### 1. Create the Monitor User and Token

In the PVE web UI or via API:

**Option A: Dedicated user (recommended)**

```bash
# Create a monitoring user
pveum user add monitor@pve -comment "MCP read-only monitor"

# Assign PVEAuditor role at root
pveum acl modify / -users monitor@pve -roles PVEAuditor

# Create the API token
pveum user token add monitor@pve monitoring -privsep 0
```

**Option B: Existing user**

```bash
# Create token on existing user
pveum user token add admin@pve monitoring -privsep 0
```

Record the **token secret** — it's only shown once.

### 2. Create the Admin Token

```bash
# Using existing admin user — create a dedicated token
pveum user token add root@pam admin -privsep 0

# Or create a dedicated admin user
pveum user add mcp-admin@pve -comment "MCP admin operations"
pveum acl modify / -users mcp-admin@pve -roles PVEAdmin
pveum user token add mcp-admin@pve admin -privsep 0
```

### Token ID Format

Token IDs use the format `user@realm!tokenid`:

| Example | User | Realm | Token Name |
|---------|------|-------|------------|
| `monitor@pve!monitoring` | monitor | pve | monitoring |
| `admin@pve!admin` | admin | pve | admin |
| `root@pam!mcp-token` | root | pam | mcp-token |

### Privilege Separation (`privsep`)

| `privsep` | Behavior |
|-----------|----------|
| `0` | Token inherits all user permissions (recommended for MCP) |
| `1` | Token has separate permissions — must be assigned independently |

For MCP usage, `privsep=0` is recommended because the dual-token model provides separation at the MCP level.

## Least-Privilege Setup

### Minimal Read-Only (PVEAuditor)

For environments where you only need monitoring:

```
PROXMOX_MONITOR_TOKEN_ID=monitor@pve!monitoring
PROXMOX_MONITOR_TOKEN_SECRET=<secret>
PROXMOX_ADMIN_TOKEN_ID=monitor@pve!monitoring   # Same token — no elevated ops
PROXMOX_ADMIN_TOKEN_SECRET=<secret>
PROXMOX_ALLOW_ELEVATED=false
```

This setup only uses the monitor token. Elevated tools will be rejected.

### Standard Setup (Recommended)

Separate tokens with elevated ops enabled:

```
PROXMOX_MONITOR_TOKEN_ID=monitor@pve!monitoring
PROXMOX_MONITOR_TOKEN_SECRET=<monitor-secret>
PROXMOX_ADMIN_TOKEN_ID=admin@pve!admin
PROXMOX_ADMIN_TOKEN_SECRET=<admin-secret>
PROXMOX_ALLOW_ELEVATED=true
```

### Restricted Admin (Specific Permissions)

Create a custom role with only the permissions you need:

```bash
# Create a custom role
pveum role add MCPAdmin -privs "VM.PowerMgmt VM.Console VM.Snapshot VM.Monitor VM.Config.Disk"

# Assign to admin user
pveum acl modify / -users mcp-admin@pve -roles MCPAdmin
```

## Security Considerations

- **Never commit token secrets** to git or configuration files in version control
- Store secrets in environment variables or a secrets manager
- The `PROXMOX_ENDPOINTS_FILE` path requires `chmod 600` — the server will refuse to load files with permissive permissions
- See [[Security]] for full security documentation