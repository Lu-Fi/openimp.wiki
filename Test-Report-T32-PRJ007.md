# Test report: T32 PRJ007 module (T32NQ, gc4653)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T32NQ, sensor gc4653, Ethernet (YT8512 PHY), flash Puya PY25Q128HA 16 MiB, IR-cut filter yes (GPIO pulses, 200 ms H-bridge), IR LED no, speaker no, microphone no, PTZ no. 1 module tested.

## Firmware

- Profile `prj007_t32nq_gc4653_eth` (`configs/cameras-testing`), 3.10 vendor kernel tree, U-Boot 2026.07 ([Lu-Fi aperto](https://github.com/Lu-Fi/thingino-firmware)): [`931633d5d`](https://github.com/Lu-Fi/thingino-firmware/commit/931633d5d), [`c270b809c`](https://github.com/Lu-Fi/thingino-firmware/commit/c270b809c), [`76175f642`](https://github.com/Lu-Fi/thingino-firmware/commit/76175f642)

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only). The vendor stack could be loaded as reference after #855 / #1356.

## Results

- Light box gate run 2026-12-09..11, 3000 K: better 7 (2 beyond vendor) / equal 99 / worse 0, GATE PASS ([report](https://lu-fi.github.io/openimp/lightbox/t32-prj007-gc4653-box-1209-2026-12-11-3000.html); re-rated 2026-12-14: equal 107, still pass). Gate counts are better / (of which beyond vendor) / equal / worse against the vendor stack in the same box. On 2026-12-14 the reports were re-rated under stricter rules ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)); the re-rated pages are linked where they differ. No IR LEDs, so night rows are `nohw`.
- 72 h soak: not done yet (planned after the OIMP Plus box runs).
- First boot on silicon 2026-11-24, device API test 2026-11-24 ([#99](https://github.com/Lu-Fi/openimp/issues/99)).

## Issues (generated)

<!-- issues:begin -->
**Open**

| Issue | Title | Severity | State |
|---|---|---|---|
| [#2485](https://github.com/Lu-Fi/openimp/issues/2485) | [T32/T33] Small driver items: STREAMOFF stops all channels before the argument copy; t32_core_iq_bin walks core.allocs without core.lock | low | open |
| [#2484](https://github.com/Lu-Fi/openimp/issues/2484) | [open-tx-isp] Two checks exit 0 (green) when they skip: check_t32_fsfmt_2173.sh and check_t20_streamon_lock_2230.sh | low | open |
| [#2483](https://github.com/Lu-Fi/openimp/issues/2483) | [T32/T33] Frame-done wait: waiters of one channel share a flag that each clears; jiffies vs ms; large values become negative | low | open |
| [#2478](https://github.com/Lu-Fi/openimp/issues/2478) | [T32] STREAMON after a failed sensor stream-off returns 0 without starting the stream | medium | open |
| [#2455](https://github.com/Lu-Fi/openimp/issues/2455) | [T32/T33] driver: the direct MSCA channel start ignores crop and front crop without an error | low | open |
| [#2442](https://github.com/Lu-Fi/openimp/issues/2442) | [T32/T33] a stream restart after a day/night bin load replays the older anti-flicker / AE / AWB sets (vendor: the new bin values stay) | low | open |
| [#2395](https://github.com/Lu-Fi/openimp/issues/2395) | [T32] sc630ai mode 1 / gc6603 WDR: again.max is not an entry of the table the wired alloc_again walks (mode table function unused) | medium | open |
| [#2392](https://github.com/Lu-Fi/openimp/issues/2392) | [T32/T41/A1 7.x] soc_vpu.c channel/vpu waits still restart on a signal (goto find_*_try_point), same class as #1947 | medium | open |
| [#2391](https://github.com/Lu-Fi/openimp/issues/2391) | [T32] gc5613 (7.x t32pro): WDR short-gain cap 390142 is above the last table entry 63440 -> gain loop walks past the table | medium | open |
| [#2337](https://github.com/Lu-Fi/openimp/issues/2337) | [OpenIMP] E3 review low group: 14 minor findings (E3-11..E3-09) | low | open |
| [#2333](https://github.com/Lu-Fi/openimp/issues/2333) | [OpenIMP] A review low group: 4 minor findings (A-21..A-24) | low | open |
| [#2331](https://github.com/Lu-Fi/openimp/issues/2331) | [T32] IMP_ISP_SetAeAlgoFunc / SetAwbAlgoFunc on T32 store the record and return 0 (T-02) | medium | open |
| [#2328](https://github.com/Lu-Fi/openimp/issues/2328) | [T32/T33] Ours accepts only FrameSource (group < 12) and OSD groups as source and only outputID 0 (S2-03) | medium | open |
| [#2310](https://github.com/Lu-Fi/openimp/issues/2310) | [T32] IMP_ISP_SetAeAlgoFunc / SetAwbAlgoFunc on T32 store the record and answer 0 (I-03) | medium | open |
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
| [#2176](https://github.com/Lu-Fi/openimp/issues/2176) | [T32/T33] CSI D-PHY reset / shutdown not per stream like the vendor; T32 init / exit touch ISP registers while the block is gated; clock enable failure ignored | medium | open |
| [#2175](https://github.com/Lu-Fi/openimp/issues/2175) | [T32/T33] sensor object lifetime: sensor rmmod while streaming does not stop the stream, proc show / sensor getters read it without core.lock, last-close race | medium | open |
| [#2172](https://github.com/Lu-Fi/openimp/issues/2172) | [T32/T33] kernel 3.10 vendor trees: VPU / rmem / IPU error paths lack the generic 3.10 hardening (late IRQ answers the next job, close list race, unchecked cache-flush ioctls, T33 IVDC timeout never completes) | medium | open |
| [#2083](https://github.com/Lu-Fi/openimp/issues/2083) | [common] sinfo proc lows: T32/T33 min_fps/max_fps missing, zero width/height/fps print 0 (vendor: empty), proc removal under the show lock, BEYOND_VENDOR rows | low | open |
| [#2082](https://github.com/Lu-Fi/openimp/issues/2082) | [T23/T32/T33] sinfo i2c_adapter reads a wrong word: T23 uses the 4.4 offset 0x190 on 3.10 (nr at 0xe0), T32/T33 apply a sensor-relative offset to client->adapter | medium | open |
| [#1885](https://github.com/Lu-Fi/openimp/issues/1885) | [T32] tests: proof_audit rates T32 binoracle blocks against the T33 vendor module (stub / ok verdict depends on which module is set) | low | open |
| [#1880](https://github.com/Lu-Fi/openimp/issues/1880) | T32 AWB section comments: lg_cnt_a / lg_p3312 contradict each other on 'settled' (de-lift names) | low | open |
| [#1874](https://github.com/Lu-Fi/openimp/issues/1874) | [T32] CCM start refuses a section with exposure switch +0x35f = 0; the vendor tisp_ccm_init starts it (unit EV gains, all CCM registers written) | low | open |
| [#1871](https://github.com/Lu-Fi/openimp/issues/1871) | [T32] AF DMA setup and GSM init have no cfgMode != 0 form (vendor writes register indices 1984..1988 / 6231 through tisp_reg_write) | low | open |
| [#1869](https://github.com/Lu-Fi/openimp/issues/1869) | [T32] oracle reference module 3de22982 differs from the shipped tx-isp-t32.ko 71bfc866 (tisp_csc_api_get and more) | low | open |
| [#1823](https://github.com/Lu-Fi/openimp/issues/1823) | [T32] ch0 frame-gap trains during JPEG over-limit re-encode bursts (vendor none, same scene event) | medium | open |
| [#1680](https://github.com/Lu-Fi/openimp/issues/1680) | [T41/T23/T32] remaining VPU waits that never end: T41 Radix + channel wait on -ERESTARTSYS, T23 helix BSFULL timeout retry loop (#1612 follow-up) | - | open |
| [#1612](https://github.com/Lu-Fi/openimp/issues/1612) | [T23/T32/3.10/5.15] VPU (Helix/Radix) waits restart on -ERESTARTSYS: a killed streamer with a hung job spins in the kernel (T41 fixed in #1278) | - | open |
| [#1453](https://github.com/Lu-Fi/openimp/issues/1453) | [T32/T33] binary oracle: 182/184 T33 and 699 T32 functions get no vendor counterpart (name alias rules do not map), so the per-function oracle proves nothing there | medium | open |
| [#1342](https://github.com/Lu-Fi/openimp/issues/1342) | [T32/T33] AWB ct detection: MXU2 candidate refinement like the vendor + cheaper scalar axis lookups | medium | open |
| [#1341](https://github.com/Lu-Fi/openimp/issues/1341) | T32/T33 oimp_awb_plus / oimp_gamma_plus / oimp_flicker_plus parity with T41 (module parameters, default = vendor) | low | open |
| [#1322](https://github.com/Lu-Fi/openimp/issues/1322) | [T32/T33] ISP per-frame work costs 2-5x the vendor CPU (scalar C ports of the vendor MXU2 SIMD LCE/AWB/AE); Release-1 gate item | medium | open |
| [#1228](https://github.com/Lu-Fi/openimp/issues/1228) | [T32] unplanned restart (PC __delay) during a tx_isp_t32 runtime reload ~90 s after boot | medium | open |
| [#1219](https://github.com/Lu-Fi/openimp/issues/1219) | [T32] IVDC direct mode: device proof on the PRJ007 module (QEMU only so far) | low | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#2474](https://github.com/Lu-Fi/openimp/issues/2474) | [T23/T31/T32/T33] ISP masks are cut to the crop size although the crop next to a scaler is dropped (fix of #2453 without effect) | 2026-12-26 |
| [#2472](https://github.com/Lu-Fi/openimp/issues/2472) | [T32/T33/T40/T41] lock order inversion isp_mask_lock <-> ISP lock: IMP_ISP_Open against SetMask / SetMaskBlock can hang | 2026-12-26 |
| [#2479](https://github.com/Lu-Fi/openimp/issues/2479) | [tests] vendor-header tests that pass with SKIPPED: isp-mask-clip / wire, SnapRaw, T40 / T41 p3-controls, T41 isp-osd / rawvic / rawrow | 2026-12-26 |
| [#2476](https://github.com/Lu-Fi/openimp/issues/2476) | [T32/T33] dma_alloc: a buffer carved from a pool is freed without write-back and invalidate | 2026-12-26 |
| [#2449](https://github.com/Lu-Fi/openimp/issues/2449) | [T32/T33] FrameSource ignores a crop window, front crop and mirror in IMPFSChnAttr and returns 0 (F-17) | 2026-12-26 |
| [#2388](https://github.com/Lu-Fi/openimp/issues/2388) | [T32/T33] anti-flicker start state of a new session depends on the previous session (bin 50 Hz default not re-applied) | 2026-12-26 |
| [#1937](https://github.com/Lu-Fi/openimp/issues/1937) | [T32] tests: t32_tmoblk_oracle strict exit without IQ bins prints no SKIP marker, sweeps count it as FAIL | 2026-12-26 |
| [#2409](https://github.com/Lu-Fi/openimp/issues/2409) | [T32/T33] E3 review low findings E3-37..39: T33 H.265 0x30000 bits 20:19 from s+0x423, T33 JPEG BSFULL leaves the engine stopped with section size 0, stale RegisterChn comment / dead group check | 2026-12-26 |
| [#2397](https://github.com/Lu-Fi/openimp/issues/2397) | [T32/T33] HERA low findings E3-33, E3-35: T32 SDE_CFG1 bit 6 missing; T33 H.265 0x30048 only two fixed values instead of the vendor formula | 2026-12-26 |
| [#2376](https://github.com/Lu-Fi/openimp/issues/2376) | [T32] t32-event binary oracle does not compare list node words: n->prev and POISON2 mutants survive | 2026-12-26 |
| [#2423](https://github.com/Lu-Fi/openimp/issues/2423) | [T32/T33] FrameSource DisableChn of a not enabled channel returns 0, vendor 0x80010040 | 2026-12-25 |
| [#2332](https://github.com/Lu-Fi/openimp/issues/2332) | [T32/T33] The PM state is not known to the rest of the channel code (T2-01) | 2026-12-25 |
| [#2307](https://github.com/Lu-Fi/openimp/issues/2307) | [T32/T33] A suspended channel is still "enabled" for OpenIMP. (a) PM_Suspend, then DisableChn (the normal (F-18) | 2026-12-25 |
| [#2411](https://github.com/Lu-Fi/openimp/issues/2411) | [T32] tests: check_t32_mutbuild.sh red without the reference C (t32_aeb_oracle.c includes ref/), blocks otx group t32t33 | 2026-12-25 |
| [#2179](https://github.com/Lu-Fi/openimp/issues/2179) | [T32/T33] tuning: frame-done wait control 0x8000091 sleeps with t32_tc_lock held (blocks every tuning control); wait unit ms vs vendor jiffies | 2026-12-25 |
| [#2174](https://github.com/Lu-Fi/openimp/issues/2174) | [T32/T33] /dev/tx-isp STREAMON has no state gate (second STREAMON re-inits a live stream, STREAMON before S_INPUT); STREAMOFF leaves the frame channels marked streaming | 2026-12-25 |
| [#2173](https://github.com/Lu-Fi/openimp/issues/2173) | [T32/T33] frame channel GET_FORMAT returns an all-zero format and overwrites the stored channel format; SET_FORMAT computes no bytesperline / sizeimage | 2026-12-25 |
| [#1910](https://github.com/Lu-Fi/openimp/issues/1910) | [T32] tests: five t32_oracle reference oracles red on next in reference mode (aeu / aev3 mismatches, awbu / awbe mutants do not build, gibx mutant survives) | 2026-12-25 |
| [#2408](https://github.com/Lu-Fi/openimp/issues/2408) | [T32/T33] H.265 per-unit tables never reach the VPU: lists set the vendor enable bits but point at zeroed buffers (MotionQuality, H.265 ROI map, QpgAI still map, GDR intra rows) | 2026-12-25 |
| [#2407](https://github.com/Lu-Fi/openimp/issues/2407) | [T32/T33] tests/t32 audio2x_test test_ao_disable_vs_blocked_send fails under host load (timing flake) | 2026-12-25 |

Plus 21 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T32](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT32).

Generated 2026-12-26 from GitHub labels.
<!-- issues:end -->

## OIMP Plus (generated)

<!-- plus:begin -->
| Feature | What it does | On this SoC | Default | Proof |
|---|---|---|---|---|
| oimp_ae_plus | faster, overshoot-free auto exposure | kernel: `ae_speed` | 0 | not yet measured in the box |
| oimp_awb_plus | gray-world / hold-last fallback, EV blend, saturation weighting, recover | kernel: `awb_sat_weight`, `awb_recover` | 0 | box gate run 2026-12-11 vs the vendor; no Plus ON vs OFF box verdict |
| oimp_gamma_plus | brightness-dependent gamma strength (EV knots) | kernel: `gamma_ev_knot`, `gamma_ev_str` | off (identity) | not yet measured in the box |
| oimp_flicker_plus | mains-flicker detector, optional automatic anti-flicker | kernel: `ae_flicker_detect`, `antiflicker_auto` | 0 | not yet measured in the box |
| oimp_dn_plus | visible-light figure for the day/night decision (observer only) | kernel: `dn_vis` | 0 | not yet measured in the box |
| oimp_mix_plus | blends several illuminants in a mixed-light scene | no | - | - |

Availability is read from the open-tx-isp driver code (`git grep` on `next`), so a switch is listed only when this SoC's driver has it. Default 0 / off = vendor behaviour unless shown; every switch can be set back at runtime (sysfs). Features without a Plus ON vs OFF box phase are not listed as wins. Source: open-tx-isp `docs/BEYOND_VENDOR.md`, OpenIMP light-box reports.

Generated 2026-12-21 from the OIMP Plus feature table.
<!-- plus:end -->

## Adaptations made

- DDR 1000/400 MHz CL11 like the vendor (U-Boot patch 0006), GMAC 50 MHz (kernel `soc/t32/0008`), mem/rmem 72M/56M: [`b2fed7bd3`](https://github.com/Lu-Fi/thingino-firmware/commit/b2fed7bd3), [`931633d5d`](https://github.com/Lu-Fi/thingino-firmware/commit/931633d5d). Why: thingino preset did not boot reliably.
- YT8512 PHY config for Linux eth ([#849](https://github.com/Lu-Fi/openimp/issues/849), kernel `soc/t32/0009`) and PHY hard reset on PB26 before the GMAC reset ([`4f13b7efa`](https://github.com/Lu-Fi/thingino-firmware/commit/4f13b7efa), [#1071](https://github.com/Lu-Fi/openimp/issues/1071)). Why: no link after Linux boot / partial power cycle.
- IR-cut confirmed, no IR or warm LED ([`d9a83c230`](https://github.com/Lu-Fi/thingino-firmware/commit/d9a83c230)); light sensor and aux output from the vendor HAL ([`e24f6d9a9`](https://github.com/Lu-Fi/thingino-firmware/commit/e24f6d9a9)); timps and ISP args in the profile ([`76175f642`](https://github.com/Lu-Fi/thingino-firmware/commit/76175f642)). Why: match the real module.
- Driver changes on this board are in open-tx-isp: [#850](https://github.com/Lu-Fi/openimp/issues/850), [#852](https://github.com/Lu-Fi/openimp/issues/852), [#853](https://github.com/Lu-Fi/openimp/issues/853), [#858](https://github.com/Lu-Fi/openimp/issues/858), [#923](https://github.com/Lu-Fi/openimp/issues/923), [#924](https://github.com/Lu-Fi/openimp/issues/924).

## Not tested

- Audio (no hardware), night picture rows (no IR LED), IVDC direct mode on silicon.

**Date of the evidence:** 2026-11-24 (bring-up), 2026-12-09..11 (box)
