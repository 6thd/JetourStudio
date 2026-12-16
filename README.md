# Jetour Studio

Experimental Android infotainment projection companion for the original Jetour X70 (2020) display.

**Status: discovery only. No compatibility or road-use certification.**

## Objective
Develop a modular, reversible projection application without replacing or modifying the vehicle head unit. Preserve original controls and camera priority. Existing Android Auto adapter remains the fallback.

## Engineering gates
1. J01: record observed connection behavior and unknowns.
2. J02: inspect candidate upstream source, licensing, permissions and protocol compatibility offline.
3. J03: test a minimal projection session while stationary, only after review and owner approval.
4. J04: implement modular transport, rendering and touch handling after a compatibility pass.
5. J05: build an accessible, distraction-minimized dashboard.
6. J06: validate disconnect, recovery, camera priority and safety before any release.

## Non-goals
No root, firmware flashing, MCU/CAN changes, access-control or driving-safety bypasses. No sensitive data or vehicle identifiers in public logs. No claims of native APK support without evidence.

All development after initialization belongs on feature branches, with review before merging. No third-party code imported until license and provenance are verified.
