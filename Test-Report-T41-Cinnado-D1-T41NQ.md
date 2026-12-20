# Test report: T41 Cinnado D1 (T41NQ, sc5336)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T41NQ, sensor sc5336 2880x1620, Wi-Fi ATBM6132BU (USB), flash 16 MB NOR (GD25Q128CSIG), PTZ yes. Audio / IR-cut: not recorded here. 1 device tested.

## Firmware

- Profile `cinnado_d1_t41nq_sc5336_atbm6132bu` (`configs/cameras-exp`), kernel 4.4.94 (merged), Wi-Fi stack as modules because the built-in cfg80211/mac80211 overflow the kernel partition.

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only).

## Results

- Light box gate run 2026-12-07, 5000 K: better 5 / beyond 31 / equal 111 / worse 0, 3000 K: 5 / 31 / 110 / 0 ([5000 K report](https://lu-fi.github.io/openimp/lightbox/cinnado-d1-t41nq-sc5336-kajplats-gate-1203-2026-12-07-5000.html), [3000 K report](https://lu-fi.github.io/openimp/lightbox/cinnado-d1-t41nq-sc5336-kajplats-gate-1203-2026-12-07-3000.html)). Re-rated 2026-12-14: 5000 K passes, 3000 K has 20 invalid rows (no encoder noise-ceiling proof), gate revoked ([#1465](https://github.com/Lu-Fi/openimp/issues/1465); [5000 K re-rated](https://lu-fi.github.io/openimp/lightbox/cinnado-d1-t41nq-sc5336-kajplats-gate-1203-2026-12-07-5000-rerated-1214.html)). Box run 2026-12-08: equal 39, worse 0 ([report](https://lu-fi.github.io/openimp/lightbox/cinnado-d1-t41nq-sc5336-box-1208-2026-12-08-3000.html)). Gate counts are better / (of which beyond vendor) / equal / worse against the vendor stack in the same box. On 2026-12-14 the reports were re-rated under stricter rules ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)); the re-rated pages are linked where they differ.
- 72 h soak 2026-12-11..14: 0 unplanned reboots, 0 oops (`release.yaml`).

## Known issues

- Closed: [#949](https://github.com/Lu-Fi/openimp/issues/949) 3 unplanned reboots in 14 h, [#951](https://github.com/Lu-Fi/openimp/issues/951) SDIO IRQ storm with no card, [#1234](https://github.com/Lu-Fi/openimp/issues/1234) k7 defconfig U-Boot selection, [#1195](https://github.com/Lu-Fi/openimp/issues/1195) encoder PSNR invalid with shifted picture, [#548](https://github.com/Lu-Fi/openimp/issues/548) k7 sc5336 driver

## Adaptations made

- Profile ([`f964d3648`](https://github.com/Lu-Fi/thingino-firmware/commit/f964d3648)), IR-cut pins swapped, `invert_y`, limitless PTZ ([`2a3f20e16`](https://github.com/Lu-Fi/thingino-firmware/commit/2a3f20e16)), merged. Why: stock behaviour of the board.
- Wi-Fi chip power-cycled on 4.4 when the profile asks ([`b93e11c8a`](https://github.com/Lu-Fi/thingino-firmware/commit/b93e11c8a)), SD card polled ([`725a14dbf`](https://github.com/Lu-Fi/thingino-firmware/commit/725a14dbf)) and card detect on PB26 ([`6a777602e`](https://github.com/Lu-Fi/thingino-firmware/commit/6a777602e)), merged in the fork. Why: the USB Wi-Fi was not reset on warm reboot and did not come back; no card-detect pin at first.
- sc5336 revision poll ([`8a24cf7e6`](https://github.com/Lu-Fi/thingino-firmware/commit/8a24cf7e6), [#1195](https://github.com/Lu-Fi/openimp/issues/1195)). Why: sensor race at start.
- Strero profile on the open stack ([`c24ecbe7b`](https://github.com/Lu-Fi/thingino-firmware/commit/c24ecbe7b)), motor coil polarity ([`c5fe91d6e`](https://github.com/Lu-Fi/thingino-firmware/commit/c5fe91d6e)), *pending*.

## Not tested

- Kernel 7.4 box run.

**Date of the evidence:** 2026-12-07..2026-12-14
