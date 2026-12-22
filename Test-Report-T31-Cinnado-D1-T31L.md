# Test report: T31 Cinnado D1 (T31L, sc2336)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T31L, sensor sc2336, Wi-Fi ATBM6031(X). Flash: not recorded here. 6 devices of this model are in the fleet; 5 were sampled.

## Firmware

- Profile `cinnado_d1_t31l_sc2336_atbm6031` / `..._atbm6031x`, kernel 3.10.14, open stack fleet image.

## Stacks tested

OpenIMP + open-tx-isp with timps. Vendor comparisons for T31 use the box camera ([Test-Report-T31-Wuuk-Y0510](Test-Report-T31-Wuuk-Y0510)); several devices of this model served as apitest cameras.

## Results

- Fleet sampler 2026-11-07..2026-12-08, 5 devices: 0 unplanned reboots, 0 oops each (`docs/status/soak.json`; sampler data, not a gate soak).

## Issues (generated)

<!-- issues:begin -->
**Open**

| Issue | Title | Severity | State |
|---|---|---|---|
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
| [#1021](https://github.com/Lu-Fi/openimp/issues/1021) | [T31] Pre-box: snapshot latency max 364 ms vs vendor 195 ms | 2026-11-29 |

Plus 15 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T31](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT31).

Generated 2026-12-22 from GitHub labels.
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

- None specific to this model.

## Not tested

- Light box on this model, per-device soak with release image.

**Date of the evidence:** 2026-11-07..12-08 (sampler)
