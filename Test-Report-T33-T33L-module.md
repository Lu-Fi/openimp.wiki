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
| [#2179](https://github.com/Lu-Fi/openimp/issues/2179) | [T32/T33] tuning: frame-done wait control 0x8000091 sleeps with t32_tc_lock held (blocks every tuning control); wait unit ms vs vendor jiffies | medium | open |
| [#2178](https://github.com/Lu-Fi/openimp/issues/2178) | [T33] ISP soft reset after the stop ack uses the T32 SRBC sequence (sub-us pulse, stop released first); T33 vendor holds reset 2 ms with stop asserted | medium | open |
| [#2177](https://github.com/Lu-Fi/openimp/issues/2177) | [T33] VIC hold release after flip / bin switch always writes 0x4440; the T33 vendor writes 0x4410 for sensor data type 2 (like T32) | medium | open |
| [#2176](https://github.com/Lu-Fi/openimp/issues/2176) | [T32/T33] CSI D-PHY reset / shutdown not per stream like the vendor; T32 init / exit touch ISP registers while the block is gated; clock enable failure ignored | medium | open |
| [#2175](https://github.com/Lu-Fi/openimp/issues/2175) | [T32/T33] sensor object lifetime: sensor rmmod while streaming does not stop the stream, proc show / sensor getters read it without core.lock, last-close race | medium | open |
| [#2174](https://github.com/Lu-Fi/openimp/issues/2174) | [T32/T33] /dev/tx-isp STREAMON has no state gate (second STREAMON re-inits a live stream, STREAMON before S_INPUT); STREAMOFF leaves the frame channels marked streaming | medium | open |
| [#2173](https://github.com/Lu-Fi/openimp/issues/2173) | [T32/T33] frame channel GET_FORMAT returns an all-zero format and overwrites the stored channel format; SET_FORMAT computes no bytesperline / sizeimage | medium | open |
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
| [#1359](https://github.com/Lu-Fi/openimp/issues/1359) | [T32/T33] SetFaceAwb only stores a copy, the AWB never gets the face zone (vendor tisp_awb_api_set_face) | low | open |
| [#1358](https://github.com/Lu-Fi/openimp/issues/1358) | [T23/T32/T33] other AE / tuning attributes set before the AE attach may be lost (same gap class as anti-flicker #1357) | medium | open |
| [#1342](https://github.com/Lu-Fi/openimp/issues/1342) | [T32/T33] AWB ct detection: MXU2 candidate refinement like the vendor + cheaper scalar axis lookups | medium | open |
| [#1341](https://github.com/Lu-Fi/openimp/issues/1341) | T32/T33 oimp_awb_plus / oimp_gamma_plus / oimp_flicker_plus parity with T41 (module parameters, default = vendor) | low | open |
| [#524](https://github.com/Lu-Fi/openimp/issues/524) | T33: AOV (RISC-V VIC hand-over) not ported - deferred by user decision | low | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#2210](https://github.com/Lu-Fi/openimp/issues/2210) | [T32/T33] encoder lock order inversion enc_lock <-> e1_lock: frame sink (EncPadOn) vs every E1 API call -> full encoder hang | 2026-12-25 |
| [#1938](https://github.com/Lu-Fi/openimp/issues/1938) | [T33] security: bin path ioctls 0xc004542a/b do not bound sel: 136-byte kernel write / 127-byte read at a user-chosen offset (vendor too) | 2026-12-24 |
| [#1653](https://github.com/Lu-Fi/openimp/issues/1653) | [lightbox runner] oimpplus "switch acted" rows wrong on T33 (dn_vis dead but "acted", ae_speed=1 "never acted" but faster); dn_vis separation uses a stale figure | 2026-12-24 |
| [#1511](https://github.com/Lu-Fi/openimp/issues/1511) | [T33] light-box runner: health ping misses (ICMP redirect on the host route) void enc rows as camera-unhealthy on both stacks | 2026-12-24 |
| [#1506](https://github.com/Lu-Fi/openimp/issues/1506) | [T33] light-box runner: host suspend voided gate run r1215a (no sleep inhibitor in lb_chain/lb_run) | 2026-12-24 |
| [#1802](https://github.com/Lu-Fi/openimp/issues/1802) | delift_inventory counts the C types s8 / s16 casts and names like v0, s1 as MIPS registers (false machine class) | 2026-12-24 |
| [#1816](https://github.com/Lu-Fi/openimp/issues/1816) | [T33] LSC init: cell size with too many mesh columns left the block off (vendor falls back to 80 x 80 cells), t33_lsc_init | 2026-12-24 |
| [#1809](https://github.com/Lu-Fi/openimp/issues/1809) | [T33] CCM EV interpolation: knot distances divided unsigned (vendor: sign-extended 64-bit), tisp_ccm_interp_by_ev | 2026-12-24 |
| [#1806](https://github.com/Lu-Fi/openimp/issues/1806) | [T33] CLM user CSC mode: limits of register 0x10054 divided unsigned (vendor: signed), division by zero at coefficient 1.0 | 2026-12-24 |
| [#1790](https://github.com/Lu-Fi/openimp/issues/1790) | [T33] t33_binoracle run.sh: mutation lines with a / in the C text are split at the wrong place (12 lines apply another edit) | 2026-12-24 |
| [#1651](https://github.com/Lu-Fi/openimp/issues/1651) | [T33][OIMP Plus] gamma_ev_str: box EV range 400 .. 13000 keeps the strength at 255 .. 224 and the grey dE row has no direction | 2026-12-22 |
| [#1650](https://github.com/Lu-Fi/openimp/issues/1650) | [T33][OIMP Plus] awb_recover has no case on T33L cv2005 (still gate off in the bin, fired 0 with N = 1): cannot win in the box | 2026-12-22 |
| [#1652](https://github.com/Lu-Fi/openimp/issues/1652) | [T33][tests] t3x_alias_1453_check red on next: T33 name map not regenerated after the TMO / de-lift commits | 2026-12-21 |
| [#1335](https://github.com/Lu-Fi/openimp/issues/1335) | T32/T33 oimp_ae_plus ae_speed parity with T41 (module parameter, default = vendor) | 2026-12-21 |
| [#1640](https://github.com/Lu-Fi/openimp/issues/1640) | [T33 box] profile t33-cam122-box-1219 is stale after the fleet-1221 flash: vendor-pass timpsd v1.15.0 vs image timps 48b603c, open half blocked by stack-config guard | 2026-12-21 |
| [#1614](https://github.com/Lu-Fi/openimp/issues/1614) | [runner] lb_run.sh ignores LB_STATUS_OWNER: own planned STATUS line passes lb_chain but stops the run | 2026-12-21 |
| [#1557](https://github.com/Lu-Fi/openimp/issues/1557) | [T33] light box 5000 K: H.264 encoder PSNR worse than the vendor (FixQP 25, CBR 1000/2000, enc picture drift) in gate cycle 7 | 2026-12-21 |
| [#1516](https://github.com/Lu-Fi/openimp/issues/1516) | [T32/T33] review follow-ups: DQBUF ts/seq read after unlock, misc devices before hw init, MEMORY_MALLOC order WARN, T33 per-frame pf_kick | 2026-12-18 |
| [#1514](https://github.com/Lu-Fi/openimp/issues/1514) | [T32/T33] /dev/isp-m0 has no open state machine (vendor: -1 when tuning not OPEN, second opener rejected) | 2026-12-18 |
| [#1513](https://github.com/Lu-Fi/openimp/issues/1513) | [T32/T33] unbounded while(!t32_hw_msca_pop_done()) loop in the hard IRQ (WDT reset if the FIFO state bit hangs) | 2026-12-18 |

Plus 12 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T33](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT33).

Generated 2026-12-25 from GitHub labels.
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
