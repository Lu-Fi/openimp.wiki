# Test report: T20 Wyze Cam v2 (T20X, jxf23)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T20X, sensor jxf23, Wi-Fi RTL8189FTV, flash 16 MB. PTZ no. Audio, IR-cut: not recorded here.

## Firmware

- Profile `wyze_cam2_t20x_jxf23_rtl8189ftv`, kernel 3.10.14. A kernel 7.x open-stack profile `..._k7_open` exists as *pending* work.

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only).

## Results

- Light box gate run 2026-11-26/27: 5000 K better 8 (1 beyond vendor) / equal 146 / worse 0, 3000 K 7 / 1 / 144 / 0 ([5000 K report](https://lu-fi.github.io/openimp/lightbox/wyze-t20x-jxf23-kajplats-gate-1127-2026-11-27-5000.html), [3000 K report](https://lu-fi.github.io/openimp/lightbox/wyze-t20x-jxf23-kajplats-gate-1127-2026-11-27-3000.html)). Re-rated 2026-12-14 both still pass, worse 0 ([5000 K re-rated](https://lu-fi.github.io/openimp/lightbox/wyze-t20x-jxf23-kajplats-gate-1127-2026-11-27-5000-rerated-1214.html)). Gate counts are better / (of which beyond vendor) / equal / worse against the vendor stack in the same box. On 2026-12-14 the reports were re-rated under stricter rules ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)); the re-rated pages are linked where they differ.
- 72 h soak 2026-12-05..08: 0 unplanned reboots, 0 oops (`release.yaml`, `lightbox_soak`; first attempt 12-02 stopped for Wi-Fi/AP timeouts).
- Since 2026-12-14 the camera also runs kernel 7.x development images; driver rebind and reload tests there produced oopses that were tracked and fixed ([#1602](https://github.com/Lu-Fi/openimp/issues/1602)). They are not part of the 3.10 soak above.
- Earlier box runs 2026-11-08..10 and 2026-11-21 are in the report list of the repository (`docs/lightbox/`).

## Issues (generated)

<!-- issues:begin -->
**Open**

| Issue | Title | Severity | State |
|---|---|---|---|
| [#1617](https://github.com/Lu-Fi/openimp/issues/1617) | [T10/T20/T21/T32] open ch0 RTSP frame rate 6-17 % below the vendor under 3-client load (light-box stab rows, re-rated by #1615) | medium | open |
| [#1599](https://github.com/Lu-Fi/openimp/issues/1599) | [T20 7.x] small port items: jz_proc on error paths, LISTEN_BUF wake, sensor unbind UAF/owner, -w hides API errors, SDK pin skew, n_gains | low | open |
| [#1598](https://github.com/Lu-Fi/openimp/issues/1598) | [T20 7.x] SDK platform glue re-registers its static platform devices on re-probe; MEM resources end one byte past the block | medium | open |
| [#1142](https://github.com/Lu-Fi/openimp/issues/1142) | [T20] Soak: unplanned kernel restart after 33.9 h (PC __delay, panic path, no lastpanic) on rl1b image | high | open |
| [#955](https://github.com/Lu-Fi/openimp/issues/955) | [T20] light box: open pass runs on a reloaded tx-isp module, vendor after a reboot (ISP 0x204 0 vs 0x400) | low | open |
| [#792](https://github.com/Lu-Fi/openimp/issues/792) | [T20] Vendor-vs-open AE A/B with the vendor AE graph default (split from #603) | medium | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#1662](https://github.com/Lu-Fi/openimp/issues/1662) | [T20][tests] t10_binoracle run_gen.sh gen20 hangs: 30 min timeout at 3.5 min CPU once T20_OEM_KO is set | 2026-12-22 |
| [#1603](https://github.com/Lu-Fi/openimp/issues/1603) | [T10/T20] tx_isp_t20_firmware.c: two -Wreturn-type errors hidden by -w (lines 14107, 14497) | 2026-12-20 |
| [#1602](https://github.com/Lu-Fi/openimp/issues/1602) | [T20 7.x] stream start after a glue unbind/bind oopses in sensor_init: apical_sensor_early_init keeps the first (freed) core | 2026-12-20 |
| [#1597](https://github.com/Lu-Fi/openimp/issues/1597) | [T20 7.x] V4L2 bridge: REGISTER_SENSOR race on the active bridge and alloc_again NULL dereference | 2026-12-20 |
| [#1583](https://github.com/Lu-Fi/openimp/issues/1583) | [T10/T20] firmware prints T20FW mesh_reload/switch_wdr traces at KERN_INFO on every stream start | 2026-12-20 |
| [#1580](https://github.com/Lu-Fi/openimp/issues/1580) | [T20] kernel 7.4 open port reworked into open-tx-isp per review of thingino#2655 | 2026-12-19 |
| [#1578](https://github.com/Lu-Fi/openimp/issues/1578) | T20/T10 7.4 open bridge: analogue gain stuck at 1x (gain code passed to Q10 control) | 2026-12-19 |
| [#1449](https://github.com/Lu-Fi/openimp/issues/1449) | [T20] tx-isp-t20 day/night calibration reload sleeps (kmalloc) with IRQs disabled (DEBUG_ATOMIC_SLEEP) | 2026-12-15 |
| [#1450](https://github.com/Lu-Fi/openimp/issues/1450) | [T10/T20] oracle-nightly re-runs all 115 binoracle blocks every night: no per-block cache | 2026-12-14 |
| [#1353](https://github.com/Lu-Fi/openimp/issues/1353) | [OIMP Plus] flicker_plus detector compared frames ~1 s apart: blind to 100/120 Hz bands at integer fps | 2026-12-12 |
| [#1253](https://github.com/Lu-Fi/openimp/issues/1253) | [T20/T21/T23/T30] Helix LOCKSTAT RUN time wraps when the RUN crosses a second (unsigned nsec division); kick_us torn 64-bit read | 2026-12-09 |
| [#1236](https://github.com/Lu-Fi/openimp/issues/1236) | [T20] ISP DPC register 0x204: vendor 0x400, open stack 0 | 2026-12-06 |
| [#1001](https://github.com/Lu-Fi/openimp/issues/1001) | T10/T20/T21/T30: encoder rate = min(sensor, output) and GOP kept in seconds like the vendor (cross-SoC of #986) | 2026-12-02 |
| [#1075](https://github.com/Lu-Fi/openimp/issues/1075) | [T20] Soak cam Wi-Fi unreachable most of the time after the 2026-11-30 restart (32 % wlan0 RX drops, stack OK) | 2026-11-30 |
| [#1073](https://github.com/Lu-Fi/openimp/issues/1073) | [T10/T20] open-tx-isp next: external/ingenic-sdk submodule committed as an absolute-path symlink (844b702b2) | 2026-11-30 |
| [#962](https://github.com/Lu-Fi/openimp/issues/962) | [T10/T20] encoder rate drop: vendor uses the sensor rate carried on the frame (frame-count mask), OpenIMP paces by wall clock (cross-SoC of #921) | 2026-11-28 |
| [#956](https://github.com/Lu-Fi/openimp/issues/956) | [T10/T20] STREAMOFF does not end a pending LISTEN_BUF wait (EncoderExit/DisableChn wait 0.5 s + 1 s) | 2026-11-27 |
| [#607](https://github.com/Lu-Fi/openimp/issues/607) | open-tx-isp: move kernel-7 fixes (thingino patches 0050-0053) into open-tx-isp next | 2026-11-27 |
| [#606](https://github.com/Lu-Fi/openimp/issues/606) | T20 k7: no video after open-tx-isp 91fec5399 (vb2_v4l2_buffer overlays the #467 FIFO entry) | 2026-11-27 |
| [#954](https://github.com/Lu-Fi/openimp/issues/954) | [T10/T20] JPEG picture runs as 12 VPU jobs with a CPU parse (86-98 ms), vendor runs one job (5 ms) | 2026-11-27 |

Plus 8 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T20](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT20).

Generated 2026-12-22 from GitHub labels.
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

- IPU mid-frame wedge mitigation on kernel 3.10 (fast detect, reset, retry): [`ea08985c0`](https://github.com/Lu-Fi/thingino-firmware/commit/ea08985c0), merged. Why: T20 IPU could wedge mid-frame.
- T10/T20 presets 20 fps and 16k audio bitrate ([`cc9524433`](https://github.com/Lu-Fi/thingino-firmware/commit/cc9524433), merged). Why: lower CPU load on small SoCs.
- Kernel 7.x: T20 open-tx-isp port [`e13975a4d`](https://github.com/Lu-Fi/thingino-firmware/commit/e13975a4d) and profile `wyze_cam2_t20x_jxf23_rtl8189ftv_k7_open` [`3cb239c29`](https://github.com/Lu-Fi/thingino-firmware/commit/3cb239c29), *pending*.

## Not tested

- Kernel 7.x open stack on this model (pending).

**Date of the evidence:** 2026-11-26/27 (box), 2026-12-05..08 (soak)
