# Test report: T23 TP-Link Tapo C500 (T23N, sc2336p)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T23N, sensor sc2336p, Wi-Fi ATBM6012BX, flash 8 MB. 1 device tested. Audio / IR-cut / PTZ: not recorded here.

## Firmware

- Profile `tplink_tapo_c500_t23n_sc2336p_atbm6012bx`, kernel 3.10.14.

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only).

## Results

- Light box gate run 2026-11-30/12-01: 5000 K and 3000 K both better 6 (1 beyond vendor) / equal 134 / worse 0 ([5000 K report](https://lu-fi.github.io/openimp/lightbox/tapo-c500-t23-sc2336p-kajplats-gate-1130b-2026-11-30-5000.html), [3000 K report](https://lu-fi.github.io/openimp/lightbox/tapo-c500-t23-sc2336p-kajplats-gate-1130b-2026-11-30-3000.html)). Re-rated 2026-12-14: still pass, equal 138, worse 0. Gate counts are better / (of which beyond vendor) / equal / worse against the vendor stack in the same box. On 2026-12-14 the reports were re-rated under stricter rules ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)); the re-rated pages are linked where they differ. The gate is valid (`release.yaml` `lightbox_runs`).
- 72 h soak 2026-12-03..06 (72.3 h): 0 unplanned reboots, 0 oops.

## Issues (generated)

<!-- issues:begin -->
**Open**

| Issue | Title | Severity | State |
|---|---|---|---|
| [#1812](https://github.com/Lu-Fi/openimp/issues/1812) | [T41/T31/T23] ISP IRQ requested with the line enabled before the subdev registers are mapped (cross-SoC of #1800) | medium | open |
| [#1775](https://github.com/Lu-Fi/openimp/issues/1775) | [T23] lifted tisp_s_mdns_ratio: wrong source offset (tparams + 0x1830) and an endless loop (pointer-typed counter) | medium | open |
| [#1772](https://github.com/Lu-Fi/openimp/issues/1772) | [T23] lifted sensor REGISTER (VIN ioctl 0x2000000): list_add_tail with the new prev and a signed IS_ERR test | medium | open |
| [#1755](https://github.com/Lu-Fi/openimp/issues/1755) | T23: dead tisp_awb_get_ct_trend lift loops endlessly (stock copies 6 words) | low | open |
| [#1742](https://github.com/Lu-Fi/openimp/issues/1742) | [T23] lifted ispcore_video_s_stream / tx_isp_video_s_stream differ from stock: state never 4, no channel stream-off, ops table called as code, internal ops instead of video ops | low | open |
| [#1696](https://github.com/Lu-Fi/openimp/issues/1696) | T21/T23: sensor_get_normal_fps not vendor-equal (T21 wrong formula, T23 stub returns 0) | low | fix pending merge |
| [#1680](https://github.com/Lu-Fi/openimp/issues/1680) | [T41/T23/T32] remaining VPU waits that never end: T41 Radix + channel wait on -ERESTARTSYS, T23 helix BSFULL timeout retry loop (#1612 follow-up) | - | open |
| [#1678](https://github.com/Lu-Fi/openimp/issues/1678) | [T23] lifted RELEASE_SENSOR (subdev_sensor_ops_ioctl 0x2000001): endless list walk, mutex kept on error, wrong return and fall-through | medium | open |
| [#1612](https://github.com/Lu-Fi/openimp/issues/1612) | [T23/T32/3.10/5.15] VPU (Helix/Radix) waits restart on -ERESTARTSYS: a killed streamer with a hung job spins in the kernel (T41 fixed in #1278) | - | open |
| [#1508](https://github.com/Lu-Fi/openimp/issues/1508) | [T23] lifted ADR calls registers through LD_dispatch at 416 sites (same per-frame cost pattern as T21 #1482) | low | open |
| [#1491](https://github.com/Lu-Fi/openimp/issues/1491) | [T21/T23] ADR deep oracles: trap zeroes v1, every prep stops (oracle compared nothing) | low | open |
| [#1467](https://github.com/Lu-Fi/openimp/issues/1467) | [T23/T40/T41] vendor-live functions that are dead in our driver (possible missing features): tisp_core_switch_bin, JZ_Isp_Awb, tisp_ae_sec_*, tisp_awb_main_sel_en, tisp_adr_sec_init, tisp_gsm_sec_long_process_api, tisp_data_info_get | low | open |
| [#1358](https://github.com/Lu-Fi/openimp/issues/1358) | [T23/T32/T33] other AE / tuning attributes set before the AE attach may be lost (same gap class as anti-flicker #1357) | medium | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#1648](https://github.com/Lu-Fi/openimp/issues/1648) | [T23] t23_vsio_1424_oracle + t23_bl_1426_oracle: specs name callees missing in our core object (tx_isp_vic_start, tisp_s_autozoom_control); hidden because oracle_env has no T23_CORE_O | 2026-12-21 |
| [#1531](https://github.com/Lu-Fi/openimp/issues/1531) | T23: lifted tisp_ccm_sort_ct_list indexes ct_list[4*j] and loops to an address (possible memory writes on the day/night CCM refresh) | 2026-12-19 |
| [#1519](https://github.com/Lu-Fi/openimp/issues/1519) | [T23] mbus_to_bayer_write: broken jump-table lift (calls a word of a format string), no caller - remove | 2026-12-18 |
| [#1481](https://github.com/Lu-Fi/openimp/issues/1481) | [T23] lifted AE costs 1.62x vendor instructions per frame (lift_xlate on every global address) | 2026-12-15 |
| [#1478](https://github.com/Lu-Fi/openimp/issues/1478) | T23: apitest cases/picture areas get no frames (GetFrame no frame within 2000 ms) and wedge the ISP until reboot | 2026-12-15 |
| [#1441](https://github.com/Lu-Fi/openimp/issues/1441) | [T23] SetMaskBlock/GetMaskBlock: lifted pointer scale writes height/colour outside mscaler | 2026-12-14 |
| [#1426](https://github.com/Lu-Fi/openimp/issues/1426) | [T23] 3 more live functions lost branch-likely branches (autozoom_s_attr, ivdc_core_ops_init, tisp_s_draw_block_attr) | 2026-12-14 |
| [#1424](https://github.com/Lu-Fi/openimp/issues/1424) | [T23] live vic_sensor_ops_ioctl lost 3 branch-likely branches (beqzl/bnel left as asm comments) | 2026-12-14 |
| [#1420](https://github.com/Lu-Fi/openimp/issues/1420) | [T23] 51 lifted div/madd/mflo steps left as asm comments in tx_isp_t23_core.c (AE0 weight mean, AWB, ivdc pad event) | 2026-12-13 |
| [#1391](https://github.com/Lu-Fi/openimp/issues/1391) | [T23] ADR subsection: unchecked bin index reads outside the 512 bins for a negative section point (vendor-inherited) | 2026-12-13 |
| [#1389](https://github.com/Lu-Fi/openimp/issues/1389) | [T23] AE deflicker: _nodes_num 0 makes ae0_tune2 read _deflick_lut[-1] (vendor-inherited) | 2026-12-13 |
| [#1411](https://github.com/Lu-Fi/openimp/issues/1411) | T23 tx_isp_core_remove: t23_core_device misses the 0xd8..0xe7 gap (state read at 0xd8, vendor 0xe8) | 2026-12-13 |
| [#1377](https://github.com/Lu-Fi/openimp/issues/1377) | [T23] Tiziano_awb_fpga/JZ_Isp_Awb still store through &ivdc_threshold_line + stock .bss offsets (wrong-object writes per AWB run) | 2026-12-12 |
| [#1315](https://github.com/Lu-Fi/openimp/issues/1315) | [T23] lift suspects: param_array_get offset scaling, mdns_param_array_set stride, garbage isp_vic_frd_show format strings | 2026-12-09 |
| [#1253](https://github.com/Lu-Fi/openimp/issues/1253) | [T20/T21/T23/T30] Helix LOCKSTAT RUN time wraps when the RUN crosses a second (unsigned nsec division); kick_us torn 64-bit read | 2026-12-09 |
| [#1296](https://github.com/Lu-Fi/openimp/issues/1296) | [T23] #1129 printf guard misses '{' on the signature line: 2 short isp_printf sites in live isp_subdev_init_clks | 2026-12-09 |
| [#1287](https://github.com/Lu-Fi/openimp/issues/1287) | [T23] QC3 profile in Lu-Fi aperto lacks the device-checked fixes (sensor_mount_flip=3 #846, client_queue_kb) and has a cameras-exp duplicate | 2026-12-08 |
| [#1241](https://github.com/Lu-Fi/openimp/issues/1241) | [T23] IVDC start skip fails PollingStream (-1) instead of waiting for the next frame (cross-SoC of #1239) | 2026-12-06 |
| [#1213](https://github.com/Lu-Fi/openimp/issues/1213) | [T41/T23] linked lifted functions still load/store relative to $zero (lost base): WDR fusion, suspend_all, s_ctrl, hv_flip ... | 2026-12-06 |
| [#1136](https://github.com/Lu-Fi/openimp/issues/1136) | [T23] open AWB runtime has no CT-prior step (vendor JZ_Isp_Awb EV-blended _awb_ct_th_inter / _awb_ct_wgt_inter): check vendor-equality | 2026-12-03 |

Plus 14 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T23](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT23).

Generated 2026-12-23 from GitHub labels.
<!-- issues:end -->

## OIMP Plus (generated)

<!-- plus:begin -->
| Feature | What it does | On this SoC | Default | Proof |
|---|---|---|---|---|
| oimp_ae_plus | faster, overshoot-free auto exposure | kernel: `ae_speed` | 0 | not yet measured in the box |
| oimp_awb_plus | gray-world / hold-last fallback, EV blend, saturation weighting, recover | kernel: `awb_sat_weight`, `awb_gw_fallback`, `awb_ev_blend` | 0 | not yet measured in the box |
| oimp_gamma_plus | brightness-dependent gamma strength (EV knots) | kernel: `gamma_ev_knot`, `gamma_ev_str` | off (identity) | not yet measured in the box |
| oimp_flicker_plus | mains-flicker detector, optional automatic anti-flicker | kernel: `ae_flicker_detect`, `antiflicker_auto` | 0 | not yet measured in the box |
| oimp_dn_plus | visible-light figure for the day/night decision (observer only) | kernel: `dn_vis` | 0 | not yet measured in the box |
| oimp_mix_plus | blends several illuminants in a mixed-light scene | no | - | - |

Availability is read from the open-tx-isp driver code (`git grep` on `next`), so a switch is listed only when this SoC's driver has it. Default 0 / off = vendor behaviour unless shown; every switch can be set back at runtime (sysfs). Features without a Plus ON vs OFF box phase are not listed as wins. Source: open-tx-isp `docs/BEYOND_VENDOR.md`, OpenIMP light-box reports.

Generated 2026-12-21 from the OIMP Plus feature table.
<!-- plus:end -->

## Adaptations made

- sc2336p flip applied at sensor init ([`bbcaafd6b`](https://github.com/Lu-Fi/thingino-firmware/commit/bbcaafd6b)), merged. Why: shvflip on T23 sc2336p was not applied.
- Driver fixes found on this model: [#1061](https://github.com/Lu-Fi/openimp/issues/1061), [#1062](https://github.com/Lu-Fi/openimp/issues/1062) (open-tx-isp, merged).

## Not tested

- Kernel 7.x.

**Date of the evidence:** 2026-11-30..2026-12-06
