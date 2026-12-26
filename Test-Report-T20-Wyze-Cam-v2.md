# Test report: T20 Wyze Cam v2 (T20X, jxf23)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T20X, sensor jxf23, Wi-Fi RTL8189FTV, flash 16 MB. PTZ no. Audio, IR-cut: not recorded here.

## Firmware

- Profile `wyze_cam2_t20x_jxf23_rtl8189ftv`, kernel 3.10.14. A kernel 7.x open-stack profile `..._k7_open` exists as *pending* work.

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only).

## Results

- Light box gate run 2026-11-26/27: 5000 K better 8 (1 beyond vendor) / equal 146 / worse 0, 3000 K 7 / 1 / 144 / 0 ([5000 K report](https://lu-fi.github.io/openimp/lightbox/wyze-t20x-jxf23-kajplats-gate-1127-2026-11-27-5000.html), [3000 K report](https://lu-fi.github.io/openimp/lightbox/wyze-t20x-jxf23-kajplats-gate-1127-2026-11-27-3000.html)). Re-rated 2026-12-14 both still pass, worse 0 ([5000 K re-rated](https://lu-fi.github.io/openimp/lightbox/wyze-t20x-jxf23-kajplats-gate-1127-2026-11-27-5000-rerated-1214.html)). Gate counts are better / (of which beyond vendor) / equal / worse against the vendor stack in the same box. On 2026-12-14 the reports were re-rated under stricter rules ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)); the re-rated pages are linked where they differ.
- 72 h soak 2026-12-05..08: 0 unplanned reboots, 0 oops (`release.yaml`, `lightbox_soak`; first attempt 12-02 stopped for Wi-Fi/AP timeouts).
- Since 2026-12-14 the camera also runs kernel 7.x development images; driver rebind and reload tests there produced oopses that were tracked and fixed ([#1602](https://github.com/Lu-Fi/openimp/issues/1602)). They are not part of the 3.10 soak above.
- Earlier box runs 2026-11-08..10 and 2026-11-21 are in the report list of the repository (`docs/lightbox/`).

## Issues (generated)

<!-- issues:begin -->
**Open**

| Issue | Title | Severity | State |
|---|---|---|---|
| [#2484](https://github.com/Lu-Fi/openimp/issues/2484) | [open-tx-isp] Two checks exit 0 (green) when they skip: check_t32_fsfmt_2173.sh and check_t20_streamon_lock_2230.sh | low | open |
| [#2482](https://github.com/Lu-Fi/openimp/issues/2482) | [T20/T21/T23/T30] IMP_Encoder_PollingStream(chn, 0) returns at once; vendor waits without limit (follow-up of #2356) | medium | fix pending merge |
| [#2414](https://github.com/Lu-Fi/openimp/issues/2414) | [T20] timps drops AUs above 1 MiB (AU exceeds max buffer) at 1080p fixqp low QP | low | open |
| [#2254](https://github.com/Lu-Fi/openimp/issues/2254) | T10/T20/T30 H.264: vendor SPS has max_num_ref_frames 0 for a GOP of 1 | low | open |
| [#2085](https://github.com/Lu-Fi/openimp/issues/2085) | [common] shared header lows: equidistant modulation u16 keeps an unmasked step (len 2 differs from T20/T30 vendor), pad type names swapped, dead shims, QBUF guard fail-open | low | open |
| [#1965](https://github.com/Lu-Fi/openimp/issues/1965) | [T10/T20] kernel 3.10.14 config: ~410 KiB RAM (log ring, JFFS2 window), debug options only in diag builds, T10 bit-banged sensor I2C | low | open |
| [#1964](https://github.com/Lu-Fi/openimp/issues/1964) | [T10/T20] stability: bound the two endless register polls and replace BUG() / divide traps in frame paths (vendor-equal hazards) | low | open |
| [#1963](https://github.com/Lu-Fi/openimp/issues/1963) | [T10/T20] performance: measure and cut per-frame / IRQ cost (whole-frame cache sync per QBUF, DIS grid copy with DIS off, day/night switch with IRQs off) | low | open |
| [#1962](https://github.com/Lu-Fi/openimp/issues/1962) | [T10/T20] tests: per-function branch coverage of the vdiff replay (scenario proof = called once; review found 5 deviations in untaken branches) | low | open |
| [#1961](https://github.com/Lu-Fi/openimp/issues/1961) | [T10/T20] kernel 3.10.14: remaining soc_vpu / jz_nvpu / jz_ipu error-path defects (FLUSH_CACHE unchecked, CLOSE power-down race, lost free-list token, interruptible IPU waits); no lastpanic hook on T10 | low | open |
| [#1960](https://github.com/Lu-Fi/openimp/issues/1960) | [T10/T20] videobuf: MMAP pool never reuses holes (comment says it does); 3.10 dma-buf export without module owner (fd may outlive rmmod) | low | open |
| [#1959](https://github.com/Lu-Fi/openimp/issues/1959) | [T10/T20] hardening batch 2: S_CROP overflow, pipeline rollback reads subdevs[4], CSI copy without the #1098 fixes, kernel pointer in fmt.pix.priv, ext-memory / i2c write bounds | low | open |
| [#1958](https://github.com/Lu-Fi/openimp/issues/1958) | [T10/T20] bring-up switches writable in the ISR / FSM path, 57 dead lifted functions, 940 lines under #if 0, stale comments, Kbuild per-file flags without effect on 7.x | low | open |
| [#1957](https://github.com/Lu-Fi/openimp/issues/1957) | [T10/T20] firmware unit: 9 small deviations from the stock ko in branches the vdiff replay never takes (misaligned register write, masked sequence >= 5 bytes, iridix 32-bit LUT, NR rows, sensor FSM event 11 / flag) | low | open |
| [#1956](https://github.com/Lu-Fi/openimp/issues/1956) | [T10/T20] IQ bin validator: night table header unchecked, 32-bit size product wraps on the target (host test is 64 bit); contrast curve and AE_BALANCED read past their tables | low | open |
| [#1953](https://github.com/Lu-Fi/openimp/issues/1953) | [T10/T20] sensor fps path: 32-bit VTS overflow for fractional rates (30000/1001), 7.x bridge rounds the fps word, probe error paths unbalanced | low | open |
| [#1951](https://github.com/Lu-Fi/openimp/issues/1951) | [T10/T20] rmmod after a failed stream-off leaves the firmware kthread running on freed state; stale static ispcore after re-probe (3.10); semaphore leak per reload | medium | open |
| [#1950](https://github.com/Lu-Fi/openimp/issues/1950) | [T10/T20] video-in: G_INPUT without an active sensor oopses (NULL vi->active), list walks read past the list head, S_INPUT error labels swapped | medium | open |
| [#1947](https://github.com/Lu-Fi/openimp/issues/1947) | [T20 7.x] soc-vpu-t20 on kernel 7.x is the unpatched vendor driver: signal spin in vpu_wait_complete, double free-list add, user kernel pointers, raw register window (3.10 fixes 0097-0104 missing) | high | open |
| [#1907](https://github.com/Lu-Fi/openimp/issues/1907) | [T20/T31 7.x] thingino master pins OpenIMP b14b292c (2026-11-23) for kernel 7: #1572 and #1574 were measured on a stack 738 commits behind next | - | open |
| [#1598](https://github.com/Lu-Fi/openimp/issues/1598) | [T20 7.x] SDK platform glue re-registers its static platform devices on re-probe; MEM resources end one byte past the block | medium | open |
| [#1142](https://github.com/Lu-Fi/openimp/issues/1142) | [T20] Soak: unplanned kernel restart after 33.9 h (PC __delay, panic path, no lastpanic) on rl1b image | high | open |
| [#955](https://github.com/Lu-Fi/openimp/issues/955) | [T20] light box: open pass runs on a reloaded tx-isp module, vendor after a reboot (ISP 0x204 0 vs 0x400) | low | open |
| [#792](https://github.com/Lu-Fi/openimp/issues/792) | [T20] Vendor-vs-open AE A/B with the vendor AE graph default (split from #603) | medium | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#2443](https://github.com/Lu-Fi/openimp/issues/2443) | [T10/T20] FrameSource rounds heights to a multiple of 8: probably an obsolete workaround for the VPU motion window | 2026-12-26 |
| [#2343](https://github.com/Lu-Fi/openimp/issues/2343) | [OpenIMP] O review low group part 2: 2 minor findings (O-39..O-40) | 2026-12-26 |
| [#2434](https://github.com/Lu-Fi/openimp/issues/2434) | [T10/T20] rate control walks down to the minimum QP while over the bit rate (GOP 3, T10 SMART) | 2026-12-26 |
| [#2433](https://github.com/Lu-Fi/openimp/issues/2433) | [T10/T20] rate control: the gopRelation history and the GOP bit budget wrap in 32 bits | 2026-12-26 |
| [#2379](https://github.com/Lu-Fi/openimp/issues/2379) | [T20/T21/T23/T30] E2 review low findings E2-29..33: radix cmdlist capacity check after write, T23 JPEG retry undocumented, t20_hs_apply half-switched SPS, list-value oracle, leftovers | 2026-12-26 |
| [#2231](https://github.com/Lu-Fi/openimp/issues/2231) | [T10/T20] 3.10 dma-buf release: module_put as the last call leaves a return in unloaded text (document) | 2026-12-25 |
| [#2230](https://github.com/Lu-Fi/openimp/issues/2230) | [T10/T20] channel stream-on not under core->stop_lock: races the core stream-off of the same channel (vendor-equal) | 2026-12-25 |
| [#2229](https://github.com/Lu-Fi/openimp/issues/2229) | [T10/T20] 7.x frame queue flags TIMESTAMP_MONOTONIC while the stamps are CLOCK_MONOTONIC_RAW (stock-equal, document) | 2026-12-25 |
| [#2297](https://github.com/Lu-Fi/openimp/issues/2297) | [T10/T20] T30 got width x height x 2 for exactly this reason (#697: "a noisy picture overran it and hung the (E2-03) | 2026-12-25 |
| [#2253](https://github.com/Lu-Fi/openimp/issues/2253) | T10/T20/T30 H.264: SPS gaps_in_frame_num_value_allowed_flag must be 1 in every SPS (vendor) | 2026-12-25 |
| [#2252](https://github.com/Lu-Fi/openimp/issues/2252) | T10/T20/T30 H.264: SPS max_num_ref_frames drops to 1 on every SPS rebuild (vendor: from maxHSkipType) | 2026-12-25 |
| [#2242](https://github.com/Lu-Fi/openimp/issues/2242) | [T31/T20/T21/T30] GetSensorAttr never fails (vendor -1 without tuning, passes the ioctl error); GetBcshHue/GetAE_IT_MAX overwrite the value on error (I-32, I-31) | 2026-12-25 |
| [#2241](https://github.com/Lu-Fi/openimp/issues/2241) | [T10/T20/T30] ISP tuning caches (DRC, Temper, WDR) survive Disable/EnableTuning: a Set with the old value is dropped (I-19) | 2026-12-25 |
| [#1857](https://github.com/Lu-Fi/openimp/issues/1857) | [T20] frame_channel_video_irq_notify: 7.x build stamps frames with CLOCK_MONOTONIC (ktime_get_ns), vendor and 3.10 path use getrawmonotonic (proof-gap review) | 2026-12-25 |
| [#1955](https://github.com/Lu-Fi/openimp/issues/1955) | [T10/T20] undocumented deviations from the stock driver: compact AWB default, tuning ioctl changes (WaitFrameDone ms, errno), capture path (sizeimage, dmabuf, qbuf_guard, MMAP pool): BEYOND_VENDOR rows missing | 2026-12-25 |
| [#1954](https://github.com/Lu-Fi/openimp/issues/1954) | [T10/T20] compact AWB colour-temperature lookup t20_awb_ct_update does not clamp to the mesh axes (vendor AWB_mesh 0x2ba04.. clamps): garbage CT outside the axes | 2026-12-25 |
| [#1952](https://github.com/Lu-Fi/openimp/issues/1952) | [T10/T20] SetSensorFPS with a zero low word (e.g. den 0x10000) divides by zero in the sensor driver: kernel oops, no check in apical_isp_fps_s_control | 2026-12-25 |
| [#1949](https://github.com/Lu-Fi/openimp/issues/1949) | [T10/T20] isp_core_frame_channel_streamoff is check-then-act: two stoppers decrement chan_state twice (sleeping wait widened the vendor window) | 2026-12-25 |
| [#1948](https://github.com/Lu-Fi/openimp/issues/1948) | [T10/T20] AE/AWB ROI rejected when the left edge is >= 128/255: ae_roi.part.1 / awb_roi.part.2 shift signed (vendor srl 0x187c4 / 0x18a54) | 2026-12-25 |
| [#1599](https://github.com/Lu-Fi/openimp/issues/1599) | [T20 7.x] small port items: jz_proc on error paths, LISTEN_BUF wake, sensor unbind UAF/owner, -w hides API errors, SDK pin skew, n_gains | 2026-12-23 |

Plus 22 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T20](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT20).

Generated 2026-12-26 from GitHub labels.
<!-- issues:end -->

## OIMP Plus (generated)

<!-- plus:begin -->
| Feature | What it does | On this SoC | Default | Proof |
|---|---|---|---|---|
| oimp_ae_plus | faster, overshoot-free auto exposure | kernel: `ae_speed` | 0 | not yet measured in the box |
| oimp_awb_plus | gray-world / hold-last fallback, EV blend, saturation weighting, recover | kernel: `awb_sat_weight`, `awb_gw_fallback`, `awb_hold_last` | 0 | not yet measured in the box |
| oimp_gamma_plus | brightness-dependent gamma strength (EV knots) | kernel: `gamma_ev_knot`, `gamma_ev_str` | off (identity) | not yet measured in the box |
| oimp_flicker_plus | mains-flicker detector, optional automatic anti-flicker | userspace (OpenIMP) | 0 | not yet measured in the box |
| oimp_dn_plus | visible-light figure for the day/night decision (observer only) | kernel: `dn_vis` | 0 | not yet measured in the box |
| oimp_mix_plus | blends several illuminants in a mixed-light scene | no | - | - |

Availability is read from the open-tx-isp driver code (`git grep` on `next`), so a switch is listed only when this SoC's driver has it. Default 0 / off = vendor behaviour unless shown; every switch can be set back at runtime (sysfs). Features without a Plus ON vs OFF box phase are not listed as wins. Source: open-tx-isp `docs/BEYOND_VENDOR.md`, OpenIMP light-box reports.

Generated 2026-12-21 from the OIMP Plus feature table.
<!-- plus:end -->

## Adaptations made

- IPU mid-frame wedge mitigation on kernel 3.10 (fast detect, reset, retry): [`ea08985c0`](https://github.com/Lu-Fi/thingino-firmware/commit/ea08985c0), merged. Why: T20 IPU could wedge mid-frame.
- T10/T20 presets 20 fps and 16k audio bitrate ([`cc9524433`](https://github.com/Lu-Fi/thingino-firmware/commit/cc9524433), merged). Why: lower CPU load on small SoCs.
- Kernel 7.x: T20 open-tx-isp port [`e13975a4d`](https://github.com/Lu-Fi/thingino-firmware/commit/e13975a4d) and profile `wyze_cam2_t20x_jxf23_rtl8189ftv_k7_open` [`3cb239c29`](https://github.com/Lu-Fi/thingino-firmware/commit/3cb239c29), *pending*.

## Not tested

- Kernel 7.x open stack on this model (pending).

**Date of the evidence:** 2026-11-26/27 (box), 2026-12-05..08 (soak)
