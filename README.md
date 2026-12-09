<div align="center">

# Taramandal — Autonomous Drone Light-Show Platform

**3D choreography studio, vectorized swarm simulator, and PX4 ground-control station scaling to 1,000+ drones.**

<p>
  <img src="https://img.shields.io/badge/Status-V1_Acceptance_Passed_%28PX4_SITL_%2B_Gazebo%29-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `Taramandal-GCS`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `Taramandal-GCS-core`.

## Overview

Autonomous drone light-show platform: 3D choreography studio, vectorized 1,000-drone simulator, Ed25519-signed missions, and PX4 ground-control station. Public docs, releases & roadmap.

## Key Capabilities

- **Unified Studio + GCS Engine (`tara-core` & `tara-sim`)**: Single source of truth for safety limits, Hungarian-assignment formation morphing with downwash-cone penalties, and vectorized 1,000-drone simulation.
- **Three Live Viewports**: Operations dashboard, georeferenced CesiumJS Earth view, and a 1,000-drone night-sky audience viewport with live deviation HUD.
- **Cryptographic Command & RF Link Layer**: Ed25519-signed trajectory uploads, HMAC-SHA256 + anti-replay broadcast link, asymmetric 10 Hz downlink / 0.5 Hz slotted TDMA uplink, and serial radio transport.
- **Flight Safety & V1 Acceptance**: Pre-arm interlocks, 120 m ceiling enforcement, dynamic trajectory geofence, selective per-drone abort, black-box flight recorder with replay, and 3S LiPo sag telemetry.
- **Taramandal Nano 240 Pro Hardware Track**: Companion sub-250 g DGCA Nano show-drone programme (FreeCAD FEM digital twin, KiCad EDA, ROS 2 URDF, DFMA scaling blueprint).

## High-Level Architecture

```mermaid
flowchart LR
  Studio["Choreography Studio (3D / Music Beat-Snap / .skyc)"] --> Validator["tara-core Safety & Geofence Validator"]
  Validator --> Compiler["Deterministic Binary Mission Compiler (Ed25519 Signed)"]
  Compiler --> GCS["FastAPI + MAVSDK Ground Control Station"]
  GCS --> Sim["tara-sim / PX4 SITL + Gazebo"]
  GCS --> Radio["Serial Radio & Slotted TDMA Fleet Link"]
  GCS --> Views["Ops Dashboard · CesiumJS Globe · 1,000-Drone Night-Sky HUD"]
```

## Technology Stack

| Component / Technology |
|---|
| `Python` |
| `FastAPI` |
| `PX4` |
| `MAVSDK` |
| `Gazebo` |
| `React` |
| `Three.js` |
| `CesiumJS` |
| `SQLite / Telemetry` |

## Latest Updates

### V1 Hardware & Telemetry Gate (2026-11-27)
- Added 3S LiPo auto-detection, dynamic load sag protection, and mechanical vibration telemetry.
- Added Pixhawk flight agent, parameter dump, and DataFlash forensic tooling.
- Shipped serial radio transport for 10 Hz broadcast downlink and slotted uplink with link-health HUD.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
