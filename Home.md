# OpenIMP: open libimp for Ingenic SoCs

> **Status: RC3 (v2026.11.07-rc3) released, RC3 gate green.** Gate SoCs: T10, T20, T21, T23, T30, T31, T40, T41 (T32/T33 joined the Release 1 gate on 2026-11-25). Release note: [RC3](https://github.com/Lu-Fi/openimp/releases/tag/v2026.11.07-rc3). Rules: [Release Gates](Release-Gates); **website: https://lu-fi.github.io/openimp/** (status per SoC, light-box protocols open vs vendor, trend per camera); live matrix: https://lu-fi.github.io/openimp/feature-matrix.html; board: https://github.com/users/Lu-Fi/projects/1. RC1 releases (kept for history): Releases: [openimp](https://github.com/Lu-Fi/openimp/releases/tag/v2026.10.11-rc1), [open-tx-isp](https://github.com/Lu-Fi/open-tx-isp/releases/tag/v2026.10.11-rc1). Feature matrix: [Feature Matrix](Feature-Matrix). Branches and tags: [Release Scheme](Release-Scheme).

OpenIMP is an open implementation of Ingenic's `libimp` video API (framesource, ISP tuning, encoder, JPEG, OSD, IVS, audio I/O). This wiki documents the whole open stack; the kernel-driver view is in the companion wiki.

The open stack is a replacement for the vendor camera media stack on Ingenic T-series SoCs (T10, T20, T21, T23, T30, T31, T40, T41):

| Component | Replaces | Repository |
|---|---|---|
| **open-tx-isp** | vendor kernel driver `tx-isp-<soc>.ko` | https://github.com/Lu-Fi/open-tx-isp |
| **OpenIMP** | vendor userspace `libimp.so` | https://github.com/Lu-Fi/openimp |

It is used in [thingino](https://github.com/themactep/thingino-firmware) firmware, selected with `BR2_PACKAGE_THINGINO_ISP_OPEN=y`. The packages live in thingino's branches `ciao` and `aperto` (upstream since pull request #1756) and are pinned to a release tag of OpenIMP and open-tx-isp: since the merge of [themactep/thingino-firmware#1945](https://github.com/themactep/thingino-firmware/pull/1945) on 2026-11-07, upstream `aperto` and `ciao` pin the tag `v2026.11.07-rc3` (RC3) of both repositories (fetched from the Lu-Fi repositories) and timps v1.12.1. On supported SoCs the open stack is the default choice of the "ISP stack" menu. The goal is behavioural equivalence with the vendor stack, plus fixes and extras where the vendor stack is weak (see [Beyond the Vendor](Beyond-the-Vendor)).

## Status: RC3 released (2026-11-07)

- **RC3 `v2026.11.07-rc3`** (same tag in OpenIMP and open-tx-isp; timps v1.12.0): RC3 gate green: every vendor function a streamer calls works on the eight gate SoCs (2017 of 2017 cells), no open critical/high issue, RC3 milestone empty. Release note with all changes since RC2, known limitations and upgrade notes: [docs/releases/RC3.md](https://github.com/Lu-Fi/openimp/blob/next/docs/releases/RC3.md) / [GitHub release](https://github.com/Lu-Fi/openimp/releases/tag/v2026.11.07-rc3).
- Highlights: T30 on the lab camera (H.264, H.265 with live rate control, OEM picture rate controller, calm first stream window, ISP bypass RAW); T40 vendor-equal picture in a fair light-box comparison (AE target and metering, night floor, AWB bank refresh, CPU 0.34 % vs 2.26 %); driver reviews T10/T20/T21/T23/T31.
- Next: **Release 1** = the image built from RC3 runs 3 days (72 h) without an unplanned reset on at least one camera per gate SoC, plus one green light-box run (the fair vendor comparison) on every gate SoC ([Release Gates](Release-Gates)).
- **After RC3 (`next`, 2026-12-18, not released):** T41 vendor AE (71 functions) and defog (30) in readable C, T33 review fixes (#1512-#1516), T40 / T23 de-lift corrections (#1518, #1519), new beyond-vendor rows (#1435, #1485, #1489, #1495, #1500, #1502); the Readable C page now also splits the machine-lifted remainder into rename-only and really machine functions. Details: [Changelog](Changelog).
- **After RC3 (`next`, 2026-12-13, not released):** T41 `IMP_ISP_RAW_RowControl` from the vendor 1.2.5 export (#1385, host-tested, device proof owed), Release 1 gate rule "a completed clean 72 h soak passes for good" in the tooling (T23 and T31 passed, T41 box run entered; five of ten SoCs have a green box run plus soak, Release 1 not tagged yet), driver de-lift batches. No matrix symbol moved. Details: [Changelog](Changelog).
- **After RC3 (`next`, 2026-12-12, not released):** OIMP Plus on T10 / T20 / T30 and T32 / T33 (gamma EV, AWB saturation weight, `ae_speed`, flicker option B; beyond vendor, default = vendor, device proofs owed), Helix create time without zeroing on T21 / T23 / T10 (#1275, vendor-equal), T32 H.264 `GetChnAttrRcMode` like vendor 1.0.5 (#1324), T41/T40 push-model follow-ups (#1319). Release 1: a completed clean 72 h soak passes for good (T23, T31 passed; T41 box soak running); T32 light-box run GATE PASS. Matrix: 306 / 87 / 58 (symbols not raised by this round). Details: [Changelog](Changelog).
- **After RC3 (`next`, 2026-12-08, not released):** T41 JPEG over IVDC (VPU1) is on by default again after the lock fix (#1276, vendor-equal, device-proven; `OPENIMP_T41_IVDC_JPEG=0` is a kill switch), T41 IVDC direct mode vendor deltas (#1257), T30 first picture (#1265 / #1266, device proof owed). Matrix unchanged (303 / 84 / 17). Details: [Changelog](Changelog).
- **After RC3 (`next`, 2026-12-06, not released):** T41 IVDC direct mode and JPEG over IVDC on the OpenIMP side (default off, host / QEMU evidence), T23 IVDC start skip (device-tested), T21 push model like the vendor library, T30 encoder buffers at CreateChn, OSD at the vendor width, T31 / T21 unsigned tuning id checks. Matrix unchanged (303 / 84 / 17). Details: [Changelog](Changelog).
- **After RC3 (`next`, 2026-11-22, not released):** T23 IVDC direct mode (`direct_mode=1`, like the vendor 1.3.0; flips split between MSCA and sensor, beyond vendor) with a smaller encoder rmem footprint (buffers at CreateChn, shared bitstream area, T21 EMC layout, #799) and the H+V flip fix (upgrade note in the Release 1 draft, #795); T33 encoder like vendor 2.0.2.1 (GDR, P-skip, RC parameters, multi-section, stand-alone YUV / JPEG encoder #752) and custom AE / AWB libraries that really drive the exposure and white balance (#805, beyond vendor); T31 CBR IDR target and start QP like the vendor (#604); T32 online LDC in QEMU (#751). Details: [Changelog](Changelog), [Beyond the Vendor](Beyond-the-Vendor), [Per-SoC Status](Per-SoC-Status).
- **Earlier after RC3 (`next`, 2026-11-16):** T33 device checks on the T33L module (mirror / flip, privacy mask, gamma, colour controls, CCM, CSC, auto zoom, face AE; honest proof counts after the audit #643), opt-in fitted colour matrices on the T10 (#102, beyond vendor), T10 / T20 firmware fixes; details in the [Changelog](Changelog). Earlier (2026-11-14): T30 column re-judged on the T30X lab runs (b55 to b88), T40 H.264 FixQP lambdas and GOP IDRs as the vendor 1.3.1, T40 AE with continuous analog gain, T40/T41 GOP restart as the vendor glue, T30 sensor module pinned while the ISP holds it, T10/T20 stream-off and buffer-list fixes, T32 and T33 in QEMU only (driver port merged, planned, not a gate). Details: [Changelog](Changelog), counts: [Per-SoC Status](Per-SoC-Status). Release 1 (14 days on the RC3 image) is not started yet ([Release Gates](Release-Gates)).
- **RC2 `v2026.10.25-rc2`** (previous): T41 complete against the matrix, T40 usable end to end on the open driver, T31 MXU2 AWB ([Release Scheme](Release-Scheme)).

## Status of RC1 (v2026.10.11-rc1, 2026-10-11; history)

This section is the state at RC1 and is kept for history; everything in it is superseded by RC2 and RC3 above.

- **Release SoCs:** T10, T20, T21, T23, T31. **Experimental** (not part of the release promise): T30 (no device in the lab, host/build evidence only), T40 (first device run only) and T41 (channel 1 and night colour open). Per SoC: [Per-SoC Status](Per-SoC-Status).
- **Code:** OpenIMP agg-35 (687a68e4, plus documentation) and open-tx-isp 6e464ac7. The agg-35 soak ran on 10 cameras from 2026-10-10 18:04 to 2026-10-11 08:00 (about 14 h): 0 kernel oopses, 0 unexplained reboots, 0 application restarts.
- **Known issues:** T41 channel 1 colour at night; one unexplained T31 black picture of about 80 s; T23 day/night flapping at dusk (day/night is decided by the application; the library and driver report sensor values); T40 CBR at about 20 % of the target rate and no H.265. Full list: [Changelog](Changelog#rc1-v20261011-rc1).
- **After RC1 (`next`, agg-36 to agg-38, at that time not released; released in RC2):** build and host tests only, no soak yet. Device-tested on their branches: T40 rate control, H.265, ISP OSD, night-mode calls, AWB statistics (T23/T31/T40/T41), seven T41 ISP tuning calls, T41 reload fixes. At that time in progress, not in `next`: the open T40 kernel driver (real frames on the T40XP/sc830ai board; released since RC2). See [Changelog](Changelog).
- **Where to look:** [Feature Matrix](Feature-Matrix) (open versus vendor, per SoC, with the tag-pinned full matrix and HTML version), [Changelog](Changelog), release pages linked above.
- At RC1, image tuning was not yet vendor-equivalent on every sensor (since then: T40 vendor-equal in the fair light-box pass #84; the fair pass on every SoC is a Release 1 item, #230). Stability of the kernel driver comes before new features.

## Pages

- [Supported SoCs and Sensors](Supported-SoCs-and-Sensors) - what works where
- [Architecture](Architecture) - driver, library, memory regions, encoders
- [Building](Building) - standalone and thingino, BR2 options
- [Installing and Switching](Installing-and-Switching) - open versus vendor stack, boot guard
- [Module Parameters](Module-Parameters) - open-tx-isp load-time parameters
- [Module Parameters: complete list](Module-Parameters-All) - every parameter of every SoC with type, permission and default (generated)
- [Environment Variables](Environment-Variables) - OPENIMP_* switches
- [Beyond the Vendor](Beyond-the-Vendor) - extra features and how applications use them
- [OIMP Plus](OIMP-Plus) - codename of the beyond-vendor 3A switches (`oimp_ae_plus`, `oimp_awb_plus`)
- [API Reference](API-Reference) - every ISP, FrameSource, Encoder, OSD, IVS, Audio, DMIC and System function explained, with per-SoC status ([ISP](API-ISP), [FrameSource](API-FrameSource), [Encoder](API-Encoder), [OSD](API-OSD), [IVS](API-IVS), [Audio](API-Audio), [DMIC](API-DMIC), [System](API-System))
- [Memory](Memory) - rmem, ispmem, MMAP pool, shortfall log lines
- [Troubleshooting](Troubleshooting) - log lines and their meaning
- [Reset Diagnostics](Reset-Diagnostics) - what survives an unplanned reboot and how to capture the cause
- [Testing](Testing) - device checks, the A/B method, the device API test app, QEMU first
- [Performance](Performance) - open stack versus vendor stack: sizes, memory, CPU, latency, bitrate
- [Feature Matrix](Feature-Matrix) - open versus vendor feature matrix (link to the generated, filterable page)
- [Per-SoC Status](Per-SoC-Status) - one row per SoC (current counts)
- [Changelog](Changelog) - newest changes first, RC1 summary and the full dated log
- [Release Scheme](Release-Scheme) - main, next, aperto, tags (RC1, RC2, RC3)
- [Release Gates](Release-Gates) - RC3 and Release 1 rules, current counts, matrix and board links
- [Test Pattern](Test-Pattern) - synthetic test pictures, modes 1-6

## Test reports

- [Test Reports](Test-Reports): one page per tested camera model (hardware, firmware, results, adaptations).

## Reporting a problem

Open an issue at https://github.com/Lu-Fi/openimp/issues (library, encoder, application integration) or https://github.com/Lu-Fi/open-tx-isp/issues (kernel driver, ISP, memory). If unsure, use openimp. What to include: [Troubleshooting](Troubleshooting#reporting-a-problem).

## Companion wiki

Kernel driver: [open-tx-isp wiki](https://github.com/Lu-Fi/open-tx-isp/wiki)

## Conventions

Test cameras are anonymised as cam-A (T31), cam-B (T23), cam-C (T20), cam-D (T21), cam-E (T10), cam-F (T41); cam-G and cam-H are further T23 cameras (other sensors), cam-K is a T40. Flash only complete OTA images.
