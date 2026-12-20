# Test report: T33L module (T33L, cv2005)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T33L, sensor cv2005, Ethernet (external TI DP83825 PHY over RMII, GMAC clock 50 MHz), flash Puya PY25Q128HA 16 MiB, IR-cut GPIOs fitted, speaker no, microphone no (module on a bench). 1 module tested.

## Firmware

- Profile `jzt33l_d61_t33l_cv2005_eth` (`configs/cameras-testing`), 3.10 vendor kernel tree, thingino U-Boot: [`6b92f6cb8`](https://github.com/Lu-Fi/thingino-firmware/commit/6b92f6cb8) (merged Lu-Fi aperto).

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only). Vendor libimp 2.0.2.1 for comparisons (also in QEMU).

## Results

- Device API test and matrix round on the module 2026-11-14..18 ([#99](https://github.com/Lu-Fi/openimp/issues/99); [Per-SoC Status](Per-SoC-Status)): H.264, H.265, sub-stream, JPEG, day/night, mirror/flip, privacy mask, gamma, colour controls, OSD all device-checked.
- Light box: the module is in the box since 2026-12-15. Gate chain 2026-12-20: smoke pass (0 invalid rows), full runs at 3000 K and 5000 K with 0 failed and 0 invalid rows on both stacks; the vendor-relative verdicts (better / equal / worse) and the OIMP Plus runs are *pending* ([#1557](https://github.com/Lu-Fi/openimp/issues/1557)). An earlier bench run (2026-11-17) was removed because it was not a box run.
- No soak yet (`release.yaml`: T33 not entered).

## Known issues

- [#393](https://github.com/Lu-Fi/openimp/issues/393) bring-up umbrella (open); [#99](https://github.com/Lu-Fi/openimp/issues/99) (open)
- Closed, found on the module: [#669](https://github.com/Lu-Fi/openimp/issues/669) hflip, [#670](https://github.com/Lu-Fi/openimp/issues/670) forced night, [#675](https://github.com/Lu-Fi/openimp/issues/675) black frame after reload, [#684](https://github.com/Lu-Fi/openimp/issues/684) / [#690](https://github.com/Lu-Fi/openimp/issues/690) IQ-bin allocation failure after ~12 restarts, [#688](https://github.com/Lu-Fi/openimp/issues/688) night colour, [#691](https://github.com/Lu-Fi/openimp/issues/691) stale first snapshot, [#742](https://github.com/Lu-Fi/openimp/issues/742) H.264 over 250 KiB section, [#758](https://github.com/Lu-Fi/openimp/issues/758) WDT on module swap, [#789](https://github.com/Lu-Fi/openimp/issues/789) vendor apitest reboot, [#824](https://github.com/Lu-Fi/openimp/issues/824) SU_Base_Shutdown, [#992](https://github.com/Lu-Fi/openimp/issues/992) T33 kernel mapping lost, [#996](https://github.com/Lu-Fi/openimp/issues/996) / [#997](https://github.com/Lu-Fi/openimp/issues/997) rmem flush oops on bad address, [#619](https://github.com/Lu-Fi/openimp/issues/619) IR-cut GPIOs

## Adaptations made

- Profile, 3.10 tree, U-Boot 2026.07 fixes: [`6b92f6cb8`](https://github.com/Lu-Fi/thingino-firmware/commit/6b92f6cb8). Why: bring up the module on thingino layout.
- GMAC clock 50 MHz for the DP83825 RMII PHY. Why: no link otherwise.
- IR-cut GPIOs checked on the device ([#619](https://github.com/Lu-Fi/openimp/issues/619)). Why: profile pins had no visible effect.
- Kernel rmem flush range check ([#997](https://github.com/Lu-Fi/openimp/issues/997)); IQ-bin memory ([#684](https://github.com/Lu-Fi/openimp/issues/684)); both open-tx-isp, merged.

## Not tested

- Soak (after the box gate), audio (no hardware), IPU OSD (the IPU does not take register writes).

**Date of the evidence:** 2026-11-14..2026-11-22 (device), 2026-12-20 (box, pending)
