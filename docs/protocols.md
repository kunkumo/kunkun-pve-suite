# Protocols & Contracts

This document summarizes the wire protocols, command envelopes, and AI-Agent interfaces shared across `kcontrol`, `node`, `kk-vm`, and `gx`.

---

## 1. D-Hub Outbound TLS 1.3 Guest Channel

To avoid opening inbound management ports inside Windows guests or depending on hypervisor serial agents, `kk-vm` initiates all connections **outbound** over TLS 1.3 with certificate SHA-256 fingerprint pinning and bearer token authentication.

```mermaid
sequenceDiagram
    participant D as Guest (kk-vm)
    participant B as Hub (kcontrol D-Hub)

    loop Every 20s
        D->>B: POST /v1/d/telemetry (hostId, vmid, uuid, vmName, version, proxySummary)
        B-->>D: 200 OK (ttlSec=45, pendingCommand count)
    end

    loop Long-Poll (25s wait)
        D->>B: GET /v1/d/commands?hostId=...&vmid=...&wait=25
        B-->>D: 200 OK { commands: [{ id, type, payload }] }
        D->>D: Execute command (clipboard / proxy / clone / locale / ping)
        D->>B: POST /v1/d/commands/{id}/result { state, ok, result, error }
    end
```

### Design Invariants
- **Idempotency & No Blind Retries**: Once a guest claims an interactive command (such as clipboard injection), its execution outcome may have side effects; timeouts revoke pending commands cleanly and never silently replay claimed commands.
- **Strict Identity Binding**: Telemetry includes normalized SMBIOS UUID (`Win32_ComputerSystemProduct`) and hostname so the hub separates *guest offline* from *guest identity mismatch* during dispatch.
- **Catalog Sync Without Destructive Wipes**: Periodic proxy catalog sync merges hub-managed entries by source tag; an empty hub catalog never overwrites locally imported guest nodes or landings.

---

## 2. Delayed Virtual Clipboard Protocol (`clipwire`)

Cross-machine file paste works identically whether triggered from the native WebView2 desktop shell (`CF_HDROP` local registration) or a standard web browser (multipart staging upload):

1. **Snapshot Phase** (`POST /v1/paste`):
   - Desktop shell reads local `CF_HDROP` paths (filtering symlinks/mount-points while permitting cloud-synced OneDrive files) and registers an in-memory ticket without copying source files.
   - Browser mode streams multipart files into a hidden `.kunkun-clip/<ticketId>/` staging directory with strict size verification.
2. **Prepare Phase** (`D-Hub` `clipboard_files`):
   - Hub dispatches `{ requestId, ticketId, shareUrl, entries[] }` to `kk-vm`.
   - `kk-vm` publishes a pure-Go COM `IDataObject` implementing `FileGroupDescriptorW`, `FileContents` (`TYMED_ISTREAM`), and `Preferred DropEffect` via `OleSetClipboard`.
3. **Commit Phase** (`Ctrl+V` → HTTP `Range` Stream):
   - Only after `D-Hub` confirms receipt does the operator frontend inject `Ctrl+V`.
   - Windows Explorer invokes `IStream::Read` / `IStream::Seek` on demand; `kk-vm` streams bytes directly from the hub's LAN HTTP endpoint with `Range` support, automatic reconnect on user prompt pauses, and active-reader lease extension.

---

## 3. Process Proxy Link & Catalog Contract

<div align="center">
  <img src="../assets/demo-process-proxy.gif" alt="VM Manager Process Proxy & Line Probe Demo" width="840" />
</div>

`kk-vm` implements a unified parser across both its Go backend and WebUI preview layer supporting:
- **Multi-Protocol URIs**: `hysteria2://` / `hy2://` (including `user:pass` credentials, port-hopping ranges `start-end`, `mport`, and filtering `obfs=none`), `vless://` (default `443`, `type=raw` → `tcp`, `httpupgrade`, IPv6, `reality`, `skip-cert-verify`), `trojan://` (`ws`/`grpc`/`fp`), `ss://` (SIP002 with `/` in Base64 + legacy full-Base64), `vmess://` (Base64 JSON), `tuic://`, `anytls://`, `socks5://`, `http://`.
- **Subscription & Bundle Formats**: Clash YAML (`proxies:` and provider `payload:`), one-level `proxy-providers` expansion with relative URL resolution, Base64 subscriptions with post-decode UTF-8 BOM stripping, single-line URL auto-detection in paste boxes, and full JSON configuration bundles exported from the hub.

---

## 4. Agent-Ready MCP & CLI Contract

<div align="center">
  <img src="../assets/demo-agent-mcp.gif" alt="Agent CLI & 6-Verb /v1/mcp Demo" width="840" />
</div>

Both `kcontrol` CLI and the `--remote` HTTP gateway are engineered so AI agents can inspect and operate environments with zero guesswork:

### Zero-Guesswork CLI (`--json`)
```bash
kcontrol discover --json                 # Auto-detect ACD, ABCD, Remote, hosts & solo URLs
kcontrol online --host <H> --json        # Live D-Hub guest telemetry & versions
kcontrol open <H>:<ID> --url-only --json # Resolve target alias to direct solo viewer URL
kcontrol exec --host <H> --vmid <ID> --kind ping --json
```

### 6-Verb `/v1/mcp` Surface (`kcontrol --remote`)
A deliberately minimal, strictly typed MCP surface covering full visual observation and control:
1. `hosts` — Enumerate reachable hosts, transport mode (`udp-p2p` vs `tcp`), and online VMs.
2. `view` — Manage quality profile leases (`wall` / `720` / `1080`) and request keyframes.
3. `snap` — Capture zero-disk in-memory JPEG snapshots (`/v1/snap?raw=1`) for vision models.
4. `control` — Dispatch scoped pointer/keyboard events with human-takeover protection.
5. `vm` — Query VM status and perform verified power operations.
6. `task` — Inspect and stop managed background tasks.
