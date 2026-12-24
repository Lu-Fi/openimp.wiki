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
| [#1900](https://github.com/Lu-Fi/openimp/issues/1900) | [T41] tests: IRQ_NOAUTOEN guard is an exact-line pin; tx_isp PM dev-16 without BUILD_BUG_ON | low | open |
| [#1896](https://github.com/Lu-Fi/openimp/issues/1896) | [T41] PM: tx_isp_suspend returns on the first failed subdev suspend without rollback (stock-equal, undocumented) | medium | open |
| [#1895](https://github.com/Lu-Fi/openimp/issues/1895) | [T41] PM: ispcore_suspend_module waits for the 0x204 frame-stop ack without a bound (stock-equal, live since #1793) | medium | open |
| [#1894](https://github.com/Lu-Fi/openimp/issues/1894) | [T41] PM: ispcore_resume_module enables the ISP clocks on every resume, suspend never disables them (stock-equal) | medium | open |
| [#1865](https://github.com/Lu-Fi/openimp/issues/1865) | [T41] dead-lift removal drops chx_shd_flags and the stock stores of tisp_msca_init; pinned compare is blind to vanished write-only statics | low | open |
| [#1860](https://github.com/Lu-Fi/openimp/issues/1860) | [T41] t41ae_fix_div_32_at: zero divisor still gives 0.5, stock divu on XBurst2 gives an all-ones fraction; #1501 fix d036e3e43 is not reached (proof-gap review) | - | open |
| [#1777](https://github.com/Lu-Fi/openimp/issues/1777) | T41: tisp_simple_intp unsigned lerp and gain>16.0 refusal in dnr/ysp/dmsc interpolators (twin of #1767/#1770) | low | open |
| [#1758](https://github.com/Lu-Fi/openimp/issues/1758) | [T40/T41] x4 pointer slips at lifted sites: vb2 queue cancel on chan+176, reg_map_set, dn event regs (class #1752/#1753) | medium | open |
| [#1736](https://github.com/Lu-Fi/openimp/issues/1736) | [T41] ispcore_frame_channel_ir_qbuf locks channel +0x2a0 instead of +0xa8 (typed-pointer offset x4), unlocks +0xa8 | low | open |
| [#1731](https://github.com/Lu-Fi/openimp/issues/1731) | [T41] isp_subdev_init_clks also releases the clock whose rate was refused (stock 0x132f8 keeps it): beyond vendor, not documented | low | open |
| [#1682](https://github.com/Lu-Fi/openimp/issues/1682) | [T41/T40/T30] lifted common exit returns 0 instead of the delay-slot v0 (-EINVAL) for NULL / ERR_PTR args (7 functions, like #1472) | medium | open |
| [#1680](https://github.com/Lu-Fi/openimp/issues/1680) | [T41/T23/T32] remaining VPU waits that never end: T41 Radix + channel wait on -ERESTARTSYS, T23 helix BSFULL timeout retry loop (#1612 follow-up) | - | open |
| [#1668](https://github.com/Lu-Fi/openimp/issues/1668) | [T41] isp_mbus_to_bayer accepts mbus 0x520c..0x5213 that the vendor ko rejects (own quartet table) | low | open |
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
| [#1841](https://github.com/Lu-Fi/openimp/issues/1841) | [T41] oracle nightly skips the whole tx_isp_t41_recovered unit: keep-table retry does not match gcc's UTF-8 quotes (VAE_ST) | 2026-12-24 |
| [#1861](https://github.com/Lu-Fi/openimp/issues/1861) | [T41][tests] oracle_t41_ae_c.py --chain / oracle_t41_vae_direct_1480.py --base FAIL on clean next: data_diff compares untouched objects of the 12-15 BASE_O (proof-gap review) | 2026-12-24 |
| [#1844](https://github.com/Lu-Fi/openimp/issues/1844) | [T41] binary oracle cannot book the shared math: specgen mutate finds no GNU-style definition (NODEF), forwarding entry points have no mutation site | 2026-12-24 |
| [#1815](https://github.com/Lu-Fi/openimp/issues/1815) | [T41] ae_limits / ae_scene / msca_init oracles red on the queued #1568 chain (rb1222m2-t41pm 41a7aae88) | 2026-12-23 |
| [#1793](https://github.com/Lu-Fi/openimp/issues/1793) | [T41] tx-isp platform driver has no dev_pm_ops: system suspend/resume never reaches tx_isp_suspend/resume (vendor driver.pm = tx_isp_pm_ops) | 2026-12-23 |
| [#1568](https://github.com/Lu-Fi/openimp/issues/1568) | [T41] class b: 68 lifted vendor steps whose vendor caller is live in ours but no source calls them (PM resume hooks of 9 blocks, IRQ callbacks) | 2026-12-23 |
| [#1812](https://github.com/Lu-Fi/openimp/issues/1812) | [T41/T31/T23] ISP IRQ requested with the line enabled before the subdev registers are mapped (cross-SoC of #1800) | 2026-12-23 |
| [#1726](https://github.com/Lu-Fi/openimp/issues/1726) | [T41] frame_chan_event: error paths differ from stock (isp_err3 on an empty queue, lastaddr never stored, state errors counted once, NULL event -EINVAL) | 2026-12-23 |
| [#1727](https://github.com/Lu-Fi/openimp/issues/1727) | [T41] ispcore_core_ops_init never writes the two bus words 0x13012028 = 0x8840400f / 0x1301206c = 0 (stock writes them on every ISP init) | 2026-12-23 |
| [#1660](https://github.com/Lu-Fi/openimp/issues/1660) | [T41] vin suspend/resume print a wrong __func__ string (lifted register base lost, #1139 residue) | 2026-12-23 |
| [#1684](https://github.com/Lu-Fi/openimp/issues/1684) | [T41] tisp_ct_update returns the CCM bypass bit (512) instead of stock 0 on the early exit | 2026-12-23 |
| [#1683](https://github.com/Lu-Fi/openimp/issues/1683) | [T41] ispcore_frame_channel1_debug_qbuf passes a 1-word record to the debug op (stock 3 words: Y, UV, channel+24) | 2026-12-23 |
| [#1675](https://github.com/Lu-Fi/openimp/issues/1675) | [T41] tisp_day_or_night_event CSC-CR fixed branch writes 0xf23b0/0xf0040 instead of stock 0xf08ec/0xf0010 (pointer-scaled lift) | 2026-12-23 |
| [#1671](https://github.com/Lu-Fi/openimp/issues/1671) | [T41] ispcore_resume_module / ispcore_suspend_module compare the state isp+296 unsigned, vendor signed (slti) | 2026-12-23 |
| [#1719](https://github.com/Lu-Fi/openimp/issues/1719) | [T41] ispcore_core_ops_ioctl keeps the frame-done event result: error print and no child fan-out when the frame channel answers an error (stock drops it) | 2026-12-23 |
| [#1709](https://github.com/Lu-Fi/openimp/issues/1709) | [T41] tisp_ae_init sets up exposure limits and list with stale copies that differ from the stock module (channel 1 limits, short-exposure limits without WDR) | 2026-12-23 |
| [#1732](https://github.com/Lu-Fi/openimp/issues/1732) | T41 isp-w02 'dir' write of 5 bytes does not clear the snapraw directory (stock isp_vic_cmd_set 0x40f4) | 2026-12-23 |
| [#1817](https://github.com/Lu-Fi/openimp/issues/1817) | [T41] tests: msca/irsca 1214 oracle stops at strstr (t41_note) as soon as the T41 .o is built - 200/200 false mismatches, mergeq only sees SKIP | 2026-12-23 |
| [#1725](https://github.com/Lu-Fi/openimp/issues/1725) | [T41] ispcore_video_s_stream: -EINVAL instead of -1, unsigned state compare, no ISP start/stop after a child error (stock 0x72cd8) | 2026-12-23 |
| [#1483](https://github.com/Lu-Fi/openimp/issues/1483) | [T41] native AWB copies 2x 67.6 KB per frame and walks the whole 32 KB bank in an unconditional diag loop; native ADR uses byte-wise accessors | 2026-12-22 |

Plus 23 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T41](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT41).

Generated 2026-12-24 from GitHub labels.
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
