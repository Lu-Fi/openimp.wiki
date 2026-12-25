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
| [#2278](https://github.com/Lu-Fi/openimp/issues/2278) | [T32/T33] HERA H.264 CABAC start states built in one static scratch buffer shared by all channel threads (E3-22) | high | open |
| [#2268](https://github.com/Lu-Fi/openimp/issues/2268) | [T32/T33] GetStream(block 0) returns at once while the vendor sleeps until a stream is ready: no BEYOND_VENDOR row (E3-20) | low | open |
| [#2267](https://github.com/Lu-Fi/openimp/issues/2267) | [T32/T33] IMP_Encoder_PollingStream(chn, 0) returns at once; vendor waits without limit; unregistered channel waits instead of 0x80040008 (E3-19) | medium | open |
| [#2266](https://github.com/Lu-Fi/openimp/issues/2266) | [T32/T33] 14 encoder channel calls return -1 where the vendor returns 0x8004xxxx codes (E3-21) | medium | open |
| [#2265](https://github.com/Lu-Fi/openimp/issues/2265) | [T32/T33] blocking AO SendFrame holds send_lock over the unbounded free-slot wait; ClearChnBuf/DisableChn cannot end a paused stall (review T3-01) | low | open |
| [#2264](https://github.com/Lu-Fi/openimp/issues/2264) | [T32/T33] AO SetVolMute/SetGain/getters touch volume state without t32_ao.lock (review T6-03) | low | open |
| [#2263](https://github.com/Lu-Fi/openimp/issues/2263) | [T32/T33] AO effect Disable/Enable frees or reconfigures AGC/NS/DRC-EQ handles while SendFrame runs them (review T6-01) | medium | open |
| [#2257](https://github.com/Lu-Fi/openimp/issues/2257) | [T32/T33] SnapRaw_Start error paths leave all encoders stopped and module bit 11 set; SnapRaw_End bails before the encoder restart | medium | open |
| [#2256](https://github.com/Lu-Fi/openimp/issues/2256) | [T32/T33] SnapRaw_Start: 32-bit frame size x count wraps, wrapped block allocated; T33 block smaller than the 16-bit WDMA frame | medium | open |
| [#2246](https://github.com/Lu-Fi/openimp/issues/2246) | [T32/T33] AI/AO EnableHpf zeroes the coefficient pointer of the proprietary libaudioProcess, cut-off only with -neo | low | open |
| [#2244](https://github.com/Lu-Fi/openimp/issues/2244) | [T32/T33] IMP_DMIC_EnableHpf ignores the cut-off and zeroes the coefficient pointer (A-07) | medium | open |
| [#2243](https://github.com/Lu-Fi/openimp/issues/2243) | [T41/T32/T33] IMP_DMIC_Disable never sends DMIC_AI_DISABLE_STREAM: route keeps running, refcount grows (A-06) | medium | open |
| [#2235](https://github.com/Lu-Fi/openimp/issues/2235) | [T32/T33] Public imp_osd.h not vendor layout: IMPOSDRgnAttr 72 vs 272 bytes (library uses private ABI types) | medium | fix pending merge |
| [#2225](https://github.com/Lu-Fi/openimp/issues/2225) | [T32/T33] tests: enc-lock / vui tests pass with SKIPPED when vendor headers are missing | low | open |
| [#2224](https://github.com/Lu-Fi/openimp/issues/2224) | [T40/T41] AEC small items: ring failure without AMIC_DISABLE_AEC, SetChnParam aecChn/depth checks, unlocked ref_on/aec_on | low | open |
| [#2223](https://github.com/Lu-Fi/openimp/issues/2223) | [T40/T41/T32/T33] AEC use-after-free: GetFrame runs aec_process while DisableAec frees the handle | medium | open |
| [#2189](https://github.com/Lu-Fi/openimp/issues/2189) | [T32/T33] OUTSIDE-OPEN-STACK tracking: vendor 3.10 clock / reset code, gc4653 sensor source, network patches, profiles (2026-12-24 review, no fix agents) | low | open |
| [#2188](https://github.com/Lu-Fi/openimp/issues/2188) | [T32/T33] proposal: memory / power (one IQ bin copy instead of two, t33_gr_tmp once, D-PHY down after stream-off, VPU clocks not fixed at 500 MHz) | low | open |
| [#2187](https://github.com/Lu-Fi/openimp/issues/2187) | [T32/T33] proposal: shorter hard-IRQ / IRQ-off windows (GSM 512 reads, 18 KB memset, 39 KB copy per frame), MXU2 selftest once per load, per-frame CPU trims | low | open |
| [#2186](https://github.com/Lu-Fi/openimp/issues/2186) | [T32/T33] undocumented beyond-vendor rows (fail-closed IQ checks, LCE t41 thr & 31, T33 LCE identity curve) and wrong comments (v4/t41 selector, tunctl wired controls) | low | open |
| [#2185](https://github.com/Lu-Fi/openimp/issues/2185) | [T32/T33] 3A / IQ lows (defog NULL buffer after failed vmalloc, LSC off instead of 80x80 fallback, LSC hvflip ntab unclamped, AF / TMO init unwind, T33 CCM init EV 0, gamma_plus fixed after SetGamma(0)) | low | open |
| [#2184](https://github.com/Lu-Fi/openimp/issues/2184) | [T32/T33] core / VIC / IVDC / LDC / ioctl lows (state after last close, unchecked IPC / LDC sizes, MSCA selector 3 past the array, offline_ldc openers, error ISR silent) | low | open |
| [#2183](https://github.com/Lu-Fi/openimp/issues/2183) | [T32/T33] dead and leftover lifted code: 173 unbuilt headers, ~430 uncalled functions with latent defects, biased pointers / ints through pointers in live code | low | open |
| [#2182](https://github.com/Lu-Fi/openimp/issues/2182) | [T32/T33] tests: proof gaps (T32 REFS oracles SKIP on next, four oracles do not link, T33 AE / CCM without T33-ko proof, awbL / lcet41 domains miss real bin values) | medium | open |
| [#2179](https://github.com/Lu-Fi/openimp/issues/2179) | [T32/T33] tuning: frame-done wait control 0x8000091 sleeps with t32_tc_lock held (blocks every tuning control); wait unit ms vs vendor jiffies | medium | fix pending merge |
| [#2176](https://github.com/Lu-Fi/openimp/issues/2176) | [T32/T33] CSI D-PHY reset / shutdown not per stream like the vendor; T32 init / exit touch ISP registers while the block is gated; clock enable failure ignored | medium | open |
| [#2175](https://github.com/Lu-Fi/openimp/issues/2175) | [T32/T33] sensor object lifetime: sensor rmmod while streaming does not stop the stream, proc show / sensor getters read it without core.lock, last-close race | medium | open |
| [#2174](https://github.com/Lu-Fi/openimp/issues/2174) | [T32/T33] /dev/tx-isp STREAMON has no state gate (second STREAMON re-inits a live stream, STREAMON before S_INPUT); STREAMOFF leaves the frame channels marked streaming | medium | fix pending merge |
| [#2173](https://github.com/Lu-Fi/openimp/issues/2173) | [T32/T33] frame channel GET_FORMAT returns an all-zero format and overwrites the stored channel format; SET_FORMAT computes no bytesperline / sizeimage | medium | fix pending merge |
| [#2172](https://github.com/Lu-Fi/openimp/issues/2172) | [T32/T33] kernel 3.10 vendor trees: VPU / rmem / IPU error paths lack the generic 3.10 hardening (late IRQ answers the next job, close list race, unchecked cache-flush ioctls, T33 IVDC timeout never completes) | medium | open |
| [#2083](https://github.com/Lu-Fi/openimp/issues/2083) | [common] sinfo proc lows: T32/T33 min_fps/max_fps missing, zero width/height/fps print 0 (vendor: empty), proc removal under the show lock, BEYOND_VENDOR rows | low | open |
| [#2082](https://github.com/Lu-Fi/openimp/issues/2082) | [T23/T32/T33] sinfo i2c_adapter reads a wrong word: T23 uses the 4.4 offset 0x190 on 3.10 (nr at 0xe0), T32/T33 apply a sensor-relative offset to client->adapter | medium | open |
| [#1937](https://github.com/Lu-Fi/openimp/issues/1937) | [T32] tests: t32_tmoblk_oracle strict exit without IQ bins prints no SKIP marker, sweeps count it as FAIL | low | open |
| [#1910](https://github.com/Lu-Fi/openimp/issues/1910) | [T32] tests: five t32_oracle reference oracles red on next in reference mode (aeu / aev3 mismatches, awbu / awbe mutants do not build, gibx mutant survives) | medium | fix pending merge |
| [#1885](https://github.com/Lu-Fi/openimp/issues/1885) | [T32] tests: proof_audit rates T32 binoracle blocks against the T33 vendor module (stub / ok verdict depends on which module is set) | low | open |
| [#1880](https://github.com/Lu-Fi/openimp/issues/1880) | T32 AWB section comments: lg_cnt_a / lg_p3312 contradict each other on 'settled' (de-lift names) | low | open |
| [#1874](https://github.com/Lu-Fi/openimp/issues/1874) | [T32] CCM start refuses a section with exposure switch +0x35f = 0; the vendor tisp_ccm_init starts it (unit EV gains, all CCM registers written) | low | open |
| [#1871](https://github.com/Lu-Fi/openimp/issues/1871) | [T32] AF DMA setup and GSM init have no cfgMode != 0 form (vendor writes register indices 1984..1988 / 6231 through tisp_reg_write) | low | open |
| [#1869](https://github.com/Lu-Fi/openimp/issues/1869) | [T32] oracle reference module 3de22982 differs from the shipped tx-isp-t32.ko 71bfc866 (tisp_csc_api_get and more) | low | open |
| [#1823](https://github.com/Lu-Fi/openimp/issues/1823) | [T32] ch0 frame-gap trains during JPEG over-limit re-encode bursts (vendor none, same scene event) | medium | open |
| [#1680](https://github.com/Lu-Fi/openimp/issues/1680) | [T41/T23/T32] remaining VPU waits that never end: T41 Radix + channel wait on -ERESTARTSYS, T23 helix BSFULL timeout retry loop (#1612 follow-up) | - | open |
| [#1612](https://github.com/Lu-Fi/openimp/issues/1612) | [T23/T32/3.10/5.15] VPU (Helix/Radix) waits restart on -ERESTARTSYS: a killed streamer with a hung job spins in the kernel (T41 fixed in #1278) | - | open |
| [#1453](https://github.com/Lu-Fi/openimp/issues/1453) | [T32/T33] binary oracle: 182/184 T33 and 699 T32 functions get no vendor counterpart (name alias rules do not map), so the per-function oracle proves nothing there | medium | open |
| [#1359](https://github.com/Lu-Fi/openimp/issues/1359) | [T32/T33] SetFaceAwb only stores a copy, the AWB never gets the face zone (vendor tisp_awb_api_set_face) | low | open |
| [#1358](https://github.com/Lu-Fi/openimp/issues/1358) | [T23/T32/T33] other AE / tuning attributes set before the AE attach may be lost (same gap class as anti-flicker #1357) | medium | open |
| [#1342](https://github.com/Lu-Fi/openimp/issues/1342) | [T32/T33] AWB ct detection: MXU2 candidate refinement like the vendor + cheaper scalar axis lookups | medium | open |
| [#1341](https://github.com/Lu-Fi/openimp/issues/1341) | T32/T33 oimp_awb_plus / oimp_gamma_plus / oimp_flicker_plus parity with T41 (module parameters, default = vendor) | low | open |
| [#1322](https://github.com/Lu-Fi/openimp/issues/1322) | [T32/T33] ISP per-frame work costs 2-5x the vendor CPU (scalar C ports of the vendor MXU2 SIMD LCE/AWB/AE); Release-1 gate item | medium | open |
| [#1228](https://github.com/Lu-Fi/openimp/issues/1228) | [T32] unplanned restart (PC __delay) during a tx_isp_t32 runtime reload ~90 s after boot | medium | open |
| [#1219](https://github.com/Lu-Fi/openimp/issues/1219) | [T32] IVDC direct mode: device proof on the PRJ007 module (QEMU only so far) | low | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#2222](https://github.com/Lu-Fi/openimp/issues/2222) | [T32/T33] Public imp_encoder.h not vendor-equal: SuperFrmCfg 20 vs 24 bytes, ROI prototypes, 21 types and 50 prototypes missing (E3-15) | 2026-12-25 |
| [#2232](https://github.com/Lu-Fi/openimp/issues/2232) | [T23/T32/T40/T41] OSD: one failed /dev/ipu open or 10 IPU errors switch covers and pictures off until restart; /dev/ipu never closed (O-10) | 2026-12-25 |
| [#1847](https://github.com/Lu-Fi/openimp/issues/1847) | [T32] GSM histogram RAM is read before the read port is armed: t32_gsm_read_ram defers the 0x201 writes (vendor tisp_gsm_read_ram writes first) | 2026-12-25 |
| [#1839](https://github.com/Lu-Fi/openimp/issues/1839) | [T32] t32_event_push dereferences NULL on a never-initialised channel, vendor tisp_event_push returns 0 | 2026-12-25 |
| [#1808](https://github.com/Lu-Fi/openimp/issues/1808) | [T32] SetISPCSCAttr is stored only: no CSC / BCSH / CLM refresh, user CSC mode 6 limits (register 0x10054) never computed | 2026-12-25 |
| [#2202](https://github.com/Lu-Fi/openimp/issues/2202) | [T32] oracle gate runs t33_binoracle/t32-clmcsc71 against the oracle module 3de22982 instead of the shipped 71bfc866 (block red on old and new) | 2026-12-25 |
| [#2210](https://github.com/Lu-Fi/openimp/issues/2210) | [T32/T33] encoder lock order inversion enc_lock <-> e1_lock: frame sink (EncPadOn) vs every E1 API call -> full encoder hang | 2026-12-25 |
| [#1872](https://github.com/Lu-Fi/openimp/issues/1872) | [T32] tests: t32-lcetcs binoracle mutations 4-9 stale after the #539 named-field commit; check_t32_mutstale skips file/from/to confs | 2026-12-24 |
| [#1805](https://github.com/Lu-Fi/openimp/issues/1805) | [T32] tests: t32_bcsh_oracle / t32_bcshf_oracle red on next in reference mode (mismatches since the #1321 CSC API change) | 2026-12-24 |
| [#1804](https://github.com/Lu-Fi/openimp/issues/1804) | [T32] tests: t32_oracle sed mutations stale again on next (104 lines in 27 confs; suite SKIPs without the reference C) | 2026-12-24 |
| [#1617](https://github.com/Lu-Fi/openimp/issues/1617) | [T10/T20/T21/T32] open ch0 RTSP frame rate 6-17 % below the vendor under 3-client load (light-box stab rows, re-rated by #1615) | 2026-12-22 |
| [#1335](https://github.com/Lu-Fi/openimp/issues/1335) | T32/T33 oimp_ae_plus ae_speed parity with T41 (module parameter, default = vendor) | 2026-12-21 |
| [#1445](https://github.com/Lu-Fi/openimp/issues/1445) | [T32] check #1442 class: IVDC JPEG channel holding the encoder group (T33 fix is T33-only) | 2026-12-20 |
| [#1516](https://github.com/Lu-Fi/openimp/issues/1516) | [T32/T33] review follow-ups: DQBUF ts/seq read after unlock, misc devices before hw init, MEMORY_MALLOC order WARN, T33 per-frame pf_kick | 2026-12-18 |
| [#1514](https://github.com/Lu-Fi/openimp/issues/1514) | [T32/T33] /dev/isp-m0 has no open state machine (vendor: -1 when tuning not OPEN, second opener rejected) | 2026-12-18 |
| [#1513](https://github.com/Lu-Fi/openimp/issues/1513) | [T32/T33] unbounded while(!t32_hw_msca_pop_done()) loop in the hard IRQ (WDT reset if the FIFO state bit hangs) | 2026-12-18 |
| [#1512](https://github.com/Lu-Fi/openimp/issues/1512) | [T32/T33] stream-off / last close stop only AE/AWB works; AF and LCE works run until rmmod and read registers after the clock gate | 2026-12-18 |
| [#1500](https://github.com/Lu-Fi/openimp/issues/1500) | [T32/T33] private_gpio_free has an extra gpio_is_valid check that is not in the vendor and not documented as beyond vendor | 2026-12-16 |
| [#1470](https://github.com/Lu-Fi/openimp/issues/1470) | [T32] 72 h soak .136: unexpected reset at 71.1 h (2026-12-15 08:22 CET), no oops, metrics flat before | 2026-12-16 |
| [#1492](https://github.com/Lu-Fi/openimp/issues/1492) | [T32/T33] register-list pages still written uncached; vendor keeps lists cached and syncs in cfg_trig (follow-up of #1474 item 3B) | 2026-12-15 |

Plus 12 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T32](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT32).

Generated 2026-12-25 from GitHub labels.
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
