# Test report: T33L module (T33L, cv2005)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T33L, sensor cv2005, Ethernet (external TI DP83825 PHY over RMII, GMAC clock 50 MHz), flash Puya PY25Q128HA 16 MiB, IR-cut GPIOs fitted, speaker no, microphone no (module on a bench). 1 module tested.

## Firmware

- Profile `jzt33l_d61_t33l_cv2005_eth` (`configs/cameras-testing`), 3.10 vendor kernel tree, thingino U-Boot: [`6b92f6cb8`](https://github.com/Lu-Fi/thingino-firmware/commit/6b92f6cb8) (merged Lu-Fi aperto).

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only). Vendor libimp 2.0.2.1 for comparisons (also in QEMU).

## Results

- Device API test and matrix round on the module 2026-11-14..18 ([#99](https://github.com/Lu-Fi/openimp/issues/99); [Per-SoC Status](Per-SoC-Status)): H.264, H.265, sub-stream, JPEG, day/night, mirror/flip, privacy mask, gamma, colour controls, OSD all device-checked.
- Light box: the module is in the box since 2026-12-15. Gate chain 2026-12-20: smoke pass (0 invalid rows), full runs at 3000 K and 5000 K with 0 failed and 0 invalid rows on both stacks; the vendor-relative verdicts (better / equal / worse) and the OIMP Plus runs are *pending* ([#1557](https://github.com/Lu-Fi/openimp/issues/1557)). An earlier bench run (2026-11-17) was removed because it was not a box run.
- No soak yet (`release.yaml`: T33 not entered).

## Issues (generated)

<!-- issues:begin -->
**Open**

| Issue | Title | Severity | State |
|---|---|---|---|
| [#2487](https://github.com/Lu-Fi/openimp/issues/2487) | [T33] JPEG with a small SetJpegBsSize skips pictures after the coarser re-encode retries (65536: 157 of 301 skipped) | low | fix pending merge |
| [#2486](https://github.com/Lu-Fi/openimp/issues/2486) | [T33] H.264/H.265 with both section modes off needs 8100 KB rmem and CreateChn fails on the T33L | medium | fix pending merge |
| [#2485](https://github.com/Lu-Fi/openimp/issues/2485) | [T32/T33] Small driver items: STREAMOFF stops all channels before the argument copy; t32_core_iq_bin walks core.allocs without core.lock | low | open |
| [#2484](https://github.com/Lu-Fi/openimp/issues/2484) | [open-tx-isp] Two checks exit 0 (green) when they skip: check_t32_fsfmt_2173.sh and check_t20_streamon_lock_2230.sh | low | open |
| [#2483](https://github.com/Lu-Fi/openimp/issues/2483) | [T32/T33] Frame-done wait: waiters of one channel share a flag that each clears; jiffies vs ms; large values become negative | low | open |
| [#2478](https://github.com/Lu-Fi/openimp/issues/2478) | [T32] STREAMON after a failed sensor stream-off returns 0 without starting the stream | medium | open |
| [#2455](https://github.com/Lu-Fi/openimp/issues/2455) | [T32/T33] driver: the direct MSCA channel start ignores crop and front crop without an error | low | open |
| [#2445](https://github.com/Lu-Fi/openimp/issues/2445) | [T21/T23/T30/T33] rate control keeps a constant QP with GOP length 1 | low | open |
| [#2442](https://github.com/Lu-Fi/openimp/issues/2442) | [T32/T33] a stream restart after a day/night bin load replays the older anti-flicker / AE / AWB sets (vendor: the new bin values stay) | low | open |
| [#2337](https://github.com/Lu-Fi/openimp/issues/2337) | [OpenIMP] E3 review low group: 14 minor findings (E3-11..E3-09) | low | open |
| [#2333](https://github.com/Lu-Fi/openimp/issues/2333) | [OpenIMP] A review low group: 4 minor findings (A-21..A-24) | low | open |
| [#2328](https://github.com/Lu-Fi/openimp/issues/2328) | [T32/T33] Ours accepts only FrameSource (group < 12) and OSD groups as source and only outputID 0 (S2-03) | medium | open |
| [#2302](https://github.com/Lu-Fi/openimp/issues/2302) | [T32/T33] OpenIMP offers 6 groups and 9 channels, the vendor 12 and 16 (E3-03) | medium | open |
| [#2300](https://github.com/Lu-Fi/openimp/issues/2300) | [T32/T33] The H.264 tables are frozen FIXQP traces (E3-23) | medium | open |
| [#2246](https://github.com/Lu-Fi/openimp/issues/2246) | [T32/T33] AI/AO EnableHpf zeroes the coefficient pointer of the proprietary libaudioProcess, cut-off only with -neo | low | open |
| [#2189](https://github.com/Lu-Fi/openimp/issues/2189) | [T32/T33] OUTSIDE-OPEN-STACK tracking: vendor 3.10 clock / reset code, gc4653 sensor source, network patches, profiles (2026-12-24 review, no fix agents) | low | open |
| [#2188](https://github.com/Lu-Fi/openimp/issues/2188) | [T32/T33] proposal: memory / power (one IQ bin copy instead of two, t33_gr_tmp once, D-PHY down after stream-off, VPU clocks not fixed at 500 MHz) | low | open |
| [#2187](https://github.com/Lu-Fi/openimp/issues/2187) | [T32/T33] proposal: shorter hard-IRQ / IRQ-off windows (GSM 512 reads, 18 KB memset, 39 KB copy per frame), MXU2 selftest once per load, per-frame CPU trims | low | open |
| [#2186](https://github.com/Lu-Fi/openimp/issues/2186) | [T32/T33] undocumented beyond-vendor rows (fail-closed IQ checks, LCE t41 thr & 31, T33 LCE identity curve) and wrong comments (v4/t41 selector, tunctl wired controls) | low | open |
| [#2185](https://github.com/Lu-Fi/openimp/issues/2185) | [T32/T33] 3A / IQ lows (defog NULL buffer after failed vmalloc, LSC off instead of 80x80 fallback, LSC hvflip ntab unclamped, AF / TMO init unwind, T33 CCM init EV 0, gamma_plus fixed after SetGamma(0)) | low | open |
| [#2184](https://github.com/Lu-Fi/openimp/issues/2184) | [T32/T33] core / VIC / IVDC / LDC / ioctl lows (state after last close, unchecked IPC / LDC sizes, MSCA selector 3 past the array, offline_ldc openers, error ISR silent) | low | open |
| [#2183](https://github.com/Lu-Fi/openimp/issues/2183) | [T32/T33] dead and leftover lifted code: 173 unbuilt headers, ~430 uncalled functions with latent defects, biased pointers / ints through pointers in live code | low | open |
| [#2182](https://github.com/Lu-Fi/openimp/issues/2182) | [T32/T33] tests: proof gaps (T32 REFS oracles SKIP on next, four oracles do not link, T33 AE / CCM without T33-ko proof, awbL / lcet41 domains miss real bin values) | medium | open |
| [#2181](https://github.com/Lu-Fi/openimp/issues/2181) | [T33] per-frame AE runs T32 bodies: manual exposure-list cases call SET_FPS and clamp differently, min-EV limit counter, SetAeExpList(enable 0), trigger fps step, it_min 0 (no T33-ko proof) | medium | open |
| [#2180](https://github.com/Lu-Fi/openimp/issues/2180) | [T33] AWB spec_calculate runs the T32 port: one frame earlier, real register reads where the T33 vendor reads 0x3fff, extra T32 ring block | medium | open |
| [#2176](https://github.com/Lu-Fi/openimp/issues/2176) | [T32/T33] CSI D-PHY reset / shutdown not per stream like the vendor; T32 init / exit touch ISP registers while the block is gated; clock enable failure ignored | medium | open |
| [#2175](https://github.com/Lu-Fi/openimp/issues/2175) | [T32/T33] sensor object lifetime: sensor rmmod while streaming does not stop the stream, proc show / sensor getters read it without core.lock, last-close race | medium | open |
| [#2172](https://github.com/Lu-Fi/openimp/issues/2172) | [T32/T33] kernel 3.10 vendor trees: VPU / rmem / IPU error paths lack the generic 3.10 hardening (late IRQ answers the next job, close list race, unchecked cache-flush ioctls, T33 IVDC timeout never completes) | medium | open |
| [#2083](https://github.com/Lu-Fi/openimp/issues/2083) | [common] sinfo proc lows: T32/T33 min_fps/max_fps missing, zero width/height/fps print 0 (vendor: empty), proc removal under the show lock, BEYOND_VENDOR rows | low | open |
| [#2082](https://github.com/Lu-Fi/openimp/issues/2082) | [T23/T32/T33] sinfo i2c_adapter reads a wrong word: T23 uses the 4.4 offset 0x190 on 3.10 (nr at 0xe0), T32/T33 apply a sensor-relative offset to client->adapter | medium | open |
| [#1936](https://github.com/Lu-Fi/openimp/issues/1936) | [T33] t33_aecost_host: expected AE trace belongs to the T33L flash bin (c07bdd1d), oracle_env now uses the SDK bin (307538a2) | low | open |
| [#1924](https://github.com/Lu-Fi/openimp/issues/1924) | [T33] t33_binoracle_blocks times out in the full oracle run (about 150 blocks one after the other, ~5600 s > 2400 s) | medium | open |
| [#1909](https://github.com/Lu-Fi/openimp/issues/1909) | [T33] /proc ISP FLIP MODE text differs between vendor and open stack (picture orientation equal) | low | open |
| [#1880](https://github.com/Lu-Fi/openimp/issues/1880) | T32 AWB section comments: lg_cnt_a / lg_p3312 contradict each other on 'settled' (de-lift names) | low | open |
| [#1649](https://github.com/Lu-Fi/openimp/issues/1649) | [T33][OIMP Plus] awb_sat_weight 3 / 4 never reach the live AWB frame; no box row in which the switch can act | medium | open |
| [#1612](https://github.com/Lu-Fi/openimp/issues/1612) | [T23/T32/3.10/5.15] VPU (Helix/Radix) waits restart on -ERESTARTSYS: a killed streamer with a hung job spins in the kernel (T41 fixed in #1278) | - | open |
| [#1510](https://github.com/Lu-Fi/openimp/issues/1510) | Runner: CPU busy rows are tick-sampled and alias with the frame rate (2..38 % for one load); add fixed-work load row | medium | open |
| [#1453](https://github.com/Lu-Fi/openimp/issues/1453) | [T32/T33] binary oracle: 182/184 T33 and 699 T32 functions get no vendor counterpart (name alias rules do not map), so the per-function oracle proves nothing there | medium | open |
| [#1342](https://github.com/Lu-Fi/openimp/issues/1342) | [T32/T33] AWB ct detection: MXU2 candidate refinement like the vendor + cheaper scalar axis lookups | medium | open |
| [#1341](https://github.com/Lu-Fi/openimp/issues/1341) | T32/T33 oimp_awb_plus / oimp_gamma_plus / oimp_flicker_plus parity with T41 (module parameters, default = vendor) | low | open |
| [#524](https://github.com/Lu-Fi/openimp/issues/524) | T33: AOV (RISC-V VIC hand-over) not ported - deferred by user decision | low | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#2474](https://github.com/Lu-Fi/openimp/issues/2474) | [T23/T31/T32/T33] ISP masks are cut to the crop size although the crop next to a scaler is dropped (fix of #2453 without effect) | 2026-12-26 |
| [#2472](https://github.com/Lu-Fi/openimp/issues/2472) | [T32/T33/T40/T41] lock order inversion isp_mask_lock <-> ISP lock: IMP_ISP_Open against SetMask / SetMaskBlock can hang | 2026-12-26 |
| [#2480](https://github.com/Lu-Fi/openimp/issues/2480) | [T33] OSD: a shown mosaic above or below the picture is not reported when nothing else is drawn | 2026-12-26 |
| [#2479](https://github.com/Lu-Fi/openimp/issues/2479) | [tests] vendor-header tests that pass with SKIPPED: isp-mask-clip / wire, SnapRaw, T40 / T41 p3-controls, T41 isp-osd / rawvic / rawrow | 2026-12-26 |
| [#2476](https://github.com/Lu-Fi/openimp/issues/2476) | [T32/T33] dma_alloc: a buffer carved from a pool is freed without write-back and invalidate | 2026-12-26 |
| [#2449](https://github.com/Lu-Fi/openimp/issues/2449) | [T32/T33] FrameSource ignores a crop window, front crop and mirror in IMPFSChnAttr and returns 0 (F-17) | 2026-12-26 |
| [#2388](https://github.com/Lu-Fi/openimp/issues/2388) | [T32/T33] anti-flicker start state of a new session depends on the previous session (bin 50 Hz default not re-applied) | 2026-12-26 |
| [#2409](https://github.com/Lu-Fi/openimp/issues/2409) | [T32/T33] E3 review low findings E3-37..39: T33 H.265 0x30000 bits 20:19 from s+0x423, T33 JPEG BSFULL leaves the engine stopped with section size 0, stale RegisterChn comment / dead group check | 2026-12-26 |
| [#2397](https://github.com/Lu-Fi/openimp/issues/2397) | [T32/T33] HERA low findings E3-33, E3-35: T32 SDE_CFG1 bit 6 missing; T33 H.265 0x30048 only two fixed values instead of the vendor formula | 2026-12-26 |
| [#2423](https://github.com/Lu-Fi/openimp/issues/2423) | [T32/T33] FrameSource DisableChn of a not enabled channel returns 0, vendor 0x80010040 | 2026-12-25 |
| [#2332](https://github.com/Lu-Fi/openimp/issues/2332) | [T32/T33] The PM state is not known to the rest of the channel code (T2-01) | 2026-12-25 |
| [#2307](https://github.com/Lu-Fi/openimp/issues/2307) | [T32/T33] A suspended channel is still "enabled" for OpenIMP. (a) PM_Suspend, then DisableChn (the normal (F-18) | 2026-12-25 |
| [#2179](https://github.com/Lu-Fi/openimp/issues/2179) | [T32/T33] tuning: frame-done wait control 0x8000091 sleeps with t32_tc_lock held (blocks every tuning control); wait unit ms vs vendor jiffies | 2026-12-25 |
| [#2174](https://github.com/Lu-Fi/openimp/issues/2174) | [T32/T33] /dev/tx-isp STREAMON has no state gate (second STREAMON re-inits a live stream, STREAMON before S_INPUT); STREAMOFF leaves the frame channels marked streaming | 2026-12-25 |
| [#2173](https://github.com/Lu-Fi/openimp/issues/2173) | [T32/T33] frame channel GET_FORMAT returns an all-zero format and overwrites the stored channel format; SET_FORMAT computes no bytesperline / sizeimage | 2026-12-25 |
| [#2178](https://github.com/Lu-Fi/openimp/issues/2178) | [T33] ISP soft reset after the stop ack uses the T32 SRBC sequence (sub-us pulse, stop released first); T33 vendor holds reset 2 ms with stop asserted | 2026-12-25 |
| [#2177](https://github.com/Lu-Fi/openimp/issues/2177) | [T33] VIC hold release after flip / bin switch always writes 0x4440; the T33 vendor writes 0x4410 for sensor data type 2 (like T32) | 2026-12-25 |
| [#2408](https://github.com/Lu-Fi/openimp/issues/2408) | [T32/T33] H.265 per-unit tables never reach the VPU: lists set the vendor enable bits but point at zeroed buffers (MotionQuality, H.265 ROI map, QpgAI still map, GDR intra rows) | 2026-12-25 |
| [#2407](https://github.com/Lu-Fi/openimp/issues/2407) | [T32/T33] tests/t32 audio2x_test test_ao_disable_vs_blocked_send fails under host load (timing flake) | 2026-12-25 |
| [#2322](https://github.com/Lu-Fi/openimp/issues/2322) | [T32/T33] IMP_System_MemPoolRequest reserves size bytes of rmem (DMA_AllocDescriptor "mempool"), but (S-08) | 2026-12-25 |

Plus 21 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T33](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT33).

Generated 2026-12-26 from GitHub labels.
<!-- issues:end -->

## OIMP Plus (generated)

<!-- plus:begin -->
| Feature | What it does | On this SoC | Default | Proof |
|---|---|---|---|---|
| oimp_ae_plus | faster, overshoot-free auto exposure | kernel: `ae_speed` | 0 | not yet measured in the box |
| oimp_awb_plus | gray-world / hold-last fallback, EV blend, saturation weighting, recover | kernel: `awb_sat_weight`, `awb_recover` | 0 | not yet measured in the box |
| oimp_gamma_plus | brightness-dependent gamma strength (EV knots) | kernel: `gamma_ev_knot`, `gamma_ev_str` | off (identity) | not yet measured in the box |
| oimp_flicker_plus | mains-flicker detector, optional automatic anti-flicker | no | - | - |
| oimp_dn_plus | visible-light figure for the day/night decision (observer only) | kernel: `dn_vis` | 0 | not yet measured in the box |
| oimp_mix_plus | blends several illuminants in a mixed-light scene | no | - | - |

Availability is read from the open-tx-isp driver code (`git grep` on `next`), so a switch is listed only when this SoC's driver has it. Default 0 / off = vendor behaviour unless shown; every switch can be set back at runtime (sysfs). Features without a Plus ON vs OFF box phase are not listed as wins. Source: open-tx-isp `docs/BEYOND_VENDOR.md`, OpenIMP light-box reports.

Generated 2026-12-21 from the OIMP Plus feature table.
<!-- plus:end -->

## Adaptations made

- Profile, 3.10 tree, U-Boot 2026.07 fixes: [`6b92f6cb8`](https://github.com/Lu-Fi/thingino-firmware/commit/6b92f6cb8). Why: bring up the module on thingino layout.
- GMAC clock 50 MHz for the DP83825 RMII PHY. Why: no link otherwise.
- IR-cut GPIOs checked on the device ([#619](https://github.com/Lu-Fi/openimp/issues/619)). Why: profile pins had no visible effect.
- Kernel rmem flush range check ([#997](https://github.com/Lu-Fi/openimp/issues/997)); IQ-bin memory ([#684](https://github.com/Lu-Fi/openimp/issues/684)); both open-tx-isp, merged.

## Not tested

- Soak (after the box gate), audio (no hardware), IPU OSD (the IPU does not take register writes).

**Date of the evidence:** 2026-11-14..2026-11-22 (device), 2026-12-20 (box, pending)
