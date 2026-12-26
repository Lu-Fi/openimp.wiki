# Test report: T21 Victure PC420 (T21N, jxf23)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T21N, sensor jxf23, Ethernet + Wi-Fi RTL8188FTV, flash 8 MB, RAM about 41 MB. 2 devices tested (one open-stack twin, one used as vendor reference image for a month, then open stack). Audio / IR-cut: not recorded here.

## Firmware

- Profile `victure_pc420_t21n_jxf23_eth+rtl8188ftv`, kernel 3.10.14.

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only). A vendor-stack image (vendor libimp 1.0.33 + vendor tx-isp) ran on the second device for a period as the true vendor reference.

## Results

- Light box gate run 2026-11-23/24: 5000 K better 12 (30 beyond vendor) / equal 107 / worse 0, 3000 K 13 / 30 / 105 / 0 ([5000 K report](https://lu-fi.github.io/openimp/lightbox/victure-pc420-t21n-jxf23-kajplats-1123-2026-11-24-5000.html), [3000 K report](https://lu-fi.github.io/openimp/lightbox/victure-pc420-t21n-jxf23-kajplats-1123-2026-11-24-3000.html)). Re-rated 2026-12-14: worse 1 per temperature (FixQP 25 blocking flag row), gate revoked ([5000 K re-rated](https://lu-fi.github.io/openimp/lightbox/victure-pc420-t21n-jxf23-kajplats-1123-2026-11-24-5000-rerated-1214.html)). Gate counts are better / (of which beyond vendor) / equal / worse against the vendor stack in the same box. On 2026-12-14 the reports were re-rated under stricter rules ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)); the re-rated pages are linked where they differ.
- 72 h soak 2026-12-06..09 (72.3 h): 0 unplanned reboots, 0 oops, on a diagnostic image ([#1083](https://github.com/Lu-Fi/openimp/issues/1083)).

## Issues (generated)

<!-- issues:begin -->
**Open**

| Issue | Title | Severity | State |
|---|---|---|---|
| [#2482](https://github.com/Lu-Fi/openimp/issues/2482) | [T20/T21/T23/T30] IMP_Encoder_PollingStream(chn, 0) returns at once; vendor waits without limit (follow-up of #2356) | medium | fix pending merge |
| [#2463](https://github.com/Lu-Fi/openimp/issues/2463) | [T21] ISR reads one done entry per interrupt on channels 0-2: a stall longer than one frame can halve the frame rate for good | medium | open |
| [#2445](https://github.com/Lu-Fi/openimp/issues/2445) | [T21/T23/T30/T33] rate control keeps a constant QP with GOP length 1 | low | open |
| [#2424](https://github.com/Lu-Fi/openimp/issues/2424) | [T21] five de-lift guards (adr_fpga, awb_ctdet, aeleaf, fxdiv, fxmult) are not wired in tests/Makefile in chain step 1 | low | open |
| [#2304](https://github.com/Lu-Fi/openimp/issues/2304) | [T21/T23] K2-01 condition on T23 now exact: only a RUNNING channel talks to the driver, and only for a (F-02) | medium | open |
| [#2204](https://github.com/Lu-Fi/openimp/issues/2204) | T21 ho1224_t21_check fails on the T21 review tip: configs became a static const struct (oracle needs the symbol) | medium | open |
| [#2087](https://github.com/Lu-Fi/openimp/issues/2087) | [common] Plus feature state (flicker 12.9 KiB, AWB t1x / gwfb, dn_vis apical) is static BSS while off: allocate on first enable | low | open |
| [#1999](https://github.com/Lu-Fi/openimp/issues/1999) | [T21] proposal: one const table {id, pointer, size, refresh} + generic get/set instead of 20 hand-written *_param_array_get/set switch functions (~2300 lines, home of every table slip found) | low | open |
| [#1998](https://github.com/Lu-Fi/openimp/issues/1998) | [T21] proposal: soc_vpu flushes a fixed 1 MiB (32768 cache-line ops) per encode job on kernel 3.10.14: measure, then flush only the used descriptor chain | low | open |
| [#1997](https://github.com/Lu-Fi/openimp/issues/1997) | [T21] proposal: tuning-bin loader does an order-5 kmalloc (121 kB) at every tisp_init; on a fragmented 64 MB board the driver silently runs compiled-in defaults | low | open |
| [#1996](https://github.com/Lu-Fi/openimp/issues/1996) | [T21] proposal: measure and cut the IRQ-off time of the T21 event thread (AE/AWB/ADR/defog/LSC callbacks and ~260 register writes per gain step run with IRQs off; AWB statistics still unpacked at night) | low | open |
| [#1995](https://github.com/Lu-Fi/openimp/issues/1995) | [T21] proposal: msleep(1)/msleep(2) polling at HZ=100 costs 10-20 ms per round: channel stop, ISP reset and helix reset waits are 10x slower than written, timeouts 10x longer | low | open |
| [#1994](https://github.com/Lu-Fi/openimp/issues/1994) | [T21] proposal: ADR statistics IRQ matches slots in 0x1000 steps although four 2 KiB slots are programmed 0x800 apart: only slots 0 and 2 are ever unpacked (vendor-equal) | low | open |
| [#1993](https://github.com/Lu-Fi/openimp/issues/1993) | [T21] oracle tooling gaps: param table specs draw the id as random u32 (switch bodies never run), nightly marks the whole T21 unit UNGEN since 12-23, stale DEVIATION rows never triaged, exp2 spec draws out-of-domain inputs | low | open |
| [#1992](https://github.com/Lu-Fi/openimp/issues/1992) | [T21] lift leftovers for the de-lift queue: 914 unused locals in tx_isp_unlocked_ioctl, raw offsets next to view structs, dead branches, kernel pointers in int32_t, IRQ name read as first word of pdev | low | open |
| [#1991](https://github.com/Lu-Fi/openimp/issues/1991) | [T21] undocumented deviations from the stock ko: BEYOND_VENDOR rows missing for framechan poll / O_NONBLOCK / DQBUF on signal / qbuf_guard / errno changes, GetExpr, total gain, netlink length checks, fps den 0, defog divisor 0 | low | open |
| [#1990](https://github.com/Lu-Fi/openimp/issues/1990) | [T21] small 3A / tuning lows: netlink socket released with sock_release, refused anti-flicker value still stored, max-again clamp races the AE event thread, two locks for tisp_ae_hist_last | low | open |
| [#1989](https://github.com/Lu-Fi/openimp/issues/1989) | [T21] error prints with wrong arguments: function name passed as format (3 sites), printk called with level 2 as format (mdns get/set), line and id swapped (5 sites) | low | open |
| [#1988](https://github.com/Lu-Fi/openimp/issues/1988) | [T21] netlink tuning (protocol 23): setters copy fixed block sizes without checking the payload length, no capability check, register offset unbounded; tuning-bin counts used as loop bounds unchecked (vendor-equal) | low | open |
| [#1987](https://github.com/Lu-Fi/openimp/issues/1987) | [T21] two callers hand tisp_event_push an 8-word array although it reads words 4..11 (16 bytes read past the array) | low | open |
| [#1986](https://github.com/Lu-Fi/openimp/issues/1986) | [T21] lifecycle lows: clock-enable leak after a failed activate, globe_ispdev left dangling after a failed probe, tuning node usable after the core was slaked, CSC guard open after the first session | low | open |
| [#1985](https://github.com/Lu-Fi/openimp/issues/1985) | [T21] ISR error counters (isp_err*, isp_overflow, isp_breakfrm) and the 'debug :' line of /proc/jz/isp/isp-m0 are missing; isp_fifostatus[] is a shadow array nobody writes | low | open |
| [#1984](https://github.com/Lu-Fi/openimp/issues/1984) | [T21] eight small deviations from the vendor ko in core paths: link-pad name compare matches prefixes, errno values, STREAMON bit order, S_FMT strictness, gain width, proc parser over-read | low | open |
| [#1983](https://github.com/Lu-Fi/openimp/issues/1983) | [T21] tiziano_gib_lut_init is never cleared: gib registers 0x408 / 0x40c are written once per module load although every tisp_init soft-resets the ISP (vendor-equal, needs device proof) | low | open |
| [#1982](https://github.com/Lu-Fi/openimp/issues/1982) | [T21] profile checks (UNSURE): sc2235 probe reprograms VPLL and never puts the handle; wansview_q6 defconfig has an unquoted BR2_SENSOR_1_NAME | low | open |
| [#1981](https://github.com/Lu-Fi/openimp/issues/1981) | [T21] kernel 3.10.14 low findings: IPU GET_PBUFF memset(NULL) after a failed kmalloc, soc_vpu TLB ioctl slips, helix /proc param over-read, wdt_control/wdt_time proc writers use the seq_file as wdt state | low | open |
| [#1980](https://github.com/Lu-Fi/openimp/issues/1980) | [T21] helix __vpu_reset and the ISP reset do unlocked read-modify-write on CPM_SRBC and write back a stale snapshot: an ISP stop request can be erased (vendor-equal) | low | open |
| [#1979](https://github.com/Lu-Fi/openimp/issues/1979) | [T21] SetSensorFPS with a zero low word (e.g. den 0x10000) divides by zero in the T21 sensor drivers (kernel oops); 32-bit overflow for fractional rates; no check on the ISP forward path | medium | open |
| [#1978](https://github.com/Lu-Fi/openimp/issues/1978) | [T21] seven shipped T21 sensor drivers request reset/pwdn GPIOs on every registration and free them unconditionally in remove (fixed only for jxf23 by SDK patch 0005) | medium | open |
| [#1977](https://github.com/Lu-Fi/openimp/issues/1977) | [T21] kernel 3.10.14: Ingenic clk refcount is unlocked; since patch 0011 the IPU (preemptible) and helix share the AHB1 gate: gate can end closed with count 1 (encoder/IPU stall) | medium | open |
| [#1976](https://github.com/Lu-Fi/openimp/issues/1976) | [T21] kernel oops on cleanup after a FAILED first sensor bring-up: core init(0) at state 2 runs tisp_deinit -> tisp_event_push on a never initialised event queue (vendor-equal) | medium | open |
| [#1975](https://github.com/Lu-Fi/openimp/issues/1975) | [T21] tisp_clm_param_array_get id 0x153 copies from the VALUE of tiziano_clm_lut_shift (missing &): kernel oops on a netlink tuning get | medium | open |
| [#1974](https://github.com/Lu-Fi/openimp/issues/1974) | [T21] tisp_sdns_param_array_set id 0xce refreshes SDNS with four bytes of the AE ROI weight table as gain key (vendor: sdns gain_old) | medium | open |
| [#1973](https://github.com/Lu-Fi/openimp/issues/1973) | [T21] netlink tuning path uses second, older copies of tiziano_ae_set_hardware_param / tiziano_deflicker_expt / tisp_ae_param_array_set that differ from the vendor | medium | open |
| [#1972](https://github.com/Lu-Fi/openimp/issues/1972) | [T21] AF statistics path is absent (vendor: af_interrupt_static on IRQ slot 19 -> Tiziano_af_fpga): GetAFMetrices / AF attr metric are constants | medium | open |
| [#1971](https://github.com/Lu-Fi/openimp/issues/1971) | [T21] tuning ioctl answers the AE zone getter (CID 0x8000030) with 0 without calling it: IMP_ISP_Tuning_GetAeZone returns an untouched buffer | medium | open |
| [#1970](https://github.com/Lu-Fi/openimp/issues/1970) | [T21] V4L2 bridge: DQBUF blocks under video->lock and ignores O_NONBLOCK (QBUF / STREAMOFF / close of another thread hang until a frame arrives) | medium | open |
| [#1969](https://github.com/Lu-Fi/openimp/issues/1969) | [T21] core IRQ line has no enabled flag: a doubled stream-off leaves disable depth 2 and the next stream gets no ISP interrupt (vendor-equal); disable_irq() called under a spinlock | medium | open |
| [#1968](https://github.com/Lu-Fi/openimp/issues/1968) | [T21] frame channel lacks three vendor ioctls: G_FMT 0x404c56c4, 0x800456c5, live crop/scaler 0xc04c56d6 (pad handlers exist but are unreachable) | medium | open |
| [#1967](https://github.com/Lu-Fi/openimp/issues/1967) | [T21] core ISR applies mirror/flip, day-night switch, CSC word and first_into on every interrupt (vendor: only on a ch0 frame-done with FIFO data) | medium | open |
| [#1966](https://github.com/Lu-Fi/openimp/issues/1966) | check_changed: t21 scope skips cross-SoC guards the gate runs (t23_param_own_check, T21 r2 gate red) | - | open |
| [#1921](https://github.com/Lu-Fi/openimp/issues/1921) | [tests] re-validation lists a function named __attribute__ (T21): four L_* functions of tx_isp_t21_adr_oem.inc share one row and have no verdict | low | open |
| [#1881](https://github.com/Lu-Fi/openimp/issues/1881) | [T21] subdev_sensor_ops_ioctl: S/G_REGISTER "no active sensor" print has the wrong line number; first vendor oracle lists the own deviations | low | open |
| [#1866](https://github.com/Lu-Fi/openimp/issues/1866) | [T21] CHANGELOG on next lists four de-lift entries whose code never landed (adr_fpga, Awb_Ct_Detect, defog, AE leaf) | low | open |
| [#1778](https://github.com/Lu-Fi/openimp/issues/1778) | T21: isp_vic_frd_show error-log loop bound unsigned (stock: signed i < err_all) | low | open |
| [#1773](https://github.com/Lu-Fi/openimp/issues/1773) | T21: __fill_v4l2_buffer returned 0 for buffer states other than QUEUED/ACTIVE/DONE/ERROR (stock returns the state) | low | open |
| [#1769](https://github.com/Lu-Fi/openimp/issues/1769) | [T21] three tparams directory pointers point at unrelated variables (adr_light_end, adr_gam_y, coc_kneepoint_pow) instead of the tables inside tparams | low | open |
| [#1697](https://github.com/Lu-Fi/openimp/issues/1697) | [T21] tisp_param_operate_process: get-array reply length wraps differently from the vendor ((uint16_t)len + 24 instead of (uint16_t)(len + 24)) | low | open |
| [#1692](https://github.com/Lu-Fi/openimp/issues/1692) | [T21] set AF attribute (control 0x8000042) is a no-op: lifted s_ctrl passes NULL to tisp_s_af_attr | low | open |
| [#1677](https://github.com/Lu-Fi/openimp/issues/1677) | [T21] OEM layer: 16 lifted isp_printf error-path calls dropped entirely (vendor warnings lost, cross #1373) | low | open |
| [#1491](https://github.com/Lu-Fi/openimp/issues/1491) | [T21/T23] ADR deep oracles: trap zeroes v1, every prep stops (oracle compared nothing) | low | open |
| [#1251](https://github.com/Lu-Fi/openimp/issues/1251) | [T21] PC420 WLAN: first join to the preferred AP rejected after reboot -f, falls back to second network | low | open |
| [#1249](https://github.com/Lu-Fi/openimp/issues/1249) | [T21] PC420 WLAN (8188fu): after a disconnect the station re-associates without authenticating, AP rejects it forever | medium | open |
| [#1248](https://github.com/Lu-Fi/openimp/issues/1248) | [T21] tisp_event_push: event free empty error (1895x in 4 h soak) before the .24 went silent | medium | open |
| [#1083](https://github.com/Lu-Fi/openimp/issues/1083) | [T21] Soak: silent WDT resets, CPU spinning in __delay (2 in 10 h on rl1b image) | high | open |
| [#874](https://github.com/Lu-Fi/openimp/issues/874) | timps: three RequestIDR in the first frames of a stream start give three IDR pictures (vendor-equal in libimp) | low | open |
| [#815](https://github.com/Lu-Fi/openimp/issues/815) | Light-box runner: ISP trace has no samples on the T21 vendor stack (aeresp) | - | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#2438](https://github.com/Lu-Fi/openimp/issues/2438) | [T21/T23] H.264 P pictures: the vendor feeds the mean motion of the last picture into 0x5007c, OpenIMP writes 0 | 2026-12-26 |
| [#2437](https://github.com/Lu-Fi/openimp/issues/2437) | [T21] H.264 command list: 0x30000 bit 18 (picture width <= 528) of the vendor is missing | 2026-12-26 |
| [#2343](https://github.com/Lu-Fi/openimp/issues/2343) | [OpenIMP] O review low group part 2: 2 minor findings (O-39..O-40) | 2026-12-26 |
| [#2444](https://github.com/Lu-Fi/openimp/issues/2444) | [T21/T23] VBR / SMART: the bit budget of a very long GOP overflows, the channel uses less than half of its rate | 2026-12-26 |
| [#2426](https://github.com/Lu-Fi/openimp/issues/2426) | [T21] P-picture list: motion window 0x50060, FSC 0x5004c and 0xb0000 differ from vendor 1.0.33 | 2026-12-26 |
| [#2379](https://github.com/Lu-Fi/openimp/issues/2379) | [T20/T21/T23/T30] E2 review low findings E2-29..33: radix cmdlist capacity check after write, T23 JPEG retry undocumented, t20_hs_apply half-switched SPS, list-value oracle, leftovers | 2026-12-26 |
| [#2295](https://github.com/Lu-Fi/openimp/issues/2295) | [T21/T23] T21 1.0.33 jzm_enc_api_nofpic_t21.o: the code at .so 0x93d60/0x941a8/0x941e0 is h264_get_mb_qp (E2-10) | 2026-12-25 |
| [#2242](https://github.com/Lu-Fi/openimp/issues/2242) | [T31/T20/T21/T30] GetSensorAttr never fails (vendor -1 without tuning, passes the ioctl error); GetBcshHue/GetAE_IT_MAX overwrite the value on error (I-32, I-31) | 2026-12-25 |
| [#2211](https://github.com/Lu-Fi/openimp/issues/2211) | [T21/T23/T30/T31] IMP_AO_Enable without IMP_AO_SetPubAttr divides by zero (fragment 0) -> SIGFPE | 2026-12-25 |
| [#1743](https://github.com/Lu-Fi/openimp/issues/1743) | [T21/T30] tx_isp_video_s_stream: T21 returns -515 after the walk, unwind after a failed subdev differs from stock (slots i..1); T21 core ioctl error print | 2026-12-24 |
| [#1766](https://github.com/Lu-Fi/openimp/issues/1766) | T21: tiziano_awb_init tests awb_first instead of awb_frz before the AWB hardware setup | 2026-12-24 |
| [#1767](https://github.com/Lu-Fi/openimp/issues/1767) | T21: tisp_sharpen_intp first curve used a logical shift of the gain (stock: sra for all seven) | 2026-12-24 |
| [#1696](https://github.com/Lu-Fi/openimp/issues/1696) | T21/T23: sensor_get_normal_fps not vendor-equal (T21 wrong formula, T23 stub returns 0) | 2026-12-23 |
| [#1702](https://github.com/Lu-Fi/openimp/issues/1702) | [T21] subdev view and link pad enum name input/output pads opposite to the vendor ko (names only) | 2026-12-23 |
| [#1792](https://github.com/Lu-Fi/openimp/issues/1792) | [T21] lifted gib/defog/dpc param_array_set: gib copies from the id as address, sizes shifted by one id (overflows) | 2026-12-23 |
| [#1617](https://github.com/Lu-Fi/openimp/issues/1617) | [T10/T20/T21/T32] open ch0 RTSP frame rate 6-17 % below the vendor under 3-client load (light-box stab rows, re-rated by #1615) | 2026-12-22 |
| [#1246](https://github.com/Lu-Fi/openimp/issues/1246) | [T21] diagsample slab_top field prints garbage (no /proc/slabinfo on T21) | 2026-12-22 |
| [#1482](https://github.com/Lu-Fi/openimp/issues/1482) | [T21] lifted ADR uses lift_xlate at 150 sites (same per-frame cost pattern as T23 AE) | 2026-12-16 |
| [#1386](https://github.com/Lu-Fi/openimp/issues/1386) | [T21] AE exposure caches: effect delay _exp_parameter[10] >= 9 indexes past ev/ad/ag/dg_cache (vendor-inherited) | 2026-12-12 |
| [#1374](https://github.com/Lu-Fi/openimp/issues/1374) | [T21] tisp_af_param_array_set/get: wrong objects and sizes, copies to raw stock addresses 0xa7408/0x289b8 | 2026-12-12 |

Plus 27 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T21](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT21).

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

- timps day/night `jump_pct` 15: [`6ddb26f3c`](https://github.com/Lu-Fi/thingino-firmware/commit/6ddb26f3c) ([#1216](https://github.com/Lu-Fi/openimp/issues/1216)), merged. Why: the PC420 ciao profile value was missing in aperto.
- `shvflip=1` in the profile ([`56ef28ae1`](https://github.com/Lu-Fi/thingino-firmware/commit/56ef28ae1)), merged. Why: sensor orientation of this board.
- Kernel 3.10 IPU: re-program the op on the wedge retry, hold AHB1 during an op ([`8e2f2155b`](https://github.com/Lu-Fi/thingino-firmware/commit/8e2f2155b), [#875](https://github.com/Lu-Fi/openimp/issues/875)), merged. Why: first OSD op after idle wedged the IPU.
- Diagnostic kernel 3.10 (dead-task, schedule and IRQ-entry checks, built-in reset diagnostics): [`4072b33a1`](https://github.com/Lu-Fi/thingino-firmware/commit/4072b33a1) ([#1083](https://github.com/Lu-Fi/openimp/issues/1083)), *pending*. Why: catch the silent resets.

## Not tested

- Wi-Fi reconnect robustness (open issues above).

**Date of the evidence:** 2026-11-22..2026-12-09 (box, soak)
