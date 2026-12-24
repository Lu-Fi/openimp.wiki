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
| [#1825](https://github.com/Lu-Fi/openimp/issues/1825) | [T30] t30_optdiff red on next: new UNINIT hit in cb_set_80000a1 (8edc206ab), never reviewed | medium | open |
| [#1807](https://github.com/Lu-Fi/openimp/issues/1807) | [T30] QEMU 0.7.43: qemu_t30x image streams no ISP frames (isp IRQs 0, encoder no frames) with open-tx-isp integ-1222o | medium | open |
| [#1743](https://github.com/Lu-Fi/openimp/issues/1743) | [T21/T30] tx_isp_video_s_stream: T21 returns -515 after the walk, unwind after a failed subdev differs from stock (slots i..1); T21 core ioctl error print | low | open |
| [#1682](https://github.com/Lu-Fi/openimp/issues/1682) | [T41/T40/T30] lifted common exit returns 0 instead of the delay-slot v0 (-EINVAL) for NULL / ERR_PTR args (7 functions, like #1472) | medium | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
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
| [#1001](https://github.com/Lu-Fi/openimp/issues/1001) | T10/T20/T21/T30: encoder rate = min(sensor, output) and GOP kept in seconds like the vendor (cross-SoC of #986) | 2026-12-02 |
| [#891](https://github.com/Lu-Fi/openimp/issues/891) | T30: device check of the AHB1 gate hold during an IPU op (kernel patch 0011, follow-up of #875) | 2026-12-01 |
| [#1069](https://github.com/Lu-Fi/openimp/issues/1069) | [T30] first picture after StartRecvPic is one frame older than with the vendor libimp (-148 vs -90 ms) | 2026-11-30 |
| [#965](https://github.com/Lu-Fi/openimp/issues/965) | [T30] encoder rate drop: vendor keep mask from the frame's sensor rate (encoder_get_fps_mask 0xb6524), OpenIMP paces by wall clock (cross-SoC of #921) | 2026-11-29 |
| [#958](https://github.com/Lu-Fi/openimp/issues/958) | [T21/T30] Helix 0x4010c channel field: cross-check the T23 rule (soc_vpu channel_id in bits 24..27) on the vendor T21/T30 libs | 2026-11-27 |
| [#932](https://github.com/Lu-Fi/openimp/issues/932) | [T21/T23/T30/T31] GetFrame next to a bound encoder shares the frames (cross-SoC of #922, vendor depth-list copy) | 2026-11-27 |
| [#948](https://github.com/Lu-Fi/openimp/issues/948) | [T21][T30] ISP flips lack the vendor Temper guard + 120 ms wait (cross-SoC from #944) | 2026-11-27 |
| [#908](https://github.com/Lu-Fi/openimp/issues/908) | T21/T30/T31: FrameSource keeps parked ready buffers 1 s after the reader stops (VBM_PULL_IDLE_MS), same as #905 on T23 | 2026-11-25 |
| [#840](https://github.com/Lu-Fi/openimp/issues/840) | [T30] default compact AWB (simple_3a=1) holds the calibration seed: strong yellow cast under warm room light vs vendor | 2026-11-23 |
| [#620](https://github.com/Lu-Fi/openimp/issues/620) | [T30] simple_3a=0 has no vendor AWB path (vendor 3A flow not complete on T30) | 2026-11-23 |

Plus 14 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T30](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT30).

Generated 2026-12-24 from GitHub labels.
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
