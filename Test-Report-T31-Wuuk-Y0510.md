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
| [#2494](https://github.com/Lu-Fi/openimp/issues/2494) | [T31] driver refuses tuning controls 0x8000165 .. 0x8000168: IMP_ISP_Tuning_SetFWFreeze answers -1, vendor 0 | low | open |
| [#2492](https://github.com/Lu-Fi/openimp/issues/2492) | [T31] IMP_ISP_WDR_ENABLE mode and the WDR buffer pointer share one word: DelSensor can crash, WDR is off after the first DelSensor | medium | open |
| [#2491](https://github.com/Lu-Fi/openimp/issues/2491) | [T31] ISP privacy masks are gone with the mirror on a channel without scaler (main stream in sensor size) | critical | open |
| [#2490](https://github.com/Lu-Fi/openimp/issues/2490) | [T31] driver: channel crop and fcrop are cut against the output size instead of the sensor picture: fcrop ignored or line salad, crop without scaler ignored | high | open |
| [#2488](https://github.com/Lu-Fi/openimp/issues/2488) | [T31] ISP privacy masks at the wrong place with crop + scaler; not visible or broken picture with fcrop | high | open |
| [#2413](https://github.com/Lu-Fi/openimp/issues/2413) | [T31/T40/T41] Codec core low findings E1a-44..49, E1a-51: HEVC 8x8 scaling list order, AL_sWriteFwdCoeffs pointer truncation on 64-bit hosts, untested AVC/HEVC tables, dead SW H.264 stub, #2290 pool limits | low | open |
| [#2368](https://github.com/Lu-Fi/openimp/issues/2368) | [T31] oracle module drift: full check uses b5ba5fa8, merge oracle 86b9235f; t32 recipe N/MUT_N not passed to the merge oracle | medium | open |
| [#2290](https://github.com/Lu-Fi/openimp/issues/2290) | [T31/T40/T41] The kernel frees coherent buffers only when the last user of the pooled fd closes it (E1a-35) | medium | open |
| [#2262](https://github.com/Lu-Fi/openimp/issues/2262) | [T31] tests: dmic_switch_test AEC-frame window flaky under host load | low | open |
| [#2255](https://github.com/Lu-Fi/openimp/issues/2255) | [T31] tests: dmic_switch_test aec_frames > before is flaky under host load | low | open |
| [#2248](https://github.com/Lu-Fi/openimp/issues/2248) | [T31/T40/T41] AVPU CAVLC: non-aligned slice-header tail is not spliced into Enc2 (Baseline/CAVLC streams undecodable) | medium | open |
| [#2245](https://github.com/Lu-Fi/openimp/issues/2245) | [T30/T31] DMIC disable paths can wait forever on a stalled oss2 DMIC read (A-08) | low | open |
| [#2234](https://github.com/Lu-Fi/openimp/issues/2234) | [T40/T31/T41] AVPU IRQ waiter: failed join leaves a T40 channel without completions, a waiter that exits on a WAIT_IRQ error is never restarted (T4-04, E1a-17) | low | open |
| [#2203](https://github.com/Lu-Fi/openimp/issues/2203) | [T31] Tiziano_adr_fpga block weights in the overflow domain (sigma 0..3): logical instead of arithmetic >> 16, invented fallback when no weight bracket matches | low | open |
| [#2194](https://github.com/Lu-Fi/openimp/issues/2194) | [T31] Tiziano_adr_fpga mode 3: the three blends divide unsigned, the vendor signed (weights above 256 give another ADR curve) | medium | open |
| [#2191](https://github.com/Lu-Fi/openimp/issues/2191) | [T31] tx_isp_vin_slake_subdev: last slake does not deselect the active sensor nor release the sensor list (vendor 0x3fb0..0x3fec) | medium | open |
| [#2087](https://github.com/Lu-Fi/openimp/issues/2087) | [common] Plus feature state (flicker 12.9 KiB, AWB t1x / gwfb, dn_vis apical) is static BSS while off: allocate on first enable | low | open |
| [#2086](https://github.com/Lu-Fi/openimp/issues/2086) | [tools] tx_isp_trace.ko: kthread_stop on a self-exited thread after 4 s (t31_front_only), raw function/data addresses kept without a module reference | low | open |
| [#2084](https://github.com/Lu-Fi/openimp/issues/2084) | [T31 k7] t31_ipu.c lows: unbind with an open /dev/ipu fd reaches freed state, OSD route clip edge cases unchecked | low | open |
| [#2049](https://github.com/Lu-Fi/openimp/issues/2049) | [T31] proposal: design: read the real control words instead of shadow statics, one {id, pointer, size, refresh} table per block for get and set, debug module parameters only in debug builds, common exposure slot table | low | open |
| [#2048](https://github.com/Lu-Fi/openimp/issues/2048) | [T31] proposal: power: event thread wakes 5 times per second with no stream; AVPU gate + AHB1 + cgu_vpu on from insmod (3.10 SDK avpu) | low | open |
| [#2047](https://github.com/Lu-Fi/openimp/issues/2047) | [T31] proposal: memory: netlink tuning buffers (2 x 64 KB, order 5) only when a tool connects, one register mapping per block, tuning ioctl copies only the reported size | low | open |
| [#2046](https://github.com/Lu-Fi/openimp/issues/2046) | [T31] proposal: measure and cut the IRQ-off time of the tuning event dispatch (AE0, AWB, ADR, defog soft process, gamma LUT rewrite, AF, MXU2 selftest run with local IRQs off) | low | open |
| [#2045](https://github.com/Lu-Fi/openimp/issues/2045) | [T31] proposal: check initial values of all static tables against the vendor image in `make check` (wkB6/rom.py found B6-02 and the shifted ADR blob mechanically) | low | open |
| [#2044](https://github.com/Lu-Fi/openimp/issues/2044) | [T31] test gaps found by the review: ae0_tune2 has no vendor oracle, adrfpga oracle draws tiny inputs, no proof for GIB / GB / DMSC writers / WDR runtime glue / AF packer, 460 area-A functions without a named proof | low | open |
| [#2043](https://github.com/Lu-Fi/openimp/issues/2043) | [T31] kernel / sensor lows on T31: clk_set_parent on a stopped CGU clock, i2s divider search, sensor GPIO ownership (33 drivers), ERR_PTR clock in sensor probe error, VPLL reprogramming, jzmmc proc dir, dtsi vendor prefix | low | open |
| [#2042](https://github.com/Lu-Fi/openimp/issues/2042) | [T31] kernel avpu lows (vendor-inherited): clock counts after a busy bind and after rmmod, GFP_ATOMIC event per IRQ bit, wait_irq with two waiters, unchecked flush-cache ioctl on 3.10, probe / remove error paths | low | open |
| [#2041](https://github.com/Lu-Fi/openimp/issues/2041) | [T31] lift leftovers for the de-lift queue: dead second copies, write-only statics, stale comments ("OEM EXACT" on code that is not), dead file tx_isp_tuning_mdns_refresh.inc, unregistered sysfs group | low | open |
| [#2040](https://github.com/Lu-Fi/openimp/issues/2040) | [T31] undocumented deviations from the stock ko (review round): BEYOND_VENDOR rows missing for about 40 points (ISR mask default, DQBUF non-blocking, rmem guard, WDR runtime on a work queue, AWB plausibility filter, debug module parameters ...) | low | open |
| [#2039](https://github.com/Lu-Fi/openimp/issues/2039) | [T31] tuning-tool parameter set paths differ from the vendor: read-only AWB ids copied, mdns / sharpen refresh key, tisp_af_set_par_cfg stub, flicker id 0xb without table rebuild | low | open |
| [#2038](https://github.com/Lu-Fi/openimp/issues/2038) | [T31] IQ lows: LSC CT points as four separate statics, defog / ADR generic-resolution scales, BCSH init resets user controls, unmasked vs masked register fields, WDR AE block grid roles | low | open |
| [#2037](https://github.com/Lu-Fi/openimp/issues/2037) | [T31] AE / AWB lows: 64-bit histogram-tail product, AE1 statistics skipped in linear mode, AWB luminance threshold without the ISP digital gain, MXU2 selftest with IRQs off, freeze semantics, IT token | low | open |
| [#2036](https://github.com/Lu-Fi/openimp/issues/2036) | [T31] core / VIC lows: ISR error print from the wrong base and missing counters, channel stop costs a jiffy per poll ("3 s" timeout is 30-60 s), msca_ch_en races, GFP literal 0xd0 on kernel 7, proc debug interface | low | open |
| [#2035](https://github.com/Lu-Fi/openimp/issues/2035) | [T31] lifecycle lows: IRQ gate flag vs depth not atomic and disable_irq under a spinlock, missing iounmaps, misc device registered before the graph, k7 proc root removal, tuning node error paths | low | open |
| [#2034](https://github.com/Lu-Fi/openimp/issues/2034) | [T31] ioctl / netlink ABI and errno deviations from the stock ko (frame channel REQBUFS / QUERYBUF / STREAM_ON result, GetDefogStrength by value, no-op id ranges) | low | open |
| [#2033](https://github.com/Lu-Fi/openimp/issues/2033) | [T31] 32 of 33 shipped T31 sensor drivers: set_fps computes sclk * den in 32 bit (overflow for fractional rates such as 30000/1001); open-tx-isp only rejects den == 0 | medium | open |
| [#2032](https://github.com/Lu-Fi/openimp/issues/2032) | [T31] Kbuild guards use `always +=`, which kernel 7.x kbuild ignores: exports check and libgcc guard never run in 7.x builds (T31 and T40) | medium | open |
| [#2031](https://github.com/Lu-Fi/openimp/issues/2031) | [T31] avpu (3.10 and 7.x): buffers from GET_DMA_MMAP are never freed on release (avpu_free_dma has no caller); reachability from OpenIMP UNSURE | medium | open |
| [#2030](https://github.com/Lu-Fi/openimp/issues/2030) | [T31] gib_ir_mode starts {0, 0} instead of the vendor {1, 0}: the DEIR IR update never runs (RGB-IR sensors) | medium | open |
| [#2029](https://github.com/Lu-Fi/openimp/issues/2029) | [T31] GB black-level lists: bank loader stores R..IR in the reverse order of the interpolation / register table (R <-> IR and Gr <-> B exchanged, WDR mode) | medium | open |
| [#2028](https://github.com/Lu-Fi/openimp/issues/2028) | [T31] AWB cluster mode: histogram and seed state cleared at the start of every frame (vendor never clears them); no-pixel frame runs on instead of the fail outputs | medium | open |
| [#2027](https://github.com/Lu-Fi/openimp/issues/2027) | [T31] MDNS register 0x7814 bits [3:0] carry mdns_ass_enable_array instead of the gain-interpolated mdns_y_con_thres (computed, never used) | medium | open |
| [#2026](https://github.com/Lu-Fi/openimp/issues/2026) | [T31] tisp_dmsc_param_array_set stores into a shadow store only: 44 of 74 DMSC ids have no effect, no register refresh (tuning tool / netlink / ioctl writes) | medium | open |
| [#2025](https://github.com/Lu-Fi/openimp/issues/2025) | [T31] three DMSC registers are packed from the wrong / swapped parameter words: 0x49a0 / 0x49a4 (d_ud_ns_opt), 0x4944 (deir_oe_en), 0x4874 (sp_alias_par) | medium | open |
| [#2024](https://github.com/Lu-Fi/openimp/issues/2024) | [T31] SetCCMAttr manual matrix is ignored when BCSH carries the colour matrix (identity copied instead of the user matrix); GetCCMAttr does not return the live CCM | medium | open |
| [#2023](https://github.com/Lu-Fi/openimp/issues/2023) | [T31] ADR / DRC strength set by the user is dropped by every tiziano_adr_params_init (day/night switch, init, param id 0x3ab) while the getter still reports it | medium | open |
| [#2022](https://github.com/Lu-Fi/openimp/issues/2022) | [T31] ADR: param_adr_para_array always loaded from the built-in ROM copy; the 8 main ADR words of the IQ bin are ignored | medium | open |
| [#2021](https://github.com/Lu-Fi/openimp/issues/2021) | [T31] CCM register 0x5020: the two halves are swapped (vendor dp[4] << 16 / dp[3]) | medium | open |
| [#2020](https://github.com/Lu-Fi/openimp/issues/2020) | [T31] BCSH RGB offset path is 64 times too small (missing << 6 before fix_point_mult2_32, floor instead of round toward zero): OffsetRGB has no effect | medium | open |
| [#2019](https://github.com/Lu-Fi/openimp/issues/2019) | [T31] pinned integration time (SetExpr manual IT) is shortened in bright scenes; vendor keeps the pinned IT | medium | open |
| [#2018](https://github.com/Lu-Fi/openimp/issues/2018) | [T31] AWB algorithm 1 (global) has no _rgbg_weight_global mesh: CT detection uses the EV-chosen mesh; algorithm flag survives bank loads | medium | open |
| [#2017](https://github.com/Lu-Fi/openimp/issues/2017) | [T31] AE solver takes its minimum tuple and manual values from shadow statics instead of ae_exp_th[4/5/7] / tisp_ae_ctrls: integration time below the sensor minimum, tool writes not applied | medium | open |
| [#2016](https://github.com/Lu-Fi/openimp/issues/2016) | [T31] AE scene-mode detection (_ae_stat[3]) differs from the vendor: other gate, other operands, other exits | medium | open |
| [#2015](https://github.com/Lu-Fi/openimp/issues/2015) | [T31] WDR enable path: tisp_init uses the day/night bypass mask (0xa1fffff6, vendor 0xa1ffdf76), tisp_dpc_wdr_en is an empty stub, IspAeFlag[0] not set, RDNS init binds the linear list | medium | open |
| [#2014](https://github.com/Lu-Fi/openimp/issues/2014) | [T31] state without a tuning bin differs from the vendor module image: zeroed bank and stale tuning_bin_loaded flag, ADR default blob read 0x34 bytes early, other built-in tables | medium | open |
| [#2013](https://github.com/Lu-Fi/openimp/issues/2013) | [T31] tuning-bin loader checks only the file size: no version string, header flag or CRC check (vendor refuses such bins) | medium | open |
| [#2012](https://github.com/Lu-Fi/openimp/issues/2012) | [T31] kernel 7: private_dma_cache_sync is __flush_cache_all(), called about 10 times per frame (vendor: range sync) | medium | open |
| [#2011](https://github.com/Lu-Fi/openimp/issues/2011) | [T31] DVP 8-bit Bayer (mbus 0x3001 / 0x3002) on the low pins gets VIC input format 0xc0000 instead of 0; mbus 0x3015..0x30ff accepted | medium | open |
| [#2010](https://github.com/Lu-Fi/openimp/issues/2010) | [T31] BT601 / BT656 / BT1120 VIC start lacks the vendor's `reg0 = 2; reg0 = 1` step and the attr+0x18 check (Ghidra only) | medium | open |
| [#2009](https://github.com/Lu-Fi/openimp/issues/2009) | [T31] VIC probe error path frees vic_dev but ourISPdev->vic_dev keeps the pointer: use after free and double free at exit | medium | open |
| [#2008](https://github.com/Lu-Fi/openimp/issues/2008) | [T31] core ISR runs the day/night apply, Bayer write and first_into on every interrupt and before the ch0 drain (vendor: only inside status bit 0) | medium | open |
| [#2007](https://github.com/Lu-Fi/openimp/issues/2007) | [T31] QBUF does not sync the buffer cache range (vendor: dma_sync_single_for_device(addr, length, 2)); effect on consumers UNSURE | medium | open |
| [#2006](https://github.com/Lu-Fi/openimp/issues/2006) | [T31] ISP is activated once at insmod and never slaked: clocks on from insmod to rmmod, tisp_init not re-run for a new sensor / mode, unbalanced clock enables | medium | open |
| [#2005](https://github.com/Lu-Fi/openimp/issues/2005) | [T31] netlink tuning protocol (proto 23) differs from the vendor: array payload one word early (+0x14 instead of +0x18), message types 2 / 3 are other commands | medium | open |
| [#2004](https://github.com/Lu-Fi/openimp/issues/2004) | [T31] WDR tool-control block is loaded from bank offset 0x034f0 instead of 0x134f0 (typo): wrong WDR mode / gamma source after every bank load | high | open |
| [#2003](https://github.com/Lu-Fi/openimp/issues/2003) | [T31] defog soft process is a simplified rewrite, not the vendor algorithm (four per-block threshold lookups discarded, other region windows) | high | open |
| [#2002](https://github.com/Lu-Fi/openimp/issues/2002) | [T31] sensor short-exposure, short-gain, digital-gain and LOGIC events are never sent (vendor sends 7 slots per frame start): WDR sensors never get the short exposure | high | open |
| [#1928](https://github.com/Lu-Fi/openimp/issues/1928) | [T31] ae0_tune2 luma: first frame with a stable bin state takes the sample instead of the FIFO mean (stock 0x50e64); self oracles ae0tune / aesp1126 / flk1161 compare a pre-#1473 reference | high | open |
| [#1926](https://github.com/Lu-Fi/openimp/issues/1926) | mergeq: cherry-picked "#line N" directives go stale when the file moved on next (T31 chain, 4 wrong values) | - | open |
| [#1907](https://github.com/Lu-Fi/openimp/issues/1907) | [T20/T31 7.x] thingino master pins OpenIMP b14b292c (2026-11-23) for kernel 7: #1572 and #1574 were measured on a stack 738 commits behind next | - | open |
| [#1813](https://github.com/Lu-Fi/openimp/issues/1813) | [T31] tisp_init gets sensor wdr_cache instead of the WDR ioctl state (core+0x17c); streamoff does not clear it like stock | medium | open |
| [#1783](https://github.com/Lu-Fi/openimp/issues/1783) | [T31] tx_isp_unlocked_ioctl WDR enable/disable (0x800456d8/0x800456d9) are stubs: no core+0x17c, no tisp_s_wdr_en (vendor does both) | medium | open |
| [#1761](https://github.com/Lu-Fi/openimp/issues/1761) | [T31] tiziano_s_awb_start also writes the night parameter bank (stock: day bank only) | - | open |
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
| [#2474](https://github.com/Lu-Fi/openimp/issues/2474) | [T23/T31/T32/T33] ISP masks are cut to the crop size although the crop next to a scaler is dropped (fix of #2453 without effect) | 2026-12-26 |
| [#2456](https://github.com/Lu-Fi/openimp/issues/2456) | [T31] ISP privacy masks (SetMask) are gone after IMP_ISP_DisableSensor + EnableSensor in one session, nothing says so | 2026-12-26 |
| [#2343](https://github.com/Lu-Fi/openimp/issues/2343) | [OpenIMP] O review low group part 2: 2 minor findings (O-39..O-40) | 2026-12-26 |
| [#2436](https://github.com/Lu-Fi/openimp/issues/2436) | [T31/T40/T41] rate control: the bit budget of a long GOP wraps, a still scene that gets busy is coded at the minimum QP for a whole GOP | 2026-12-26 |
| [#2432](https://github.com/Lu-Fi/openimp/issues/2432) | [T31/T40/T41] VBR: the elapsed-time share of the rate controller wraps after minutes to hours, the bit rate then leaves the target | 2026-12-26 |
| [#2384](https://github.com/Lu-Fi/openimp/issues/2384) | [T41/T31] E1b review low findings E1b-61..63: CreateChn touches IVDC before the 'already created' check, YuvEncode chroma offset for size 0 / height %16, rate_control_test hashes not reproducible | 2026-12-26 |
| [#2383](https://github.com/Lu-Fi/openimp/issues/2383) | [T40/T41 (T31 UNSURE)] uGopCtrlMode / uNumB / bEnableLT / uFreqLT are stored but never used; vendor rejects modes other than 2/4/16 and runs pyramidal / B / long-term GOPs; OpenIMP always IPPP and returns success | 2026-12-25 |
| [#2313](https://github.com/Lu-Fi/openimp/issues/2313) | [T23/T31] IMPFSChnAttr.fcrop (T31/T23 header field) is ignored: SET_FMT always carries fcrop_enable=0 (K-03) | 2026-12-25 |
| [#2303](https://github.com/Lu-Fi/openimp/issues/2303) | [T31] A rotated frame (SetChnRotate 90/270) has pitch ALIGN16(out_w) and chroma at pitchALIGN16(out_h) (F-01) | 2026-12-25 |
| [#2389](https://github.com/Lu-Fi/openimp/issues/2389) | [T31] tests/t31 dmic_switch and custom-algo flaky under parallel load (1 fail each, green on rerun) | 2026-12-25 |
| [#2378](https://github.com/Lu-Fi/openimp/issues/2378) | [T31/T41 + check others] IMP_AI_SetPubAttr: vendor raises numPerFrm to >= 40 ms and writes it back to the caller; OpenIMP does not | 2026-12-25 |
| [#2212](https://github.com/Lu-Fi/openimp/issues/2212) | [T31/T40/T41] H.264 Baseline/Main requests: T31 Baseline command carries High/CABAC words (undecodable), T40/T41 code every channel as High, T31 Main promoted to High | 2026-12-25 |
| [#2370](https://github.com/Lu-Fi/openimp/issues/2370) | [T31/T40/T41] rate control Newton loop can run forever (32-bit power overflow at large QP distance); on T31/T40 it holds g_t31_al_rc_lock so every channel stops | 2026-12-25 |
| [#2372](https://github.com/Lu-Fi/openimp/issues/2372) | [T31] IMP_Encoder_SetChnQp / SetChnQpIPDelta also act on FIXQP channels; vendor 1.1.6 returns 0 and does nothing - keep as beyond vendor and document | 2026-12-25 |
| [#2288](https://github.com/Lu-Fi/openimp/issues/2288) | [T31/T40/T41] T31 and T41 refuse a completion whose payload count is 0 or larger than the buffer (:8191-8203 (E1a-30) | 2026-12-25 |
| [#2286](https://github.com/Lu-Fi/openimp/issues/2286) | [T31/T40] On T40 every picture asks the kernel to sync up to 1 MiB past a 9.5 KiB ring, four times (2 at (E1a-15) | 2026-12-25 |
| [#2283](https://github.com/Lu-Fi/openimp/issues/2283) | [T23/T31] HW_Encoder_Encode_Software writes a synthetic grey Baseline 3.1 stream (the comment at (E1a-04) | 2026-12-25 |
| [#2289](https://github.com/Lu-Fi/openimp/issues/2289) | [T31] A user who selects the software JPEG encoder gets a JPEG-core job per H.264 picture: (E1a-34) | 2026-12-25 |
| [#2281](https://github.com/Lu-Fi/openimp/issues/2281) | [T31/T40/T41] Everything else an application sets between CreateChn and the first picture is wiped: ROI windows (E1a-02) | 2026-12-25 |
| [#2358](https://github.com/Lu-Fi/openimp/issues/2358) | [T31/T40/T41] E1b review low findings: T41 CreateChn inner -1 codes, SetChnAttrRcMode stores before check, T31 GOP rounding, #2251 beyond-vendor row only names T41 | 2026-12-25 |

Plus 35 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T31](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT31).

Generated 2026-12-26 from GitHub labels.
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
