# Test report: T10 SecuPlug SP1 (T10L, jxh42)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T10 (T10L), sensor jxh42, Wi-Fi MT7601U (USB), flash 8 MB, PTZ yes (motor), IR-cut yes. Audio: not recorded here.

## Firmware

- Profile `secuplug_sp1_t10l_jxh42_mt7601`, kernel 3.10.14 (merged image); a kernel 7.4 variant is under test (*pending branches*, see adaptations).

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only). Kernel 7.4 runs (2026-12-20, *pending branches*): all four combinations vendor libimp / OpenIMP x timps / raptor.

## Results

- Light box, open vs vendor, gate run 2026-11-24..26: 5000 K better 9 (1 beyond vendor) / equal 146 / worse 0, 3000 K better 10 / 1 / 141 / 0: [5000 K report](https://lu-fi.github.io/openimp/lightbox/secuplug-t10-jxh42-kajplats-gate-1125-2026-11-26-5000.html), [3000 K report](https://lu-fi.github.io/openimp/lightbox/secuplug-t10-jxh42-kajplats-gate-1125-2026-11-26-3000.html). Re-rated 2026-12-14: worse 2 (5000 K) / 1 (3000 K), mostly audio output gain / mute / volume rows, so the gate run is revoked ([#1465](https://github.com/Lu-Fi/openimp/issues/1465), `release.yaml`). Gate counts are better / (of which beyond vendor) / equal / worse against the vendor stack in the same box. On 2026-12-14 the reports were re-rated under stricter rules ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)); the re-rated pages are linked where they differ.
- 72 h soak 2026-12-02..05 on the 3.10 image: 0 unplanned reboots, 0 oops (`docs/status/release.yaml`, `lightbox_soak`).
- Kernel 7.4 Wi-Fi run 2026-12-20 (one device, MT7601U in-tree driver, light wpa_supplicant, RSSI -33 dBm, 30 min main 1280x720 + sub 640x360 over RTSP/TCP, audio/OSD off):

| | vendor + timps | vendor + raptor | open + timps | open + raptor |
|---|---|---|---|---|
| back after full OTA | yes | yes | yes | yes |
| main fps (avg) / Mbit/s | 11.6 / 1.51 | 21.1 / 2.65 | 0.1 / 0.02, dropped at 150 s ([#1611](https://github.com/Lu-Fi/openimp/issues/1611)) | 12.0 / 1.56 |
| sub stream | dropped after 1036 s | dropped after 316 s | full 30 min, 10.7 fps | full 30 min, 19.4 fps |
| CPU idle / MemAvailable | 80 % / 14.4 MB | 65 % / 14.0 MB | 81 % / 17.2 MB | 60 % / 13.5 MB |
| oops | 0 (1 warning) | 0 | 0 | 0 |

  Day/night and settings after reboot OK on all four. With the warm-reset kernel fix ([#1608](https://github.com/Lu-Fi/openimp/issues/1608)) 4 full OTAs and 7 plain reboots came back by themselves (45-74 s). On this link open + raptor was the only combination with both streams for 30 min; open + timps has the lowest CPU load and most free memory once #1611 is fixed. Earlier runs on a weaker access point are superseded.

## Known issues

- [#1610](https://github.com/Lu-Fi/openimp/issues/1610) vendor + raptor on 7.4: speaker crackles while AO is enabled and idle (open)
- [#1609](https://github.com/Lu-Fi/openimp/issues/1609) 7.4: in-tree mt7601u is station-only, no setup portal / AP mode (open)
- [#1611](https://github.com/Lu-Fi/openimp/issues/1611) 7.4 Wi-Fi: timps drops the main RTSP session on a slow link (send queue overflow); fix under test in timps (open)
- [#1608](https://github.com/Lu-Fi/openimp/issues/1608) 7.4: after a warm reset the MT7601U came up without Wi-Fi (old firmware kept, driver skipped the MCU reset); kernel fix device-proven (*pending*)
- [#1607](https://github.com/Lu-Fi/openimp/issues/1607) 7.4: `wlan.mac` from the user config not applied (fix on a pending branch)
- [#1606](https://github.com/Lu-Fi/openimp/issues/1606) 7.4: QEMU boot of the Wi-Fi image shows missing init libs and timps errors (open)

## Adaptations made

- S03mac keeps an already set `wlan.mac` ([#1607](https://github.com/Lu-Fi/openimp/issues/1607)): thingino [`b28f7290e`](https://github.com/Lu-Fi/thingino-firmware/commit/b28f7290e) *pending*. Why: Wi-Fi-only board has no `eth.mac`, so the first boot overwrote the configured MAC.
- timps main stream 1280x720 in the 7.4 profile ([`73e6f38a9`](https://github.com/Lu-Fi/thingino-firmware/commit/73e6f38a9), *pending*, [#1606](https://github.com/Lu-Fi/openimp/issues/1606)). Why: the sensor is 1280x720, a 1920x1080 request made EnableChn fail.
- In-tree `mt7601u` driver on kernel 7.x ([`faa9118c6`](https://github.com/Lu-Fi/thingino-firmware/commit/faa9118c6)) and the T10L 7.4 profile gets its MT7601U Wi-Fi back ([`4d466ed4f`](https://github.com/Lu-Fi/thingino-firmware/commit/4d466ed4f)), both *pending*. Why: out-of-tree driver does not build on 7.x.
- open-tx-isp T10 on kernel 7.x ([`388be7e79`](https://github.com/Lu-Fi/thingino-firmware/commit/388be7e79)), *pending*. Why: T10 ISP driver port to 7.x.
- mt7601u warm-reset kernel patch: reset the MCU and reload the firmware when the old firmware still runs ([`2f7930cef`](https://github.com/Lu-Fi/thingino-firmware/commit/2f7930cef), *pending*, [#1608](https://github.com/Lu-Fi/openimp/issues/1608)). Why: every warm reboot could leave the camera without Wi-Fi.
- mt7601u AP mode kernel patch for the setup portal ([#1609](https://github.com/Lu-Fi/openimp/issues/1609)), *pending*, device test pending.
- Light wpa_supplicant build used on the 7.4 image (1010 KiB, SAE capable), upstream PR [themactep/thingino-firmware#2669](https://github.com/themactep/thingino-firmware/pull/2669); portal mode needs the AP patch ([#1609](https://github.com/Lu-Fi/openimp/issues/1609)).
- Profile SP1: flip in the sensor instead of the ISP ([`774d1c399`](https://github.com/Lu-Fi/thingino-firmware/commit/774d1c399)), measured motor speed and travel ([`bc8f2ab7f`](https://github.com/Lu-Fi/thingino-firmware/commit/bc8f2ab7f)), both merged.

## Not tested

- 7.4: audio (no tests without a per-test OK, [#1610](https://github.com/Lu-Fi/openimp/issues/1610)), SAE as a client (the access point offers WPA2 only), AP / portal mode (patch test pending, [#1609](https://github.com/Lu-Fi/openimp/issues/1609)).

**Date of the evidence:** 2026-11-24..26 (box), 2026-12-02..05 (soak), 2026-12-20 (7.4 Wi-Fi runs)
