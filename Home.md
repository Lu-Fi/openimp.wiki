# OpenIMP: open libimp for Ingenic SoCs

OpenIMP is an open implementation of Ingenic's `libimp` video API (framesource, ISP tuning, encoder, JPEG, OSD, IVS, audio I/O). This wiki documents the whole open stack; the kernel-driver view is in the companion wiki.

The open stack is a replacement for the vendor camera media stack on Ingenic T-series SoCs (T10, T20, T21, T23, T30, T31, T40, T41):

| Component | Replaces | Repository |
|---|---|---|
| **open-tx-isp** | vendor kernel driver `tx-isp-<soc>.ko` | https://github.com/opensensor/open-tx-isp |
| **OpenIMP** | vendor userspace `libimp.so` | https://github.com/opensensor/openimp |
| **timps** | streamer (uses the IMP API) | part of thingino firmware |

It is used in [thingino](https://github.com/themactep/thingino-firmware) firmware, selected with `BR2_PACKAGE_THINGINO_ISP_OPEN=y`. The goal is behavioural equivalence with the vendor stack, plus fixes and extras where the vendor stack is weak (see [Beyond the Vendor](Beyond-the-Vendor)).

## Status (2026-10-04)

Experimental but running: six test cameras (T10, T20, T21, T23, T31, T41) stream H.264 with the fully open stack from flashed images; H.265 on T31; hardware JPEG, second stream, OSD, motion detection and day/night work on the five older cameras; T41 is still being completed (day/night, AE/AWB quality). Image tuning is not yet vendor-equivalent on every sensor. Stability of the kernel driver comes before new features. See [Changelog](Changelog) and [Supported SoCs and Sensors](Supported-SoCs-and-Sensors).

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
- [Changelog](Changelog) - summary of changes
- [Release Scheme](Release-Scheme) - next, release, tags

## Companion wiki

Kernel driver: [open-tx-isp wiki](https://github.com/Lu-Fi/open-tx-isp/wiki)

## Conventions

Test cameras are anonymised as cam-A (T31), cam-B (T23), cam-C (T20), cam-D (T21), cam-E (T10) and cam-F (T41). Flash only complete OTA images.
