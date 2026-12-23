# Test report: T41 Cinnado D1 (T41NQ, sc5336)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T41NQ, sensor sc5336 2880x1620, Wi-Fi ATBM6132BU (USB), flash 16 MB NOR (GD25Q128CSIG), PTZ yes. Audio / IR-cut: not recorded here. 1 device tested.

## Firmware

- Profile `cinnado_d1_t41nq_sc5336_atbm6132bu` (`configs/cameras-exp`), kernel 4.4.94 (merged), Wi-Fi stack as modules because the built-in cfg80211/mac80211 overflow the kernel partition.

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only).

## Results

- Light box gate run 2026-12-07, 5000 K: better 5 / beyond 31 / equal 111 / worse 0, 3000 K: 5 / 31 / 110 / 0 ([5000 K report](https://lu-fi.github.io/openimp/lightbox/cinnado-d1-t41nq-sc5336-kajplats-gate-1203-2026-12-07-5000.html), [3000 K report](https://lu-fi.github.io/openimp/lightbox/cinnado-d1-t41nq-sc5336-kajplats-gate-1203-2026-12-07-3000.html)). Re-rated 2026-12-14: 5000 K passes, 3000 K has 20 invalid rows (no encoder noise-ceiling proof), gate revoked ([#1465](https://github.com/Lu-Fi/openimp/issues/1465); [5000 K re-rated](https://lu-fi.github.io/openimp/lightbox/cinnado-d1-t41nq-sc5336-kajplats-gate-1203-2026-12-07-5000-rerated-1214.html)). Box run 2026-12-08: equal 39, worse 0 ([report](https://lu-fi.github.io/openimp/lightbox/cinnado-d1-t41nq-sc5336-box-1208-2026-12-08-3000.html)). Gate counts are better / (of which beyond vendor) / equal / worse against the vendor stack in the same box. On 2026-12-14 the reports were re-rated under stricter rules ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)); the re-rated pages are linked where they differ.
- 72 h soak 2026-12-11..14: 0 unplanned reboots, 0 oops (`release.yaml`).

## Issues (generated)

<!-- issues:begin -->
**Open**

| Issue | Title | Severity | State |
|---|---|---|---|
| [#1817](https://github.com/Lu-Fi/openimp/issues/1817) | [T41] tests: msca/irsca 1214 oracle stops at strstr (t41_note) as soon as the T41 .o is built - 200/200 false mismatches, mergeq only sees SKIP | - | open |
| [#1815](https://github.com/Lu-Fi/openimp/issues/1815) | [T41] ae_limits / ae_scene / msca_init oracles red on the queued #1568 chain (rb1222m2-t41pm 41a7aae88) | medium | open |
| [#1812](https://github.com/Lu-Fi/openimp/issues/1812) | [T41/T31/T23] ISP IRQ requested with the line enabled before the subdev registers are mapped (cross-SoC of #1800) | medium | open |
| [#1793](https://github.com/Lu-Fi/openimp/issues/1793) | [T41] tx-isp platform driver has no dev_pm_ops: system suspend/resume never reaches tx_isp_suspend/resume (vendor driver.pm = tx_isp_pm_ops) | medium | fix pending merge |
| [#1777](https://github.com/Lu-Fi/openimp/issues/1777) | T41: tisp_simple_intp unsigned lerp and gain>16.0 refusal in dnr/ysp/dmsc interpolators (twin of #1767/#1770) | low | open |
| [#1758](https://github.com/Lu-Fi/openimp/issues/1758) | [T40/T41] x4 pointer slips at lifted sites: vb2 queue cancel on chan+176, reg_map_set, dn event regs (class #1752/#1753) | medium | open |
| [#1736](https://github.com/Lu-Fi/openimp/issues/1736) | [T41] ispcore_frame_channel_ir_qbuf locks channel +0x2a0 instead of +0xa8 (typed-pointer offset x4), unlocks +0xa8 | low | open |
| [#1732](https://github.com/Lu-Fi/openimp/issues/1732) | T41 isp-w02 'dir' write of 5 bytes does not clear the snapraw directory (stock isp_vic_cmd_set 0x40f4) | low | fix pending merge |
| [#1731](https://github.com/Lu-Fi/openimp/issues/1731) | [T41] isp_subdev_init_clks also releases the clock whose rate was refused (stock 0x132f8 keeps it): beyond vendor, not documented | low | open |
| [#1727](https://github.com/Lu-Fi/openimp/issues/1727) | [T41] ispcore_core_ops_init never writes the two bus words 0x13012028 = 0x8840400f / 0x1301206c = 0 (stock writes them on every ISP init) | medium | fix pending merge |
| [#1726](https://github.com/Lu-Fi/openimp/issues/1726) | [T41] frame_chan_event: error paths differ from stock (isp_err3 on an empty queue, lastaddr never stored, state errors counted once, NULL event -EINVAL) | low | fix pending merge |
| [#1725](https://github.com/Lu-Fi/openimp/issues/1725) | [T41] ispcore_video_s_stream: -EINVAL instead of -1, unsigned state compare, no ISP start/stop after a child error (stock 0x72cd8) | low | open |
| [#1719](https://github.com/Lu-Fi/openimp/issues/1719) | [T41] ispcore_core_ops_ioctl keeps the frame-done event result: error print and no child fan-out when the frame channel answers an error (stock drops it) | low | fix pending merge |
| [#1709](https://github.com/Lu-Fi/openimp/issues/1709) | [T41] tisp_ae_init sets up exposure limits and list with stale copies that differ from the stock module (channel 1 limits, short-exposure limits without WDR) | low | fix pending merge |
| [#1684](https://github.com/Lu-Fi/openimp/issues/1684) | [T41] tisp_ct_update returns the CCM bypass bit (512) instead of stock 0 on the early exit | medium | fix pending merge |
| [#1683](https://github.com/Lu-Fi/openimp/issues/1683) | [T41] ispcore_frame_channel1_debug_qbuf passes a 1-word record to the debug op (stock 3 words: Y, UV, channel+24) | medium | fix pending merge |
| [#1682](https://github.com/Lu-Fi/openimp/issues/1682) | [T41/T40/T30] lifted common exit returns 0 instead of the delay-slot v0 (-EINVAL) for NULL / ERR_PTR args (7 functions, like #1472) | medium | open |
| [#1680](https://github.com/Lu-Fi/openimp/issues/1680) | [T41/T23/T32] remaining VPU waits that never end: T41 Radix + channel wait on -ERESTARTSYS, T23 helix BSFULL timeout retry loop (#1612 follow-up) | - | open |
| [#1675](https://github.com/Lu-Fi/openimp/issues/1675) | [T41] tisp_day_or_night_event CSC-CR fixed branch writes 0xf23b0/0xf0040 instead of stock 0xf08ec/0xf0010 (pointer-scaled lift) | medium | fix pending merge |
| [#1671](https://github.com/Lu-Fi/openimp/issues/1671) | [T41] ispcore_resume_module / ispcore_suspend_module compare the state isp+296 unsigned, vendor signed (slti) | low | fix pending merge |
| [#1668](https://github.com/Lu-Fi/openimp/issues/1668) | [T41] isp_mbus_to_bayer accepts mbus 0x520c..0x5213 that the vendor ko rejects (own quartet table) | low | open |
| [#1660](https://github.com/Lu-Fi/openimp/issues/1660) | [T41] vin suspend/resume print a wrong __func__ string (lifted register base lost, #1139 residue) | low | fix pending merge |
| [#1568](https://github.com/Lu-Fi/openimp/issues/1568) | [T41] class b: 68 lifted vendor steps whose vendor caller is live in ours but no source calls them (PM resume hooks of 9 blocks, IRQ callbacks) | low | open |
| [#1467](https://github.com/Lu-Fi/openimp/issues/1467) | [T23/T40/T41] vendor-live functions that are dead in our driver (possible missing features): tisp_core_switch_bin, JZ_Isp_Awb, tisp_ae_sec_*, tisp_awb_main_sel_en, tisp_adr_sec_init, tisp_gsm_sec_long_process_api, tisp_data_info_get | low | open |
| [#1338](https://github.com/Lu-Fi/openimp/issues/1338) | [T41] Stream restart after a Helix IVDC timeout once stalled > 100 s in ISP stream-on (1 of 40) | low | open |
| [#1320](https://github.com/Lu-Fi/openimp/issues/1320) | [T41] Kernel helix vpu_release sleeps (clk_disable_unprepare) under spinlocks | low | open |
| [#1278](https://github.com/Lu-Fi/openimp/issues/1278) | [T41] Kernel Helix timeout path kills the SoC when a VPU1 (IVDC) JPEG job stalls (WDT, no oops) | high | open |
| [#1252](https://github.com/Lu-Fi/openimp/issues/1252) | [T41/T31] k7 V4L2 bridge: set_fps publishes a rounded integer fps (vendor keeps the requested fps); exposure fallback vts-1 below the old margin | low | open |
| [#1245](https://github.com/Lu-Fi/openimp/issues/1245) | [T40/T41] sc5336 (T40) and sc5336p drivers: same unchecked 0x3040 read at stream on as #1195 | medium | open |
| [#626](https://github.com/Lu-Fi/openimp/issues/626) | Kernel 7 T41: the non-ISP CGU dividers still have CE/busy swapped (SFC, MSC, DDR, MAC, ...) | medium | open |
| [#458](https://github.com/Lu-Fi/openimp/issues/458) | Test pattern mode 5: colour at maximum gain (T41) and daylight checks (T40/T41) | - | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#1483](https://github.com/Lu-Fi/openimp/issues/1483) | [T41] native AWB copies 2x 67.6 KB per frame and walks the whole 32 KB bank in an unconditional diag loop; native ADR uses byte-wise accessors | 2026-12-22 |
| [#1271](https://github.com/Lu-Fi/openimp/issues/1271) | [T41] AWB in dim light: grey dE00 6.3 (open) / 6.5 (vendor) at 3000 K 15 %, both too warm | 2026-12-22 |
| [#1267](https://github.com/Lu-Fi/openimp/issues/1267) | [T41] fw_ota.sh stages on a read-only SD mount (busybox test -w is true for root) -> OTA scp fails | 2026-12-22 |
| [#1407](https://github.com/Lu-Fi/openimp/issues/1407) | [T40/T41] lifted div/mflo and seh left as asm comments: quotient never computed (157 T40 sites, live tx_isp_vic_start / Tiziano_adr_fpga) | 2026-12-20 |
| [#1604](https://github.com/Lu-Fi/openimp/issues/1604) | [T41] V4L2 bridge: active sensor test-and-set without a lock (same pattern as T20 #1597) | 2026-12-20 |
| [#1566](https://github.com/Lu-Fi/openimp/issues/1566) | [T41] tisp_slake_all lost its jr.hb tail call to tisp_wdr_process_deinit (allow list says dead, caller ispcore_slake_module is live) | 2026-12-19 |
| [#1501](https://github.com/Lu-Fi/openimp/issues/1501) | [T41] vendor AE fix_point_div_32 divides by zero in darker scenes (guard note off=0x174e0, 8 per run on .34): caller unknown | 2026-12-19 |
| [#1487](https://github.com/Lu-Fi/openimp/issues/1487) | [T41] host test t41_ae_algo_host does not compile (LINUX_VERSION_CODE in the extracted AE algo block) and is not in make check | 2026-12-18 |
| [#1517](https://github.com/Lu-Fi/openimp/issues/1517) | [T41] ispcore_frame_channel_get_fmt: lift copies 116 bytes from NULL where the vendor returns 0 (3 of 4 paths) | 2026-12-18 |
| [#1503](https://github.com/Lu-Fi/openimp/issues/1503) | T41 defog init writes its three PM callbacks 56..68 bytes behind dfg_tpm_cb (corrupts isp_ch0_frm_done / t41_wdr_buf_info) | 2026-12-16 |
| [#1502](https://github.com/Lu-Fi/openimp/issues/1502) | [T41] vendor AE: deflicker period search reads entry 65535 with deflick_n 0; hist threshold copy 8 bytes too long (vendor-inherited) | 2026-12-16 |
| [#1480](https://github.com/Lu-Fi/openimp/issues/1480) | [T41] vendor AE + defog (default on) run machine-translated with guarded noinline accessors: 2.1-3.1x vendor instructions per frame | 2026-12-15 |
| [#1493](https://github.com/Lu-Fi/openimp/issues/1493) | [T41] defog per-frame path never runs on .34: ISP status bit 10 (defog statistics IRQ) never seen, defog_irqs=0, defog_frames=0 | 2026-12-15 |
| [#1490](https://github.com/Lu-Fi/openimp/issues/1490) | [T32/T33/T41] DQBUF retries on -ERESTARTSYS like the vendor: a killed consumer can wedge the ISP until reboot (same class as T23 #1485) | 2026-12-15 |
| [#1436](https://github.com/Lu-Fi/openimp/issues/1436) | [T41] tisp_ysp_sharpness_set passes gain 0 while info[2] > 16<<16 (before the first frame); the vendor passes info[2] directly | 2026-12-14 |
| [#1370](https://github.com/Lu-Fi/openimp/issues/1370) | [T41] vendor paths not reachable in the open driver: per-block PM resume, IR frame channel, HLDC init, raw dump, LDC release | 2026-12-14 |
| [#1380](https://github.com/Lu-Fi/openimp/issues/1380) | [T41] SetSharpness drives DMSC; the vendor tisp_set_sharpness scales the YSP block (oracle-proven t41_ysp_strength is unused) | 2026-12-14 |
| [#1433](https://github.com/Lu-Fi/openimp/issues/1433) | [T41] tisp_wdr_interrupt_static never queues event 13 (deghost-enable gate the vendor does not have) | 2026-12-14 |
| [#1432](https://github.com/Lu-Fi/openimp/issues/1432) | [T41] WDR event 13: tisp_tmo_timeratio_curve_adjust / tisp_tmo_ev_interp / tisp_wdr_params_hard_refresh not vendor-proven | 2026-12-14 |
| [#1427](https://github.com/Lu-Fi/openimp/issues/1427) | [T41] Tiziano_wdr_deghost_fpga lift uses the channel number as a pointer (NULL+0x14 read on WDR with deghost) | 2026-12-14 |

Plus 27 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T41](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT41).

Generated 2026-12-23 from GitHub labels.
<!-- issues:end -->

## OIMP Plus (generated)

<!-- plus:begin -->
| Feature | What it does | On this SoC | Default | Proof |
|---|---|---|---|---|
| oimp_ae_plus | faster, overshoot-free auto exposure | kernel: `ae_speed` | 1 | not yet measured in the box |
| oimp_awb_plus | gray-world / hold-last fallback, EV blend, saturation weighting, recover | kernel: `awb_sat_weight`, `awb_dim` | 0 (`awb_dim` 1) | box A/A run 2026-12-07: equal to the vendor; no Plus ON vs OFF box verdict ([report](https://lu-fi.github.io/openimp/lightbox/cinnado-d1-t41nq-sc5336-oimpplus-aa-1207-2026-12-07-3000.html)) |
| oimp_gamma_plus | brightness-dependent gamma strength (EV knots) | no | - | - |
| oimp_flicker_plus | mains-flicker detector, optional automatic anti-flicker | no | - | - |
| oimp_dn_plus | visible-light figure for the day/night decision (observer only) | kernel: `dn_vis` | 0 | not yet measured in the box |
| oimp_mix_plus | blends several illuminants in a mixed-light scene | kernel: `awb_mix` | 0 | box run 2026-12-07: equal to the vendor; no Plus ON vs OFF box verdict ([report](https://lu-fi.github.io/openimp/lightbox/cinnado-d1-t41nq-sc5336-mix-oimpplus-1207-2026-12-07-3000.html)) |

Availability is read from the open-tx-isp driver code (`git grep` on `next`), so a switch is listed only when this SoC's driver has it. Default 0 / off = vendor behaviour unless shown; every switch can be set back at runtime (sysfs). Features without a Plus ON vs OFF box phase are not listed as wins. Source: open-tx-isp `docs/BEYOND_VENDOR.md`, OpenIMP light-box reports.

Generated 2026-12-21 from the OIMP Plus feature table.
<!-- plus:end -->

## Adaptations made

- Profile ([`f964d3648`](https://github.com/Lu-Fi/thingino-firmware/commit/f964d3648)), IR-cut pins swapped, `invert_y`, limitless PTZ ([`2a3f20e16`](https://github.com/Lu-Fi/thingino-firmware/commit/2a3f20e16)), merged. Why: stock behaviour of the board.
- Wi-Fi chip power-cycled on 4.4 when the profile asks ([`b93e11c8a`](https://github.com/Lu-Fi/thingino-firmware/commit/b93e11c8a)), SD card polled ([`725a14dbf`](https://github.com/Lu-Fi/thingino-firmware/commit/725a14dbf)) and card detect on PB26 ([`6a777602e`](https://github.com/Lu-Fi/thingino-firmware/commit/6a777602e)), merged in the fork. Why: the USB Wi-Fi was not reset on warm reboot and did not come back; no card-detect pin at first.
- sc5336 revision poll ([`8a24cf7e6`](https://github.com/Lu-Fi/thingino-firmware/commit/8a24cf7e6), [#1195](https://github.com/Lu-Fi/openimp/issues/1195)). Why: sensor race at start.
- Strero profile on the open stack ([`c24ecbe7b`](https://github.com/Lu-Fi/thingino-firmware/commit/c24ecbe7b)), motor coil polarity ([`c5fe91d6e`](https://github.com/Lu-Fi/thingino-firmware/commit/c5fe91d6e)), *pending*.

## Not tested

- Kernel 7.4 box run.

**Date of the evidence:** 2026-12-07..2026-12-14
