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

## Issues (generated)

<!-- issues:begin -->
**Open**

| Issue | Title | Severity | State |
|---|---|---|---|
| [#1813](https://github.com/Lu-Fi/openimp/issues/1813) | [T31] tisp_init gets sensor wdr_cache instead of the WDR ioctl state (core+0x17c); streamoff does not clear it like stock | medium | open |
| [#1812](https://github.com/Lu-Fi/openimp/issues/1812) | [T41/T31/T23] ISP IRQ requested with the line enabled before the subdev registers are mapped (cross-SoC of #1800) | medium | open |
| [#1796](https://github.com/Lu-Fi/openimp/issues/1796) | [T31] WDR tuning set id 0x431 overwrites the area word and every id re-inits WDR (tisp_wdr_param_array_set) | medium | fix pending merge |
| [#1795](https://github.com/Lu-Fi/openimp/issues/1795) | [T31] AE tuning parameter ids 0x9/0x18 and set tail differ from stock (tisp_ae_param_array_get/set) | medium | fix pending merge |
| [#1791](https://github.com/Lu-Fi/openimp/issues/1791) | [T31] tisp_awb_set_cluster_awb_params: cluster attribute stored in the wrong word order (lift bug) | - | fix pending merge |
| [#1789](https://github.com/Lu-Fi/openimp/issues/1789) | [T31] tisp_mdns_param_array_get maps 22 of 471 ids, set ids 0x252..0x25b write the wrong FIIR lists | medium | open |
| [#1784](https://github.com/Lu-Fi/openimp/issues/1784) | T31: tisp_sdns_set_par_cfg / sdns_param_array_set cover IDs 0x105..0x120 only (stock 0x105..0x17f) | medium | open |
| [#1783](https://github.com/Lu-Fi/openimp/issues/1783) | [T31] tx_isp_unlocked_ioctl WDR enable/disable (0x800456d8/0x800456d9) are stubs: no core+0x17c, no tisp_s_wdr_en (vendor does both) | medium | open |
| [#1781](https://github.com/Lu-Fi/openimp/issues/1781) | T31: tisp_s_Gamma / s_aezone_weight / s_aeroi_weight skip the active tuning bank (stock writes tparams+0x111c0) | low | fix pending merge |
| [#1770](https://github.com/Lu-Fi/openimp/issues/1770) | T31: six gain interpolators use a logical shift of the gain (stock: sra), twin of #1767 | low | open |
| [#1765](https://github.com/Lu-Fi/openimp/issues/1765) | [T31] tisp_g_dpc_strength returns the strength, stock returns 0 | - | open |
| [#1763](https://github.com/Lu-Fi/openimp/issues/1763) | [T31] core subdev ops have no ioctl: stock ispcore_core_ops_ioctl (0x6690c) not wired, lifted stub unused | medium | open |
| [#1762](https://github.com/Lu-Fi/openimp/issues/1762) | [T31] WDR state kept in lifted shadow data_b2e74 instead of sensor_info+0x5c (tisp_g/s_wdr_en, day/night, cust mode) | medium | open |
| [#1759](https://github.com/Lu-Fi/openimp/issues/1759) | [T31] AWB cluster set/get maps the user block wrong (ToleranceEn/hold lost, thresholds shifted) | - | open |
| [#1589](https://github.com/Lu-Fi/openimp/issues/1589) | [T31] thingino 7.x pin: the two T31 patches for 18601ae4 are not in open-tx-isp next (0002 does not apply) | - | open |
| [#1464](https://github.com/Lu-Fi/openimp/issues/1464) | [T31] Light box 5000 K: H.264 CBR 1000 / FixQP 35 PSNR 6.9 / 3.3 dB below the vendor (open picture drifts 1.8-2.1 Y from its reference), hidden as n/a in the gate page | medium | open |
| [#1316](https://github.com/Lu-Fi/openimp/issues/1316) | k7: sensor probe waits 10 s for fw_devlink (regulator-fixed supplies without CONFIG_REGULATOR) | low | open |
| [#1252](https://github.com/Lu-Fi/openimp/issues/1252) | [T41/T31] k7 V4L2 bridge: set_fps publishes a rounded integer fps (vendor keeps the requested fps); exposure fallback vts-1 below the old margin | low | open |
| [#1168](https://github.com/Lu-Fi/openimp/issues/1168) | [T31] .21 did not come back after a planned sysrq-b restart (one-off boot hang, cause unknown; the oops_in_irq record was power-on garbage) | medium | open |
| [#614](https://github.com/Lu-Fi/openimp/issues/614) | Kernel 7: OTA aborts when sysupgrade-stage2 differs (overlay cannot replace a lower-layer file) | medium | open |
| [#553](https://github.com/Lu-Fi/openimp/issues/553) | [T31] day EV about 11 % below the vendor at the same scene after #551 (26350 vs 29567) | low | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#1761](https://github.com/Lu-Fi/openimp/issues/1761) | [T31] tiziano_s_awb_start also writes the night parameter bank (stock: day bank only) | 2026-12-22 |
| [#1600](https://github.com/Lu-Fi/openimp/issues/1600) | [T31] tx-isp-t31.ko on next exports 10 sensor API symbols it no longer defines (private_clk_set_rate, private_i2c_*): insmod fails | 2026-12-20 |
| [#604](https://github.com/Lu-Fi/openimp/issues/604) | [T40][T41][T31] CBR HWRC window, first-IDR QP word and EP3 targets: check AVC / other SoCs against their vendor libimp (#556 follow-up) | 2026-12-12 |
| [#1313](https://github.com/Lu-Fi/openimp/issues/1313) | T31 k7 (.21): sc4336p probe at boot fails with EIO (reg 0x3107), timps AddSensor fails until a manual driver rebind | 2026-12-11 |
| [#888](https://github.com/Lu-Fi/openimp/issues/888) | T31 ko on kernel >= 4.20 (k7): frame stamps use CLOCK_MONOTONIC, vendor and OpenIMP use CLOCK_MONOTONIC_RAW | 2026-12-09 |
| [#1308](https://github.com/Lu-Fi/openimp/issues/1308) | [T41/T21/T31] isp-w02 snapraw timeout frees the buffer with the VIC MDMA armed (cross-SoC of #1254) | 2026-12-09 |
| [#1154](https://github.com/Lu-Fi/openimp/issues/1154) | [T31] isp_memopt default 1 in the open module vs 0 in the stock tx-isp-t31.ko: gate runs compared different MDNS layouts | 2026-12-03 |
| [#1166](https://github.com/Lu-Fi/openimp/issues/1166) | [T31] tx-isp-t31.ko on next 6afe6d9d7 imports __udivdi3 (ae_speed 4 predict u64 /): insmod fails | 2026-12-03 |
| [#1153](https://github.com/Lu-Fi/openimp/issues/1153) | [T31] MTF50 6 % lower than vendor at 5000 K (0.094 vs 0.100, 3 of 3 paired runs, light-box gate) | 2026-12-03 |
| [#1150](https://github.com/Lu-Fi/openimp/issues/1150) | [T31] light box 3000 K: encoder reference clip loses 1 frame (open 3/3, vendor 1/2), all encoder quality rows invalid; open ref_end lost 21 frames once | 2026-12-03 |
| [#1149](https://github.com/Lu-Fi/openimp/issues/1149) | [T31] grey ramp tone slope 5-7 % flatter than vendor at 5000 K (0.655-0.670 vs 0.702-0.706), 3 % at 3000 K (light-box gate) | 2026-12-03 |
| [#1125](https://github.com/Lu-Fi/openimp/issues/1125) | [T31] AWB at 3000 K: grey R/G 1.14-1.16 vs vendor 1.08, WB preset 6 settles in 11-12 s vs 3 s (light-box gate) | 2026-12-03 |
| [#1002](https://github.com/Lu-Fi/openimp/issues/1002) | T31: AE exposure goes to the sensor right after the AE run, vendor writes it at the next frame start / IRQ-thread wake-up (cross-SoC from #988) | 2026-12-03 |
| [#1148](https://github.com/Lu-Fi/openimp/issues/1148) | [T31] light-box runner on the docker host: missing analysis deps made every phase not_run (test fault, guard g_host_deps) | 2026-12-03 |
| [#1087](https://github.com/Lu-Fi/openimp/issues/1087) | [T31] aperto: jct set on /etc/thingino.json not visible until reboot (thingino-config writes the overlay upper dir) | 2026-12-02 |
| [#1135](https://github.com/Lu-Fi/openimp/issues/1135) | [T31] BCSH hue setter scaled unsigned (hue 0 -> 0, stock 1); ae0tune self oracle broken since #1104 | 2026-12-02 |
| [#1100](https://github.com/Lu-Fi/openimp/issues/1100) | [T31] AE: pinned integration time (SetExpr manual) leaves the gain at 1x (phase-H selector never set) | 2026-12-02 |
| [#1027](https://github.com/Lu-Fi/openimp/issues/1027) | [T31] AE compensation change ignored once the AE holds in the stable band (check vs vendor in the box) | 2026-12-02 |
| [#1028](https://github.com/Lu-Fi/openimp/issues/1028) | [T31] Camera reset during runtime swap vendor tx-isp-t31.ko -> open ko (.21, 2026-11-29) | 2026-12-01 |
| [#1020](https://github.com/Lu-Fi/openimp/issues/1020) | [T31] Pre-box: CBR overshoot ~11 % and larger P frames, FixQP 25 PSNR -1.2 dB vs vendor | 2026-11-30 |

Plus 14 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T31](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT31).

Generated 2026-12-23 from GitHub labels.
<!-- issues:end -->

## OIMP Plus (generated)

<!-- plus:begin -->
| Feature | What it does | On this SoC | Default | Proof |
|---|---|---|---|---|
| oimp_ae_plus | faster, overshoot-free auto exposure | kernel: `ae_speed` | 1 | box gate: AE settles faster than the vendor, ae_speed 1 default; no Plus ON vs OFF box verdict ([report](https://lu-fi.github.io/openimp/lightbox/wuuk-y0510-t31x-sc4336p-kajplats-gate-1203-2026-12-03-3000.html)) |
| oimp_awb_plus | gray-world / hold-last fallback, EV blend, saturation weighting, recover | kernel: `awb_sat_weight`, `awb_gw_fallback`, `awb_ev_blend` | 0 | not yet measured in the box |
| oimp_gamma_plus | brightness-dependent gamma strength (EV knots) | kernel: `gamma_ev_knot`, `gamma_ev_str` | off (identity) | not yet measured in the box |
| oimp_flicker_plus | mains-flicker detector, optional automatic anti-flicker | kernel: `ae_flicker_detect`, `antiflicker_auto` | 0 | not yet measured in the box |
| oimp_dn_plus | visible-light figure for the day/night decision (observer only) | kernel: `dn_vis` | 0 | not yet measured in the box |
| oimp_mix_plus | blends several illuminants in a mixed-light scene | no | - | - |

Availability is read from the open-tx-isp driver code (`git grep` on `next`), so a switch is listed only when this SoC's driver has it. Default 0 / off = vendor behaviour unless shown; every switch can be set back at runtime (sysfs). Features without a Plus ON vs OFF box phase are not listed as wins. Source: open-tx-isp `docs/BEYOND_VENDOR.md`, OpenIMP light-box reports.

Generated 2026-12-21 from the OIMP Plus feature table.
<!-- plus:end -->

## Adaptations made

- Reset-cause script ignores the RTC word after a power-on reset: [`5134af8fe`](https://github.com/Lu-Fi/thingino-firmware/commit/5134af8fe) ([#1168](https://github.com/Lu-Fi/openimp/issues/1168)), merged. Why: false reset reports.
- 7.x device tree: sensor supplies without a driver are disabled ([`56bba963b`](https://github.com/Lu-Fi/thingino-firmware/commit/56bba963b), [#1316](https://github.com/Lu-Fi/openimp/issues/1316)), merge state not checked; T31 sensors claim the CIM MCLK pin ([`69fc9f410`](https://github.com/Lu-Fi/thingino-firmware/commit/69fc9f410)). Why: 10 s probe delay and clock ownership on 7.4.

## Not tested

- Kernel 7.4 box run.

**Date of the evidence:** 2026-12-01..09
