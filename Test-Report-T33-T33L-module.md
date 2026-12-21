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
| [#1614](https://github.com/Lu-Fi/openimp/issues/1614) | [runner] lb_run.sh ignores LB_STATUS_OWNER: own planned STATUS line passes lb_chain but stops the run | low | open |
| [#1557](https://github.com/Lu-Fi/openimp/issues/1557) | [T33] light box 5000 K: H.264 encoder PSNR worse than the vendor (FixQP 25, CBR 1000/2000, enc picture drift) in gate cycle 7 | high | open |
| [#1511](https://github.com/Lu-Fi/openimp/issues/1511) | [T33] light-box runner: health ping misses (ICMP redirect on the host route) void enc rows as camera-unhealthy on both stacks | low | open |
| [#1510](https://github.com/Lu-Fi/openimp/issues/1510) | Runner: CPU busy rows are tick-sampled and alias with the frame rate (2..38 % for one load); add fixed-work load row | medium | open |
| [#1506](https://github.com/Lu-Fi/openimp/issues/1506) | [T33] light-box runner: host suspend voided gate run r1215a (no sleep inhibitor in lb_chain/lb_run) | low | open |
| [#1453](https://github.com/Lu-Fi/openimp/issues/1453) | [T32/T33] binary oracle: 182/184 T33 and 699 T32 functions get no vendor counterpart (name alias rules do not map), so the per-function oracle proves nothing there | medium | open |
| [#1359](https://github.com/Lu-Fi/openimp/issues/1359) | [T32/T33] SetFaceAwb only stores a copy, the AWB never gets the face zone (vendor tisp_awb_api_set_face) | low | open |
| [#1358](https://github.com/Lu-Fi/openimp/issues/1358) | [T23/T32/T33] other AE / tuning attributes set before the AE attach may be lost (same gap class as anti-flicker #1357) | medium | open |
| [#1342](https://github.com/Lu-Fi/openimp/issues/1342) | [T32/T33] AWB ct detection: MXU2 candidate refinement like the vendor + cheaper scalar axis lookups | medium | open |
| [#1341](https://github.com/Lu-Fi/openimp/issues/1341) | T32/T33 oimp_awb_plus / oimp_gamma_plus / oimp_flicker_plus parity with T41 (module parameters, default = vendor) | low | open |
| [#1335](https://github.com/Lu-Fi/openimp/issues/1335) | T32/T33 oimp_ae_plus ae_speed parity with T41 (module parameter, default = vendor) | low | open |
| [#524](https://github.com/Lu-Fi/openimp/issues/524) | T33: AOV (RISC-V VIC hand-over) not ported - deferred by user decision | low | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#1516](https://github.com/Lu-Fi/openimp/issues/1516) | [T32/T33] review follow-ups: DQBUF ts/seq read after unlock, misc devices before hw init, MEMORY_MALLOC order WARN, T33 per-frame pf_kick | 2026-12-18 |
| [#1514](https://github.com/Lu-Fi/openimp/issues/1514) | [T32/T33] /dev/isp-m0 has no open state machine (vendor: -1 when tuning not OPEN, second opener rejected) | 2026-12-18 |
| [#1513](https://github.com/Lu-Fi/openimp/issues/1513) | [T32/T33] unbounded while(!t32_hw_msca_pop_done()) loop in the hard IRQ (WDT reset if the FIFO state bit hangs) | 2026-12-18 |
| [#1512](https://github.com/Lu-Fi/openimp/issues/1512) | [T32/T33] stream-off / last close stop only AE/AWB works; AF and LCE works run until rmmod and read registers after the clock gate | 2026-12-18 |
| [#1509](https://github.com/Lu-Fi/openimp/issues/1509) | [T33] /proc/jz/isp/isp-m0 read costs 40 ms (list compare on every read): 2 CPU points in the day/night reader | 2026-12-16 |
| [#1500](https://github.com/Lu-Fi/openimp/issues/1500) | [T32/T33] private_gpio_free has an extra gpio_is_valid check that is not in the vendor and not documented as beyond vendor | 2026-12-16 |
| [#1495](https://github.com/Lu-Fi/openimp/issues/1495) | [T33] IMP_ISP_Tuning scaler level control only stores a copy: no level check, no -1, scaler never programmed (vendor tisp_set_scaler_level_control_set) | 2026-12-15 |
| [#1492](https://github.com/Lu-Fi/openimp/issues/1492) | [T32/T33] register-list pages still written uncached; vendor keeps lists cached and syncs in cfg_trig (follow-up of #1474 item 3B) | 2026-12-15 |
| [#1489](https://github.com/Lu-Fi/openimp/issues/1489) | [T32/T33] AWBG/DG register lists run every frame even without a change (15.5 vs vendor 12 ISP IRQ entries per frame) | 2026-12-15 |
| [#1499](https://github.com/Lu-Fi/openimp/issues/1499) | [T33] proc AWB Info: AWBGlobal R/G B/G differ from the vendor print (vendor shows the weighted gains) | 2026-12-15 |
| [#1498](https://github.com/Lu-Fi/openimp/issues/1498) | [T33] tisp_tmo_s0s1_overflow_process (ISP overflow error path of lib_tisp_intp_handler) not ported | 2026-12-15 |
| [#1494](https://github.com/Lu-Fi/openimp/issues/1494) | [T33] per-frame TMO (tisp_tmo_interrupt_static / tmo_soft_process) not ported: mid/high greys 2-3 % darker than the vendor at 5000 K | 2026-12-15 |
| [#1488](https://github.com/Lu-Fi/openimp/issues/1488) | [T32/T33] AWB run state allocated with vzalloc (vendor kmalloc 0x38e20): TLB cost per frame | 2026-12-15 |
| [#1486](https://github.com/Lu-Fi/openimp/issues/1486) | [T32/T33] t33_gr_commit: 1024 uncached loads with IRQs off (~0.25 ms) plus udelay poll up to 2 ms | 2026-12-15 |
| [#1477](https://github.com/Lu-Fi/openimp/issues/1477) | [T32/T33] defog work on system_wq holds t33_gr_lock ~0.9 ms against AE events (vendor: own event queue) | 2026-12-15 |
| [#1476](https://github.com/Lu-Fi/openimp/issues/1476) | [T32/T33] AWB per-frame kmalloc(GFP_KERNEL) in the ordered event worker; failure not counted (vendor does not allocate) | 2026-12-15 |
| [#1475](https://github.com/Lu-Fi/openimp/issues/1475) | [T32/T33] dpf/lcepf stop runs after iounmap(isp_base) and kfree(tisp_w) in t33_mod_free: possible oops on rmmod | 2026-12-15 |
| [#1474](https://github.com/Lu-Fi/openimp/issues/1474) | [T32/T33] per-frame LCE/AE/register-list paths access curves and lists word by word through uncached KSEG1 (vendor: cached kmalloc + dma cache sync) | 2026-12-15 |
| [#1469](https://github.com/Lu-Fi/openimp/issues/1469) | [T33] AWB gray R/G +0.027 vs vendor at 5000 K in the light box (B/G equal) | 2026-12-15 |
| [#1490](https://github.com/Lu-Fi/openimp/issues/1490) | [T32/T33/T41] DQBUF retries on -ERESTARTSYS like the vendor: a killed consumer can wedge the ISP until reboot (same class as T23 #1485) | 2026-12-15 |

Plus 12 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T33](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT33).

Generated 2026-12-21 from GitHub labels.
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
