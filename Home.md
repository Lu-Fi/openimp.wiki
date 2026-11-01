# OpenIMP: open libimp for Ingenic SoCs

> **Status: RC2 (v2026.10.25-rc2) tagged, RC3 in progress.** Gate SoCs: T10, T20, T21, T23, T31, T40, T41 (T30 experimental, no camera). Rules: [Release Gates](Release-Gates); live matrix: https://lu-fi.github.io/openimp/feature-matrix.html; board: https://github.com/users/Lu-Fi/projects/1. RC1 releases (kept for history): Releases: [openimp](https://github.com/Lu-Fi/openimp/releases/tag/v2026.10.11-rc1), [open-tx-isp](https://github.com/Lu-Fi/open-tx-isp/releases/tag/v2026.10.11-rc1). Feature matrix: [Feature Matrix](Feature-Matrix). Branches and tags: [Release Scheme](Release-Scheme).

OpenIMP is an open implementation of Ingenic's `libimp` video API (framesource, ISP tuning, encoder, JPEG, OSD, IVS, audio I/O). This wiki documents the whole open stack; the kernel-driver view is in the companion wiki.

The open stack is a replacement for the vendor camera media stack on Ingenic T-series SoCs (T10, T20, T21, T23, T30, T31, T40, T41):

| Component | Replaces | Repository |
|---|---|---|
| **open-tx-isp** | vendor kernel driver `tx-isp-<soc>.ko` | https://github.com/Lu-Fi/open-tx-isp |
| **OpenIMP** | vendor userspace `libimp.so` | https://github.com/Lu-Fi/openimp |

It is used in [thingino](https://github.com/themactep/thingino-firmware) firmware, selected with `BR2_PACKAGE_THINGINO_ISP_OPEN=y`. The packages live in the upstream branch `aperto` (pull request #1756) and are pinned to a revision of OpenIMP and open-tx-isp; with RC1 they can pin the tag `v2026.10.11-rc1` of both repositories. The goal is behavioural equivalence with the vendor stack, plus fixes and extras where the vendor stack is weak (see [Beyond the Vendor](Beyond-the-Vendor)).

## Status: RC2 tagged, RC3 in progress (2026-11-01)

- **RC2 `v2026.10.25-rc2`** (OpenIMP `e4d11eee`, open-tx-isp `e4c2b1da`): T41 complete against the matrix, T40 usable end to end on the open driver, T31 MXU2 AWB. Release note and upgrade notes: [Release Scheme](Release-Scheme).
- **RC3 (in progress, `next`):** every vendor function a streamer calls works on the seven gate SoCs: all 1787 streamer-function cells work (T40 CPU load is vendor-like, #84 is paused and the resets #94 and #108 are unexplained), and the RC3 gate is RED while any critical/high severity issue or RC3-milestone issue is open (3 blocking issues (2 critical, 1 high; as of 2026-11-01); see the generated Release gates section). Newest device evidence (2026-11-01): T40 images agg65b to agg65f apitest PASS 398 / FAIL 0 with 6 reload cycles each, T41 camera runs for the ISP controls, T10/T23 encoder CPU -30 %/-48 %, T30 driver fixes in QEMU only. **Release 1:** RC3 published plus 14 days fleet soak. See [Release Gates](Release-Gates) and [Per-SoC Status](Per-SoC-Status).
- New since RC2 (all in [Changelog](Changelog), user-visible items in [Beyond the Vendor](Beyond-the-Vendor)): fallback frame "NO SENSOR SIGNAL" on by default on T40/T41, JPEG reuse marker, T40 3A without client, T21/T20/T23/T41 ISP fixes, one device test app per SoC ([Testing](Testing)).

## Status of RC1 (v2026.10.11-rc1, 2026-10-11)

- **Release SoCs:** T10, T20, T21, T23, T31. **Experimental** (not part of the release promise): T30 (no device in the lab, host/build evidence only), T40 (first device run only) and T41 (channel 1 and night colour open). Per SoC: [Per-SoC Status](Per-SoC-Status).
- **Code:** OpenIMP agg-35 (687a68e4, plus documentation) and open-tx-isp 6e464ac7. The agg-35 soak ran on 10 cameras from 2026-10-10 18:04 to 2026-10-11 08:00 (about 14 h): 0 kernel oopses, 0 unexplained reboots, 0 application restarts.
- **Known issues:** T41 channel 1 colour at night; one unexplained T31 black picture of about 80 s; T23 day/night flapping at dusk (day/night is decided by the application; the library and driver report sensor values); T40 CBR at about 20 % of the target rate and no H.265. Full list: [Changelog](Changelog#rc1-v20261011-rc1).
- **After RC1 (`next`, agg-36 to agg-38, not released):** build and host tests only, no soak yet. Device-tested on their branches: T40 rate control, H.265, ISP OSD, night-mode calls, AWB statistics (T23/T31/T40/T41), seven T41 ISP tuning calls, T41 reload fixes. In progress, not in `next`: the open T40 kernel driver (real frames on the T40XP/sc830ai board). See [Changelog](Changelog).
- **Where to look:** [Feature Matrix](Feature-Matrix) (open versus vendor, per SoC, with the tag-pinned full matrix and HTML version), [Changelog](Changelog), release pages linked above.
- Image tuning is not yet vendor-equivalent on every sensor. Stability of the kernel driver comes before new features.

## Pages

- [Supported SoCs and Sensors](Supported-SoCs-and-Sensors) - what works where
- [Architecture](Architecture) - driver, library, memory regions, encoders
- [Building](Building) - standalone and thingino, BR2 options
- [Installing and Switching](Installing-and-Switching) - open versus vendor stack, boot guard
- [Module Parameters](Module-Parameters) - open-tx-isp load-time parameters
- [Environment Variables](Environment-Variables) - OPENIMP_* switches
- [Beyond the Vendor](Beyond-the-Vendor) - extra features and how applications use them
- [API Reference](API-Reference) - every ISP, FrameSource, Encoder, OSD, IVS, Audio, DMIC and System function explained, with per-SoC status ([ISP](API-ISP), [FrameSource](API-FrameSource), [Encoder](API-Encoder), [OSD](API-OSD), [IVS](API-IVS), [Audio](API-Audio), [DMIC](API-DMIC), [System](API-System))
- [Memory](Memory) - rmem, ispmem, MMAP pool, shortfall log lines
- [Troubleshooting](Troubleshooting) - log lines and their meaning
- [Testing](Testing) - device checks, the A/B method, the device API test app, QEMU first
- [Performance](Performance) - open stack versus vendor stack: sizes, memory, CPU, latency, bitrate
- [Feature Matrix](Feature-Matrix) - open versus vendor feature matrix (link to the generated, filterable page)
- [Per-SoC Status](Per-SoC-Status) - one row per SoC (current counts)
- [Changelog](Changelog) - newest changes first, RC1 summary and the full dated log
- [Release Scheme](Release-Scheme) - main, next, aperto, tags (RC1, RC2)
- [Release Gates](Release-Gates) - RC3 and Release 1 rules, current counts, matrix and board links
- [Test Pattern](Test-Pattern) - synthetic test pictures, modes 1-5

## Reporting a problem

Open an issue at https://github.com/Lu-Fi/openimp/issues (library, encoder, application integration) or https://github.com/Lu-Fi/open-tx-isp/issues (kernel driver, ISP, memory). If unsure, use openimp. What to include: [Troubleshooting](Troubleshooting#reporting-a-problem).

## Companion wiki

Kernel driver: [open-tx-isp wiki](https://github.com/Lu-Fi/open-tx-isp/wiki)

## Conventions

Test cameras are anonymised as cam-A (T31), cam-B (T23), cam-C (T20), cam-D (T21), cam-E (T10), cam-F (T41); cam-G and cam-H are further T23 cameras (other sensors), cam-K is a T40. Flash only complete OTA images.
