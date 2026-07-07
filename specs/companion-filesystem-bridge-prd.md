# PRD: Companion Filesystem Bridge

**Status:** Draft
**Area:** Agent tools / Companion
**Related:** `companion/` (pairing + discovery), `src/agent_tools/filesystem_tools.py`, `src/tool_execution.py` (workspace confinement), `routes/workspace_routes.py`

---

## 1. Problem

Odysseus's agent filesystem tools (`read_file`, `write_file`, `edit_file`, `ls`, `glob`, `grep`, `bash`) operate on the **server's** filesystem. That is the right behaviour when Odysseus runs natively on the machine that holds the files, but it breaks the "work on my files like Claude Code" experience in two common deployments:

1. **Docker** — the container only sees its own filesystem; host folders are invisible unless bind-mounted at compose time.
2. **Remote server** — Odysseus runs on a homelab box / VPS while the user's files live on their laptop. No amount of server-side configuration can reach them.

Users in these setups cannot point the agent at a project folder on their own machine.

## 2. Goal

Let a user run a small, trusted **companion daemon** on their own computer that pairs with their Odysseus server and exposes explicitly-allowed folders to the agent's existing filesystem tools — so a chat can select a *remote* workspace (`companion://laptop/~/Projects/foo`) and the agent reads, edits, searches, and writes files there with the same UX as a local workspace.

### Non-goals (v1)

- Remote shell execution (`bash` on the companion machine). High risk; deferred to v2 behind its own opt-in.
- Multiple simultaneous companions per chat turn. One active remote workspace at a time.
- File sync / offline caching. All operations are live RPCs.
- Non-admin access. Filesystem tools remain admin-only (`NON_ADMIN_BLOCKED_TOOLS`).
- Binary file editing (read of binaries returns metadata/refusal, same as local tools).

## 3. Users & scenarios

- **Docker self-hoster:** runs the daemon on the host, agent gets host-folder access without recreating containers or editing compose mounts.
- **Homelab user:** Odysseus on a server, files on a MacBook. Runs the daemon on the MacBook; the laptop appears as a selectable workspace source in the picker.
- **Single native user:** unaffected; local workspaces keep working exactly as today.

## 4. User experience

1. **Pair:** Admin opens *Settings → Companion → Pair a device* (reuses the existing one-time pairing-token flow in `companion/pairing.py`). Runs on their laptop:
   `odysseus-companion --server https://odysseus.local:7000 --token <one-time-token> --allow ~/Projects --allow ~/notes`
2. **Connect:** The daemon opens a persistent **outbound WebSocket** to the server and registers its device name and allowed roots. No inbound ports or firewall changes on the laptop.
3. **Pick a workspace:** The workspace picker (`static/js/workspace.js`) gains a source selector: *This server* / *\<device name\> (connected)*. Browsing a connected device lists directories under its allowed roots only.
4. **Work:** The agent's file tools transparently operate on the remote workspace. Tool results, diffs (`edit_file` unified diffs), and errors render identically to local operations.
5. **Disconnect:** If the daemon drops mid-turn, tools fail fast with a clear error ("companion 'laptop' is offline"); the UI marks the workspace pill as disconnected.

## 5. Functional requirements

### 5.1 Companion daemon

- Single-file Python CLI (installable via `pipx install odysseus-companion`; lives in `companion/daemon/` in this repo), no dependencies beyond `websockets`.
- Config: server URL, credential, list of **allowed root directories** (required; empty list = daemon refuses to start), device display name.
- Serves RPCs: `stat`, `list_dir`, `read_file`, `write_file`, `glob`, `grep` (grep runs daemon-side; only matches cross the wire).
- **Daemon-side enforcement** (server is never trusted for confinement):
  - Every path is `realpath`-resolved and must land under an allowed root — same containment logic as `_resolve_tool_path_in_workspace`.
  - The sensitive-path denylist (`.ssh`, `.gnupg`, key/credential filename patterns) is compiled into the daemon and evaluated locally.
  - Per-file size cap on reads (default 2 MB) and per-response cap on grep/glob results, mirroring server-side limits.
- Auto-reconnect with backoff; heartbeat ping/pong.

### 5.2 Server: transport & registry

- New WebSocket endpoint `POST /api/companion/bridge` (upgrades): authenticated with a **companion device token** minted by the existing pairing flow, scoped `role=companion-fs` (distinct from user API tokens; cannot call other APIs).
- In-memory connection registry: `{device_id → connection, device_name, allowed_roots, connected_at}`. One connection per device; a new connection replaces the old.
- RPC layer: JSON messages `{id, op, params}` / `{id, ok, result | error}`, per-call timeout (default 30 s), bounded in-flight requests per device.

### 5.3 Server: tool routing

- `vet_workspace` / `_resolve_tool_path` learn a `companion://<device_id>/<path>` workspace scheme. When the active workspace (already a per-turn `contextvar`) is remote, each filesystem tool's I/O closure dispatches over the bridge instead of calling `os` functions. The tool classes, schemas, and outputs do not change.
- `bash`, background jobs, and any tool that requires a local working directory **refuse** with an explanatory error when the active workspace is remote (v1).
- `GET /api/workspace/browse` accepts a `device` param and proxies listing to the daemon (admin-only, same gate as today).

### 5.4 Settings & management UI

- Settings panel lists paired devices: name, connection status, allowed roots (as reported by the daemon), last seen; with *revoke* (deletes the device token, closes the socket).

## 6. Security requirements

- **Defense in depth:** confinement enforced on *both* sides — server-side workspace resolution AND daemon-side root containment + denylist. A compromised server cannot read outside the roots the user configured on their own machine.
- Pairing tokens are one-time and minted only via the existing CSRF-safe admin POST flow. Device tokens are revocable and scoped to the bridge endpoint only.
- Bridge traffic rides the server's existing TLS story; the daemon warns loudly when connecting over plain HTTP to a non-localhost address.
- Filesystem tools stay in `NON_ADMIN_BLOCKED_TOOLS`; remote workspaces add no new access for non-admin users.
- All RPC parameters from the server are treated as untrusted input by the daemon (path traversal, oversized payloads, symlink escapes → resolved and rejected).
- Audit: server logs every remote write/edit with device, path, and byte count (paths only — never content).

## 7. Technical design sketch

```
┌────────────┐  outbound WSS   ┌─────────────────────────────┐
│ Companion  │ ───────────────▶│ /api/companion/bridge       │
│ daemon     │   JSON-RPC      │  ConnectionRegistry         │
│ (laptop)   │◀─────────────── │        ▲                    │
│ · allowlist│                 │        │ dispatch when ws   │
│ · denylist │                 │  filesystem_tools closures  │
└────────────┘                 │  (_read/_write/_ls/_glob…)  │
                               └─────────────────────────────┘
```

Key seam: `filesystem_tools.py` already isolates raw I/O in small inner functions (`_read`, `_write`, `_ls`, `_glob`, `_grep`). v1 introduces a `WorkspaceIO` interface with `LocalIO` (current behaviour) and `BridgeIO` (RPC) implementations, chosen from the active workspace. Estimated ~300 LOC daemon, ~250 LOC server transport, ~150 LOC tool routing + UI.

## 8. Milestones

1. **M1 — Transport:** daemon skeleton, pairing-scoped device tokens, bridge endpoint, registry, ping/stat round-trip.
2. **M2 — Read path:** remote workspace scheme, browse proxy, `read_file`/`ls`/`glob`/`grep` over the bridge; picker UI source selector.
3. **M3 — Write path:** `write_file`/`edit_file` with diff rendering, audit logging, disconnect handling, settings management UI.
4. **M4 — Hardening:** fuzz path handling on the daemon, size/time limits, docs (`docs/companion-filesystem.md`), packaging (`pipx`).
5. **v2 (separate PRD):** opt-in remote `exec`, per-write user confirmation mode, multiple concurrent devices.

## 9. Success metrics

- A remote workspace chat can complete a read-search-edit-verify loop on a laptop folder with zero server-side filesystem configuration.
- Zero paths outside daemon allowlists are ever serviced (asserted by daemon tests + fuzzing).
- Local-workspace behaviour is byte-for-byte unchanged (existing `test_tool_path_confinement.py` suite still green, untouched).

## 10. Open questions

- Should the workspace picker remember the last-used remote workspace per chat session (parity with local behaviour in `storage.js`)?
- Device token storage on the daemon side: plaintext config file vs. macOS Keychain / Linux secret-service integration?
- Do we cap concurrent RPCs per turn to protect slow home uplinks, and at what number?
- Windows companion support in v1 or defer (path semantics, no `realpath` symlink parity)?
