# Test report: T32 PRJ007 module (T32NQ, gc4653)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T32NQ, sensor gc4653, Ethernet (YT8512 PHY), flash Puya PY25Q128HA 16 MiB, IR-cut filter yes (GPIO pulses, 200 ms H-bridge), IR LED no, speaker no, microphone no, PTZ no. 1 module tested.

## Firmware

- Profile `prj007_t32nq_gc4653_eth` (`configs/cameras-testing`), 3.10 vendor kernel tree, U-Boot 2026.07 ([Lu-Fi aperto](https://github.com/Lu-Fi/thingino-firmware)): [`931633d5d`](https://github.com/Lu-Fi/thingino-firmware/commit/931633d5d), [`c270b809c`](https://github.com/Lu-Fi/thingino-firmware/commit/c270b809c), [`76175f642`](https://github.com/Lu-Fi/thingino-firmware/commit/76175f642)

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only). The vendor stack could be loaded as reference after #855 / #1356.

## Results

- Light box gate run 2026-12-09..11, 3000 K: better 7 (2 beyond vendor) / equal 99 / worse 0, GATE PASS ([report](https://lu-fi.github.io/openimp/lightbox/t32-prj007-gc4653-box-1209-2026-12-11-3000.html); re-rated 2026-12-14: equal 107, still pass). Gate counts are better / (of which beyond vendor) / equal / worse against the vendor stack in the same box. On 2026-12-14 the reports were re-rated under stricter rules ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)); the re-rated pages are linked where they differ. No IR LEDs, so night rows are `nohw`.
- 72 h soak: started 2026-12-12, result not recorded in `release.yaml` at the time of writing.
- First boot on silicon 2026-11-24, device API test 2026-11-24 ([#99](https://github.com/Lu-Fi/openimp/issues/99)).

## Known issues

- [#1219](https://github.com/Lu-Fi/openimp/issues/1219) IVDC direct mode: device proof on the module (QEMU only, open)
- [#99](https://github.com/Lu-Fi/openimp/issues/99) full T32/T33 support umbrella (open)
- Closed, found on this module: [#849](https://github.com/Lu-Fi/openimp/issues/849) eth link, [#850](https://github.com/Lu-Fi/openimp/issues/850) / [#852](https://github.com/Lu-Fi/openimp/issues/852) ISP core / LSC stream-on, [#853](https://github.com/Lu-Fi/openimp/issues/853) purple cast, [#858](https://github.com/Lu-Fi/openimp/issues/858) magenta night, [#863](https://github.com/Lu-Fi/openimp/issues/863) sensor register read, [#923](https://github.com/Lu-Fi/openimp/issues/923) gc4653 never stops streaming, [#924](https://github.com/Lu-Fi/openimp/issues/924) exposure limits, [#1071](https://github.com/Lu-Fi/openimp/issues/1071) link only after a cold start, [#1080](https://github.com/Lu-Fi/openimp/issues/1080) MSCA clock above 476 MHz, [#1314](https://github.com/Lu-Fi/openimp/issues/1314) box prep

## Adaptations made

- DDR 1000/400 MHz CL11 like the vendor (U-Boot patch 0006), GMAC 50 MHz (kernel `soc/t32/0008`), mem/rmem 72M/56M: [`b2fed7bd3`](https://github.com/Lu-Fi/thingino-firmware/commit/b2fed7bd3), [`931633d5d`](https://github.com/Lu-Fi/thingino-firmware/commit/931633d5d). Why: thingino preset did not boot reliably.
- YT8512 PHY config for Linux eth ([#849](https://github.com/Lu-Fi/openimp/issues/849), kernel `soc/t32/0009`) and PHY hard reset on PB26 before the GMAC reset ([`4f13b7efa`](https://github.com/Lu-Fi/thingino-firmware/commit/4f13b7efa), [#1071](https://github.com/Lu-Fi/openimp/issues/1071)). Why: no link after Linux boot / partial power cycle.
- IR-cut confirmed, no IR or warm LED ([`d9a83c230`](https://github.com/Lu-Fi/thingino-firmware/commit/d9a83c230)); light sensor and aux output from the vendor HAL ([`e24f6d9a9`](https://github.com/Lu-Fi/thingino-firmware/commit/e24f6d9a9)); timps and ISP args in the profile ([`76175f642`](https://github.com/Lu-Fi/thingino-firmware/commit/76175f642)). Why: match the real module.
- Driver changes on this board are in open-tx-isp: [#850](https://github.com/Lu-Fi/openimp/issues/850), [#852](https://github.com/Lu-Fi/openimp/issues/852), [#853](https://github.com/Lu-Fi/openimp/issues/853), [#858](https://github.com/Lu-Fi/openimp/issues/858), [#923](https://github.com/Lu-Fi/openimp/issues/923), [#924](https://github.com/Lu-Fi/openimp/issues/924).

## Not tested

- Audio (no hardware), night picture rows (no IR LED), IVDC direct mode on silicon.

**Date of the evidence:** 2026-11-24 (bring-up), 2026-12-09..11 (box)
