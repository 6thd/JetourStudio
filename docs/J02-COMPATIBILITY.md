# J01–J02 — Discovery and compatibility gate

Date: 2026-12-16. Status: OPEN — documentation only, no device execution approved.

## Evidence from owner observations
- Target: factory Jetour X70 (2020), hardware V1.0.2, software V2.37-i1.1-jy01.nor001, protocol V1.0.3-4h.
- Factory Carbit menu includes an Android USB / EasyConnection page.
- Existing WIZCAR T01 attached by USB; Android Auto notification appears on paired phone; projected touch works; app availability is limited.
- Direct phone connection without the adapter has not worked in owner testing. Do not assume native Android, APK installation, direct projection, Wi-Fi support, or a particular resolution.
- Keep the functioning adapter as fallback.

## Candidate upstream (documentation reviewed, not a code audit)
- [README](https://github.com/headlink-app/headlink/blob/126b05e3f3b8eafa17a0c626818af9a7b0b0d59d/README.md): phone-side Carbit projection, Android 10+, USB/Wi-Fi, virtual display, H.264, fake-car simulator, optional Shizuku for native apps.
- [LICENSE](https://github.com/headlink-app/headlink/blob/126b05e3f3b8eafa17a0c626818af9a7b0b0d59d/LICENSE): Apache-2.0. Before reuse, pin commit, verify provenance and third-party licenses, retain required notices and mark changes.
- [Compatibility](https://github.com/headlink-app/headlink/blob/126b05e3f3b8eafa17a0c626818af9a7b0b0d59d/docs/compatibility.md): X70 Plus reference, not X70 2020. Reports a head-unit freeze once when USB was connected during Wi-Fi session.
- [Security](https://github.com/headlink-app/headlink/blob/126b05e3f3b8eafa17a0c626818af9a7b0b0d59d/SECURITY.md): upstream certificate and release hash verification; raw logs may contain sensitive content.
- [Protocol notes](https://github.com/headlink-app/headlink/blob/126b05e3f3b8eafa17a0c626818af9a7b0b0d59d/docs/protocol/README.md): confidence varies; USB AOA and ADB tunnel discussed; authentication and handshake details not fully established in summary. No authentication bypass permitted.
- Documentation is now pinned; see R02 pinned-source register and J01 evidence register below. Actual source audit and offline execution remain mandatory before accepting J02.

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

## Review response — ten required amendments (2026-12-16)
Status: OPEN. Requirements below supersede any less restrictive wording above. No J03 authorization.

### R01 — Target phone and failed direct connection
Owner reported Huawei phone, successful Android Auto notification and touch with WIZCAR T01, and no working EasyConnection when the adapter is removed. This does not establish whether a direct USB accessory session was negotiated.
Required owner evidence (all unconfirmed): exact phone model/model code; EMUI/HarmonyOS and Android API/version; Google services installation mode and version (Android Auto works, not proof of native GMS certification); EasyConnection version; USB cable data capability, port, phone USB mode; accessory prompt/permission versus charge-only; exact prior test sequence and result. Record OS/build only as necessary; no IMEI, serial, phone number, accounts, or unredacted screenshots in this public repo. Do not request a new vehicle test under J02.

### R02 — Pinned upstream evidence
Retrieved via GitHub on 2026-12-16. Candidate commit: [126b05e3f3b8eafa17a0c626818af9a7b0b0d59d](https://github.com/headlink-app/headlink/commit/126b05e3f3b8eafa17a0c626818af9a7b0b0d59d). Git blob object IDs returned by GitHub at that exact commit (not SHA-256 archive checksums):

| File | Git blob ID |
|---|---|
| README.md | 75504d6bf594b283c3db913e10f18cf1a718064b |
| LICENSE | d645695673349e3947e8e5ae42332d0ac3164cd7 |
| SECURITY.md | 988dcc520d0974d4b43ee6c940d94edf58f83b16 |
| docs/compatibility.md | 49f07a990d31d8dac3e75d97edfcaa22e16a90b3 |
| docs/protocol/README.md | bb30d1abae0a12171f3d82652e65e5b697bdf1ca |
| app/app/src/main/AndroidManifest.xml | 8d68664a2ea8310a690d2a31b584c75bb62740a2 |

Before executable audit: acquire exact revision in isolated environment, verify Git objects, record archive SHA-256, inventory dependencies and licenses, preserve notices. No upstream code imported here.

### R03 — Protocol layers

### R04 — Evidence discrepancy
V1.0.3-4h is the vehicle's displayed protocol label; 6.6.2 is the reference phone app version in upstream compatibility notes; X70 Plus 2023 is the maintainer's reference vehicle. No numerical comparison proves compatibility. README claims operational USB/Wi-Fi/H.264; protocol overview includes inferred USB/authentication/video, unknown ports and handshake in its summary, despite its diagram naming channels. Record each claim with pinned file:line, test/capture provenance, confidence and unresolved discrepancy; inspect real implementation and tests; distinguish simulator from actual vehicle evidence. No authentication bypass.

### R05 — AOA / ADB tunnel stop condition
Trace USB role negotiation, accessory consent, user-space adbd versus Android system debugging, privilege and authorization boundaries, and whether minimal mode can omit the tunnel. Record source call chain and offline positive/negative tests. Do not enable system USB debugging or grant shell privileges on owner phone during J02; do not permit an unauthenticated or overprivileged tunnel. If required behavior cannot be justified safely, stop and evaluate supported alternatives.

### R06 — Artifact provenance
Upstream README suggests overriding or temporarily disabling Play Protect; this project explicitly rejects those instructions. Do not override warnings, disable scanning, or use ADB to evade installation restrictions. A reviewed pinned-source build with an approved signing key, or verified official release with independently trusted expected certificate and SHA-256, is necessary but not sufficient. Upstream SECURITY.md lists certificate SHA-256 aa89d9106fcfc189f75bfe1d8341864dc8b961be5651600f3c4198a1d651ca2b (documented claim, no APK verified). Unexpected warning or mismatch = stop. No installation authorized.

### R07 — Provisional USB-only allowlist (deny by default)
Initial static evidence: [AndroidManifest.xml at pinned commit](https://github.com/headlink-app/headlink/blob/126b05e3f3b8eafa17a0c626818af9a7b0b0d59d/app/app/src/main/AndroidManifest.xml), lines 6–36 (permissions), 101–114 (exported MainActivity and accessory filter), 117–124 (notification listener), 127–129 (connected-device service), 133–149 (companion service and Shizuku provider). The upstream app is NOT acceptable unchanged for the minimal probe.
Proposed maximum permissions, subject to necessity evidence and merged manifest review: android.permission.INTERNET (only if local USB tunnel sockets require it, no internet egress); android.permission.ACCESS_NETWORK_STATE (only if demonstrated necessary); android.permission.FOREGROUND_SERVICE and android.permission.FOREGROUND_SERVICE_CONNECTED_DEVICE (only if required by target API and USB session lifecycle). USB accessory access must be explicitly requested when needed and checked with UsbManager.hasPermission; a system dialog is not guaranteed per connection or session. Remove the USB_ACCESSORY_ATTACHED manifest filter and associated metadata in the minimal probe; use manual enumeration, requestPermission where needed, and a separate explicit in-app approval for each session. Never auto-open an accessory or rely on a remembered default. OS permission and user approval are not proof of peer identity. No other permission automatically approved.
Exported components: only launcher MainActivity (validate incoming intents; no USB auto-launch filter); no other exported service/provider/receiver. Internal service: non-exported connectedDevice foreground service only if needed. Any dependency-added component or permission, including notification permission, wake lock, location, microphone, contacts, call, Bluetooth, Wi-Fi Direct, multicast, overlays, package discovery, companion/background privileges, notification listener or Shizuku, requires separate review; excluded from first probe. No Wi-Fi or audio capture in USB-first scope. If OS requirements conflict with the allowlist, stop and revise the gate, not the security controls. Final allowlist requires merged manifest inspection, file:line rationale and tests.

### R08 — Proposed numerical acceptance, not measurements
Freeze these draft targets after a reviewed baseline; no threshold changes after a failed trial without documented approval.

| Metric | Proposed J03 requirement |
|---|---|
| Known-good WIZCAR baseline | 3 normal sessions; record negotiated/display resolution if observable, time to first frame, audio, touch, steering controls, camera priority, 15 min stability; mark unavailable data explicitly |
| Direct connect | 3/3 sequential attempts, each first valid frame within 15 s of confirmed connection consent; abort on first failure |
| Display | negotiated dimensions recorded; full test pattern visible without cropping or distortion |
| Rendering | target 30 fps; at least 24 fps mean during 60 s animated test; measurement source recorded; not proof of decoder FPS unless actually measured |
| Touch | 25/25 stationary grid targets within 2% of screen dimension; no unintended targets or out-of-bounds actions |
| Touch latency | p95 <= 250 ms over 25 samples, with measurement method/uncertainty |
| Stability | 30 min continuous session, zero freeze/crash/unexpected disconnect |
| Disconnect | 3/3 clean cycles, OEM UI restored within 5 s of normal session exit; adapter fallback restored after test |
| Safety | zero loss of OEM controls/camera priority; separate safe stationary OEM verification; audio/steering unchanged versus baseline or explicitly unverified (blocks broader release) |

No road-use approval from these metrics. Baseline and test execution require owner-approved stationary plan. If a measurement is unavailable, report NOT MEASURED rather than pass.

### R09 — Recovery and stop procedure
Before J03, obtain exact documented OEM restart/exit method for the target unit and record it; unknown method blocks physical test. If frozen: stop test and stay parked, wait up to 30 seconds for normal recovery, disconnect test cable once if safe, wait for normal OEM UI, then use only the documented OEM recovery method if needed. No reset, service menus, battery disconnection, flashing or repeated attempts. If OEM/camera functions fail to recover, stop using the experimental setup and contact qualified service. Log redacted event and recovery result; do not reconnect test build without review.

### R10 — Network and logs
Audit socket binding and interfaces, ensure USB-only probe exposes no listener to unrelated networks; no cloud egress, no unnecessary services; test rejection of unauthorized peers, timeouts, oversized/negative length and malformed frames, session teardown and resource bounds. For any later Wi-Fi Direct proposal, require separate gate covering peer authentication, scoped binding, strong unique session credentials, secret lifecycle and network isolation. No raw logs, no auto-upload; locally sanitize and manually review before export; remove IDs, addresses, tokens, app names, notifications, touches, contacts and destinations. Validate redaction with synthetic sentinel tests.

## Gate disposition after review
R01 owner evidence pending; R02 commit and six file object IDs recorded, archive SHA-256 pending; R03–R10 requirements defined, technical proofs and measurement pending. J02 remains OPEN, J03 NOT AUTHORIZED, PR #1 remains Draft. Final J02 requires pinned file:line evidence, verified provenance/dependencies, isolated offline test results, reconciled protocol/ADB findings, final allowlist, and explicit owner approval before physical testing. No code execution, APK installation, vehicle connection, or merge was performed.

## Independent follow-up review — Muse (owner-relayed; 2026-12-16)
- INTERNET is not a local-only permission. Omit it if a safe transport can work without sockets; otherwise justify necessity, inspect all socket/HTTP/DNS paths and dependency code, enforce USB-only scoped listeners, and verify no external egress under isolated negative tests and network observation. A loopback listener alone is not proof of process-wide no-egress or peer identity.
- The proposed 3/3 sessions and 25 touch samples are exploratory smoke-gate targets only. Report individual observations and measurement uncertainty; p95 from 25 observations is descriptive, not reliable tail certification. Broader reliability requires a separately approved, larger and varied sample plan, not implied by J03.
- Store exact phone/build/setup evidence in an owner-controlled private record, not this public repository; publish only reviewed, minimal non-identifying compatibility summaries. Never publish raw logs or screenshots with identifiers.

## J02-A — Initial pinned static source observations
Scope: selected source files read at pinned commit 126b05e3f3b8eafa17a0c626818af9a7b0b0d59d. Not a complete audit; no code executed. Paths below refer to that upstream commit.

| Evidence | Observation | Gate disposition |
|---|---|---|
| app/app/src/main/kotlin/headlink/app/MirrorService.kt:325–341 | USB accessory is opened via Android UsbManager and the app constructs an in-process ADB transport with a limited service-port set. This is not by itself evidence of requiring Android system USB debugging. | Actual permission path and necessity of tunnel remain open. |
| app/core/transport/src/main/kotlin/headlink/transport/adb/AdbDaemon.kt:25–60, 124–134 | Service opener supports constrained local forwarding when configured; daemon explicitly omits ADB AUTH. Identity parsing is not proof of authentication. | BLOCKED for adoption under current no-unauthenticated-tunnel gate. Do not weaken gate; assess documented authenticated alternative or provable equivalent authorization boundaries before owner review. |
| app/app/src/main/kotlin/headlink/app/MirrorService.kt:200–212, 230–235, 314–321 | Production wiring binds servers to all interfaces with a peer filter and starts Wi-Fi when no accessory is present or USB ends. | BLOCKED for USB-only probe as-is; scope listeners, prohibit automatic transport fallback, prove session teardown and verify peer authorization/no egress. |
| app/core/protocol/src/main/kotlin/headlink/protocol/MirrorServer.kt:45–75, 89–101; PxcServer.kt:71–108 | Binding and peer filters are configurable; actual service wiring, not defaults, determines exposure. | Review peer filter and session identity; verify isolation in tests. |
| app/core/transport/src/test/kotlin/headlink/transport/UsbPathEndToEndTest.kt:27–49 | JVM test substitutes local sockets for physical USB and uses simulated host. | Useful candidate test; no execution here, not proof of Huawei AOA or vehicle compatibility. |

Additional Git blob IDs retrieved at pinned revision:
- docs/protocol/transport-usb.md: c0e4b981209f97df0391cb41d4ff73dce05d05a1
- app/app/src/main/kotlin/headlink/app/MirrorService.kt: 9bbef56b0d1681923d378d74996b45e1abbaccfb
- app/core/transport/src/main/kotlin/headlink/transport/adb/AdbDaemon.kt: a2ebefc7157c73441f069771ad43da833d3d4dfa
- app/core/protocol/src/main/kotlin/headlink/protocol/MirrorServer.kt: 6aeb52da711535ee5830a63bdfb9841454ff8ee6
- app/core/protocol/src/main/kotlin/headlink/protocol/PxcServer.kt: 3f33955b99510a8315ea3e3c8d1d322555419b7b
- app/core/transport/src/test/kotlin/headlink/transport/UsbPathEndToEndTest.kt: 4e1da386615a401482afbfde404d9fa102d1919d

Decision: J02-A partial static evidence only. J02 OPEN, J03 NOT AUTHORIZED, no upstream import or merge. Isolated acquisition, SHA-256, complete source/dependency review and offline execution remain outstanding. Authentication gate is unresolved; no workaround or privilege expansion authorized. Do not proceed to device testing even if simulator tests pass.

## Second review response — Wateen and Muse (owner-relayed, 2026-12-16)
Reviewers are identified as relayed by the owner, not verified GitHub reviewer accounts. Response authored by Afaq (assistant). Earlier initial review identity is not independently established; do not invent attribution.

### J01 evidence register (observations relayed by owner)
Recorded 2026-12-16, source: project discussion and owner-supplied screen photographs; exact original photo/test timestamps not independently verified. No raw photos uploaded.
| ID | Observation | Evidence status |
|---|---|---|
| E01 | X70 2020 and displayed hardware/software/protocol versions as above | Owner report and photographed version screen; recorded 2026-12-16 |
| E02 | Factory Carbit menu and Android USB/EasyConnection page | Owner photographs; recorded 2026-12-16 |
| E03 | WIZCAR T01 attached to vehicle USB; phone notification says Android Auto connected; projected touch works and app selection is restricted | Owner report and photographs; recorded 2026-12-16 |
| E04 | Without adapter, EasyConnection does not work in reported setup | Owner report; recorded 2026-12-16; precise test date, sequence, cable, phone and USB state not established |
| E05 | Exact target phone and OS, app versions, USB conditions | MISSING; owner-private record required; no new test requested |
| E06 | OEM restart/recovery instructions matching original 2020 head unit | MISSING; verified manual or written dealer guidance required |
Displayed hardware/software/protocol version labels and vehicle model/year are permitted public compatibility metadata, not unique unit IDs. VIN, serial, MAC, credentials, raw logs and exact personal device setup remain private. J01 PARTIAL; evidence register is not a claim of completed discovery.

### R05/R07 correction — trust boundaries and named threat
Pinned MainActivity.kt:610–628, 638–652 shows automatic service start from attachment intent and a separate permission request path. accessory_filter.xml:6–8 matches generic manufacturer/model labels, not a unique or authenticated device. Android's official [USB accessory overview](https://developer.android.com/develop/connectivity/usb/accessory) and [UsbManager API](https://developer.android.com/reference/android/hardware/usb/UsbManager) describe automatic grants through accessory handling/default selection and temporary grants. A per-connection system dialog is not guaranteed. Use the revised R07 manual session rule.
Threat: untrusted or impersonating USB accessory with plausible generic labels may gain access to the projection session after Android permission is granted; absent authenticated peer/session binding, confidentiality of rendered content and integrity of touch/control input are at risk. This is a static threat assessment, not a demonstrated exploit on a phone or car. The generic filter alone does not grant access or prove arbitrary access without OS permission. USB consent, app-level consent, and peer authentication are distinct controls.
Pinned CarDiscovery.kt:57–65 accepts loopback or IPv4 addresses in a hotspot subnet. Network membership is not cryptographic identity. Hotspot access alone must not qualify a device for a projection session. The upstream filter is not an adequate peer-authentication control; app-specific authentication evidence remains unresolved. Wi-Fi is out of scope for initial probe.
Additional pinned Git blob IDs:
- app/app/src/main/kotlin/headlink/app/MainActivity.kt: e64fd423d2927437c4b22fd768295179fa368792
- app/app/src/main/res/xml/accessory_filter.xml: eaf47d1f73407d755efb09b40bc58ebcb18f8de8
- app/core/transport/src/main/kotlin/headlink/transport/wifi/CarDiscovery.kt: 02c07911d62ab7a0b6640c4dba8ec049bb3dd3ea

### ADR-001 — Independent app with selective reuse, not full fork
Proposed engineering decision: maintain JetourStudio as independent project, reuse only pinned, audited Apache-2.0 components after license/provenance and owner approval. Reject running or forking the whole app unchanged; avoid carrying unused Wi-Fi, privileges, services and UI. Contribute isolated fixes upstream only later with owner approval, respecting upstream security disclosure procedure. Do not publish vulnerability reproductions or raw reports. Investigate whether a supported direct AOA transport or authenticated projection mode actually exists, without assuming it does. If original head unit cannot support an authenticated or equivalently authorized session under the agreed gate, stop direct Headlink path; retain WIZCAR and evaluate supported Android Auto categories/official SDK. No weakening gate, privilege expansion, or source import to make tests pass.
License: upstream Apache-2.0 verified, JetourStudio root LICENSE pending owner selection. Proposed Apache-2.0 for project if owner approves; do not imply repository is licensed merely because public. Before any reuse add required upstream license/copyright/NOTICE where applicable, mark modifications and verify dependency obligations. No upstream code copied yet.

### Owner approval and phase gates
Approval channel: explicit written owner decision in the project conversation or verified owner GitHub PR comment, recorded as a redacted approval entry with date, decision, PR/head SHA, exact scope, constraints and evidence reference. If conversation approval, owner or delegated recorder records a non-sensitive summary in PR; no fabricated signature. Any changed artifact/scope invalidates prior approval for that scope. Silence, review praise, green checks and Draft status do not grant permission. Current physical-test, import, release and merge approvals: NONE.
J02: existing R01–R10 requirements plus static/isolated evidence and approved architecture.
J03: separately authorized stationary smoke gate R08/R09, no broader reliability claim.
J04: only after J03 and separate approval; audited modular engine with no unauthorized transports, deterministic session lifecycle, all agreed offline positive/negative tests pass, zero unresolved critical/high safety/security findings, and stationary regression under approved plan.
J05: only after J04; accessible custom UI and bounded touch, no distracting driver video or unrestricted apps while driving; approved UI test matrix passes, 0 regressions in OEM exit/camera/controls; no new sensitive permissions without review.
J06: only after J05; independent review of security, privacy, artifact provenance, compatibility and documented recovery; agreed larger reliability plan completed, no unresolved high/critical issues, explicit owner release approval. No implication of road-use certification.
Recovery evidence: public search located manuals/resources for other versions or aftermarket units, but no verified restart instruction matching original X70 2020 V2.37. E06 remains a physical test blocker; obtain OEM/dealer instructions, do not infer a button sequence from another model.

Decision after Wateen/Muse: J01 PARTIAL, J02 OPEN (architecture proposal and source evidence partial), Headlink unchanged NO-GO, J03 NOT AUTHORIZED, PR #1 HOLD/Draft. No physical tests, source imports, APK, build execution, or merge. Next: isolated source acquisition and architecture feasibility, with no new design implementation until trust boundary is resolved.
