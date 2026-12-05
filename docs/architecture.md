# System Architecture

This document details the multi-tier topology, media/control/data plane separation, and transport engineering behind **Kunkun PVE Suite**.

---

## 1. Dual-Mode Deployment Topology (`ACD` vs `ABCD`)

The exact same binaries operate seamlessly across two network topologies via `--profile acd|abcd|auto`:

| Dimension | `ACD` (Direct LAN / Lab Mode) | `ABCD` (Cross-Network Aggregation Mode) |
| :--- | :--- | :--- |
| **Control Path** | Tier A runs `kcontrol --serve` locally, directly managing Tier C hosts over LAN mTLS | Tier B runs `kcontrol` on-site; Tier A connects via `klink` `a-edge ↔ b-edge` loopback mapping |
| **Video Path** | Tier C `capture` → Tier A `kcontrol` WebCodecs wall | Tier C `capture` → Tier B `kcontrol` hub → UDP P2P (`RS-FEC + NACK`) → Tier A `kcontrol --remote` |
| **Guest Control** | Tier D `kk-vm` dials Tier A `D-Hub` TLS 1.3 directly | Tier D `kk-vm` dials Tier B `D-Hub` TLS 1.3 directly |
| **File Sharing** | Tier D pulls from Tier A LAN HTTP Share | Tier D pulls from Tier B LAN HTTP Share (never hairpins across WAN) |

---

## 2. Three-Plane Separation

```mermaid
flowchart LR
    subgraph Media["Media Plane (Loss-Tolerant, Low Latency)"]
        M1[Host Frame Grabber] --> M2[H.264 30fps Steady Bitrate]
        M2 --> M3[Single-Source Broadcast Hub]
        M3 --> M4[UDP P2P RS-FEC + NACK]
        M4 --> M5[Browser WebCodecs Decoder]
    end

    subgraph Control["Control Plane (Ordered, Authenticated)"]
        C1[mTLS 1.3 Host Daemon] --> C2[8-Way PVE Power FSM]
        C3[D-Hub Outbound TLS 1.3] --> C4[Guest Commands & Telemetry]
    end

    subgraph Data["Data Plane (On-Demand, High Throughput)"]
        D1[Clip Ticket Publisher] --> D2[HTTP Range Stream]
        D2 --> D3[Guest Win32 COM IStream]
    end
```

### Why Separate the Three Planes?
1. **Media never blocks control**: A burst of video keyframes or a slow remote viewer cannot delay power actions, heartbeat accounting, or clipboard handshakes.
2. **Data never hairpins through hypervisors**: File transfers and cross-machine pastes travel directly over LAN HTTP between the control hub and the guest OS, bypassing QEMU serial channels and hypervisor disk layers entirely.
3. **Host capture stays pure**: The host-side video engine (`capture`) has **zero input injection or VM lifecycle responsibility**, eliminating lock contention between frame encoding and user interaction.

<div align="center">
  <img src="../assets/demo-video-wall.gif" alt="KControl Multi-Host Video Wall & Solo Lease" width="860" />
</div>

---

## 3. Low-Latency H.264 Video Pipeline (`shared/videowire` & `shared/webplayer`)

### Single-Source Multi-Subscriber Hub
- Both Tier B (`kcontrol` hub) and Tier A (`kcontrol --remote`) import the exact same Go package `shared/videowire` and embedded JS player `shared/webplayer`.
- Each VM has at most **one** upstream H.264 ingest connection regardless of how many wall tiles, solo windows, or headless snapshotters watch it.
- **Non-blocking fan-out**: Per-subscriber bounded queues drop older delta packets rather than applying backpressure to the encoder or sibling viewers.
- **Static GOP cache**: The hub retains the latest SPS/PPS + IDR frame in memory. New viewers or tab switches paint the first frame immediately without waiting for the next 2-second keyframe interval.

### Authoritative View-Profile Lease Arbitration
When multiple clients view the same VM simultaneously (e.g., a 720p wall overview plus a 1080p solo window):
1. Each client acquires a time-bounded quality lease (`wall`, `720`, `1080`).
2. Tier C `capture` arbitrates all active leases and encodes at the **highest requested profile**.
3. When the high-res solo window closes or its lease expires, the host automatically drops back to the baseline wall profile to conserve CPU and bandwidth.

---

## 4. Cross-Network UDP P2P Transport (`klink`)

Traditional TCP tunneling suffers from head-of-line blocking on lossy WAN links, turning 1–2% packet loss into multi-second video freezes.

`klink` solves this with an application-layer UDP P2P transport between `a-edge` and `b-edge`:
- **100% Reed-Solomon FEC (Dual-Wave)**: Redundant parity shards recover random packet loss in 0 RTT without waiting for retransmission.
- **Selective NACK**: Bursty loss beyond FEC recovery triggers targeted shard retransmission before decoder stall.
- **Zero-Configuration Loopback Mapping**: `a-edge` exposes deterministic loopback ports for the control API and video transport, eliminating ad-hoc port forwarding conflicts.
- **Automatic TCP Fallback**: If UDP traversal is blocked by strict corporate firewalls, `kcontrol --remote` transparently falls back to TCP and reports the active transport mode in `/v1/video-status`.

---

## 5. Concurrent PVE Power State Machine

Bulk VM operations (starting, stopping, or cold-rebooting multiple VMs) run through an 8-way bounded worker pool:
- **Deterministic Restart**: Instead of issuing an unsafe guest-side soft reboot, a restart issues `qm stop`, polls the Proxmox UPID task status until `stopped` is confirmed, and only then dispatches `qm start`.
- **Target Identity Verification**: Every power action validates `(hostId, vmid, uuid)` before dispatching to prevent misrouting after VM renumbering.
