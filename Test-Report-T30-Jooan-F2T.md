# Test report: T30 Jooan F2T (T30X, sc4236)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T30X, sensor sc4236, Ethernet, flash 16 MB. Remote lab camera, 1 device tested. Audio input/output device-tested (see results); IR-cut: not recorded here.

## Firmware

- Profile `jooan_f2t_t30x_sc4236_eth`, kernel 3.10.14. Open stack and vendor stack swapped at runtime on the same board (no flash needed).

## Stacks tested

OpenIMP + open-tx-isp, and the vendor stack on the same board as reference.

## Results

- T30 is a gate SoC since 2026-11-03; every matrix cell is judged on this camera. State 2026-11-14: ISP core, AE, day/night, JPEG, FrameSource, audio, OSD, IVS, reload (10/10), rate-control modes work like the vendor; H.264 with a calmer first window (better), H.265 on Radix vendor-equal incl. live rate-control changes, software rotation, ISP bypass graph ([Per-SoC Status](Per-SoC-Status), [#208](https://github.com/Lu-Fi/openimp/issues/208), [#212](https://github.com/Lu-Fi/openimp/issues/212), [#216](https://github.com/Lu-Fi/openimp/issues/216), [#218](https://github.com/Lu-Fi/openimp/issues/218), [#228](https://github.com/Lu-Fi/openimp/issues/228)).
- No light-box run and no gate soak yet (`release.yaml`: T30 `null`).

## Issues (generated)

<!-- issues:begin -->
**Open**

| Issue | Title | Severity | State |
|---|---|---|---|
| [#2254](https://github.com/Lu-Fi/openimp/issues/2254) | T10/T20/T30 H.264: vendor SPS has max_num_ref_frames 0 for a GOP of 1 | low | open |
| [#2253](https://github.com/Lu-Fi/openimp/issues/2253) | T10/T20/T30 H.264: SPS gaps_in_frame_num_value_allowed_flag must be 1 in every SPS (vendor) | low | open |
| [#2252](https://github.com/Lu-Fi/openimp/issues/2252) | T10/T20/T30 H.264: SPS max_num_ref_frames drops to 1 on every SPS rebuild (vendor: from maxHSkipType) | medium | open |
| [#2245](https://github.com/Lu-Fi/openimp/issues/2245) | [T30/T31] DMIC disable paths can wait forever on a stalled oss2 DMIC read (A-08) | low | open |
| [#2242](https://github.com/Lu-Fi/openimp/issues/2242) | [T31/T20/T21/T30] GetSensorAttr never fails (vendor -1 without tuning, passes the ioctl error); GetBcshHue/GetAE_IT_MAX overwrite the value on error (I-32, I-31) | medium | open |
| [#2241](https://github.com/Lu-Fi/openimp/issues/2241) | [T10/T20/T30] ISP tuning caches (DRC, Temper, WDR) survive Disable/EnableTuning: a Set with the old value is dropped (I-19) | medium | open |
| [#2240](https://github.com/Lu-Fi/openimp/issues/2240) | [T30] tx_isp_csi_activate_subdev dereferences an ERR_PTR clock array (vendor 0x2eb4 skips it) | low | open |
| [#2228](https://github.com/Lu-Fi/openimp/issues/2228) | [T30] ldc_core_ops_init alloc-failure exit leaks the LDC bin file (no filp_close, vendor-equal) | low | open |
| [#2227](https://github.com/Lu-Fi/openimp/issues/2227) | [T30] frame channel owner lost after fs_slake_module: a second open after slake + activate frees the queue of the open fd | medium | fix pending merge |
| [#2226](https://github.com/Lu-Fi/openimp/issues/2226) | [T30] DIS validate_motion_vectors writes up to 961 24-byte records into the 256-record motion buffer (grid from reg 0x908, vendor-equal, no bound) | medium | fix pending merge |
| [#2085](https://github.com/Lu-Fi/openimp/issues/2085) | [common] shared header lows: equidistant modulation u16 keeps an unmasked step (len 2 differs from T20/T30 vendor), pad type names swapped, dead shims, QBUF guard fail-open | low | open |
| [#2080](https://github.com/Lu-Fi/openimp/issues/2080) | [T30] proposal: SmartSens sensor drivers resend the whole denoise register group (8-12 i2c writes) at every analogue gain update; common checked fps / GPIO helpers for the sensor template | low | open |
| [#2079](https://github.com/Lu-Fi/openimp/issues/2079) | [T30] proposal: one shared Apical firmware unit for T10 / T20 / T30 (about 15k duplicated lines; five T30-only lift errors found where the T20 twin is right) and a table for the 52 system_* wrappers | low | open |
| [#2078](https://github.com/Lu-Fi/openimp/issues/2078) | [T30] proposal: idle power - firmware thread wakes 100 times per second without a stream; NCU / LDC / MSCALER clocks on at every open even when not linked | low | open |
| [#2077](https://github.com/Lu-Fi/openimp/issues/2077) | [T30] proposal: cut hard-IRQ time (day/night reload of 93 calibration SETs runs in the frame-end IRQ, 256 histogram MMIO reads per frame during AE cooldown, repeated gamma / mesh reloads, IRQ load statistics) | low | open |
| [#2076](https://github.com/Lu-Fi/openimp/issues/2076) | [T30] tx_isp_t30_v4l2.c (/dev/videoN adapter): no ownership check against the private nodes, DQBUF blocks under video->lock, no .mmap, O_NONBLOCK lost - unit is not built with the shipped 3.10.14 config | low | open |
| [#2075](https://github.com/Lu-Fi/openimp/issues/2075) | [T30] kernel 3.10.14 soc-t30 lows: sched_clock product wraps after 208 days and the OST 64-bit read can jump 2^32 ticks, poweroff waits unbounded on the RTC, T30-only SPI0_PC patch applied for any SoC, isp_scaler module parameter keys wrong | low | open |
| [#2074](https://github.com/Lu-Fi/openimp/issues/2074) | [T30] proof coverage: all 254 evidence rows are refc (lift-vs-lift) oracles, 9 confirmed deviations sit in 'proven' functions; ~450 functions have no vendor-based proof; no test for the kernel patches and the 4 sensor drivers | low | open |
| [#2073](https://github.com/Lu-Fi/openimp/issues/2073) | [T30] printk in hard IRQ and per-call pr_info lines (frame-end debug prints, every 32nd AE update, per ioctl / SET_FORMAT with %p kernel pointers); fmt.pix.priv returns a kernel address | low | open |
| [#2072](https://github.com/Lu-Fi/openimp/issues/2072) | [T30] lift leftovers for the de-lift queue: raw kmalloc_caches / GFP numbers, open-coded UP spinlock, goto-code LDC init, integers in pointer variables, spi_io_read_sample still raw, dead shadow state, swapped constant names | low | open |
| [#2071](https://github.com/Lu-Fi/openimp/issues/2071) | [T30] lifecycle lows: semaphore leaked per ISP init, double misc_deregister in the probe error path, clocks left enabled after a failed activate, no undo when kthread_run fails | low | open |
| [#2070](https://github.com/Lu-Fi/openimp/issues/2070) | [T30] undocumented deviations: BEYOND_VENDOR rows missing (core remove without slake, IRQ quiesce, sensor-module notifier, VIC ISR prints, strict bin load, CCM init writes); the 13 vendor module parameters have perm 0 instead of 0444 | low | open |
| [#2069](https://github.com/Lu-Fi/openimp/issues/2069) | [T30] core / VIC / CSI / MSCALER: nine small deviations from the vendor ko (CSI reset pulse lost, swapped core_ops_ioctl bodies, link-setup codes, unbalanced mutex_unlock, YUV / RGB formats dropped, bytesperline, extra MMIO reads) | low | open |
| [#2068](https://github.com/Lu-Fi/openimp/issues/2068) | [T30] firmware unit: 14 small deviations from the vendor ko in API commands and init (return codes, masks, u16/u32 LUT entries, extra register writes, loop bound, IRQ enable) | low | open |
| [#2067](https://github.com/Lu-Fi/openimp/issues/2067) | [T30] shipped sensor drivers: imx307 set_fps divides by zero after a failed HMAX i2c read and writes an invalid SHS; sc1235 truncates exposure above 4095 lines; sc4236 / sc2235 oops on an unsupported module parameter | medium | open |
| [#2066](https://github.com/Lu-Fi/openimp/issues/2066) | [T10/T20/T21/T23/T30] kernel 3.10.14 cgu_set_parent drops a parent-only change (register written only when the divider differs; fixed for T31 by 0091); T30 PLL calculation wraps in 32 bit | medium | open |
| [#2065](https://github.com/Lu-Fi/openimp/issues/2065) | [T30] kernel 3.10.14 Radix (H.265) VPU: no per-job state (late completion gives every later RUN the previous job's result), vpu_open returns -EBUSY with the spinlock held and resets 655 ms with IRQs off, vpu_release clears the SR bit in CPM_OPCR | medium | open |
| [#2064](https://github.com/Lu-Fi/openimp/issues/2064) | [T30] /dev/tx-isp open count is never started (refcnt++ only when already non-zero): with two openers the first close stops clocks, fw thread and sensor under the other (vendor-equal) | medium | open |
| [#2063](https://github.com/Lu-Fi/openimp/issues/2063) | [T30] hang class: unbounded busy waits (VIC_CONTROL after MIPI start, ISP status 0x130/0x134, _GET_LUT_PTR on a NULL lookup) and silent stream-on failures (LFB timeout, NCU/LDC without buffers) - vendor-equal | medium | open |
| [#2062](https://github.com/Lu-Fi/openimp/issues/2062) | [T30] sensor registration: failed g_chip_ident unregisters the i2c client before tx_isp_subdev_deinit (write into freed sensor object); cbus_type 2 dereferences a NULL subdev (vendor-equal) | medium | open |
| [#2061](https://github.com/Lu-Fi/openimp/issues/2061) | [T30] frame channel queue has no lock across DQBUF / STREAMOFF / REQBUFS / STREAMON: DQBUF tests done_list outside done_lock (list_del on the head possible), error paths leak or re-queue buffers | medium | open |
| [#2060](https://github.com/Lu-Fi/openimp/issues/2060) | [T30] direct (non-LFB) NV12 writer path is an own implementation: no Y/UV bank comparison, no pause/resume, no NULL BUFFER_DONE as in the vendor ISR; no BEYOND_VENDOR row | medium | open |
| [#2056](https://github.com/Lu-Fi/openimp/issues/2056) | [T30] calibration loader: cached parameter manager is reused on every later core init (vendor re-reads the file and restores the live tables); a missing bin fails the ISP open; short customer block is read out of bounds | medium | open |
| [#2055](https://github.com/Lu-Fi/openimp/issues/2055) | [T30] tx_isp_t30_restore_linear_irq_pipeline rewrites TOP registers 0x40/0x44/0x80..0x9c/0x10/0x14/0x18/0x110/0x118/0x124 as whole words at every stream-on (own register copy, not a vendor function) | medium | open |
| [#2052](https://github.com/Lu-Fi/openimp/issues/2052) | [T30] default AE is the own compact controller (simple_3a=1), not the vendor AE flow; SetAeStrategy and sensor digital gain have no effect; no BEYOND_VENDOR row | medium | open |
| [#2051](https://github.com/Lu-Fi/openimp/issues/2051) | [T30] sc1235 sensor: max_again 256410 is not a gain-table entry (0xf0 = 256041, 0xf1 = 256435): at the AE gain cap the sensor gets analogue gain code 0 | high | open |
| [#1981](https://github.com/Lu-Fi/openimp/issues/1981) | [T21] kernel 3.10.14 low findings: IPU GET_PBUFF memset(NULL) after a failed kmalloc, soc_vpu TLB ioctl slips, helix /proc param over-read, wdt_control/wdt_time proc writers use the seq_file as wdt state | low | open |
| [#1980](https://github.com/Lu-Fi/openimp/issues/1980) | [T21] helix __vpu_reset and the ISP reset do unlocked read-modify-write on CPM_SRBC and write back a stale snapshot: an ISP stop request can be erased (vendor-equal) | low | open |
| [#1979](https://github.com/Lu-Fi/openimp/issues/1979) | [T21] SetSensorFPS with a zero low word (e.g. den 0x10000) divides by zero in the T21 sensor drivers (kernel oops); 32-bit overflow for fractional rates; no check on the ISP forward path | medium | open |
| [#1978](https://github.com/Lu-Fi/openimp/issues/1978) | [T21] seven shipped T21 sensor drivers request reset/pwdn GPIOs on every registration and free them unconditionally in remove (fixed only for jxf23 by SDK patch 0005) | medium | open |
| [#1977](https://github.com/Lu-Fi/openimp/issues/1977) | [T21] kernel 3.10.14: Ingenic clk refcount is unlocked; since patch 0011 the IPU (preemptible) and helix share the AHB1 gate: gate can end closed with count 1 (encoder/IPU stall) | medium | open |
| [#1961](https://github.com/Lu-Fi/openimp/issues/1961) | [T10/T20] kernel 3.10.14: remaining soc_vpu / jz_nvpu / jz_ipu error-path defects (FLUSH_CACHE unchecked, CLOSE power-down race, lost free-list token, interruptible IPU waits); no lastpanic hook on T10 | low | open |
| [#1807](https://github.com/Lu-Fi/openimp/issues/1807) | [T30] QEMU 0.7.43: qemu_t30x image streams no ISP frames (isp IRQs 0, encoder no frames) with open-tx-isp integ-1222o | medium | open |
| [#1682](https://github.com/Lu-Fi/openimp/issues/1682) | [T41/T40/T30] lifted common exit returns 0 instead of the delay-slot v0 (-EINVAL) for NULL / ERR_PTR args (7 functions, like #1472) | medium | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#2211](https://github.com/Lu-Fi/openimp/issues/2211) | [T21/T23/T30/T31] IMP_AO_Enable without IMP_AO_SetPubAttr divides by zero (fragment 0) -> SIGFPE | 2026-12-25 |
| [#2058](https://github.com/Lu-Fi/openimp/issues/2058) | [T30] DIS block: dis_analyze_stats lets dis_analyze write 2 words through pointers to single ints (kernel stack overwrite), validate_motion_vectors steps 6 instead of 24 bytes, iir_filter_v2 and dis_update_settings differ from the vendor | 2026-12-25 |
| [#2053](https://github.com/Lu-Fi/openimp/issues/2053) | [T30] ldc_core_ops_init reads /etc/sensor/ldc_<sensor>.bin with vfs_read but without set_fs(KERNEL_DS): the LDC parameter file is never loaded (vendor sets addr_limit) | 2026-12-25 |
| [#2054](https://github.com/Lu-Fi/openimp/issues/2054) | [T30] channel stream-on writes register 0x104 with mask 0xf800ffff (clears bits 16..26, keeps bit 27); vendor clears bit 27 only (0xf7ffffff) | 2026-12-25 |
| [#2059](https://github.com/Lu-Fi/openimp/issues/2059) | [T30] selftest_sensor_id calls the ADDRESS of the get_id slot as code (vendor 0x1f724 loads the callback): oops on the selftest command | 2026-12-25 |
| [#2057](https://github.com/Lu-Fi/openimp/issues/2057) | [T30] apical_cmd_process: condition after apical_api_read_buffer is inverted (vendor 0x1f1a8 beqz skips the clear): API buffer size is never cleared | 2026-12-25 |
| [#2171](https://github.com/Lu-Fi/openimp/issues/2171) | [T30] read_data (Apical command port) swaps the byte sources of bits 15:8 and 7:0 and uses arithmetic shifts (vendor 0x1ec70; T20 twin already fixed) | 2026-12-25 |
| [#2050](https://github.com/Lu-Fi/openimp/issues/2050) | [T30] sensor_fsm_process_state: arms of state 4 and state 6 are swapped (vendor jump table .rodata 0x19b0): sensor_sw_init never runs after sensor_hw_init | 2026-12-25 |
| [#1743](https://github.com/Lu-Fi/openimp/issues/1743) | [T21/T30] tx_isp_video_s_stream: T21 returns -515 after the walk, unwind after a failed subdev differs from stock (slots i..1); T21 core ioctl error print | 2026-12-24 |
| [#1825](https://github.com/Lu-Fi/openimp/issues/1825) | [T30] t30_optdiff red on next: new UNINIT hit in cb_set_80000a1 (8edc206ab), never reviewed | 2026-12-24 |
| [#1837](https://github.com/Lu-Fi/openimp/issues/1837) | [T30] readable mscaler_frame_channel_streamoff.isra.0 returns int 0, OEM v0 is residue: auto oracle DEVIATION in integ-1223m-t30 | 2026-12-23 |
| [#1601](https://github.com/Lu-Fi/openimp/issues/1601) | [T30] tx-isp-t30.ko on next calls APICAL_READ_16 but nothing defines it: unresolved symbol, insmod fails | 2026-12-20 |
| [#1537](https://github.com/Lu-Fi/openimp/issues/1537) | T30: s_ctrl 0x8000025 copies 12 user bytes into a 4-byte stack local (stack overwrite), flag inverted, wrong divisor width | 2026-12-18 |
| [#1353](https://github.com/Lu-Fi/openimp/issues/1353) | [OIMP Plus] flicker_plus detector compared frames ~1 s apart: blind to 100/120 Hz bands at integer fps | 2026-12-12 |
| [#1304](https://github.com/Lu-Fi/openimp/issues/1304) | T30 lift bug: apical_sbus_i2c_init/apical_sbus_isp_init store raw ko offsets as bus callbacks | 2026-12-11 |
| [#1266](https://github.com/Lu-Fi/openimp/issues/1266) | [T30] first 1080p JPEG after a cold start runs as ~34 VPU jobs with a CPU parse (~0.31 ms/KB) | 2026-12-11 |
| [#1282](https://github.com/Lu-Fi/openimp/issues/1282) | [T30] csi_reset_us module parameter (fast-boot CSI reset waits) needs a device proof | 2026-12-11 |
| [#1253](https://github.com/Lu-Fi/openimp/issues/1253) | [T20/T21/T23/T30] Helix LOCKSTAT RUN time wraps when the RUN crosses a second (unsigned nsec division); kick_us torn 64-bit read | 2026-12-09 |
| [#1265](https://github.com/Lu-Fi/openimp/issues/1265) | [T30] #1215 CreateChn encoder buffer zeroing costs ~130 ms on the first JPEG after a cold start | 2026-12-07 |
| [#1215](https://github.com/Lu-Fi/openimp/issues/1215) | [T30] late chn0 start fails: rmem fragmented, t30-helix-ref (HSkip 3rd ref, 3060 KB) not allocatable, encoder restart loop | 2026-12-05 |

Plus 19 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T30](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT30).

Generated 2026-12-25 from GitHub labels.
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

- None: the stock profile runs unchanged; all changes are in OpenIMP / open-tx-isp (see issues).

## Not tested

- Light box, 72 h soak, AEC measurement.

**Date of the evidence:** 2026-11-03..14 (device runs)
