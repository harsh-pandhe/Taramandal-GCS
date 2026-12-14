<div align="center">
  <img src="docs/assets/hero_bento.png" alt="Taramandal — 3D Drone Light-Show Studio, GCS & Sub-250g Swarm UAVs" width="100%" />
</div>

<div align="center">

# Taramandal — Autonomous Drone Light-Show Platform

**3D choreography studio, vectorized swarm simulator, and PX4 ground-control station scaling to 1,000+ drones.**

<p>
  <img src="https://img.shields.io/badge/Domain-Autonomous_Drone_Swarms-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-V1_Acceptance_Passed_%28PX4_SITL_%2B_Gazebo%29-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `Taramandal-GCS`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `Taramandal-GCS-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Coordinating dozens to hundreds of autonomous multi-rotors in close proximity requires deterministic collision-free transitions, sub-second pre-flight safety validation, authenticated radio links, and a single source of truth shared between choreography designers and flight operators. Splitting studio tools from ground control creates drift between simulated safety limits and actual takeoff checks.

### The Solution
**Taramandal** unifies **Studio** and **GCS** inside one architecture powered by `tara-core` and `tara-sim`. Designers generate formations (including image-to-formation and music beat-snap), validate them against 120 m altitude ceilings and downwash-cone separation rules, compile deterministic Ed25519-signed binary missions, and execute shows over PX4 SITL + Gazebo or physical serial radio links while monitoring live telemetry across an operations console, a georeferenced CesiumJS globe, and a 1,000-drone WebGL night-sky audience HUD.

### Key Capabilities
- **Unified Studio + GCS Engine (`tara-core` & `tara-sim`)**: Single source of truth for safety limits, Hungarian-assignment formation morphing with downwash-cone penalties, and vectorized 1,000-drone simulation.
- **Three Live Viewports**: Operations dashboard, georeferenced CesiumJS Earth view, and a 1,000-drone night-sky audience viewport with live deviation HUD.
- **Cryptographic Command & RF Link Layer**: Ed25519-signed trajectory uploads, HMAC-SHA256 + anti-replay broadcast link, asymmetric 10 Hz downlink / 0.5 Hz slotted TDMA uplink, and serial radio transport.
- **Flight Safety & V1 Acceptance**: Pre-arm interlocks, 120 m ceiling enforcement, dynamic trajectory geofence, selective per-drone abort, black-box flight recorder with replay, and 3S LiPo sag telemetry.
- **Taramandal Nano 240 Pro Hardware Track**: Companion sub-250 g DGCA Nano show-drone programme (FreeCAD FEM digital twin, KiCad EDA, ROS 2 URDF, DFMA scaling blueprint).

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Simulated Fleet Scale** | `1,000 drones` | Measured on vectorized `tara-sim` & black-box WebGL replay |
| **Show Validation Speed** | `Sub-second (500 drones)` | Optimized from 36 s down to seconds with CI regression guard |
| **Automated Test Suite** | `1,821+ Studio / 1,994+ total` | End-to-end PX4 SITL + Gazebo V1 acceptance gates passed; V2 Scene Graph suite green |
| **Trajectory Tracking** | `5 cm (simulation)` | Onboard velocity + acceleration feedforward follower with fail-closed emergency frames |
| **Safety Envelopes** | `0.5 m / 2.0 m / 120 m` | Pre-flight launch tolerance, lateral RTL ring, and hard altitude cap |
| **RF Link Layer** | `10 Hz down / 0.5 Hz up` | Asymmetric broadcast downlink + slotted TDMA uplink with HMAC-SHA256 |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Studio["Choreography Studio (3D / Music Beat-Snap / .skyc)"] --> Validator["tara-core Safety & Geofence Validator"]
  Validator --> Compiler["Deterministic Binary Mission Compiler (Ed25519 Signed)"]
  Compiler --> GCS["FastAPI + MAVSDK Ground Control Station"]
  GCS --> Sim["tara-sim / PX4 SITL + Gazebo"]
  GCS --> Radio["Serial Radio & Slotted TDMA Fleet Link"]
  GCS --> Views["Ops Dashboard · CesiumJS Globe · 1,000-Drone Night-Sky HUD"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Designer as Studio UI (.skyc / Beat-Snap)
  participant Core as tara-core Validator
  participant Compiler as Binary Compiler (Ed25519)
  participant GCS as FastAPI + MAVSDK GCS
  participant Fleet as PX4 SITL / Serial Radio Fleet
  Designer->>Core: Submit multi-formation choreography
  Core-->>Designer: Verify 0.5m pad tolerance, downwash cones & 120m cap
  Core->>Compiler: Pass certified waypoints
  Compiler->>GCS: Emit signed mission bundle + dynamic geofence
  GCS->>Fleet: Pre-arm interlock check & HMAC broadcast trigger
  Fleet-->>GCS: 10Hz telemetry, 3S LiPo sag & black-box flight logs
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Draft: Author Choreography
  Draft --> Validated: Fail-Closed Export Gate Pass
  Validated --> Signed: Ed25519 Trajectory Sign
  Signed --> PreArmCheck: Fleet Discovery & Pad Tolerance (0.5m)
  PreArmCheck --> Armed: All Interlocks Green
  Armed --> InShow: Broadcast Trigger + 10Hz Downlink
  InShow --> SelectiveAbort: Proximity < 2.0m or Fault Matrix
  InShow --> Landed: Show Complete
  SelectiveAbort --> Landed: Controlled RTL / Slow Land
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **`tara-core`** | Single Source of Truth | Unified geofence, separation, velocity, and battery sag limits enforced identically in Studio, Sim, and GCS. |
| **`tara-sim`** | Vectorized Fleet Simulator | High-throughput 100–1,000+ drone kinematics with Gilbert–Elliott RF loss, TDMA jitter, and fault injection. |
| **Mission Compiler** | Cryptographic Packaging | Deterministic binary mission compiler with Ed25519 trajectory signatures and post-rounding re-certification. |
| **GCS & Radio Bridge** | MAVSDK + Serial Transport | FastAPI gRPC-to-REST bridge, 5 Hz WebSocket telemetry, authenticated fleet discovery, and 3S LiPo sag detection. |
| **Hardware Track** | Nano 240 Pro / Sovereign-X | Sub-250 g (`209.23 g`) show-drone digital twin with CalculiX FEA, KiCad 10 PCBA, ROS 2 URDF, and Pixhawk DataFlash forensics. |

### Technology Stack
`Python` `FastAPI` `PX4` `MAVSDK` `Gazebo` `React` `Three.js` `CesiumJS` `SQLite / Telemetry`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **V1 Acceptance (SITL + Single-Drone Fault Matrix)** | `Completed` | Studio-built show flown end-to-end in PX4 SITL + Gazebo; pilot takeover & dead-GCS lifeline proven. |
| **Scale & Black-Box Flight Recorder** | `Completed` | 1,000-drone replay on night-sky + CesiumJS globe; Pixhawk DataFlash forensic tools. |
| **3S LiPo Sag & Serial Radio Transport** | `Completed` | Dynamic load sag protection, vibration telemetry, and slotted uplink link-health HUD. |
| **RTK Hardware Alpha & Multi-Drone Outdoor Bench** | `In Progress` | Bench bring-up on F450 mule and Sovereign-X / Nano 240 Pro sub-250 g airframe. |

### Recent Release Notes

### Public Showcase (2026-12-09)
- Launched public showcase, release-notes, and community issue tracker while core flight/GCS codebase continues in private development.

### V1 Hardware & Telemetry Gate (2026-11-27)
- Added 3S LiPo auto-detection, dynamic load sag protection, and mechanical vibration telemetry.
- Added Pixhawk flight agent, parameter dump, and DataFlash forensic tooling.
- Shipped serial radio transport for 10 Hz broadcast downlink and slotted uplink with link-health HUD.

### V1 SITL Acceptance & Scale (2026-10-01)
- Completed end-to-end Studio-to-GCS PX4 SITL + Gazebo acceptance flights and single-drone hover fault matrix.
- Measured black-box flight recorder replay at 1,000 drones and optimized `/api/validate` to sub-second latency.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Why is the source code in `Taramandal-GCS-core` private?</strong></summary>

Flight-control safety interlocks, cryptographic signing keys, and proprietary show-drone hardware workflows are maintained privately while public docs, releases, and issue tracking live here.

</details>

<details>
<summary><strong>Does Taramandal work with real PX4 hardware as well as simulation?</strong></summary>

Yes — V1 supports both vectorized `tara-sim` / PX4 SITL + Gazebo and MAVSDK serial vehicle/radio transports.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

