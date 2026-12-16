# J01–J02 — Discovery and compatibility gate

Date: 2026-12-16. Status: OPEN — documentation only, no device execution approved.

## Evidence from owner observations
- Target: factory Jetour X70 (2020), hardware V1.0.2, software V2.37-i1.1-jy01.nor001, protocol V1.0.3-4h.
- Factory Carbit menu includes an Android USB / EasyConnection page.
- Existing WIZCAR T01 attached by USB; Android Auto notification appears on paired phone; projected touch works; app availability is limited.
- Direct phone connection without the adapter has not worked in owner testing. Do not assume native Android, APK installation, direct projection, Wi-Fi support, or a particular resolution.
- Keep the functioning adapter as fallback.

## Candidate upstream (documentation reviewed, not a code audit)
- [README](https://github.com/headlink-app/headlink/blob/main/README.md): phone-side Carbit projection, Android 10+, USB/Wi-Fi, virtual display, H.264, fake-car simulator, optional Shizuku for native apps.
- [LICENSE](https://github.com/headlink-app/headlink/blob/main/LICENSE): Apache-2.0. Before reuse, pin commit, verify provenance and third-party licenses, retain required notices and mark changes.
- [Compatibility](https://github.com/headlink-app/headlink/blob/main/docs/compatibility.md): X70 Plus reference, not X70 2020. Reports a head-unit freeze once when USB was connected during Wi-Fi session.
- [Security](https://github.com/headlink-app/headlink/blob/main/SECURITY.md): upstream certificate and release hash verification; raw logs may contain sensitive content.
- [Protocol notes](https://github.com/headlink-app/headlink/blob/main/docs/protocol/README.md): confidence varies; USB AOA and ADB tunnel discussed; authentication and handshake details not fully established in summary. No authentication bypass permitted.
- Documentation is mutable; record a pinned upstream revision and actual source evidence before accepting J02.

## J02 required offline checks
1. Inspect manifest, exported components, permissions, dependencies, build scripts, CI and release provenance at pinned revision. Do not disable Play Protect or grant broad permissions to install.
2. Audit USB role negotiation, protocol version handling, parser length limits, authentication handling, touch input scope, audio focus, disconnect and timeouts. Reject unsafe or unneeded privileged behavior.
3. Verify simulator and JVM tests in isolated environment; add malformed-frame, disconnect, invalid dimensions and input-boundary tests. No vehicle or phone connection in this step.
4. Determine minimal unprivileged dashboard mode. No Shizuku, notification access, contacts, messaging, background autostart or broad app launching for initial probe.
5. Record evidence and limitations, obtain owner approval before any APK installation or vehicle test.

## J03 stationary test plan (NOT AUTHORIZED by this document)
Use a parked vehicle in a safe location, one transport at a time. Preserve OEM UI and normal vehicle controls. Do not modify firmware, MCU, CAN, or safety interlocks.
- Baseline original home/adapter session, camera availability and exit procedure.
- Stop adapter session normally; disconnect adapter; try only reviewed direct USB transport. If unsupported, record failure, do not force or flash.
- Check handshake, negotiated dimensions and codec; display a static test pattern and touch targets. Verify bounds and orientation.
- Check clean exit, disconnect, reconnect and OEM UI restoration. Restore adapter after ending session.
- Camera priority must be validated separately under safe stationary conditions with qualified assistance where necessary; no motion required for initial tests.
- Abort immediately on freeze, boot loop, loss of OEM UI, unexpected privileged prompt, abnormal audio or camera behavior. Restore known-good configuration via normal documented controls; do not repeat a failing test without review.
- Redact logs before sharing: no serials, VIN, MAC, credentials, messages, contacts or location data.

## Acceptance decision
J02 PASS requires actual source review, provenance, offline tests and reviewed minimal permission profile. J03 PASS additionally requires observed direct handshake, visible correctly sized dashboard, bounded touch, clean disconnect/recovery and preserved OEM safety behavior. No claim of road-use readiness. No unrestricted apps or video for driver while driving. If direct transport fails, keep WIZCAR and evaluate supported official Android Auto app categories or documented SDK options.
