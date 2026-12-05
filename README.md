<div align="center">

# Kunkun PVE Suite

**Low-Latency Multi-Host Proxmox VE Desktop Streaming, Unified Control Plane & Windows Guest Runtime**

[![Architecture](https://img.shields.io/badge/Architecture-A%2FB%2FC%2FD_Multi--Tier-111111?style=flat-square)](docs/architecture.md)
[![Stack](https://img.shields.io/badge/Stack-Pure_Go_%7C_WebView2_%7C_WebCodecs_%7C_Win32_COM-000000?style=flat-square)](docs/windows-internals.md)
[![Transport](https://img.shields.io/badge/Transport-mTLS_1.3_%7C_UDP_P2P_(RS--FEC+NACK)-222222?style=flat-square)](docs/protocols.md)
[![MCP](https://img.shields.io/badge/AI_Ready-6--Verb_MCP_%26_JSON_CLI-333333?style=flat-square)](docs/protocols.md#4-agent-ready-mcp--cli-contract)

*Production architecture reference & engineering deep-dive — single-binary Go control plane, zero-copy host video pipeline, delayed COM virtual clipboard, process-level TUN networking, and automated Hyper-V lab verification.*

</div>

---

## Overview

**Kunkun PVE Suite** is an end-to-end distributed workstation control and virtualization management architecture designed for managing fleets of Windows virtual machines across LAN (`ACD`) and cross-network (`ABCD`) topologies with **sub-frame visual latency**, **zero-dependency single-binary deployment**, and **first-class AI Agent operability**.

Instead of relying on heavy RDP/VNC stacks, fragile guest agents, or scattered scripts, the suite separates the system into three clean planes:

- **Control Plane** — mTLS 1.3 host orchestration + outbound TLS 1.3 guest hub (`D-Hub`) that works even behind NAT and without traditional serial guest agents.
- **Media Plane** — Pure host-side H.264 capture with a single-source multi-subscriber broadcast hub, adaptive quality leases, WebCodecs hardware decoding, and RS-FEC + NACK UDP P2P relay.
- **Data Plane** — Authenticated LAN HTTP file sharing paired with pure-Go Win32 COM `IDataObject`/`IStream` delayed virtual file clipboard streaming.

---

## System Topology (Dual-Mode: `ACD` Local & `ABCD` Cross-Network)

```mermaid
flowchart TB
    subgraph A["Tier A · Operator / AI Agent Workstation"]
        A_CLI["kcontrol CLI & --remote Portal<br/>6-Verb /v1/mcp · Solo WebCodecs View"]
        A_EDGE["klink a-edge<br/>UDP P2P (RS-FEC + NACK) + Loopback Mapping"]
    end

    subgraph B["Tier B · Site Aggregation Hub (Optional in ACD)"]
        B_CTRL["kcontrol Hub<br/>Video Wall · mTLS Pool · D-Hub TLS 1.3 · Share HTTP"]
        B_EDGE["klink b-edge<br/>NAT Traversal & Stream Relay"]
    end

    subgraph C["Tier C · Proxmox VE Linux Hosts"]
        C_CAP["capture (Python + C)<br/>Zero-Copy Frame Grab · H.264 30fps · /dev/shm"]
        C_NODE["node (Pure Go)<br/>mTLS PVE Power FSM · Chunked File Stage"]
    end

    subgraph D["Tier D · Managed Windows VMs"]
        D_VM["kk-vm (Pure Go + WebView2)<br/>Outbound TLS Hub · Process TUN Proxy<br/>Win32 COM Virtual Clipboard · Clone & Locale Init"]
        D_GX["gx (Pure Go + Win32 OLE)<br/>Virtual Drag-and-Drop Shared Drive"]
    end

    A_CLI <-->|ABCD Cross-Network| A_EDGE
    A_EDGE <==>|UDP P2P RS-FEC + NACK<br/>Auto TCP Fallback| B_EDGE
    B_EDGE <--> B_CTRL
    A_CLI -.->|ACD Direct Mode| B_CTRL

    B_CTRL <-->|mTLS 1.3| C_NODE
    C_CAP ==>|H.264 Wire Stream + View Lease| B_CTRL
    D_VM <-->|Outbound TLS 1.3 Long-Poll| B_CTRL
    D_VM <-->|HTTP Range Clip Tickets| B_CTRL
    D_GX <-->|HTTP Shared Drive| B_CTRL
```

---

## Subsystems at a Glance

| Subsystem | Role & Placement | Core Stack | Highlights |
| :--- | :--- | :--- | :--- |
| **`kcontrol`** | Unified Windows Control Plane & Remote Portal (Tier A / B) | Pure Go · WebView2 · `shared/videowire` · `shared/webplayer` | Single binary (`--serve` hub + `--remote` gateway + JSON CLI); multi-host video wall; zero-copy JPEG snapshot; 6-verb `/v1/mcp`; DPAPI-encrypted catalogs |
| **`klink`** | Cross-Network P2P & Edge Mesh (Tier A ↔ B) | Pure Go · UDP P2P · RS-FEC | 100% Reed-Solomon FEC dual-wave + selective NACK video transport; deterministic loopback port mapping; automatic TCP fallback |
| **`capture` & `node`** | Host Video Engine & PVE Daemon (Tier C Linux) | Python + C `.so` · Go mTLS | Strict separation of media vs control; 720p/1080p 30fps steady bitrate H.264; 2s wall-clock IDR; 8-way concurrent PVE power FSM with UPID stop-wait |
| **`kk-vm`** | Unified Windows Guest Runtime (Tier D Windows) | Pure Go · WebView2 · Win32 COM/OLE · Mihomo TUN | Outbound TLS 1.3 command hub; delayed virtual file clipboard; automatic descendant process-tree routing; SMBIOS clone init; decoupled 4-locale UI & timezone engine |
| **`gx`** | Windows Virtual Shared Drive Client (Tier D Windows) | Pure Go · Win32 OLE/Shell | Auto-failover primary/backup share discovery; virtual `CFSTR_FILEDESCRIPTORW` drag-and-drop streaming on drop |
| **`pve-deploy` & `hyperv-lab`** | Fleet Provisioning & Isolated Verification Lab | Go · SSH/SFTP · C# Hyper-V WMI v2 | Automated host bootstrap & VM cloning; local nested Hyper-V lab with headless HTTP/MCP control, offline WebSocket console, and one-click baseline revert |

---

## Key Engineering Highlights

- **Single-Source Multi-Subscriber Video Hub (`shared/videowire`)**
  Multiple desktop shells, web tabs, and headless snapshot consumers subscribe to one host stream without multiplying encoder load. Slow consumers drop stale delta frames instead of stalling the pipeline, while a compact static GOP cache delivers instant first-frame paint on reconnect.
- **Zero-Footprint Cross-Machine File Paste (`clipwire` + Win32 COM)**
  Copying a 2 GB folder on Tier A and pressing `Ctrl+V` inside Tier D writes only a lightweight `FileGroupDescriptorW` manifest into the guest clipboard via pure-Go Win32 COM. Bytes stream on-demand over HTTP `Range` requests only when Explorer actually commits the paste — complete with native Windows progress UI, cancellation, and reconnect recovery.
- **Process-Tree Network Routing Engine**
  Managed TUN routing discovers child/grandchild processes dynamically (supporting `.exe`, `.lnk`, `.url`, `.bat` resolution) and resets stale pre-proxy physical TCP connections via `iphlpapi` so newly proxied apps immediately enter the tunnel without restart.
- **Built-In Production Observability**
  Every subsystem ships with per-module daily JSONL logs, an in-memory ring buffer, runtime-toggleable verbose debug mode, monotonic per-hop counters (Capture → Encode → Hub → Transport → Decode → Render), and one-click diagnostic bundle export.

---

## Reference Documentation

| Document | What It Covers |
| :--- | :--- |
| **[System Architecture](docs/architecture.md)** | Dual-mode `ACD`/`ABCD` topology, three-plane separation, `videowire` H.264 hub, view-profile lease arbitration, and UDP P2P RS-FEC + NACK transport |
| **[Protocols & Contracts](docs/protocols.md)** | `D-Hub` outbound TLS command protocol, `clipwire` ticket lifecycle, 6-verb AI Agent `/v1/mcp` contract, and `--profile auto` CLI conventions |
| **[Windows Internals Deep-Dive](docs/windows-internals.md)** | Pure-Go Win32 COM `IDataObject`/`IStream` engineering, x64 `ULONG` ABI pitfalls, High-IL vs Medium-IL COM/UIPI boundaries, STA message pump hygiene, and Go `http.ServeContent` `ReaderFrom` traps |
| **[Observability & Hyper-V Lab](docs/observability-and-testing.md)** | Two-tier logging architecture, monotonic hop telemetry, and automated nested Hyper-V baseline verification |

---

## Author

Built and operated by **[@kunkumoAI](https://x.com/kunkumoAI)** · [GitHub Profile](https://github.com/kunkumo) · [AI Agent Stack Showcase](https://github.com/kunkumo/kunkun-agent-stack)
