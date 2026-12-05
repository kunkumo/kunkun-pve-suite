# Observability & Nested Hyper-V Verification Lab

Shipping multi-host streaming and Windows system software without built-in telemetry or reproducible offline testing turns every regression into guesswork. This suite bakes observability and isolated lab verification into the core architecture.

---

## 1. Two-Tier Structured Logging

All services write UTF-8 JSONL logs partitioned by **module and date** (`logs/<module>/YYYY-MM-DD.jsonl`) with automatic 1–2 MiB rotation and a dedicated error fast-path (`logs/errors/YYYY-MM-DD.jsonl`):

- **Always-On Layer (Default)**:
  - Process lifecycle, exact version, and startup flags
  - Unhandled panics, state machine errors, HTTP `>= 400` and slow requests (`> 300ms`)
  - WebSocket / TLS hub connect & disconnect reasons, queue drops, stall auto-recovery
  - Per-minute aggregation of repetitive success probes so logs stay compact and signal-dense
- **Hot-Toggle Debug Layer (`--debug` or runtime API)**:
  - Full request/latency traces, input coalescing metrics, codec/profile transitions, and frontend frame-timing events
  - Toggleable at runtime without restarting active streams
- **Strict Redaction**: Credentials, tokens, cookies, and proxy secrets are scrubbed to `***` before serialization.
- **Bounded Query API (`GET /v1/logs`)**: Filters by module, time window, host, job ID, and level on the owning machine; never dumps raw multi-megabyte log files over RPC.

---

## 2. Monotonic Per-Hop Pipeline Telemetry

Every asynchronous media or transfer pipeline exposes **monotonic counters, last-activity timestamps, queue depth, and last error** at every hop:

```text
Capture -> Encode -> Hub Ingest -> P2P / WS Transport -> WebCodecs Decode -> Canvas Render
```

- Missing metrics at a given hop explicitly render as empty/unavailable — upstream counters are **never** silently substituted for downstream hops.
- A single diagnostic snapshot pinpoints within 10 seconds whether a stall lives in host capture, network transport, or browser decode.

---

## 3. Isolated Nested Hyper-V Lab (`hyperv-lab`)

Instead of testing deployment scripts, clone initialization, or OS locale transitions on live hosts, all risky changes are verified inside a local **nested Hyper-V lab**:

- **Controller**: Lightweight Windows service exposing HTTP `/v1/*` and `POST /mcp` over Hyper-V WMI v2.
- **Offline Console**: Network-independent WebSocket console for inspecting boot screens and BIOS/EFI states before networking comes up.
- **Repeatable Acceptance Pipeline**:
  1. One-click revert of nested PVE host VM to a clean baseline checkpoint.
  2. Automated provisioning via `pve-deploy` (SSH/SFTP).
  3. Mother VM → full clone boot → SMBIOS UUID identity recognition → hostname/MAC/wallpaper initialization → `kk-vm` outbound TLS registration.
  4. Real end-to-end verification of streaming, input, clipboard, proxy, and locale switching with artifact capture.
