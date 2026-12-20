# Test report: T23 TP-Link Tapo C500 (T23N, sc2336p)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T23N, sensor sc2336p, Wi-Fi ATBM6012BX, flash 8 MB. 1 device tested. Audio / IR-cut / PTZ: not recorded here.

## Firmware

- Profile `tplink_tapo_c500_t23n_sc2336p_atbm6012bx`, kernel 3.10.14.

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only).

## Results

- Light box gate run 2026-11-30/12-01: 5000 K and 3000 K both better 6 (1 beyond vendor) / equal 134 / worse 0 ([5000 K report](https://lu-fi.github.io/openimp/lightbox/tapo-c500-t23-sc2336p-kajplats-gate-1130b-2026-11-30-5000.html), [3000 K report](https://lu-fi.github.io/openimp/lightbox/tapo-c500-t23-sc2336p-kajplats-gate-1130b-2026-11-30-3000.html)). Re-rated 2026-12-14: still pass, equal 138, worse 0. Gate counts are better / (of which beyond vendor) / equal / worse against the vendor stack in the same box. On 2026-12-14 the reports were re-rated under stricter rules ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)); the re-rated pages are linked where they differ. The gate is valid (`release.yaml` `lightbox_runs`).
- 72 h soak 2026-12-03..06 (72.3 h): 0 unplanned reboots, 0 oops.

## Known issues

- [#1061](https://github.com/Lu-Fi/openimp/issues/1061) WB presets 2..8 differ from vendor (closed, found by the box)
- [#1062](https://github.com/Lu-Fi/openimp/issues/1062) AWB writes neutral gains for one frame after lamps off (closed)
- [#1047](https://github.com/Lu-Fi/openimp/issues/1047) 3000 K encoder PSNR 3-4 dB below vendor (closed)

## Adaptations made

- sc2336p flip applied at sensor init ([`bbcaafd6b`](https://github.com/Lu-Fi/thingino-firmware/commit/bbcaafd6b)), merged. Why: shvflip on T23 sc2336p was not applied.
- Driver fixes found on this model: [#1061](https://github.com/Lu-Fi/openimp/issues/1061), [#1062](https://github.com/Lu-Fi/openimp/issues/1062) (open-tx-isp, merged).

## Not tested

- Kernel 7.x.

**Date of the evidence:** 2026-11-30..2026-12-06
