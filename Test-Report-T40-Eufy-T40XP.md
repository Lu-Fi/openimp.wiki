# Test report: T40 Eufy T40XP (sc830ai)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T40XP, sensors sc830ai (4K at 20 fps used) and sc3338 (second sensor), Wi-Fi AIC8800D40, flash 32 MB, hardware watchdog, speaker and microphone yes. 1 device tested.

## Firmware

- Profile `eufy_t8416_t40xp_sc830_aic8800d40` (`configs/cameras-exp`), kernel 4.4.94 (merged).

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only).

## Results

- Fair vendor-vs-open pass ([#84](https://github.com/Lu-Fi/openimp/issues/84), closed 2026-11-07) and further light-box runs 2026-11-12..18: [2026-11-15 5000 K](https://lu-fi.github.io/openimp/lightbox/eufy-t40xp-sc830ai-kajplats-2026-11-15-5000.html), [2026-11-15 3000 K](https://lu-fi.github.io/openimp/lightbox/eufy-t40xp-sc830ai-kajplats-2026-11-15-3000.html), [2026-11-18 5000 K](https://lu-fi.github.io/openimp/lightbox/eufy-t40xp-sc830ai-kajplats-2026-11-18-5000.html). These pre-date the gate counting (no gate verdict recorded). Vendor-equal picture, CPU 0.34 % vs 2.26 % ([Home](Home)).
- Fleet sampler 2026-11-20..28: 0 unplanned reboots, 0 oops (sampler data, no gate soak). No gate light-box run yet (`release.yaml`: T40 `null`).

## Known issues

- [#1290](https://github.com/Lu-Fi/openimp/issues/1290) first boot after a full OTA joins a non-preferred AP and does not move back (open)
- Closed: [#556](https://github.com/Lu-Fi/openimp/issues/556) H.265 quality below vendor, [#525](https://github.com/Lu-Fi/openimp/issues/525) speaker audible but mic flat, [#505](https://github.com/Lu-Fi/openimp/issues/505) / [#494](https://github.com/Lu-Fi/openimp/issues/494) ISP interrupt rate / antiflicker rungs, [#242](https://github.com/Lu-Fi/openimp/issues/242) boot dump_stack, [#1255](https://github.com/Lu-Fi/openimp/issues/1255) RMII MAC disable, [#1309](https://github.com/Lu-Fi/openimp/issues/1309) sensor rmmod clk warnings, [#1479](https://github.com/Lu-Fi/openimp/issues/1479) sensor release not observable, [#167](https://github.com/Lu-Fi/openimp/issues/167) gamma curve no effect

## Adaptations made

- RMII MAC node disabled in the device tree ([`ed3efe48e`](https://github.com/Lu-Fi/thingino-firmware/commit/ed3efe48e), [`8cbbe420b`](https://github.com/Lu-Fi/thingino-firmware/commit/8cbbe420b), [#242](https://github.com/Lu-Fi/openimp/issues/242)), merged. Why: gpio redefinition dump_stack at boot.
- Capture from MICL, `mono_channel=1` ([`5240763ea`](https://github.com/Lu-Fi/thingino-firmware/commit/5240763ea)), merged. Why: microphone is on the left channel.
- Card-detect and reset button from a camera dtsi, speaker GPIO 63 ([`370b91f9a`](https://github.com/Lu-Fi/thingino-firmware/commit/370b91f9a)), merged. Why: speaker output.
- Kernel rmem flush ioctl range/direction check ([`acd5936b1`](https://github.com/Lu-Fi/thingino-firmware/commit/acd5936b1)), merged. Why: bad user address oops.
- Known hazard: the uImage must fit the 1600k kernel partition (the build only warns); a flash with an overflowing image bricked a device once; USB cloner recovery. Plain `reboot` can fail, `sysrq-b` is used.

## Not tested

- T40 gate light-box run, 72 h gate soak, sc3338 sensor on the open driver.

**Date of the evidence:** 2026-11-07..2026-11-28
