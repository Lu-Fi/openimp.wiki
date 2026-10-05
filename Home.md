# OpenIMP: open libimp for Ingenic SoCs

OpenIMP is an open implementation of Ingenic's `libimp` video API (framesource, ISP tuning, encoder, JPEG, OSD, IVS, audio I/O). This wiki documents the whole open stack; the kernel-driver view is in the companion wiki.

The open stack is a replacement for the vendor camera media stack on Ingenic T-series SoCs (T10, T20, T21, T23, T30, T31, T40, T41):

| Component | Replaces | Repository |
|---|---|---|
| **open-tx-isp** | vendor kernel driver `tx-isp-<soc>.ko` | https://github.com/Lu-Fi/open-tx-isp |
| **OpenIMP** | vendor userspace `libimp.so` | https://github.com/Lu-Fi/openimp |
| **timps** | streamer (uses the IMP API) | https://github.com/Lu-Fi/timps |

It is used in [thingino](https://github.com/themactep/thingino-firmware) firmware, selected with `BR2_PACKAGE_THINGINO_ISP_OPEN=y`. The packages live in the upstream branch `aperto` (pull request #1756), pinned to commits on the `next` branches of the Lu-Fi forks; the kernel VPU/rmem patches (#1748, #1752), the optional boot guard (#1749) and two SC2336 flip fixes (#1750, #1751) are merged there too. Note: this `aperto` is thingino's existing branch, not the fork's planned release branch (see [Release Scheme](Release-Scheme)). The goal is behavioural equivalence with the vendor stack, plus fixes and extras where the vendor stack is weak (see [Beyond the Vendor](Beyond-the-Vendor)).

## Status (2026-10-04)

Experimental but running: the test cameras (T10, T20, T21, T23, T31, T41, plus two more T23) run images built from thingino `aperto` with the fully open stack and stream H.264; H.265 on T31 and T41; hardware JPEG, second stream, OSD, motion detection and day/night work on the five older SoCs; T41 is still being completed (flip, night column noise, AE/AWB quality, short IVS gaps). A 24 h soak of the current `next` state is running; the first release tag follows after it (see [Release Scheme](Release-Scheme)). Image tuning is not yet vendor-equivalent on every sensor. Stability of the kernel driver comes before new features. See [Changelog](Changelog) and [Supported SoCs and Sensors](Supported-SoCs-and-Sensors).

## Pages

- [Supported SoCs and Sensors](Supported-SoCs-and-Sensors) - what works where
- [Architecture](Architecture) - driver, library, streamer, memory regions, encoders
- [Building](Building) - standalone and thingino, BR2 options
- [Installing and Switching](Installing-and-Switching) - open versus vendor stack, boot guard
- [Module Parameters](Module-Parameters) - open-tx-isp load-time parameters
- [Environment Variables](Environment-Variables) - OPENIMP_* switches
- [Beyond the Vendor](Beyond-the-Vendor) - extra features and how a streamer uses them
- [Memory](Memory) - rmem, ispmem, MMAP pool, shortfall log lines
- [Troubleshooting](Troubleshooting) - log lines and their meaning
- [Testing](Testing) - device checks and the A/B method
- [Performance](Performance) - open stack versus vendor stack: sizes, memory, CPU, latency, bitrate
- [Changelog](Changelog) - summary of changes
- [Release Scheme](Release-Scheme) - next, aperto, tags

## Reporting a problem

Open an issue at https://github.com/Lu-Fi/openimp/issues (library, encoder, streamer integration) or https://github.com/Lu-Fi/open-tx-isp/issues (kernel driver, ISP, memory). If unsure, use openimp. What to include: [Troubleshooting](Troubleshooting#reporting-a-problem).

## Companion wiki

Kernel driver: [open-tx-isp wiki](https://github.com/Lu-Fi/open-tx-isp/wiki)

## Conventions

Test cameras are anonymised as cam-A (T31), cam-B (T23), cam-C (T20), cam-D (T21), cam-E (T10), cam-F (T41); cam-G and cam-H are further T23 cameras (other sensors). Flash only complete OTA images.
