# Supported SoCs and sensors

**RC3 (v2026.11.07-rc3), state of `next` 2026-11-22:** gate SoCs T10, T20, T21, T23, T30 (lab camera), T31, T40 and T41; T32 and T33 joined the Release 1 gate on 2026-11-25 (T32 on the PRJ007 module and T33 on a T33L module, open stack, no release yet; the open-tx-isp driver port is merged in `next`). Per-SoC detail: [Per-SoC Status](Per-SoC-Status); per-feature detail: [Feature Matrix](Feature-Matrix).

The open stack consists of **open-tx-isp** (kernel driver) and **OpenIMP** (userspace `libimp.so`), used in thingino firmware. Camera names in these pages are anonymised: cam-A (T31), cam-B (T23), cam-C (T20), cam-D (T21), cam-E (T10), cam-F (T41), cam-K (T40).

## SoC coverage

| SoC | open-tx-isp | OpenIMP | Kernel | State (test camera) |
|---|---|---|---|---|
| T10 | yes | no own build; the T20 build detects T10 at runtime (NVPU encoder, not Helix) | 3.10.14 | RC3 gate; fully open, H.264, 10 day/night switches without oops (cam-E) |
| T20 | yes | yes | 3.10.14 | RC3 gate; fully open, vendor-identical rate controller by default (cam-C) |
| T21 | yes | yes | 3.10.14 | RC3 gate; fully open, reference sharing on (cam-D) |
| T23 | yes | yes (native Helix encoder, no vendor helper) | 3.10.14 | RC3 gate; fully open (cam-B); frequent Helix frame drops fixed (residual interrupt); the rare single Helix encode error (errno 5): 0 errors in 6 days since the kernel fix, provisionally closed |
| T30 | yes | yes (H.264 on Helix, H.265 on Radix, audio) | 3.10.14 | RC3 gate since 2026-11-03; T30X lab camera (SC4236): H.264, H.265 with vendor-equal CBR and live rate control, OEM picture rate controller, software rotation, ISP bypass graph device-tested |
| T31 | yes | yes (H.264, H.265, HW JPEG) | 3.10.14 | RC3 gate; reference SoC, fully open (cam-A) |
| T40 | yes | yes | 4.4.94 | RC3 gate; open driver on the Eufy T40XP (sc830ai): H.264 and H.265, vendor-equal picture in the fair light-box pass (#84); only the sc830ai board is device-tested |
| T41 | yes | yes (H.264 and H.265 on the AVPU) | 4.4.94 | RC3 gate (complete against the matrix since RC2); fully open from a flashed image (cam-F and a Cinnado sc5336 camera); fair light-box comparison against the vendor still open (#230) |
| T32 | ported driver in `next` (builds on the 3.10.14 vendor tree) | first build (in development) | 3.10.14 | Release 1 gate SoC since 2026-11-25: open stack on the PRJ007 module (gc4653) since 2026-11-24, device API test 2026-11-24, QEMU against vendor libimp 2.2.0 as reference; light box and 72 h open, no release |
| T33 | ported driver in `next` | first build (in development) | - | Release 1 gate SoC since 2026-11-25: QEMU against the vendor libimp 2.0.2.1 plus device checks on a T33L module since 2026-11-14 (H.264, H.265, sub-stream, JPEG, day / night, mirror / flip, privacy mask, the picture tuning calls and custom AE / AWB libraries work on the device); light box and 72 h open, no release |

C100 is not covered. The thingino Kconfig gates are `BR2_PACKAGE_OPEN_TX_ISP_SUPPORTED` and `BR2_PACKAGE_OPENIMP_SUPPORTED` (branch `aperto`).

## Feature overview (short)

Legend: yes = device-tested, partial = known gaps, no = not available.

State 2026-11-14 (`next` after RC3), short form of the matrix rows 22-33 and 2.

| Feature | T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|---|
| H.264 | yes | yes | yes | yes | yes | yes | yes | yes |
| H.265 | no hardware | no hardware | no hardware | no hardware | yes (Radix) | yes | yes | yes |
| HW JPEG / MJPEG | yes | yes | yes | yes | yes | yes | yes | yes |
| Second stream | yes | yes | yes | yes | yes | yes | yes | yes |
| OSD | yes | yes | yes | yes | yes | yes | yes | yes |
| Motion detection (IVS) | yes | yes | yes | yes | yes | yes | yes | yes |
| Day/night (ISP side) | yes | yes | yes | yes | yes | yes | yes | yes |
| Module reload (rmmod/insmod) | yes | yes | yes | yes | yes (10/10 reloads) | yes | yes | yes |
| Audio input | yes | yes | yes | yes | yes | yes | yes | API level only (no audio hardware on the test board) |
| Audio output / AEC | yes (AEC ERLE 25 dB) | yes (24 dB) | yes (20 dB) | yes (19 dB) | output yes; AEC not measurable in the lab | yes (25 dB) | in progress | API level only |

The authoritative version is the [Feature Matrix](Feature-Matrix) (current: https://lu-fi.github.io/openimp/feature-matrix.html).

## Sensors

Sensor drivers come from the ingenic-sdk sensor modules, not from OpenIMP or open-tx-isp. The open-tx-isp README documents device tests with these sensors:

- T31: SC2336, GC2053, SC301IOT (best comparison against the vendor driver)
- T23: SC1A4T, SC2336P (two T23N cameras)
- T30: SC4236 (T30X lab camera)
- T40: SC830AI (Eufy T40XP, gate camera, open driver); GC4653 (a contributor's T40XP with the stock driver)
- T41: OS04D10 (README), GC5603 (campaign camera cam-F, needed a tuning-file fix), SC5336 (Cinnado)

Other sensors work wherever the SDK sensor module and its tuning file exist, but they were not part of the documented test campaign. Image tuning is vendor-equal where the fair light-box comparison was done (T40 sc830ai, #84); the comparison on every SoC is a Release 1 item (#230).
