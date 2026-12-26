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
| [#2503](https://github.com/Lu-Fi/openimp/issues/2503) | [T40/T41] Encoder Query: leftStreamBytes is not the vendor value | low | open |
| [#2502](https://github.com/Lu-Fi/openimp/issues/2502) | [T41] ISP masks of an ended process stay in the picture of the next one | medium | open |
| [#2500](https://github.com/Lu-Fi/openimp/issues/2500) | [T41] driver: the MSCA skips a buffer in the first frames after a channel start (2 buffers in one frame-done interrupt) | low | open |
| [#2499](https://github.com/Lu-Fi/openimp/issues/2499) | [T40/T41] StopRecvPic can drop an unread IDR: after the next StartRecvPic up to a whole GOP does not decode | medium | open |
| [#2497](https://github.com/Lu-Fi/openimp/issues/2497) | [T41] driver: the ISP core does not run after DisableSensor + EnableSensor (VIC counts frames, isp-m0 interrupts stand still) | medium | open |
| [#2495](https://github.com/Lu-Fi/openimp/issues/2495) | [T40/T41] GetStream returns one pack per access unit, the vendor one pack per stream section (SPS, PPS, SEI, slice) | low | open |
| [#2477](https://github.com/Lu-Fi/openimp/issues/2477) | [T40/T41] IMP_Free hands rmem back without write-back and invalidate (arena and pools) | low | open |
| [#2470](https://github.com/Lu-Fi/openimp/issues/2470) | [T41] first frame after a channel restart is an empty (green) buffer in 9 of 12 restarts | medium | fix pending merge |
| [#2469](https://github.com/Lu-Fi/openimp/issues/2469) | [T41] no picture after IMP_ISP_DisableSensor + EnableSensor (sensor does not answer on I2C), only DelSensor + AddSensor helps | medium | open |
| [#2462](https://github.com/Lu-Fi/openimp/issues/2462) | [T41] ISR pops one MSCA done entry per interrupt: after a stall main + sub stay at 15-25 of 30 fps (stock drains channel 1 until 0xf027c says empty) | medium | open |
| [#2459](https://github.com/Lu-Fi/openimp/issues/2459) | [T41] Main + sub stream ran at 16.5 to 19.9 instead of 20 fps on .34 at night | medium | open |
| [#2458](https://github.com/Lu-Fi/openimp/issues/2458) | [T40/T41] rmem allocator lock waits in 1 ms sleeps and is held across the cache flush ioctl | low | open |
| [#2451](https://github.com/Lu-Fi/openimp/issues/2451) | [T41 kernel] ingenic_ipu_v13: a region touching the right / bottom edge loses its last column / row (privacy mask), size 0 becomes 100x100 | medium | open |
| [#2428](https://github.com/Lu-Fi/openimp/issues/2428) | [T41] CBR with P pictures: remaining differences to the vendor rate controller found by the oracle (dynamic I/P delta, SC_PREVENTION, eRcOptions 0) | medium | open |
| [#2422](https://github.com/Lu-Fi/openimp/issues/2422) | [T41] uMaxSameSenceCnt > 1: vendor codes non-IDR I pictures every uGopLength, OpenIMP codes P | low | open |
| [#2420](https://github.com/Lu-Fi/openimp/issues/2420) | [T40/T41] raptor-hal calls IMP_Alloc(size) / IMP_PoolAlloc(pool, size): not the vendor ABI | low | open |
| [#2415](https://github.com/Lu-Fi/openimp/issues/2415) | [T41] build-t41.sh fails with the raptor-hal T41 1.2.0 headers: imp_isp.h:3785 unclosed comment under -Werror=comment | medium | open |
| [#2413](https://github.com/Lu-Fi/openimp/issues/2413) | [T31/T40/T41] Codec core low findings E1a-44..49, E1a-51: HEVC 8x8 scaling list order, AL_sWriteFwdCoeffs pointer truncation on 64-bit hosts, untested AVC/HEVC tables, dead SW H.264 stub, #2290 pool limits | low | open |
| [#2392](https://github.com/Lu-Fi/openimp/issues/2392) | [T32/T41/A1 7.x] soc_vpu.c channel/vpu waits still restart on a signal (goto find_*_try_point), same class as #1947 | medium | open |
| [#2390](https://github.com/Lu-Fi/openimp/issues/2390) | [T41] isp-w02 snapraw mode 2 refused: tisp_mdns_addr_alloc is an unrecovered stub | low | open |
| [#2333](https://github.com/Lu-Fi/openimp/issues/2333) | [OpenIMP] A review low group: 4 minor findings (A-21..A-24) | low | open |
| [#2306](https://github.com/Lu-Fi/openimp/issues/2306) | [T40/T41] OpenIMP T40/T41 has no capture thread: each consumer dequeues from the frame channel itself (F-12) | medium | open |
| [#2305](https://github.com/Lu-Fi/openimp/issues/2305) | [T40/T41] The one lock of the whole T40/T41 FrameSource/ISP front (211 lock_p1/unlock_p1 lines in src/t40) is (F-11) | medium | open |
| [#2290](https://github.com/Lu-Fi/openimp/issues/2290) | [T31/T40/T41] The kernel frees coherent buffers only when the last user of the pooled fd closes it (E1a-35) | medium | open |
| [#2285](https://github.com/Lu-Fi/openimp/issues/2285) | [T40/T41] The guard that fixed "stale IRQ consumes the pending entry and chains into dropping every following (E1a-14) | medium | open |
| [#2248](https://github.com/Lu-Fi/openimp/issues/2248) | [T31/T40/T41] AVPU CAVLC: non-aligned slice-header tail is not spliced into Enc2 (Baseline/CAVLC streams undecodable) | medium | open |
| [#2234](https://github.com/Lu-Fi/openimp/issues/2234) | [T40/T31/T41] AVPU IRQ waiter: failed join leaves a T40 channel without completions, a waiter that exits on a WAIT_IRQ error is never restarted (T4-04, E1a-17) | low | open |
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
| [#2475](https://github.com/Lu-Fi/openimp/issues/2475) | [T40/T41] ISP masks are cut to the crop size although the crop covers the scaler output | 2026-12-26 |
| [#2472](https://github.com/Lu-Fi/openimp/issues/2472) | [T32/T33/T40/T41] lock order inversion isp_mask_lock <-> ISP lock: IMP_ISP_Open against SetMask / SetMaskBlock can hang | 2026-12-26 |
| [#2465](https://github.com/Lu-Fi/openimp/issues/2465) | [T40] ISP privacy masks missing in the first 2 frames of a stream and in 1 frame after each flip change | 2026-12-26 |
| [#2481](https://github.com/Lu-Fi/openimp/issues/2481) | [T23/T40/T41] OSD: a picture as wide as a 1080 or 360 wide (rotated) frame is not drawn: x position wraps to 0xfffffff8 | 2026-12-26 |
| [#2479](https://github.com/Lu-Fi/openimp/issues/2479) | [tests] vendor-header tests that pass with SKIPPED: isp-mask-clip / wire, SnapRaw, T40 / T41 p3-controls, T41 isp-osd / rawvic / rawrow | 2026-12-26 |
| [#2454](https://github.com/Lu-Fi/openimp/issues/2454) | [T40/T41] Encoder SetPool returns 0 but the encoder buffers never come from the pool | 2026-12-26 |
| [#2436](https://github.com/Lu-Fi/openimp/issues/2436) | [T31/T40/T41] rate control: the bit budget of a long GOP wraps, a still scene that gets busy is coded at the minimum QP for a whole GOP | 2026-12-26 |
| [#2432](https://github.com/Lu-Fi/openimp/issues/2432) | [T31/T40/T41] VBR: the elapsed-time share of the rate controller wraps after minutes to hours, the bit rate then leaves the target | 2026-12-26 |
| [#2427](https://github.com/Lu-Fi/openimp/issues/2427) | [T41] CBR: a scene that cannot use its bit rate wraps the 32-bit rate history after minutes, the QP then stays at the maximum for minutes | 2026-12-26 |
| [#2417](https://github.com/Lu-Fi/openimp/issues/2417) | [T41] Rate controller GOP < 2 path: prove the QP sequence bit-exact against vendor libimp 1.2.6 (oracle) | 2026-12-26 |
| [#2418](https://github.com/Lu-Fi/openimp/issues/2418) | T41 AE base guard: in-chain 'accounted' hashes break when mergeq cherry-picks (check_t41_ae_base_1548) | 2026-12-26 |
| [#2384](https://github.com/Lu-Fi/openimp/issues/2384) | [T41/T31] E1b review low findings E1b-61..63: CreateChn touches IVDC before the 'already created' check, YuvEncode chroma offset for size 0 / height %16, rate_control_test hashes not reproducible | 2026-12-26 |
| [#2421](https://github.com/Lu-Fi/openimp/issues/2421) | [T41] IMP glue turns uGopLength 1 into gop=2: the GOP 1 rate-control path (#2371) is not reached | 2026-12-25 |
| [#2315](https://github.com/Lu-Fi/openimp/issues/2315) | [T40/T41] Set/Create copy only a "common prefix" of the caller object (T41 256, T40 1772 bytes) and zero the (K2-02) | 2026-12-25 |
| [#2324](https://github.com/Lu-Fi/openimp/issues/2324) | [T40/T41] if (first > 0 && first <= P2_RMEM_SIZE) (96 MB = 0x06000000) treats the first argument as a size (S-12) | 2026-12-25 |
| [#2371](https://github.com/Lu-Fi/openimp/issues/2371) | [T41] CBR with uGopLength 1 probably gives no stream: rate controller init rejects GOP < 2, every picture fails with EIO; vendor accepts GOP < 2 | 2026-12-25 |
| [#2325](https://github.com/Lu-Fi/openimp/issues/2325) | [T40/T41] Ours has 2 parameters and always flushes with direction 1 (write-back) (S-13) | 2026-12-25 |
| [#2193](https://github.com/Lu-Fi/openimp/issues/2193) | [T41] tisp_gsm_interrupt_hist pushes a one-word zero record instead of event 16: GSM process never runs, 44 bytes of stack read (vendor 0x66b40) | 2026-12-25 |
| [#2383](https://github.com/Lu-Fi/openimp/issues/2383) | [T40/T41 (T31 UNSURE)] uGopCtrlMode / uNumB / bEnableLT / uFreqLT are stored but never used; vendor rejects modes other than 2/4/16 and runs pyramidal / B / long-term GOPs; OpenIMP always IPPP and returns success | 2026-12-25 |
| [#2405](https://github.com/Lu-Fi/openimp/issues/2405) | [T41] Runtime SetChnBitRate on VBR / capped channels does not update uMaxBitRate (vendor does) | 2026-12-25 |

Plus 36 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T41](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT41).

Generated 2026-12-26 from GitHub labels.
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
