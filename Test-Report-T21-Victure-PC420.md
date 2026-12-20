# Test report: T21 Victure PC420 (T21N, jxf23)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T21N, sensor jxf23, Ethernet + Wi-Fi RTL8188FTV, flash 8 MB, RAM about 41 MB. 2 devices tested (one open-stack twin, one used as vendor reference image for a month, then open stack). Audio / IR-cut: not recorded here.

## Firmware

- Profile `victure_pc420_t21n_jxf23_eth+rtl8188ftv`, kernel 3.10.14.

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only). A vendor-stack image (vendor libimp 1.0.33 + vendor tx-isp) ran on the second device for a period as the true vendor reference.

## Results

- Light box gate run 2026-11-23/24: 5000 K better 12 (30 beyond vendor) / equal 107 / worse 0, 3000 K 13 / 30 / 105 / 0 ([5000 K report](https://lu-fi.github.io/openimp/lightbox/victure-pc420-t21n-jxf23-kajplats-1123-2026-11-24-5000.html), [3000 K report](https://lu-fi.github.io/openimp/lightbox/victure-pc420-t21n-jxf23-kajplats-1123-2026-11-24-3000.html)). Re-rated 2026-12-14: worse 1 per temperature (FixQP 25 blocking flag row), gate revoked ([5000 K re-rated](https://lu-fi.github.io/openimp/lightbox/victure-pc420-t21n-jxf23-kajplats-1123-2026-11-24-5000-rerated-1214.html)). Gate counts are better / (of which beyond vendor) / equal / worse against the vendor stack in the same box. On 2026-12-14 the reports were re-rated under stricter rules ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)); the re-rated pages are linked where they differ.
- 72 h soak 2026-12-06..09 (72.3 h): 0 unplanned reboots, 0 oops, on a diagnostic image ([#1083](https://github.com/Lu-Fi/openimp/issues/1083)).

## Known issues

- [#1083](https://github.com/Lu-Fi/openimp/issues/1083) silent WDT resets, CPU spinning in `__delay` (2 in 10 h on one image; open, diagnostics image running)
- [#1249](https://github.com/Lu-Fi/openimp/issues/1249) Wi-Fi: station re-associates without authenticating after a disconnect (open)
- [#1251](https://github.com/Lu-Fi/openimp/issues/1251) Wi-Fi: first join to the preferred AP rejected after `reboot -f` (open)
- [#1250](https://github.com/Lu-Fi/openimp/issues/1250) rare boot without DHCP lease (closed); [#1216](https://github.com/Lu-Fi/openimp/issues/1216) PC420 timps.conf missing in aperto (closed); [#1306](https://github.com/Lu-Fi/openimp/issues/1306) push-model PollingStream (closed); [#875](https://github.com/Lu-Fi/openimp/issues/875) IPU first OSD op after idle times out (closed)

## Adaptations made

- timps day/night `jump_pct` 15: [`6ddb26f3c`](https://github.com/Lu-Fi/thingino-firmware/commit/6ddb26f3c) ([#1216](https://github.com/Lu-Fi/openimp/issues/1216)), merged. Why: the PC420 ciao profile value was missing in aperto.
- `shvflip=1` in the profile ([`56ef28ae1`](https://github.com/Lu-Fi/thingino-firmware/commit/56ef28ae1)), merged. Why: sensor orientation of this board.
- Kernel 3.10 IPU: re-program the op on the wedge retry, hold AHB1 during an op ([`8e2f2155b`](https://github.com/Lu-Fi/thingino-firmware/commit/8e2f2155b), [#875](https://github.com/Lu-Fi/openimp/issues/875)), merged. Why: first OSD op after idle wedged the IPU.
- Diagnostic kernel 3.10 (dead-task, schedule and IRQ-entry checks, built-in reset diagnostics): [`4072b33a1`](https://github.com/Lu-Fi/thingino-firmware/commit/4072b33a1) ([#1083](https://github.com/Lu-Fi/openimp/issues/1083)), *pending*. Why: catch the silent resets.

## Not tested

- Wi-Fi reconnect robustness (open issues above).

**Date of the evidence:** 2026-11-22..2026-12-09 (box, soak)
