# Security

homepilot-proxmox-mcp is designed with defense-in-depth. Multiple security layers protect against accidental and malicious operations.

## Security Layers

### 1. Dual-Token Separation

All read-only operations use a **monitor token** with `PVEAuditor` role (least privilege). Only elevated operations use the admin token, and only when explicitly enabled and confirmed.

See [[Authentication]] for full details.

### 2. Confirm Mechanism

Every destructive/elevated tool requires `confirm=true`. This means:

- **The MCP client must explicitly pass `confirm=true`** for each elevated call
- There is no "confirm once, do everything" mode
- Each operation is individually gated

```python
# This will fail:
proxmox_delete_vm(vmid=100, node="pve")

# This will succeed (only if PROXMOX_ALLOW_ELEVATED=true):
proxmox_delete_vm(vmid=100, node="pve", confirm=True)
```

Without `confirm=true`, the tool returns:

```
Operation 'proxmox_delete_vm' requires confirm=true to execute.
This is a destructive operation — pass confirm=true to proceed.
```

### 3. Elevated Operations Gate

`PROXMOX_ALLOW_ELEVATED` is a **global kill switch**:

| Setting | Effect |
|---------|--------|
| `false` (default) | All elevated operations rejected regardless of `confirm` |
| `true` | Elevated operations allowed with `confirm=true` |

Even with `PROXMOX_ALLOW_ELEVATED=true`, each individual call still needs `confirm=true`.

This is enforced in the `ProxmoxClient.raise_if_not_elevated()` method, which checks:

1. Is `config.allow_elevated` true?
2. If not, raises `ProxmoxPermissionError`

### 4. SSRF Protection

The server validates PVE URLs to prevent Server-Side Request Forgery:

- URL **must** use `https://` scheme
- Hostname **must not** resolve to a private/internal IP address:
  - `10.0.0.0/8`
  - `172.16.0.0/12`
  - `192.168.0.0/16`
  - `127.0.0.0/8`
  - `169.254.0.0/16`
  - `::1/128`
  - `fd00::/8`
  - `fe80::/10`
- DNS resolution is checked: even if the hostname itself isn't a private IP, the resolved addresses are validated

```python
# This is blocked because it resolves to a private IP:
PROXMOX_URL=https://server.example.local:8006   # If server.example.local → 192.168.x.x

# This is allowed (public hostname):
PROXMOX_URL=https://pve.example.com:8006
```

**Note:** For homelab/internal deployments, use `PROXMOX_VERIFY=false` to bypass SSL, and configure Proxmox with a public hostname or use a VPN/SSH tunnel to reach the API.

### 5. Command Allowlist

The `PROXMOX_ALLOWED_COMMANDS`, `PROXMOX_ALLOWED_MONITOR_COMMANDS`, and `PROXMOX_ALLOWED_NODE_COMMANDS` settings restrict which shell commands can be executed via:

- `proxmox_exec_vm` — Execute commands in VMs via QEMU Guest Agent
- `proxmox_node_execute` — Execute commands on PVE nodes (DANGEROUS)

**Configuration:**

```
# Only allow specific commands
PROXMOX_ALLOWED_COMMANDS=cat /etc/os-release,systemctl status,uptime

# Only allow monitor token to run specific commands
PROXMOX_ALLOWED_MONITOR_COMMANDS=cat /etc/hostname

# Only allow node commands
PROXMOX_ALLOWED_NODE_COMMANDS=systemctl status pve-cluster
```

When a allowlist is configured, any command not matching a prefix in the list is rejected with a clear error.

When no allowlist is set (`None`), all commands are permitted (with `PROXMOX_ALLOW_ELEVATED=true` + `confirm=true`).

### 6. Endpoints File Permission Check

When using `PROXMOX_ENDPOINTS_FILE` for multi-cluster configuration:

```python
# The server refuses to load files with permissive permissions
endpoints_file = "/path/to/endpoints.json"
# Must be: chmod 600
# Will fail if: group or others have any read/write/execute bits
```

The check validates that `mode & 0o077 == 0` — no group or world permissions.

### 7. Token Validation

Token IDs are validated to match the `user@realm!tokenid` format:

```python
_TOKEN_RE = re.compile(r"^.+@.+\!.+$")
# Matches: admin@pve!admin, root@pam!mcp, monitor@pve!monitoring
# Rejects: admin, admin@pve, invalid-format
```

## Elevated vs Read-Only Tools

### Read-Only (Monitor Token)

These tools always use the monitor token and are safe to call without restriction:

- All `list_*` tools (VMs, nodes, storage, etc.)
- All `get_*` and `info` tools
- Metrics and status queries
- Snapshot listing
- Backup listing
- ACL/role/user reading

### Elevated (Admin Token + Confirm Required)

These tools require both `PROXMOX_ALLOW_ELEVATED=true` and `confirm=true`:

- VM/LXC create, start, stop, delete, migrate, configure
- Node shutdown, reboot, service management
- Network interface creation/modification/deletion
- Storage creation/modification/deletion
- Firewall rule creation/deletion
- ACL/user/role/group modifications
- Snapshot create/delete/rollback
- Backup create/restore
- Ceph OSD/pool creation/destruction
- Any `exec_vm`, `node_execute` commands
- And many more — all tools marked with `(elevated, confirm required)`

## Audit Considerations

- PVE API tokens are **not human users** — associate them with a specific service purpose
- PVE logs all API token operations with the token ID, providing an audit trail
- Use separate tokens for different services/purposes — never share an admin token
- The `confirm=true` requirement creates a clear intent signal in MCP client logs
- Consider creating a custom PVE role with minimal permissions rather than using `PVEAdmin`

## Best Practices

1. **Start with `PROXMOX_ALLOW_ELEVATED=false`** — verify read-only tools work first
2. **Use `privsep=0`** — let the dual-token model handle privilege separation
3. **Restrict command allowlists** — if using `exec_vm`, define exactly which commands are permitted
4. **Rotate tokens** — periodically recreate API tokens and update configuration
5. **Monitor PVE audit log** — check `/var/log/pveproxy.log` for token usage
6. **Use dedicated users** — `monitor@pve` for read-only, `mcp-admin@pve` for elevated ops
7. **Never commit secrets** — use environment variables or a secrets manager