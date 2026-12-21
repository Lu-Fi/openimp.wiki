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
- Kernel 7.4 Wi-Fi, one device (MT7601U in-tree driver, light wpa_supplicant): with the warm-reset kernel fix ([#1608](https://github.com/Lu-Fi/openimp/issues/1608)) 4 full OTAs and 7 plain reboots came back by themselves (45-74 s); day/night and settings after reboot OK with all four stack/streamer combinations.
- Load comparison 2026-12-21 (newest open stack vs vendor, timps v1.15.0, 30 min per run on Wi-Fi: 2 RTSP clients on the main stream + 1 on the sub stream, a snapshot every 6 s, plus a second camera pulling both streams; audio/OSD off). Kernel 7.4 runs use the native 7.x port of the T10 driver ([#1616](https://github.com/Lu-Fi/openimp/issues/1616)):

| | 3.10 open | 3.10 vendor | 7.4 open | 7.4 vendor |
|---|---|---|---|---|
| main fps (2 clients) / kbit/s | 25.0 / 3112 | 25.0 / 3081 | 24.9 / 3084 | 25.0 / 3082 |
| sub fps / kbit/s | 25.0 / 566 | 25.0 / 556 | 25.0 / 569 | 25.0 / 541 |
| snapshots ok | 293/293 | 293/293 | 292/292 | 293/293 |
| timps queue overflows | 6 | 1 | 0 | 0 |
| CPU idle | 75 % | 63 % | 63 % | 63 % |
| oops | 0 | 0 | 0 | 0 |

  Open reaches 100 % (3.10) and 99.6 % (7.4) of the vendor main-stream rate under load. The main-stream collapse of the 2026-12-20 run ([#1611](https://github.com/Lu-Fi/openimp/issues/1611)) did not reproduce in any of the four runs; the earlier low rates were limited by the Wi-Fi uplink at that time, not by the stack.
- AP mode on 7.4 (2026-12-20/21, [#1609](https://github.com/Lu-Fi/openimp/issues/1609)): AP up in 1 s, held 155 s, beacon seen at -30 dBm by a second camera, station mode back about 11 s after the AP stops, 0 oops. Thingino branch rebased on upstream master: full OTA back alone, 5 plain reboots back alone (47-50 s), both streams 23.7 / 24.7 fps over 5 min.

## Issues (generated)

<!-- issues:begin -->
**Open**

| Issue | Title | Severity | State |
|---|---|---|---|
| [#1622](https://github.com/Lu-Fi/openimp/issues/1622) | [T10 7.4] rmmod tx_isp_t10 oopses in device_link_wq while the DT sensor client jxh42 is bound | medium | open |
| [#1617](https://github.com/Lu-Fi/openimp/issues/1617) | [T10/T20/T21/T32] open ch0 RTSP frame rate 6-17 % below the vendor under 3-client load (light-box stab rows, re-rated by #1615) | medium | open |
| [#1611](https://github.com/Lu-Fi/openimp/issues/1611) | [T10 7.4] timps RTSP ch0 collapses over Wi-Fi: send-queue overflow -> forced IDR loop, client dropped after 150-170 s | medium | open |
| [#1610](https://github.com/Lu-Fi/openimp/issues/1610) | [T10] vendor+raptor on 7.4: speaker crackles while AO is enabled and idle | medium | open |
| [#1609](https://github.com/Lu-Fi/openimp/issues/1609) | [T10 7.4] mt7601u in-tree driver is STA-only: no setup portal / Wi-Fi AP on MT7601U boards | low | open |
| [#1608](https://github.com/Lu-Fi/openimp/issues/1608) | [T10 7.4] cam did not come back after the full OTA reboot; a power cycle booted it fine | medium | open |
| [#1607](https://github.com/Lu-Fi/openimp/issues/1607) | [T10 7.4] wlan.mac from thingino.user.json is not applied: mt7601u keeps the env MAC, DHCP gives another IP | medium | open |
| [#1606](https://github.com/Lu-Fi/openimp/issues/1606) | [T10 7.4] QEMU boot of the .31 WLAN image: missing lib-log/log/play in init scripts, agent listener, timps daynight/EnableChn errors | low | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#1616](https://github.com/Lu-Fi/openimp/issues/1616) | [T10 7.x] T10 kernel-7 build only works on the old open-tx-isp pin 18601ae: next HEAD has T20 7.x native, T10 not, the t10-7.x/t20-7.x patches no longer apply | 2026-12-21 |
| [#1603](https://github.com/Lu-Fi/openimp/issues/1603) | [T10/T20] tx_isp_t20_firmware.c: two -Wreturn-type errors hidden by -w (lines 14107, 14497) | 2026-12-20 |
| [#1583](https://github.com/Lu-Fi/openimp/issues/1583) | [T10/T20] firmware prints T20FW mesh_reload/switch_wdr traces at KERN_INFO on every stream start | 2026-12-20 |
| [#1578](https://github.com/Lu-Fi/openimp/issues/1578) | T20/T10 7.4 open bridge: analogue gain stuck at 1x (gain code passed to Q10 control) | 2026-12-19 |
| [#1450](https://github.com/Lu-Fi/openimp/issues/1450) | [T10/T20] oracle-nightly re-runs all 115 binoracle blocks every night: no per-block cache | 2026-12-14 |
| [#1353](https://github.com/Lu-Fi/openimp/issues/1353) | [OIMP Plus] flicker_plus detector compared frames ~1 s apart: blind to 100/120 Hz bands at integer fps | 2026-12-12 |
| [#820](https://github.com/Lu-Fi/openimp/issues/820) | [T10] Light-box gate: AWB auto at 5000 K settles in 36 s vs vendor 17 s | 2026-12-05 |
| [#819](https://github.com/Lu-Fi/openimp/issues/819) | [T10] Light-box gate: AE compensation settle slower than vendor (comp 40/160/200: 12-19 s vs 9-12 s) | 2026-12-05 |
| [#1073](https://github.com/Lu-Fi/openimp/issues/1073) | [T10/T20] open-tx-isp next: external/ingenic-sdk submodule committed as an absolute-path symlink (844b702b2) | 2026-11-30 |
| [#962](https://github.com/Lu-Fi/openimp/issues/962) | [T10/T20] encoder rate drop: vendor uses the sensor rate carried on the frame (frame-count mask), OpenIMP paces by wall clock (cross-SoC of #921) | 2026-11-28 |
| [#956](https://github.com/Lu-Fi/openimp/issues/956) | [T10/T20] STREAMOFF does not end a pending LISTEN_BUF wait (EncoderExit/DisableChn wait 0.5 s + 1 s) | 2026-11-27 |
| [#940](https://github.com/Lu-Fi/openimp/issues/940) | [T10] push model: gaps under a nice -20 burst are longer than the vendor's (lost frames per run 26 vs 19, gap count equal) | 2026-11-27 |
| [#871](https://github.com/Lu-Fi/openimp/issues/871) | Light-box runner: T10 gate profile kept ENC_REF_QP=10 / 10 s - all H.264 quality rows invalid (guard) | 2026-11-27 |
| [#870](https://github.com/Lu-Fi/openimp/issues/870) | Light-box report: single-run noisy rows rated worse (T10 gate 1124) - repeat-median rule | 2026-11-27 |
| [#954](https://github.com/Lu-Fi/openimp/issues/954) | [T10/T20] JPEG picture runs as 12 VPU jobs with a CPU parse (86-98 ms), vendor runs one job (5 ms) | 2026-11-27 |
| [#920](https://github.com/Lu-Fi/openimp/issues/920) | openimp: low findings of the 2026-11-26 code check (#896 push model) | 2026-11-27 |
| [#939](https://github.com/Lu-Fi/openimp/issues/939) | [T10] episodes of about 3 s with every 5th main-channel frame lost (80 ms gaps 200 ms apart), encode-side hold normal | 2026-11-27 |
| [#934](https://github.com/Lu-Fi/openimp/issues/934) | [T10] push model: high-burst gaps about 2x the vendor again (4 pairs outside the vendor rule, 2026-11-26 rerun) | 2026-11-26 |
| [#922](https://github.com/Lu-Fi/openimp/issues/922) | [T10/T20] GetFrame next to an encoder shares the frames with it; the vendor gives both every frame (depth-list copy) | 2026-11-26 |
| [#918](https://github.com/Lu-Fi/openimp/issues/918) | [T10/T20] push model: GetFrame next to the push encoder loses frames (20 ms ready-age path skipped) | 2026-11-26 |

Plus 11 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T10](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT10).

Generated 2026-12-21 from GitHub labels.
<!-- issues:end -->

## OIMP Plus (generated)

<!-- plus:begin -->
| Feature | What it does | On this SoC | Default | Proof |
|---|---|---|---|---|
| oimp_ae_plus | faster, overshoot-free auto exposure | kernel: `ae_speed` | 0 | not yet measured in the box |
| oimp_awb_plus | gray-world / hold-last fallback, EV blend, saturation weighting, recover | kernel: `awb_sat_weight`, `awb_gw_fallback`, `awb_hold_last` | 0 | not yet measured in the box |
| oimp_gamma_plus | brightness-dependent gamma strength (EV knots) | kernel: `gamma_ev_knot`, `gamma_ev_str` | off (identity) | not yet measured in the box |
| oimp_flicker_plus | mains-flicker detector, optional automatic anti-flicker | userspace (OpenIMP) | 0 | not yet measured in the box |
| oimp_dn_plus | visible-light figure for the day/night decision (observer only) | kernel: `dn_vis` | 0 | not yet measured in the box |
| oimp_mix_plus | blends several illuminants in a mixed-light scene | no | - | - |

Availability is read from the open-tx-isp driver code (`git grep` on `next`), so a switch is listed only when this SoC's driver has it. Default 0 / off = vendor behaviour unless shown; every switch can be set back at runtime (sysfs). Features without a Plus ON vs OFF box phase are not listed as wins. Source: open-tx-isp `docs/BEYOND_VENDOR.md`, OpenIMP light-box reports.

Generated 2026-12-21 from the OIMP Plus feature table.
<!-- plus:end -->

## Adaptations made

- S03mac keeps an already set `wlan.mac` ([#1607](https://github.com/Lu-Fi/openimp/issues/1607)): thingino [`b28f7290e`](https://github.com/Lu-Fi/thingino-firmware/commit/b28f7290e) *pending*. Why: Wi-Fi-only board has no `eth.mac`, so the first boot overwrote the configured MAC.
- timps main stream 1280x720 in the 7.4 profile ([`73e6f38a9`](https://github.com/Lu-Fi/thingino-firmware/commit/73e6f38a9), *pending*, [#1606](https://github.com/Lu-Fi/openimp/issues/1606)). Why: the sensor is 1280x720, a 1920x1080 request made EnableChn fail.
- In-tree `mt7601u` driver on kernel 7.x ([`faa9118c6`](https://github.com/Lu-Fi/thingino-firmware/commit/faa9118c6)) and the T10L 7.4 profile gets its MT7601U Wi-Fi back ([`4d466ed4f`](https://github.com/Lu-Fi/thingino-firmware/commit/4d466ed4f)), both *pending*. Why: out-of-tree driver does not build on 7.x.
- open-tx-isp T10 on kernel 7.x ([`388be7e79`](https://github.com/Lu-Fi/thingino-firmware/commit/388be7e79)), *pending*. Why: T10 ISP driver port to 7.x.
- mt7601u warm-reset kernel patch: reset the MCU and reload the firmware when the old firmware still runs ([`2f7930cef`](https://github.com/Lu-Fi/thingino-firmware/commit/2f7930cef), *pending*, [#1608](https://github.com/Lu-Fi/openimp/issues/1608)). Why: every warm reboot could leave the camera without Wi-Fi.
- mt7601u AP mode kernel patch for the setup portal ([#1609](https://github.com/Lu-Fi/openimp/issues/1609)), *pending*, device-proven.
- T10 driver native on kernel 7.x in open-tx-isp, same source as 3.10 ([#1616](https://github.com/Lu-Fi/openimp/issues/1616)); the 3.10 module stays byte-identical. Why: the 7.4 image no longer needs a patch set for the ISP driver.
- Light wpa_supplicant build used on the 7.4 image (1010 KiB, SAE capable), upstream PR [themactep/thingino-firmware#2669](https://github.com/themactep/thingino-firmware/pull/2669); portal mode needs the AP patch ([#1609](https://github.com/Lu-Fi/openimp/issues/1609)).
- Profile SP1: flip in the sensor instead of the ISP ([`774d1c399`](https://github.com/Lu-Fi/thingino-firmware/commit/774d1c399)), measured motor speed and travel ([`bc8f2ab7f`](https://github.com/Lu-Fi/thingino-firmware/commit/bc8f2ab7f)), both merged.

## Not tested

- 7.4: audio (no tests without a per-test OK, [#1610](https://github.com/Lu-Fi/openimp/issues/1610)), SAE as a client (the access point offers WPA2 only), the setup portal itself (it plays sound prompts; AP mode was tested by hand).

**Date of the evidence:** 2026-11-24..26 (box), 2026-12-02..05 (soak), 2026-12-20 (7.4 Wi-Fi runs), 2026-12-21 (load comparison, AP mode)
