# Test report: T31 WUUK Y0510 (T31X, sc4336p)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T31X, sensor sc4336p, Wi-Fi SSV6158, flash 16 MB, PTZ yes. 1 device tested (light-box camera). Audio / IR-cut: not recorded here.

## Firmware

- Profile `wuuk_y0510_t31x_sc4336p_ssv6158`, kernel 3.10.14 (merged). A kernel 7.4 profile is merged upstream ([`75d0da77b`](https://github.com/Lu-Fi/thingino-firmware/commit/75d0da77b)).

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only).

## Results

- Light box gate run 2026-12-01/02: 5000 K better 14 / equal 109 / worse 0, 3000 K better 11 (1 beyond vendor) / equal 122 / worse 0 ([5000 K report](https://lu-fi.github.io/openimp/lightbox/wuuk-y0510-t31x-sc4336p-kajplats-gate-1203-2026-12-03-5000.html), [3000 K report](https://lu-fi.github.io/openimp/lightbox/wuuk-y0510-t31x-sc4336p-kajplats-gate-1203-2026-12-03-3000.html)). Re-rated 2026-12-14: 14 rows invalid at both temperatures (no encoder noise-ceiling proof), gate revoked ([#1465](https://github.com/Lu-Fi/openimp/issues/1465), [#1464](https://github.com/Lu-Fi/openimp/issues/1464)). Gate counts are better / (of which beyond vendor) / equal / worse against the vendor stack in the same box. On 2026-12-14 the reports were re-rated under stricter rules ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)); the re-rated pages are linked where they differ.
- 72 h soak 2026-12-06..09: 0 unplanned reboots, 0 oops (`release.yaml`).

## Known issues

- [#1464](https://github.com/Lu-Fi/openimp/issues/1464) 5000 K H.264 CBR / FixQP PSNR below vendor, open picture drifts (open)
- [#1168](https://github.com/Lu-Fi/openimp/issues/1168) camera did not come back after a planned sysrq reboot (open)
- [#1316](https://github.com/Lu-Fi/openimp/issues/1316) 7.x: sensor probe waits 10 s for fw_devlink (open)

## Adaptations made

- Reset-cause script ignores the RTC word after a power-on reset: [`5134af8fe`](https://github.com/Lu-Fi/thingino-firmware/commit/5134af8fe) ([#1168](https://github.com/Lu-Fi/openimp/issues/1168)), merged. Why: false reset reports.
- 7.x device tree: sensor supplies without a driver are disabled ([`56bba963b`](https://github.com/Lu-Fi/thingino-firmware/commit/56bba963b), [#1316](https://github.com/Lu-Fi/openimp/issues/1316)), merge state not checked; T31 sensors claim the CIM MCLK pin ([`69fc9f410`](https://github.com/Lu-Fi/thingino-firmware/commit/69fc9f410)). Why: 10 s probe delay and clock ownership on 7.4.

## Not tested

- Kernel 7.4 box run.

**Date of the evidence:** 2026-12-01..09
