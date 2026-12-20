# Test report: T30 Jooan F2T (T30X, sc4236)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T30X, sensor sc4236, Ethernet, flash 16 MB. Remote lab camera, 1 device tested. Audio input/output device-tested (see results); IR-cut: not recorded here.

## Firmware

- Profile `jooan_f2t_t30x_sc4236_eth`, kernel 3.10.14. Open stack and vendor stack swapped at runtime on the same board (no flash needed).

## Stacks tested

OpenIMP + open-tx-isp, and the vendor stack on the same board as reference.

## Results

- T30 is a gate SoC since 2026-11-03; every matrix cell is judged on this camera. State 2026-11-14: ISP core, AE, day/night, JPEG, FrameSource, audio, OSD, IVS, reload (10/10), rate-control modes work like the vendor; H.264 with a calmer first window (better), H.265 on Radix vendor-equal incl. live rate-control changes, software rotation, ISP bypass graph ([Per-SoC Status](Per-SoC-Status), [#208](https://github.com/Lu-Fi/openimp/issues/208), [#212](https://github.com/Lu-Fi/openimp/issues/212), [#216](https://github.com/Lu-Fi/openimp/issues/216), [#218](https://github.com/Lu-Fi/openimp/issues/218), [#228](https://github.com/Lu-Fi/openimp/issues/228)).
- No light-box run and no gate soak yet (`release.yaml`: T30 `null`).

## Known issues

- [#100](https://github.com/Lu-Fi/openimp/issues/100) verify remaining rows on real hardware (open)
- [#1446](https://github.com/Lu-Fi/openimp/issues/1446) ~25 tuning control ids still differ (open)
- [#1601](https://github.com/Lu-Fi/openimp/issues/1601) tx-isp-t30.ko on `next` references an undefined `APICAL_READ_16` (open)
- [#487](https://github.com/Lu-Fi/openimp/issues/487) T30X silent after 25-35 min with the open ko (closed); [#272](https://github.com/Lu-Fi/openimp/issues/272) AEC not measurable in the lab (closed)

## Adaptations made

- None: the stock profile runs unchanged; all changes are in OpenIMP / open-tx-isp (see issues).

## Not tested

- Light box, 72 h soak, AEC measurement.

**Date of the evidence:** 2026-11-03..14 (device runs)
