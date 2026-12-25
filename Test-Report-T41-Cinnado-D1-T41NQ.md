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
| [#2273](https://github.com/Lu-Fi/openimp/issues/2273) | [T40/T41] IMP_AI_PollingFrame ignores the timeout and returns 0 at once without a queued frame (A-18) | medium | open |
| [#2272](https://github.com/Lu-Fi/openimp/issues/2272) | [T40/T41] IMP_AO_EnableAgc/DisableAgc/EnableHpf/DisableHpf/SetHpfCoFrequency switch the AI (microphone) effects; playback never processed (A-16) | high | open |
| [#2248](https://github.com/Lu-Fi/openimp/issues/2248) | [T31/T40/T41] AVPU CAVLC: non-aligned slice-header tail is not spliced into Enc2 (Baseline/CAVLC streams undecodable) | medium | open |
| [#2243](https://github.com/Lu-Fi/openimp/issues/2243) | [T41/T32/T33] IMP_DMIC_Disable never sends DMIC_AI_DISABLE_STREAM: route keeps running, refcount grows (A-06) | medium | open |
| [#2234](https://github.com/Lu-Fi/openimp/issues/2234) | [T40/T31/T41] AVPU IRQ waiter: failed join leaves a T40 channel without completions, a waiter that exits on a WAIT_IRQ error is never restarted (T4-04, E1a-17) | low | open |
| [#2224](https://github.com/Lu-Fi/openimp/issues/2224) | [T40/T41] AEC small items: ring failure without AMIC_DISABLE_AEC, SetChnParam aecChn/depth checks, unlocked ref_on/aec_on | low | open |
| [#2223](https://github.com/Lu-Fi/openimp/issues/2223) | [T40/T41/T32/T33] AEC use-after-free: GetFrame runs aec_process while DisableAec frees the handle | medium | open |
| [#2212](https://github.com/Lu-Fi/openimp/issues/2212) | [T31/T40/T41] H.264 Baseline/Main requests: T31 Baseline command carries High/CABAC words (undecodable), T40/T41 code every channel as High, T31 Main promoted to High | high | open |
| [#2193](https://github.com/Lu-Fi/openimp/issues/2193) | [T41] tisp_gsm_interrupt_hist pushes a one-word zero record instead of event 16: GSM process never runs, 44 bytes of stack read (vendor 0x66b40) | high | open |
| [#2169](https://github.com/Lu-Fi/openimp/issues/2169) | [T41] proposal: memory: 238 dead functions (~60-80 KB text est.), debug tools always linked (rawinject / heapwatch / procwatch ~1100 lines), order-5 AWB DMA kmalloc at every tisp_init, TMO work buffers kept until rmmod | low | open |
| [#2168](https://github.com/Lu-Fi/openimp/issues/2168) | [T41] proposal: idle wakeups: procwatch timer every 50 ms for the whole uptime, event thread wakes every 20 ms (stock 200 ms), fs_work every 200 jiffies without frames | low | open |
| [#2167](https://github.com/Lu-Fi/openimp/issues/2167) | [T41] proposal: per-frame CPU: AWB copies a 68.7 KB state twice per frame (~137 KB memcpy), TMO writes 52 registers per frame by default, IQ fan-out runs each frame without CT/EV change | low | open |
| [#2166](https://github.com/Lu-Fi/openimp/issues/2166) | [T41] OUTSIDE-OPEN-STACK tracking (T41): vendor/SDK sensor drivers, avpu, generic clk drivers | low | open |
| [#2165](https://github.com/Lu-Fi/openimp/issues/2165) | [T41] kernel 4.4.94: MSC0/MSC1 clock mux table {sclka, mpll, ext} lacks vpll (vendor 1.2.6: sclka, mpll, vpll, ext): select 2 means VPLL in hardware | medium | open |
| [#2164](https://github.com/Lu-Fi/openimp/issues/2164) | [T41] kernel 4.4.94 open-stack parts (helix / soc_vpu / IPU / clk / diag): helix error IRQ without complete(), soc_vpu pointer checks and dead error tests, request_irq before disable, orphan gate_ivdc, IPU clamp | medium | open |
| [#2163](https://github.com/Lu-Fi/openimp/issues/2163) | [T41] undocumented deviations from the stock ko: late start, opener counting, guard-only refusals (weight table, antiflicker, reserve_reg), own /proc/jz/isp/isp-m0 report, TMO per-frame default | low | open |
| [#2162](https://github.com/Lu-Fi/openimp/issues/2162) | [T41] lift leftovers for the de-lift queue: dead functions with real lift defects (238 dead functions ~6.2k lines), asm anchors, cast calls, dead getters, dead wait helper | low | open |
| [#2161](https://github.com/Lu-Fi/openimp/issues/2161) | [T41] 3A / IQ / tuning lows (day/night either-or, module control order, statis AF part, locks, raw dtype, gsm stub IRQ, wdr_en busy wait, event wait 20 ms vs 20 jiffies, ...) | low | open |
| [#2160](https://github.com/Lu-Fi/openimp/issues/2160) | [T41] core / VIC / IVDC / debug-node lows (vendor-equal hangs and leaks in debug paths, unbounded parsers, rawinject, heap census) | low | open |
| [#2159](https://github.com/Lu-Fi/openimp/issues/2159) | [T41] custom-AE set ioctl after AE deinit dereferences the freed ae_info (vae_ta_custom_en not cleared, channel index u[1] unchecked), ae_ready flag vs kfree without lock | medium | open |
| [#2158](https://github.com/Lu-Fi/openimp/issues/2158) | [T41] tuning-bin loader: second load reuses the first payload buffer with a new size (dual sensor), bank minimum not checked on first load, tisp_init clears live scaler state before its own -EBUSY test | medium | open |
| [#2157](https://github.com/Lu-Fi/openimp/issues/2157) | [T41] DPC / DRC ratio scale from a cached base that is never invalidated: stale after day/night or bin switch (stock scales from the pristine bank of the current mode) | medium | open |
| [#2156](https://github.com/Lu-Fi/openimp/issues/2156) | [T41] gain / EV fan-out: BLC/GIB by-gain update never runs by default (fan-out mask 0x80000032), WDR gets no EV / gain events (6/8/10 dropped), fan-out reads the newest allocation instead of the delay line | medium | open |
| [#2155](https://github.com/Lu-Fi/openimp/issues/2155) | [T41] tests: the 24 native-IQ header oracles (AE leafs, AWB, ADR, LCE, LSC, CCM, BCSH, gamma, ...) are not in make check and need a stock object nobody can find; mixed vendor builds; self-oracles | medium | open |
| [#2154](https://github.com/Lu-Fi/openimp/issues/2154) | [T41] tisp_bcsh_BCS_adjust is an endless loop (for(;;)) although stock is 1.4 KB of code: tisp_ct_update -> tisp_bcsh_ct_update -> aitp_to_hard hangs the event thread (latent) | medium | open |
| [#2153](https://github.com/Lu-Fi/openimp/issues/2153) | [T41] SetISPCSCAttr does not refresh CLM (stock tisp_set_csc_attr: csc_api_set, ccm / bcsh / clm refresh_by_csc); SetCCMAttr bypass branches differ | medium | open |
| [#2152](https://github.com/Lu-Fi/openimp/issues/2152) | [T41] AE getters synthesise answers: GetAeScence luma words always 0, GetAeExprInfo DGain fixed 1024 instead of the ported api_ae_get_exprinfo_attr, exp list from the bank instead of ae_cache | medium | open |
| [#2151](https://github.com/Lu-Fi/openimp/issues/2151) | [T41] optional V4L2 build (CONFIG_TX_ISP_T41_V4L2): gain code 0 / integration 0 never written, bridge lookup without refcount, wrong vb2 state on start failure, 4.4 vs 7.x API mix | medium | open |
| [#2150](https://github.com/Lu-Fi/openimp/issues/2150) | [T41] SetSensorFPS (s_ctrl 0x8000070) misses the stock tisp_set_fps part: sensor hook, tisp_par_info fps words and deflicker recompute | medium | open |
| [#2149](https://github.com/Lu-Fi/openimp/issues/2149) | [T41] tuning ioctl has no tuning-state gate (stock refuses every control unless state == 3) and ignores tx_isp_core_ioctl_mask | medium | open |
| [#2148](https://github.com/Lu-Fi/openimp/issues/2148) | [T41] sensor slot bookkeeping: active[3] overlaps the VIN mutex word, sensor index limits 2 vs 3 differ between allocator hooks, VIN, VIC, CSI and core; GetSensorInput does not ask the VIN | medium | open |
| [#2147](https://github.com/Lu-Fi/openimp/issues/2147) | [T41] frame channel done list: appended under chan+0x2e0 in frame_chan_event, unlinked under chan+0x230 in DQBUF (two locks for one list); queue lows | medium | open |
| [#2146](https://github.com/Lu-Fi/openimp/issues/2146) | [T41] probe / remove lifecycle: platform unregister walk bound by a count stored only after the register loop, work items and ispcore_sd outlive the core, remove skips tisp_deinit | medium | open |
| [#2145](https://github.com/Lu-Fi/openimp/issues/2145) | [T41] sensor_get_normal_fps adds the core pointer and never divides (stock returns the Q8 of num/den) | medium | open |
| [#2144](https://github.com/Lu-Fi/openimp/issues/2144) | [T41] VIN core ops ioctl slot points at the VIC handler: stock uses the second static vic_core_ops_ioctl of the VIN unit | medium | open |
| [#2143](https://github.com/Lu-Fi/openimp/issues/2143) | [T41] frame channel REQBUFS keeps the pre-free buffer count as index base: a second REQBUFS(n) without REQBUFS(0) writes past buffers[64] into the channel struct | high | open |
| [#2086](https://github.com/Lu-Fi/openimp/issues/2086) | [tools] tx_isp_trace.ko: kthread_stop on a self-exited thread after 4 s (t31_front_only), raw function/data addresses kept without a module reference | low | open |
| [#1896](https://github.com/Lu-Fi/openimp/issues/1896) | [T41] PM: tx_isp_suspend returns on the first failed subdev suspend without rollback (stock-equal, undocumented) | medium | open |
| [#1894](https://github.com/Lu-Fi/openimp/issues/1894) | [T41] PM: ispcore_resume_module enables the ISP clocks on every resume, suspend never disables them (stock-equal) | medium | open |
| [#1865](https://github.com/Lu-Fi/openimp/issues/1865) | [T41] dead-lift removal drops chx_shd_flags and the stock stores of tisp_msca_init; pinned compare is blind to vanished write-only statics | low | open |
| [#1860](https://github.com/Lu-Fi/openimp/issues/1860) | [T41] t41ae_fix_div_32_at: zero divisor still gives 0.5, stock divu on XBurst2 gives an all-ones fraction; #1501 fix d036e3e43 is not reached (proof-gap review) | - | open |
| [#1758](https://github.com/Lu-Fi/openimp/issues/1758) | [T40/T41] x4 pointer slips at lifted sites: vb2 queue cancel on chan+176, reg_map_set, dn event regs (class #1752/#1753) | medium | open |
| [#1736](https://github.com/Lu-Fi/openimp/issues/1736) | [T41] ispcore_frame_channel_ir_qbuf locks channel +0x2a0 instead of +0xa8 (typed-pointer offset x4), unlocks +0xa8 | low | open |
| [#1682](https://github.com/Lu-Fi/openimp/issues/1682) | [T41/T40/T30] lifted common exit returns 0 instead of the delay-slot v0 (-EINVAL) for NULL / ERR_PTR args (7 functions, like #1472) | medium | open |
| [#1680](https://github.com/Lu-Fi/openimp/issues/1680) | [T41/T23/T32] remaining VPU waits that never end: T41 Radix + channel wait on -ERESTARTSYS, T23 helix BSFULL timeout retry loop (#1612 follow-up) | - | open |
| [#1668](https://github.com/Lu-Fi/openimp/issues/1668) | [T41] isp_mbus_to_bayer accepts mbus 0x520c..0x5213 that the vendor ko rejects (own quartet table) | low | open |
| [#1467](https://github.com/Lu-Fi/openimp/issues/1467) | [T23/T40/T41] vendor-live functions that are dead in our driver (possible missing features): tisp_core_switch_bin, JZ_Isp_Awb, tisp_ae_sec_*, tisp_awb_main_sel_en, tisp_adr_sec_init, tisp_gsm_sec_long_process_api, tisp_data_info_get | low | open |
| [#1338](https://github.com/Lu-Fi/openimp/issues/1338) | [T41] Stream restart after a Helix IVDC timeout once stalled > 100 s in ISP stream-on (1 of 40) | low | open |
| [#1320](https://github.com/Lu-Fi/openimp/issues/1320) | [T41] Kernel helix vpu_release sleeps (clk_disable_unprepare) under spinlocks | low | open |
| [#1278](https://github.com/Lu-Fi/openimp/issues/1278) | [T41] Kernel Helix timeout path kills the SoC when a VPU1 (IVDC) JPEG job stalls (WDT, no oops) | high | open |
| [#1252](https://github.com/Lu-Fi/openimp/issues/1252) | [T41/T31] k7 V4L2 bridge: set_fps publishes a rounded integer fps (vendor keeps the requested fps); exposure fallback vts-1 below the old margin | low | open |
| [#1245](https://github.com/Lu-Fi/openimp/issues/1245) | [T40/T41] sc5336 (T40) and sc5336p drivers: same unchecked 0x3040 read at stream on as #1195 | medium | open |
| [#458](https://github.com/Lu-Fi/openimp/issues/458) | Test pattern mode 5: colour at maximum gain (T41) and daylight checks (T40/T41) | - | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#2251](https://github.com/Lu-Fi/openimp/issues/2251) | [T41] IMP_Encoder_* entry points return -1 where vendor 1.2.6 returns 0x8004xxxx codes; SetDefaultParam codes; wrong parity claim in BEYOND_VENDOR (E1b-28/30/31) | 2026-12-25 |
| [#2232](https://github.com/Lu-Fi/openimp/issues/2232) | [T23/T32/T40/T41] OSD: one failed /dev/ipu open or 10 IPU errors switch covers and pictures off until restart; /dev/ipu never closed (O-10) | 2026-12-25 |
| [#1900](https://github.com/Lu-Fi/openimp/issues/1900) | [T41] tests: IRQ_NOAUTOEN guard is an exact-line pin; tx_isp PM dev-16 without BUILD_BUG_ON | 2026-12-24 |
| [#1895](https://github.com/Lu-Fi/openimp/issues/1895) | [T41] PM: ispcore_suspend_module waits for the 0x204 frame-stop ack without a bound (stock-equal, live since #1793) | 2026-12-24 |
| [#626](https://github.com/Lu-Fi/openimp/issues/626) | Kernel 7 T41: the non-ISP CGU dividers still have CE/busy swapped (SFC, MSC, DDR, MAC, ...) | 2026-12-24 |
| [#1731](https://github.com/Lu-Fi/openimp/issues/1731) | [T41] isp_subdev_init_clks also releases the clock whose rate was refused (stock 0x132f8 keeps it): beyond vendor, not documented | 2026-12-24 |
| [#1777](https://github.com/Lu-Fi/openimp/issues/1777) | T41: tisp_simple_intp unsigned lerp and gain>16.0 refusal in dnr/ysp/dmsc interpolators (twin of #1767/#1770) | 2026-12-24 |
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

Plus 24 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T41](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT41).

Generated 2026-12-25 from GitHub labels.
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
