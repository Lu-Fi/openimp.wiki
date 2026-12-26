# Test report: T23 TP-Link Tapo C500 (T23N, sc2336p)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T23N, sensor sc2336p, Wi-Fi ATBM6012BX, flash 8 MB. 1 device tested. Audio / IR-cut / PTZ: not recorded here.

## Firmware

- Profile `tplink_tapo_c500_t23n_sc2336p_atbm6012bx`, kernel 3.10.14.

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only).

## Results

- Light box gate run 2026-11-30/12-01: 5000 K and 3000 K both better 6 (1 beyond vendor) / equal 134 / worse 0 ([5000 K report](https://lu-fi.github.io/openimp/lightbox/tapo-c500-t23-sc2336p-kajplats-gate-1130b-2026-11-30-5000.html), [3000 K report](https://lu-fi.github.io/openimp/lightbox/tapo-c500-t23-sc2336p-kajplats-gate-1130b-2026-11-30-3000.html)). Re-rated 2026-12-14: still pass, equal 138, worse 0. Gate counts are better / (of which beyond vendor) / equal / worse against the vendor stack in the same box. On 2026-12-14 the reports were re-rated under stricter rules ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)); the re-rated pages are linked where they differ. The gate is valid (`release.yaml` `lightbox_runs`).
- 72 h soak 2026-12-03..06 (72.3 h): 0 unplanned reboots, 0 oops.

## Issues (generated)

<!-- issues:begin -->
**Open**

| Issue | Title | Severity | State |
|---|---|---|---|
| [#2482](https://github.com/Lu-Fi/openimp/issues/2482) | [T20/T21/T23/T30] IMP_Encoder_PollingStream(chn, 0) returns at once; vendor waits without limit (follow-up of #2356) | medium | fix pending merge |
| [#2460](https://github.com/Lu-Fi/openimp/issues/2460) | [T23] driver: masks, ISP OSD and draw blocks are not written again at a channel start on the vendor frame path | medium | open |
| [#2445](https://github.com/Lu-Fi/openimp/issues/2445) | [T21/T23/T30/T33] rate control keeps a constant QP with GOP length 1 | low | open |
| [#2401](https://github.com/Lu-Fi/openimp/issues/2401) | [T30/T23] ISP review low findings I-64, I-65, OTX-I11: T30 NCU generated code proven by one synthetic bin only, T23 CCM comment, CCM 0x2000 decode | low | open |
| [#2386](https://github.com/Lu-Fi/openimp/issues/2386) | [T23] ivdc_slake_module is a stub: stock 0xc524 resets the state, runs core init and disables the clocks in reverse under the spin lock | medium | open |
| [#2304](https://github.com/Lu-Fi/openimp/issues/2304) | [T21/T23] K2-01 condition on T23 now exact: only a RUNNING channel talks to the driver, and only for a (F-02) | medium | open |
| [#2296](https://github.com/Lu-Fi/openimp/issues/2296) | [T23] The T23 vendor encoder codes the skip reference structures (at least H1M with long-term base (E2-16) | medium | open |
| [#2261](https://github.com/Lu-Fi/openimp/issues/2261) | [T23] refused Helix SetParam drops the previously accepted value from the replay cache (review E2-20) | low | open |
| [#2260](https://github.com/Lu-Fi/openimp/issues/2260) | [T23] native backend accepts SetGDRCfg/RequestGDR/SetChnInitQP/SetChangeRef/SetChnCrop with 0 but never codes them (review E2-19) | medium | open |
| [#2259](https://github.com/Lu-Fi/openimp/issues/2259) | [T23] Helix worker restart budget (8) never refills: 8 sporadic errors over a channel's life stop recovery (review E2-17) | medium | open |
| [#2199](https://github.com/Lu-Fi/openimp/issues/2199) | [T23] tx_isp_vin_activate_subdev takes no mutex (private_mutex_lock(NULL)); vendor locks vin + 232 (0x3bd8) | low | open |
| [#2114](https://github.com/Lu-Fi/openimp/issues/2114) | [T23] proposal: live AWB work does ~2300-4600 div64_u64 per run; fill the cluster weights only when ClusterEn, compute the per-zone weight once, div_u64 for 32-bit divisors | low | open |
| [#2113](https://github.com/Lu-Fi/openimp/issues/2113) | [T23] proposal: shorten IRQ-off windows: LSC LUT built under spin_lock_irqsave, MSCA curve generation + 3 KERN_WARNING under the MSCA lock, AWB stats IRQ double zone pass, isp-fs proc show under the done lock | low | open |
| [#2112](https://github.com/Lu-Fi/openimp/issues/2112) | [T23] proposal: delete the remaining dead lifted code (VIC/VIN/CSI lift ~1900 lines, unlinked stock AWB / CCM / AF / IQ fragments ~4500 lines) after the 539 chain lands | low | open |
| [#2111](https://github.com/Lu-Fi/openimp/issues/2111) | [T23] OUTSIDE-OPEN-STACK findings of the 2026-12-24 review (SDK sensors, vendor 3.10 soc-t23 base, profiles): tracking issue, no fix agents | medium | open |
| [#2110](https://github.com/Lu-Fi/openimp/issues/2110) | [T23] undocumented beyond-vendor / ABI rows: fail-closed IQ bin checks (AWB/LSC/CCM/CLM, file size), MDNS masks, 64-bit AWB distance sum, AF grid clamp, param perms 0 (vendor 0444), six missing exports | low | open |
| [#2109](https://github.com/Lu-Fi/openimp/issues/2109) | [T23] 3A / IQ value lows: CCM dp regs on bank switch, CCM blend rounding, GIB config_line[3], CSCCR fixed words, DMSC double latch, MSCA bin block unused, LSC gain flag never cleared, AWB sequence, WaitFrame flag | low | open |
| [#2108](https://github.com/Lu-Fi/openimp/issues/2108) | [T23] wrong or placeholder lifted bodies kept in live ops tables / fops (missing deref levels, stubs, word-scaled offsets, uninitialised ktime): no caller today, wrong as soon as anything is wired | low | open |
| [#2107](https://github.com/Lu-Fi/openimp/issues/2107) | [T23] guard / IRQ / stream-state lows: SET_FMT with queued buffers, unbounded vfp ISR polls, IVDC STREAMOFF IRQ mask, sticky IVDC geometry, snapraw vs bypass, stale flip state, 0644 bring-up switches | low | open |
| [#2106](https://github.com/Lu-Fi/openimp/issues/2106) | [T23] lifecycle / error-path lows: probe error paths leak IRQ + clocks (VIC/core/CSI/vfp), partial probe fails open, rmmod vs /proc readers, misc_register -EBUSY taken as success, core start errors only logged (STREAMON 0) | low | open |
| [#2105](https://github.com/Lu-Fi/openimp/issues/2105) | [T23] proof gaps: 121 of 308 reachable IQ/AE/ADR functions have no real proof ("~callee of a text guard" counted as proof), the linked AWB / AF / LSC and all IQ register packers have no vendor-vs-linked oracle, tiziano_adr_algorithm oracle is blind | medium | open |
| [#2104](https://github.com/Lu-Fi/openimp/issues/2104) | [T23] kernel 4.4.94 soc/t23 VPU lacks the 3.10.14 hardening 0097-0106 (open -EBUSY with lock held, 655 ms reset under irqsave, unchecked user pointers / phys reg window); Kconfig defaults T23 to 4.4.94 | medium | open |
| [#2103](https://github.com/Lu-Fi/openimp/issues/2103) | [T23] kernel 3.10.14 helix vpu_start: IVDC job time computed in 32-bit long (ts.tv_sec*1000): after 24.86 days uptime every IVDC job in direct modes 2/3 is cancelled with a printk per frame | medium | open |
| [#2102](https://github.com/Lu-Fi/openimp/issues/2102) | [T23] split flip (shvflip=1) on sc3336 / sc2331 / gc2083 / sc231hai / sc200ai: SDK set_vflip returns -1 on success, otx then also flips V in the MSCA (double flip = picture not flipped), resync fails at every stream-on | medium | open |
| [#2101](https://github.com/Lu-Fi/openimp/issues/2101) | [T23] MDNS reg 0x7a00 drops mdns_y_con_thres_intp (low byte always 0): vendor tisp_mdns_y_2d_param_cfg writes stren << 8 / thres (thres cleared only with isp_memopt=1) | medium | open |
| [#2100](https://github.com/Lu-Fi/openimp/issues/2100) | [T23] IQ fan-out (BCSH / CCM / CLM / gain writers) runs from three contexts under three different locks or none: custom-AE ioctl without t23_aelift_mutex, AWB work without a mutex, tuning ioctls under the tuning mutex (PREEMPT=y) | medium | open |
| [#2099](https://github.com/Lu-Fi/openimp/issues/2099) | [T23] live AWB outlier rejection: the mean-distance normaliser leaves the zone pixel weight out of the numerator (vendor Tiziano_Awb_Ct_Detect multiplies rgbg_dis * rgbg_wght * zone_pix_wgh) | medium | open |
| [#2098](https://github.com/Lu-Fi/openimp/issues/2098) | [T23] AWB zone weights have (almost) no effect: SetAwbZoneWeight (cid 0x08000010) writes the stock _awb_wght the live AWB never reads, and the live AWB uses its zone-weight mesh only in the distance normaliser, not in the two weighted means | medium | open |
| [#2097](https://github.com/Lu-Fi/openimp/issues/2097) | [T23] live (HLIL) AWB loads its tables once per module lifetime: day/night, custom mode, SwitchBin and a new sensor / IQ bin keep the first bin's AWB tables (vendor tiziano_awb_params_refresh reloads them) | medium | open |
| [#2096](https://github.com/Lu-Fi/openimp/issues/2096) | [T23] /proc/jz/isp/vin "r/w sen_reg" does raw I2C with a fixed 16-bit register address: on 8-bit-address sensors (gc2053, gc1084, jx*) a READ writes register 0x00; vendor calls the sensor's g_register / s_register | medium | open |
| [#2095](https://github.com/Lu-Fi/openimp/issues/2095) | [T23] clk_name / clka_name default to NULL, vendor defaults both to "mpll": without module parameters cgu_isp / cgu_vpu keep the boot parent; tx_isp_t23_clk.h justifies it with a wrong claim | medium | open |
| [#2094](https://github.com/Lu-Fi/openimp/issues/2094) | [T23] vendor frame path (frame_path=1, forced by fast_start=1) has none of the default-path safety guards: no rmem QBUF check, no MSCA geometry check, CPU write through a user physical address, GET_FMT stack bytes, REQBUFS short-alloc index | medium | open |
| [#2093](https://github.com/Lu-Fi/openimp/issues/2093) | [T23] IVDC direct mode: regtrace_t23_ivdc_free_ring keeps ring_n / ring_paddr, so the #800 ring guard accepts a freed ring and the IVDC DMA writes into freed pages | medium | open |
| [#2092](https://github.com/Lu-Fi/openimp/issues/2092) | [T23] regtrace_t23_vic_start_repaired: VIC reg 0x110 low half from attr+0x44 (vendor u16 attr+0x50), 0x114/0x118/0x11c/0x104/0x108 forced 0, SONY_MIPI value of reg 0x10 overwritten by 1 | medium | open |
| [#2091](https://github.com/Lu-Fi/openimp/issues/2091) | [T23] CSI / VIC / ISP core / IVDC clocks stay on from the first STREAMON until rmmod (vendor tx_isp_release slakes every subdev); the lifted CSI slake hook that a fix would wire loops forever | medium | open |
| [#2090](https://github.com/Lu-Fi/openimp/issues/2090) | [T23] /dev/tx-isp, /dev/framechanN and /dev/isp-m0 answer vendor commands with rc 0 and no effect: SetFrameDrop/GetFrameDrop, default bin path, S_INPUT, REGISTER_SENSOR struct, GET_FMT/SET_DEPTH/QUERYBUF, unknown commands | medium | open |
| [#2089](https://github.com/Lu-Fi/openimp/issues/2089) | [T23] runtime SetSensorFPS does not reach the lifted stock AE: oem_sensor_ctrl / oem_sensor_info (fps, VTS, it min/max) and the deflicker LUT stay on the stream-start rate (vendor tisp_set_fps updates them) | high | open |
| [#2088](https://github.com/Lu-Fi/openimp/issues/2088) | [T23] sensor unbind leaves regtrace_t23_source_sensor_configured set and the sensor attr pointers cached in CSI/VIC/core: next STREAMON after rmmod of the sensor reads freed module memory | high | open |
| [#2087](https://github.com/Lu-Fi/openimp/issues/2087) | [common] Plus feature state (flicker 12.9 KiB, AWB t1x / gwfb, dn_vis apical) is static BSS while off: allocate on first enable | low | open |
| [#2082](https://github.com/Lu-Fi/openimp/issues/2082) | [T23/T32/T33] sinfo i2c_adapter reads a wrong word: T23 uses the 4.4 offset 0x190 on 3.10 (nr at 0xe0), T32/T33 apply a sensor-relative offset to client->adapter | medium | open |
| [#1680](https://github.com/Lu-Fi/openimp/issues/1680) | [T41/T23/T32] remaining VPU waits that never end: T41 Radix + channel wait on -ERESTARTSYS, T23 helix BSFULL timeout retry loop (#1612 follow-up) | - | open |
| [#1612](https://github.com/Lu-Fi/openimp/issues/1612) | [T23/T32/3.10/5.15] VPU (Helix/Radix) waits restart on -ERESTARTSYS: a killed streamer with a hung job spins in the kernel (T41 fixed in #1278) | - | open |
| [#1508](https://github.com/Lu-Fi/openimp/issues/1508) | [T23] lifted ADR calls registers through LD_dispatch at 416 sites (same per-frame cost pattern as T21 #1482) | low | open |
| [#1491](https://github.com/Lu-Fi/openimp/issues/1491) | [T21/T23] ADR deep oracles: trap zeroes v1, every prep stops (oracle compared nothing) | low | open |
| [#1467](https://github.com/Lu-Fi/openimp/issues/1467) | [T23/T40/T41] vendor-live functions that are dead in our driver (possible missing features): tisp_core_switch_bin, JZ_Isp_Awb, tisp_ae_sec_*, tisp_awb_main_sel_en, tisp_adr_sec_init, tisp_gsm_sec_long_process_api, tisp_data_info_get | low | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#2474](https://github.com/Lu-Fi/openimp/issues/2474) | [T23/T31/T32/T33] ISP masks are cut to the crop size although the crop next to a scaler is dropped (fix of #2453 without effect) | 2026-12-26 |
| [#2456](https://github.com/Lu-Fi/openimp/issues/2456) | [T31] ISP privacy masks (SetMask) are gone after IMP_ISP_DisableSensor + EnableSensor in one session, nothing says so | 2026-12-26 |
| [#2481](https://github.com/Lu-Fi/openimp/issues/2481) | [T23/T40/T41] OSD: a picture as wide as a 1080 or 360 wide (rotated) frame is not drawn: x position wraps to 0xfffffff8 | 2026-12-26 |
| [#2439](https://github.com/Lu-Fi/openimp/issues/2439) | [T23] sub streams at heights like 350 or 270: the last 6 lines repeat the line above | 2026-12-26 |
| [#2438](https://github.com/Lu-Fi/openimp/issues/2438) | [T21/T23] H.264 P pictures: the vendor feeds the mean motion of the last picture into 0x5007c, OpenIMP writes 0 | 2026-12-26 |
| [#2444](https://github.com/Lu-Fi/openimp/issues/2444) | [T21/T23] VBR / SMART: the bit budget of a very long GOP overflows, the channel uses less than half of its rate | 2026-12-26 |
| [#2429](https://github.com/Lu-Fi/openimp/issues/2429) | [T23] H.264: VPU hangs on P pictures at heights that are no multiple of 8; list without the reference ring differs from vendor 1.3.0 | 2026-12-26 |
| [#2379](https://github.com/Lu-Fi/openimp/issues/2379) | [T20/T21/T23/T30] E2 review low findings E2-29..33: radix cmdlist capacity check after write, T23 JPEG retry undocumented, t20_hs_apply half-switched SPS, list-value oracle, leftovers | 2026-12-26 |
| [#2313](https://github.com/Lu-Fi/openimp/issues/2313) | [T23/T31] IMPFSChnAttr.fcrop (T31/T23 header field) is ignored: SET_FMT always carries fcrop_enable=0 (K-03) | 2026-12-25 |
| [#2239](https://github.com/Lu-Fi/openimp/issues/2239) | [T23] tx_isp_csi_slake_subdev: clock disable loop never ends, state 4 calls tx_isp_video_s_stream (vendor 0x5894: signed countdown, csi_video_s_stream) | 2026-12-25 |
| [#2198](https://github.com/Lu-Fi/openimp/issues/2198) | [T23] tx_isp_csi_activate_subdev enables only ceil(clk_num/4) clocks: byte offset compared with the clock count (vendor 0x57e0) | 2026-12-25 |
| [#2200](https://github.com/Lu-Fi/openimp/issues/2200) | [T23] tx_isp_csi_activate_subdev locks a mutex at csi_dev + 0x4c0, 884 bytes behind the 332-byte CSI device (vendor: + 0x130) | 2026-12-25 |
| [#2283](https://github.com/Lu-Fi/openimp/issues/2283) | [T23/T31] HW_Encoder_Encode_Software writes a synthetic grey Baseline 3.1 stream (the comment at (E1a-04) | 2026-12-25 |
| [#2295](https://github.com/Lu-Fi/openimp/issues/2295) | [T21/T23] T21 1.0.33 jzm_enc_api_nofpic_t21.o: the code at .so 0x93d60/0x941a8/0x941e0 is h264_get_mb_qp (E2-10) | 2026-12-25 |
| [#1358](https://github.com/Lu-Fi/openimp/issues/1358) | [T23/T32/T33] other AE / tuning attributes set before the AE attach may be lost (same gap class as anti-flicker #1357) | 2026-12-25 |
| [#2232](https://github.com/Lu-Fi/openimp/issues/2232) | [T23/T32/T40/T41] OSD: one failed /dev/ipu open or 10 IPU errors switch covers and pictures off until restart; /dev/ipu never closed (O-10) | 2026-12-25 |
| [#2211](https://github.com/Lu-Fi/openimp/issues/2211) | [T21/T23/T30/T31] IMP_AO_Enable without IMP_AO_SetPubAttr divides by zero (fragment 0) -> SIGFPE | 2026-12-25 |
| [#1775](https://github.com/Lu-Fi/openimp/issues/1775) | [T23] lifted tisp_s_mdns_ratio: wrong source offset (tparams + 0x1830) and an endless loop (pointer-typed counter) | 2026-12-24 |
| [#1772](https://github.com/Lu-Fi/openimp/issues/1772) | [T23] lifted sensor REGISTER (VIN ioctl 0x2000000): list_add_tail with the new prev and a signed IS_ERR test | 2026-12-24 |
| [#1678](https://github.com/Lu-Fi/openimp/issues/1678) | [T23] lifted RELEASE_SENSOR (subdev_sensor_ops_ioctl 0x2000001): endless list walk, mutex kept on error, wrong return and fall-through | 2026-12-24 |

Plus 29 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T23](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT23).

Generated 2026-12-26 from GitHub labels.
<!-- issues:end -->

## OIMP Plus (generated)

<!-- plus:begin -->
| Feature | What it does | On this SoC | Default | Proof |
|---|---|---|---|---|
| oimp_ae_plus | faster, overshoot-free auto exposure | kernel: `ae_speed` | 0 | not yet measured in the box |
| oimp_awb_plus | gray-world / hold-last fallback, EV blend, saturation weighting, recover | kernel: `awb_sat_weight`, `awb_gw_fallback`, `awb_ev_blend` | 0 | not yet measured in the box |
| oimp_gamma_plus | brightness-dependent gamma strength (EV knots) | kernel: `gamma_ev_knot`, `gamma_ev_str` | off (identity) | not yet measured in the box |
| oimp_flicker_plus | mains-flicker detector, optional automatic anti-flicker | kernel: `ae_flicker_detect`, `antiflicker_auto` | 0 | not yet measured in the box |
| oimp_dn_plus | visible-light figure for the day/night decision (observer only) | kernel: `dn_vis` | 0 | not yet measured in the box |
| oimp_mix_plus | blends several illuminants in a mixed-light scene | no | - | - |

Availability is read from the open-tx-isp driver code (`git grep` on `next`), so a switch is listed only when this SoC's driver has it. Default 0 / off = vendor behaviour unless shown; every switch can be set back at runtime (sysfs). Features without a Plus ON vs OFF box phase are not listed as wins. Source: open-tx-isp `docs/BEYOND_VENDOR.md`, OpenIMP light-box reports.

Generated 2026-12-21 from the OIMP Plus feature table.
<!-- plus:end -->

## Adaptations made

- sc2336p flip applied at sensor init ([`bbcaafd6b`](https://github.com/Lu-Fi/thingino-firmware/commit/bbcaafd6b)), merged. Why: shvflip on T23 sc2336p was not applied.
- Driver fixes found on this model: [#1061](https://github.com/Lu-Fi/openimp/issues/1061), [#1062](https://github.com/Lu-Fi/openimp/issues/1062) (open-tx-isp, merged).

## Not tested

- Kernel 7.x.

**Date of the evidence:** 2026-11-30..2026-12-06
