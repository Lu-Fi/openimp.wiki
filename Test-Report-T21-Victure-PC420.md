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
| [#1792](https://github.com/Lu-Fi/openimp/issues/1792) | [T21] lifted gib/defog/dpc param_array_set: gib copies from the id as address, sizes shifted by one id (overflows) | high | open |
| [#1778](https://github.com/Lu-Fi/openimp/issues/1778) | T21: isp_vic_frd_show error-log loop bound unsigned (stock: signed i < err_all) | low | open |
| [#1773](https://github.com/Lu-Fi/openimp/issues/1773) | T21: __fill_v4l2_buffer returned 0 for buffer states other than QUEUED/ACTIVE/DONE/ERROR (stock returns the state) | low | open |
| [#1769](https://github.com/Lu-Fi/openimp/issues/1769) | [T21] three tparams directory pointers point at unrelated variables (adr_light_end, adr_gam_y, coc_kneepoint_pow) instead of the tables inside tparams | low | open |
| [#1767](https://github.com/Lu-Fi/openimp/issues/1767) | T21: tisp_sharpen_intp first curve used a logical shift of the gain (stock: sra for all seven) | low | open |
| [#1766](https://github.com/Lu-Fi/openimp/issues/1766) | T21: tiziano_awb_init tests awb_first instead of awb_frz before the AWB hardware setup | low | open |
| [#1743](https://github.com/Lu-Fi/openimp/issues/1743) | [T21/T30] tx_isp_video_s_stream: T21 returns -515 after the walk, unwind after a failed subdev differs from stock (slots i..1); T21 core ioctl error print | low | open |
| [#1702](https://github.com/Lu-Fi/openimp/issues/1702) | [T21] subdev view and link pad enum name input/output pads opposite to the vendor ko (names only) | low | fix pending merge |
| [#1697](https://github.com/Lu-Fi/openimp/issues/1697) | [T21] tisp_param_operate_process: get-array reply length wraps differently from the vendor ((uint16_t)len + 24 instead of (uint16_t)(len + 24)) | low | open |
| [#1696](https://github.com/Lu-Fi/openimp/issues/1696) | T21/T23: sensor_get_normal_fps not vendor-equal (T21 wrong formula, T23 stub returns 0) | low | fix pending merge |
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
| [#1617](https://github.com/Lu-Fi/openimp/issues/1617) | [T10/T20/T21/T32] open ch0 RTSP frame rate 6-17 % below the vendor under 3-client load (light-box stab rows, re-rated by #1615) | 2026-12-22 |
| [#1246](https://github.com/Lu-Fi/openimp/issues/1246) | [T21] diagsample slab_top field prints garbage (no /proc/slabinfo on T21) | 2026-12-22 |
| [#1482](https://github.com/Lu-Fi/openimp/issues/1482) | [T21] lifted ADR uses lift_xlate at 150 sites (same per-frame cost pattern as T23 AE) | 2026-12-16 |
| [#1386](https://github.com/Lu-Fi/openimp/issues/1386) | [T21] AE exposure caches: effect delay _exp_parameter[10] >= 9 indexes past ev/ad/ag/dg_cache (vendor-inherited) | 2026-12-12 |
| [#1374](https://github.com/Lu-Fi/openimp/issues/1374) | [T21] tisp_af_param_array_set/get: wrong objects and sizes, copies to raw stock addresses 0xa7408/0x289b8 | 2026-12-12 |
| [#1372](https://github.com/Lu-Fi/openimp/issues/1372) | [T21] tisp_lsc_param_array_set/get: lift put lut_num/mesh_lsc_str/t_linear on af_array_fird1 (8 KiB .bss overwrite, id used as source pointer) | 2026-12-12 |
| [#1371](https://github.com/Lu-Fi/openimp/issues/1371) | [T21] gib_deir_r/g/b are one word: DEIR interpolation writes 128 B past each (module .bss overwrite) | 2026-12-12 |
| [#1306](https://github.com/Lu-Fi/openimp/issues/1306) | [T21] push model: PollingStream returns -1 at once when no stream is ready (push_cond realtime cond, monotonic deadline) | 2026-12-09 |
| [#1308](https://github.com/Lu-Fi/openimp/issues/1308) | [T41/T21/T31] isp-w02 snapraw timeout frees the buffer with the VIC MDMA armed (cross-SoC of #1254) | 2026-12-09 |
| [#1253](https://github.com/Lu-Fi/openimp/issues/1253) | [T20/T21/T23/T30] Helix LOCKSTAT RUN time wraps when the RUN crosses a second (unsigned nsec division); kick_us torn 64-bit read | 2026-12-09 |
| [#1247](https://github.com/Lu-Fi/openimp/issues/1247) | [T21] check that the static ADR work buffers (adr_oem.inc:9435, :19318) are never used from two contexts at once | 2026-12-09 |
| [#1250](https://github.com/Lu-Fi/openimp/issues/1250) | [T21] PC420: rare boot with WLAN joined (4-way handshake done) but no DHCP lease for 200 s | 2026-12-07 |
| [#1147](https://github.com/Lu-Fi/openimp/issues/1147) | [T21] ch0 loses 2-3 frames after some IDR pictures (3x+ gaps) under soak load | 2026-12-06 |
| [#1157](https://github.com/Lu-Fi/openimp/issues/1157) | [T21/T23/T40/T41] ae_speed=2: #1126 set-2 protection (fall-only boost, fall floor 0.5) wired on T31 only | 2026-12-03 |
| [#1072](https://github.com/Lu-Fi/openimp/issues/1072) | [T21] 2-4 % of capture intervals skip 1-3 frames under soak load (driver stamp histogram, #1063) | 2026-12-02 |
| [#1001](https://github.com/Lu-Fi/openimp/issues/1001) | T10/T20/T21/T30: encoder rate = min(sensor, output) and GOP kept in seconds like the vendor (cross-SoC of #986) | 2026-12-02 |
| [#1131](https://github.com/Lu-Fi/openimp/issues/1131) | [T23/T21] lifted indirect calls (unresolved jalr) call isp_printf instead of the OEM op (cross-SoC from #199) | 2026-12-02 |
| [#1117](https://github.com/Lu-Fi/openimp/issues/1117) | [T21] ispcore_pad_event_handle 0x3000009: lifted crop/scaler attr array in the wrong order (unreachable today) | 2026-12-01 |
| [#1088](https://github.com/Lu-Fi/openimp/issues/1088) | [T21] /proc/jz/isp/isp-fs gives no capture counters on the open tx-isp-t21 ko (vendor prints queue/lost buffers) | 2026-12-01 |
| [#1000](https://github.com/Lu-Fi/openimp/issues/1000) | T21: H.264 macroblock rate control off by default (vendor 1.0.33 always runs h264_get_mb_qp) | 2026-12-01 |

Plus 13 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T21](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT21).

Generated 2026-12-23 from GitHub labels.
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
