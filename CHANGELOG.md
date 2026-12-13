# Changelog

All notable product updates, milestones, and public release notes for **Taramandal — Autonomous Drone Light-Show Platform** are documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [V2 Scene Graph & Sprint 3 Readiness] — 2026-12-14

- **Sprint 1 (Safety & CI)** and **Sprint 2 (Integration & Release Stability)** reached **100% completion**; **Sprint 3** at **9/11 complete**.
- **V2 Choreography Engine:** Completed the 3D Scene Graph backend (2D/3D parametric shapes, Bezier splines, hull fit, keyframe animation, text & QR code formations, and array modifiers) with **1,821+ Studio tests** passing.
- **Autonomy & RF Security:** Added authenticated broadcast triggers (keyed tag + anti-replay counter, fail-closed emergency frames) and onboard velocity/acceleration feedforward achieving **5 cm tracking** in simulation.

## [Public Showcase] — 2026-12-09

- Launched public showcase, release-notes, and community issue tracker while core flight/GCS codebase continues in private development.

## [V1 Hardware & Telemetry Gate] — 2026-11-27

- Added 3S LiPo auto-detection, dynamic load sag protection, and mechanical vibration telemetry.
- Added Pixhawk flight agent, parameter dump, and DataFlash forensic tooling.
- Shipped serial radio transport for 10 Hz broadcast downlink and slotted uplink with link-health HUD.

## [V1 SITL Acceptance & Scale] — 2026-10-01

- Completed end-to-end Studio-to-GCS PX4 SITL + Gazebo acceptance flights and single-drone hover fault matrix.
- Measured black-box flight recorder replay at 1,000 drones and optimized `/api/validate` to sub-second latency.
