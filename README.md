<div align="center">

<img src="assets/hero.png" alt="Kunkun PVE Suite — a fleet of Windows VMs on many Proxmox hosts, one window or one AI agent" width="100%" />

[![Repos](https://img.shields.io/badge/repos-6_coupled-ffb224?style=flat-square&labelColor=0d1118)](#six-repositories-one-system)
[![Code](https://img.shields.io/badge/first--party_code-~198K_LOC-3cc8f2?style=flat-square&labelColor=0d1118)](#by-the-numbers)
[![Tiers](https://img.shields.io/badge/topology-A·B·C·D_4_tiers-34d399?style=flat-square&labelColor=0d1118)](docs/architecture.md)
[![MCP](https://img.shields.io/badge/AI_agents-MCP_·_JSON_CLI-a78bfa?style=flat-square&labelColor=0d1118)](docs/protocols.md)

</div>

**Kunkun PVE Suite** lets one person — or one AI agent — watch and drive a fleet of Windows VMs spread across many Proxmox VE hosts and networks.
It is not one program. It is **six independently shipped repositories** that couple through shared wire formats, so a video frame, a mouse click, a copied folder and an agent's tool call all travel the same tiers.

> This repository is the public architecture reference and demo gallery. Production source lives in private repos; every figure below is counted from them.

---

## By the numbers

| | |
| :--- | :--- |
| **~198K** lines of first-party code | Go, C, Python, C#, JS — third-party and generated code excluded |
| **560+** commits · **249** test files | Go unit tests plus end-to-end suites that run in a nested Hyper-V lab |
| **6** repositories | `control` · `link` · `pve-deploy` · `vm-manager` · `R2` · `hyperv` |
| **4** machine tiers | A operator · B site hub · C Proxmox hosts · D Windows guests |
| **1** binary per role | `kcontrol.exe`, `klink.exe`, `kk-vm.exe` — single EXE each, no console window |

---

## How the tiers couple

<div align="center"><img src="assets/topology.gif" alt="Animated topology: video, commands and files flowing across tiers A, B, C and D" width="100%" /></div>

- **Video** (cyan) is captured on each Proxmox host, encoded once, and fanned out by the hub to every viewer — wall, solo window, agent snapshot.
- **Commands** (amber) go operator → hub over a UDP P2P edge with RS-FEC + NACK, then hub → host over mTLS. Guests dial *out* to the hub, so they work behind NAT with no inbound ports.
- **Files** (green) never detour through the hypervisor: a paste inside a VM pulls bytes straight from the operator's machine over HTTP `Range`.

---

## Six repositories, one system

<div align="center"><img src="assets/ecosystem.png" alt="Matrix of six repositories against the shared contracts they implement or consume" width="100%" /></div>

Each repo builds, tests and releases on its own. What makes them one product is a small set of contracts that more than one repo speaks:

| Contract | What it carries | Who speaks it |
| :--- | :--- | :--- |
| **`videowire`** | H.264 wire stream with a cached GOP and view leases (wall 720p ⇄ solo 1080p) | `control` produces, `link` transports |
| **`clipwire`** | Clipboard tickets: a file manifest now, bytes only on paste | `control` issues, `vm-manager` consumes via Win32 COM |
| **D-Hub** | Outbound TLS command channel from every guest to the hub | `control` serves, `vm-manager` dials |
| **MCP + JSON CLI** | Agent-facing tools (`hosts` `view` `snap` `control` `vm` `task`) and `--json` on every verb | `control`, `link`, `hyperv` |
| **mTLS PKI** | Host and hub identity | `control`, `link`, `pve-deploy`, `vm-manager` |

`pve-deploy` and `R2` sit underneath: they bootstrap new Proxmox hosts, clone VMs and serve install media. `hyperv` is the nested test lab where all of it is verified before it touches real machines.

---

## Demos

<sub>All demos are UI mockups with synthetic data and RFC 5737 documentation addresses. Layouts mirror the real interfaces.</sub>

### Multi-host video wall → 1080p solo in one double-click

<div align="center"><img src="assets/demo-video-wall.gif" alt="KControl video wall of six VMs on three hosts, zooming into a 1080p solo view" width="100%" /></div>

- Six VMs on three hosts share one wall. Every tile is a live H.264 stream decoded in the browser with WebCodecs.
- Double-clicking upgrades only that stream's lease to 1080p30. The first frame comes from the cached GOP, so there is no black screen while waiting for a keyframe.
- One encoder feeds every subscriber. Slow viewers drop stale frames instead of stalling the pipeline.

### Per-process proxy routing inside the guest

<div align="center"><img src="assets/demo-process-proxy.gif" alt="kk-vm routing chrome.exe and all of its child processes through a TUN adapter" width="100%" /></div>

- Pick an app. It and every child it spawns go through a Wintun adapter. Everything else, including the control plane itself, stays direct.
- Stale pre-proxy sockets are reset through `iphlpapi`, so running apps switch over without a restart.

### Cross-machine file paste with nothing copied up front

<div align="center"><img src="assets/demo-virtual-clipboard.gif" alt="Copy on the operator machine, paste inside a VM, bytes streamed over HTTP Range" width="100%" /></div>

- `Ctrl+C` on the operator machine registers a ticket in memory. Only a manifest crosses to the guest.
- `Ctrl+V` in the VM's Explorer triggers a pure-Go Win32 COM `IDataObject` / `IStream`. Explorer then pulls the bytes over HTTP `Range`, with its native progress, cancel and resume.

### An AI agent driving a VM through MCP

<div align="center"><img src="assets/demo-agent-mcp.gif" alt="Agent terminal calling snap and control tools against a VM and verifying the result" width="100%" /></div>

- `discover --json` tells the agent which profile, hosts and endpoint to use. No guessing ports.
- `snap` returns the latest frame as an in-memory JPEG decoded from the live stream. `control` injects input. A second `snap` verifies the result.

---

## Engineering highlights

- **One encoder, many viewers.** `videowire` lets the wall, solo windows, web tabs and agent snapshots share one host-side stream, with per-hop monotonic counters from capture to render.
- **Win32 COM from pure Go.** Hand-built `IDataObject` / `IStream` vtables, x64 ABI pitfalls, integrity-level and STA message-pump details. See [windows-internals.md](docs/windows-internals.md).
- **NAT-proof guests.** Guests only make outbound TLS connections; the hub never needs to reach into a VM's network.
- **Lossy-link video.** A↔B video runs over UDP P2P with Reed-Solomon FEC and selective NACK, and falls back to TCP automatically.
- **Verify before production.** A nested Hyper-V lab with its own HTTP/MCP API reverts to a baseline in one call. Agents can therefore test changes end-to-end on throwaway machines.

## Built with AI agents, for AI agents

The suite is developed by a single engineer directing several AI coding agents in parallel: one writes backend code, one clicks through VM screens, one reviews. That workflow is why every tool exposes `--json`, every service has an MCP surface, and every change can be verified in the lab without a human at the keyboard.

---

## Reference documentation

| Document | What it covers |
| :--- | :--- |
| [System architecture](docs/architecture.md) | Dual-mode `ACD` / `ABCD` topology, three-plane split, `videowire` hub, view leases, UDP P2P transport |
| [Protocols & contracts](docs/protocols.md) | D-Hub command protocol, `clipwire` ticket lifecycle, MCP tool contract, `--profile auto` conventions |
| [Windows internals](docs/windows-internals.md) | Pure-Go Win32 COM, x64 `ULONG` pitfalls, integrity levels, STA pump hygiene |
| [Observability & lab](docs/observability-and-testing.md) | JSONL logging, hop telemetry, automated Hyper-V baseline verification |

## Author

Built by **[@kunkumoAI](https://x.com/kunkumoAI)** · [GitHub](https://github.com/kunkumo) · [AI agent stack](https://github.com/kunkumo/kunkun-agent-stack)
