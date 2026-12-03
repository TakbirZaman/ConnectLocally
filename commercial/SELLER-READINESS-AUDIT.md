# Commercial readiness audit

Audit date: 2026-12-03  
Scope: README, remaining-work record, and validation evidence. No new platform/device tests were executed.

## Product summary
Cross-platform LAN file transfer and explicitly approved remote-control functionality, with Windows, Linux and Android packages documented in the README.

## Existing evidence
The repository records Rust/Flutter test results, CI build/package checks, Linux X11 integration, TLS transfer and large-file loopback evidence. These are historical records tied to the revisions and environments described in VALIDATION.md; they are not fresh verification of the current branch.

## Release blockers and risks
- Complete real-device Android acceptance across supported OS versions, OEM power management, permission denial/revocation, rotation, foreground lifecycle and 16 KiB page-size devices.
- Complete real GNOME/KDE Wayland portal/PipeWire consent, input and cleanup tests.
- Complete physical LAN/mDNS/interface-change, Wi-Fi interruption, force-kill, disk-full and power-loss scenarios.
- Establish stable production signing keys, protected backup/recovery, release provenance and update strategy. Current documentation says signing remains outstanding.
- Re-test all platforms against the exact release commit and publish checksums and build provenance.
- Make remote-control consent, permissions, scope, session termination and platform limitations prominent in onboarding and store descriptions.

## Product limitations to disclose
PNG streaming at up to 4 fps has bandwidth/CPU tradeoffs; multi-monitor selection is limited; Windows secure-desktop input is unsupported; Wayland depends on OS portals/PipeWire; Android remote input is constrained and requires fresh OS consent.

## Commercial packaging
Sell/position this as a privacy-oriented LAN utility with clear platform matrix and transparent remote-control limitations. Do not claim universal unattended remote desktop support.

## Status
**Advanced beta; not a fully launch-certified release.** Existing CI evidence is substantial, but device acceptance and stable signing/update delivery remain open.
